# Computer-use agent portal (agents acting for a human owner)

- **category**: other
- **provider**: internal (custom)
- **reusable**: yes — the wrapper, capability intersection, limiter charging, usage buffering and run tagging are plain TypeScript over Next.js route handlers and a document database; the domain-specific handlers are the only part to replace.
- **docs**: n/a

A dedicated portal (HTML pages plus a JSON API under one route prefix) that browser or computer-use agents operate on behalf of a human owner. Each agent has its own token, capabilities and budget; every request is authorised against the owner's current rights, rate-limited, audited and metered. Pairs with [agent-session-tokens](../auth/agent-session-tokens.md) for sign-in, [firestore-claim-lease-queue](../database/firestore-claim-lease-queue.md) for work distribution and [audit-log-soft-delete](audit-log-soft-delete.md) for accountability and undo. The server-side URL fetch it needs for images follows [ssrf-safe-link-preview](ssrf-safe-link-preview.md).

## Playbook

### Prerequisites
- Agent identity and session cookie as in [agent-session-tokens](../auth/agent-session-tokens.md).
- Next.js App Router, a document database (examples use Firestore Admin SDK), `zod`.
- An existing, single create/update pipeline for your main entity (dedup, validation, side effects).

### Setup steps
1. Route layout: pages under `/agent/*` (plain forms, no client JS required) and API under `/api/agent/*`. The middleware keeps agent sessions inside these two prefixes.
2. Capabilities: a closed list of booleans per agent, e.g. `can_read_items`, `can_read_sources`, `can_manage_sources`, `can_add_item`, `can_update_item`, `can_mark_irrelevant`, `can_delete_item`, `can_merge_item`. Offer presets (`view`, `scout`, `full`) on top of the booleans in the owner UI.
3. Effective rights = owner rights ∩ agent capabilities, computed on every request: `grantable(ownerRights)` marks which capabilities the owner may hold at all (admin-only ones such as delete/merge/manage), then `effective[c] = configured[c] && grantable[c]`. Demoting the owner demotes their agents immediately.
4. Wrap every data route in `withAgent(capability | capability[], handler)`. Order inside: resolve session (401) → live agent + owner checks → per-agent rate limit (429) → capability check (403, audited as `denied`) → for writes: same-origin check, parse body, CSRF check (403) → handler.
5. Status semantics: 401 only for "no valid session" (the agent should re-login); 403 for everything after authentication (capability, CSRF, owner revoked, kill switch); 429 for limits. Form posts get a `303` back to the page with `?result=ok|error&msg=…` instead of JSON, so one handler serves both audiences.
6. Rate limits: per agent id, in-memory sliding window, separate read (e.g. 300/min) and write (e.g. 60/min) limiters. A batch endpoint charges one write hit per operation (`chargeWrites(agentId, n - 1)`), so batching cannot dilute the limit.
7. Reuse the app's one create pipeline and one update builder; the agent routes only validate and call them. Never add a second create path (keep a parity test). Deletes go through the soft-delete helper of [audit-log-soft-delete](audit-log-soft-delete.md).
8. Sources (things the agent scans): a source row has `ownerAgent`, `scheduleWindows` (time-of-day windows), `cooldownMinutes`, `lastScrapedAt`, `cursor`, `lastItemTimestamp`, `lastRun {at, ok, newItems, by}` and a `lease {by, until}`. Endpoints: list with a computed `due`/`dueReason`/`nextEligibleAt`, `claim` (takes the run lease for 30 min, max 120, renewable by the holder, 409 if held), and `checkin` (releases the lease, records the run).
9. Check-in rules: only the owner agent (or a holder of the manage capability) may check in; a failed run records the attempt (it still starts the cooldown) but keeps `cursor` and `lastScrapedAt`, so the next run resumes from the last good point; the last-item timestamp never moves backwards.
10. Run tagging: callers add `?run_id=` or `?source=` (sanitised to `^[A-Za-z0-9][A-Za-z0-9._:-]{0,63}$`; `run_id` wins) or send it once at login; it is stored in the session. The tag goes into one structured log line per request (`agent_id`, `run_tag`, `is_trusted_agent`) and onto every audit row. It is for attribution only, never for authorisation.
11. Usage metering: each response records a sample (endpoint template, status, bytes, ms, DB reads/writes counted in the request scope) into an in-memory buffer per instance. A flush runs in `after()` once N requests or T seconds have accumulated and writes increments to `usage/{agentId}__{day}` and `runs/{agentId}__{runTag}` (`FieldValue.increment`), each with an `expireAt` for a TTL policy.
12. Soft daily budget: measured in requests plus billed DB reads (e.g. default 1000 requests and 10 000 reads). Every response carries `X-Agent-Budget: req=a/b; reads=c/d; tok=n; state=ok|warn|over`. It is warn-only: crossing 80 % and 100 % writes one audit row and (at 100 %) one owner notification per day; the agent keeps working.
13. Admin kill switch: `config/agents.enabled` is checked at login and on every request; an admin can also disable one agent so the owner cannot re-enable it, and lock its budget.
14. Origin tracking: store `ipHash = HMAC(derivedSalt, ip)` (16 hex chars) and the platform geo headers (`x-vercel-ip-country` validated as `^[A-Z]{2}$`, `x-vercel-ip-city` URL-decoded, control characters stripped, 60 chars) on audit rows. Keep one `origins/{agentId}__{ipHash}` doc with first/last seen, throttled to one write per (agent, IP) per 10 minutes per instance. A per-country summary is what you build a geo firewall rule from; the address itself is never stored.
15. Expose extractor scripts: agents that can run JavaScript in a page benefit from the exact in-page extractors your server-side scrapers use. Serve them from a `GET /api/agent/scripts/<site>` route as source text (`fn.toString()` of the same functions the scraper injects), together with the CSRF token and the ingest endpoint, so the agent extracts in its own browser and posts structured results to a batch-ingest route that runs through the normal create pipeline.
16. Images from agents: accept bytes (base64, ≤ N images, magic-byte sniffed) as the main path; a URL fallback must use the hardened fetcher from [ssrf-safe-link-preview](ssrf-safe-link-preview.md).

### Core pattern
```ts
type AgentCtx = { agent: Agent; tenant: Tenant; rights: OwnerRights; capabilities: Caps; claims: Claims; csrf: string };
type Handler<P> = (req: NextRequest, ctx: AgentCtx, body: Record<string, unknown>, route: { params: Promise<P> }) => Promise<Response>;

const readLimiter = createRateLimiter({ windowMs: 60_000, max: 300 });
const writeLimiter = createRateLimiter({ windowMs: 60_000, max: 60 });

export function withAgent<P = {}>(need: Capability | Capability[], handler: Handler<P>) {
  const needed = Array.isArray(need) ? need : [need];
  return async (req: NextRequest, route: { params: Promise<P> }) => {
    const resolved = await resolveAgentSession(req.cookies.get("agent-session")?.value);
    if (!resolved.ok) return respond(req, { ok: false, status: 401, code: "UNAUTHORIZED", message: denialMessage(resolved.denial) });
    const { ctx } = resolved;
    const scope = { runTag: runTagFromParams(req.nextUrl.searchParams) ?? ctx.claims.runTag, geo: geoFromHeaders(req.headers), fsReads: 0, fsWrites: 0 };
    const startedAt = Date.now();
    const res = await requestScope.run(scope, () => guarded(req, route, ctx, needed, handler));
    const budget = await finishUsage({ ctx, req, res, startedAt, scope }); // buffers, schedules flush via after()
    res.headers.set("X-Agent-Budget", budgetHeader(budget));
    return res;
  };
}

async function guarded<P>(req: NextRequest, route: any, ctx: AgentCtx, needed: Capability[], handler: Handler<P>) {
  const write = req.method !== "GET";
  if ((write ? writeLimiter : readLimiter).hit(ctx.agent.id, Date.now()))
    return respond(req, { ok: false, status: 429, code: "RATE_LIMIT", message: "Too many requests" });
  if (!needed.every((c) => ctx.capabilities[c])) {
    await audit(ctx.agent, "denied", { ok: false, detail: `missing ${needed.join(",")}` });
    return respond(req, { ok: false, status: 403, code: "CAPABILITY", message: "Capability missing" });
  }
  let body = {};
  if (write) {
    if (!isSameOrigin(req.headers, req.nextUrl.origin)) return NextResponse.json({ ok: false, code: "CSRF" }, { status: 403 });
    const parsed = await readBody(req); // JSON object, or strings only for form posts
    if (!parsed) return respond(req, { ok: false, code: "BAD_REQUEST", message: "Unreadable body" });
    const presented = (parsed.csrf as string | undefined) ?? req.headers.get("x-csrf-token");
    if (!verifyCsrf(ctx.claims.jti, presented)) return respond(req, { ok: false, status: 403, code: "CSRF", message: "Reload the portal" });
    const { csrf: _c, ...rest } = parsed;
    body = rest;
  }
  return handler(req, ctx, body, route);
}

export const effective = (configured: Caps, rights: OwnerRights): Caps => {
  const grantable = grantableFor(rights); // e.g. delete/merge/manage only when rights.admin
  return Object.fromEntries(ALL_CAPS.map((c) => [c, configured[c] && grantable[c]])) as Caps;
};
```

```ts
// Usage flush after the response (Next after())
import { after } from "next/server";
export const runAfter = (fn: () => Promise<void>) => {
  try { after(fn); } catch { void fn().catch(console.error); } // outside a request scope (scripts, tests)
};
// finishUsage(): recordSample(sample); runAfter(() => flushIfDue(now));
```

```ts
// Source claim (lease) and check-in
export function claimSource(src: SourceMeta, agent: { name: string }, ttlMin: number, now: Date) {
  const live = src.lease && Date.parse(src.lease.until) > now.getTime();
  if (live && src.lease!.by !== agent.name) return { ok: false as const, status: 409, heldBy: src.lease!.by, until: src.lease!.until };
  return { ok: true as const, lease: { by: agent.name, until: new Date(now.getTime() + ttlMin * 60_000).toISOString() } };
}
```

### Env vars
- `SESSION_SECRET` (signing secret; CSRF and IP-salt subkeys are derived from it).
- `CRON_SECRET` (for the cleanup cron, see [audit-log-soft-delete](audit-log-soft-delete.md)).

### Gotchas
- 401 means "sign in again"; use 403 for every other denial so an agent loop does not endlessly re-login on a capability problem.
- Intersect with the owner's rights on every request instead of snapshotting at token creation; otherwise demoting or removing the owner leaves live agents over-privileged.
- Charge batch operations per op against the write limiter, and cap the batch size separately.
- Rate limiters and the usage buffer are per serverless instance. Treat the limit as a per-instance guard, keep the budget advisory (warn-only), and use a platform firewall rule for hard limits.
- Flush usage in `after()`; fire-and-forget promises can be frozen when the response ends. `after()` throws outside a request scope, so wrap it for scripts and tests. Never let metering or audit writes throw into the response.
- Meter the budget in DB reads, not just requests: one cheap-looking list call can cost thousands of reads. Count reads inside a per-request `AsyncLocalStorage` scope.
- Page views that stream cannot report a final byte count to middleware; record an estimate and label it as such.
- Run tags are labels, not credentials: sanitise to a strict pattern and never branch authorisation on them.
- Platform geo headers (country/city) are only present on the hosting platform, so treat them as optional and validate their shape before storing.
- Serving extractor scripts as `fn.toString()` keeps one copy of the extraction logic for both the server scraper and agents; test that the serialised functions still run in a browser context (no closed-over imports).
- Keep one create pipeline. A parity test that fails when a route creates records without calling it prevents drift.
- Form posts must answer with a `303` redirect and a `msg` query param only for your own known pages; never redirect to a caller-supplied path.

### Playbook confidence: high

## Adoption
Used in **1** repo in this marketplace. Related: [agent-session-tokens](../auth/agent-session-tokens.md), [firestore-claim-lease-queue](../database/firestore-claim-lease-queue.md), [audit-log-soft-delete](audit-log-soft-delete.md), [ssrf-safe-link-preview](ssrf-safe-link-preview.md).
