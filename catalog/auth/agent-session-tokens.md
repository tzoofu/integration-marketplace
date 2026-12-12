# Agent session tokens (opaque token to short-lived typed JWT cookie)

- **category**: auth
- **provider**: internal (custom)
- **reusable**: yes — token mint/hash/compare, a typed-JWT session, derived subkeys, a failure-only limiter and a middleware confinement rule are plain Node/`jose` code with no app-specific parts; any Next.js app that lets users hand a credential to a browser/computer-use agent can reuse it.
- **docs**: https://github.com/panva/jose · https://owasp.org/www-community/attacks/csrf

Lets a signed-in human mint a named, per-agent opaque token for a browser or computer-use agent. The agent never holds the owner's session: it POSTs the token once to a same-origin login endpoint and receives a short-lived (2 h) HttpOnly JWT cookie that carries a distinct `typ` claim, so the normal user-session verifier rejects it. Middleware then confines that cookie to the agent route prefixes. Compare with [personal-api-tokens](personal-api-tokens.md), which is the long-lived `Authorization: Bearer` flavour for scripts; this one is for agents that drive a browser and need a cookie, CSRF protection and fast revocation.

## Playbook

### Prerequisites
- Next.js App Router (middleware/`proxy.ts` able to read cookies and redirect), `jose`, Node `crypto`.
- A signing secret already used for the normal user session (`SESSION_SECRET`-style env var).
- A database doc per agent: `agents/{id}` with `ownerEmail`, `enabled`, `tokenHash`, `tokenPreview`, `sessionVersion` (int), `expiresAt?`, `capabilities`.
- A global kill switch doc (`config/agents { enabled }`).

### Setup steps
1. Mint on the owner's own authenticated UI: `prefix + base64url(32 random bytes)` (e.g. `agt_…`). Store only `sha256(token)` hex and a 10-char preview. Return the plaintext once.
2. Token shape check before any DB work: required prefix, length 45–100. Reject everything else with a generic 401.
3. Login is POST-only (HTML form or JSON) and same-origin: reject when `Sec-Fetch-Site` is not `same-origin`/`none` or when `Origin` differs from the app origin.
4. Look up the agent by `tokenHash` (indexed equality), then re-compare the stored hash with `timingSafeEqual` on equal-length buffers, then run the access check: kill switch on, agent enabled, not expired, owner still approved and still a member of the agent's tenant.
5. On success mint an HS256 JWT `{ typ: "agent", agentId, sv: sessionVersion, jti, an?, rt? }` with `exp = 2 h`, set it as an `HttpOnly; SameSite=Lax; Secure; Path=/` cookie, and answer `303` to the agent home so a form POST becomes a GET and the token never stays in the address bar.
6. On every later request: verify the JWT, require `typ === "agent"`, load the agent, and require `claims.sv === agent.sessionVersion`. Revoking = bump `sessionVersion` (kills every live cookie at once); disabling or expiring the agent also fails the check.
7. Derive subkeys for secondary uses with HMAC (never reuse the raw signing secret): `HMAC(secret, "agent:csrf")` for the CSRF token, `HMAC(secret, "agent:ip")` as the salt for IP hashes.
8. CSRF: token = `HMAC(csrfKey, "csrf:" + jti)`, rendered into every form and checked on every agent write (header `x-csrf-token` or body field) with a constant-time compare. It is bound to one session, and a cross-site form cannot read it.
9. Rate-limit login attempts per IP, counting failures only: a failed attempt consumes budget, a success calls `forgive(ip)`. Store the IP only as a salted hash (first 16 hex chars) in audit rows.
10. Middleware: (a) for the agent prefixes (`/agent`, `/api/agent`) never require the user session, but if `?token=` appears on a page URL, redirect to the login form (token in a URL lands in request logs); (b) for every other path, if the browser holds a valid agent cookie and no real user session, answer `403` JSON for `/api/*` and a `303` redirect to the agent home for pages.
11. Add a platform firewall rate-limit rule on the login route (see Gotchas) as the cross-instance backstop.

### Core pattern
```ts
// agent-core.ts (pure, Node-only)
import { createHash, createHmac, randomBytes, timingSafeEqual } from "crypto";

export const AGENT_TOKEN_PREFIX = "agt_";
export const AGENT_SESSION_TTL_SECONDS = 2 * 60 * 60;
export const AGENT_PATH = /^\/(agent|api\/agent)(\/|$)/;

export const generateAgentToken = () => AGENT_TOKEN_PREFIX + randomBytes(32).toString("base64url");
export const hashAgentToken = (t: string) => createHash("sha256").update(t).digest("hex");
export const looksLikeAgentToken = (t: string) =>
  t.startsWith(AGENT_TOKEN_PREFIX) && t.length >= AGENT_TOKEN_PREFIX.length + 40 && t.length <= 100;

export function safeEqual(a: string, b: string): boolean {
  const x = Buffer.from(a), y = Buffer.from(b);
  return x.length === y.length && timingSafeEqual(x, y);
}

export const csrfToken = (key: string, jti: string) =>
  createHmac("sha256", key).update(`csrf:${jti}`).digest("base64url");

export function isSameOrigin(h: Headers, expected: string): boolean {
  const site = h.get("sec-fetch-site");
  if (site && site !== "same-origin" && site !== "none") return false;
  const origin = h.get("origin");
  return !origin || origin === expected;
}

export type Denial = "unknown_agent" | "kill_switch" | "disabled" | "expired" | "session_revoked";
export function checkAccess(
  agent: { enabled: boolean; expiresAt?: string; sessionVersion: number } | null,
  cfg: { enabled: boolean }, now: Date, sv?: number,
): Denial | null {
  if (!agent) return "unknown_agent";
  if (!cfg.enabled) return "kill_switch";
  if (!agent.enabled) return "disabled";
  if (agent.expiresAt && Date.parse(agent.expiresAt) <= now.getTime()) return "expired";
  if (sv !== undefined && sv !== agent.sessionVersion) return "session_revoked";
  return null;
}
```

```ts
// agent-session.ts
import { SignJWT, jwtVerify } from "jose";
import { randomUUID, createHmac } from "crypto";

const secret = () => {
  const s = process.env.SESSION_SECRET;
  if (!s) throw new Error("SESSION_SECRET is not set"); // fail closed
  return s;
};
const key = () => new TextEncoder().encode(secret());

export const derived = (label: "csrf" | "ip") =>
  createHmac("sha256", secret()).update(`agent:${label}`).digest("hex");

export const createAgentSession = (agentId: string, sv: number) =>
  new SignJWT({ typ: "agent", agentId, sv })
    .setProtectedHeader({ alg: "HS256" }).setJti(randomUUID()).setIssuedAt()
    .setExpirationTime(`${AGENT_SESSION_TTL_SECONDS}s`).sign(key());

export async function verifyAgentSession(token: string) {
  try {
    const { payload } = await jwtVerify(token, key(), { algorithms: ["HS256"] });
    if (payload.typ !== "agent" || typeof payload.agentId !== "string"
        || typeof payload.sv !== "number" || typeof payload.jti !== "string") return null;
    return { agentId: payload.agentId, sv: payload.sv, jti: payload.jti };
  } catch { return null; }
}
// The normal verifySessionToken requires an `email` claim and no `typ`, so it rejects this cookie
// even if it is replayed under the user cookie's name.
```

```ts
// POST /api/agent/session
const failLimiter = createRateLimiter({ windowMs: 10 * 60_000, max: 10 }); // in-memory, per instance

export async function exchange(req: NextRequest, presented: unknown) {
  if (!isSameOrigin(req.headers, req.nextUrl.origin)) return deny(403);
  const ip = clientIp(req.headers);
  if (failLimiter.hit(ip, Date.now())) return deny(429);
  const token = typeof presented === "string" ? presented.trim() : "";
  if (!looksLikeAgentToken(token)) return deny(401);
  const hash = hashAgentToken(token);
  const [agent, cfg] = await Promise.all([findAgentByTokenHash(hash), readConfig()]);
  if (!agent || !safeEqual(agent.tokenHash, hash)) return deny(401);
  const denial = checkAccess(agent, cfg, new Date());
  if (denial || !(await ownerStillAllowed(agent))) {
    await audit(agent, "login_failed", { ipHash: hashIp(ip, derived("ip")) });
    return deny(403);
  }
  failLimiter.forgive(ip); // a working token is never throttled
  await audit(agent, "login", { ipHash: hashIp(ip, derived("ip")) });
  const res = NextResponse.redirect(new URL("/agent", req.url), 303);
  res.cookies.set("agent-session", await createAgentSession(agent.id, agent.sessionVersion), {
    httpOnly: true, secure: process.env.NODE_ENV === "production", sameSite: "lax", path: "/",
    maxAge: AGENT_SESSION_TTL_SECONDS,
  });
  return res;
}
```

```ts
// proxy.ts / middleware.ts (agent part)
export async function middleware(req: NextRequest) {
  const { pathname, searchParams } = req.nextUrl;
  if (AGENT_PATH.test(pathname)) {
    if (pathname === "/agent" && searchParams.has("token"))
      return NextResponse.redirect(new URL("/agent/login?error=token_in_url", req.url), 303);
    return NextResponse.next(); // agent routes check their own session
  }
  const agentCookie = req.cookies.get("agent-session")?.value;
  if (agentCookie && (await verifyAgentSession(agentCookie)) && !hasUserSession(req)) {
    return pathname.startsWith("/api/")
      ? NextResponse.json({ error: "forbidden" }, { status: 403 })
      : NextResponse.redirect(new URL("/agent", req.url), 303);
  }
  return userAuthMiddleware(req);
}
```

### Env vars
- `SESSION_SECRET` (shared with the user session; the agent subkeys are derived from it, so no extra secret to manage).

### Gotchas
- A distinct `typ` plus the absence of the user claims (`email`) is what keeps the two cookie kinds from being interchangeable. Test it both ways: the user verifier rejects an agent JWT, and the agent verifier rejects a user JWT.
- Use derived HMAC subkeys for CSRF and IP hashing. If a hash or CSRF value ever leaks, it says nothing about the JWT signing key.
- Revocation by `sessionVersion` is immediate and needs no token blocklist; the 2 h TTL bounds everything else. `jti` exists to bind the CSRF token to one session.
- Never accept the token in a URL or a GET. Redirect `?token=` to the form with a generic error so the value is never reflected or stored in request logs, and answer the login POST with `303`.
- The failure-only limiter must `forgive()` on success, otherwise a legitimate agent that re-logs in every 2 h eventually locks itself out. An in-memory limiter is per serverless instance, so pair it with a platform firewall rate-limit rule on the login route as the cross-instance backstop.
- Re-check the owner on every request (still approved, still a member of the tenant), not just at login, so removing a person also cuts off their agents.
- Never log the token, its hash or the raw IP. Audit rows hold the salted 16-char IP hash and the agent id only.
- Return the same generic 401 for "bad shape", "unknown token" and "hash mismatch"; use specific 403 messages only after the token is proven valid.
- Agent forms must work without JavaScript (POST then `303`) because many computer-use agents drive plain HTML.

### Playbook confidence: high

## Adoption
Used in **1** repo in this marketplace. Related: [personal-api-tokens](personal-api-tokens.md) (long-lived bearer keys with scopes) and [computer-use-agent-portal](../other/computer-use-agent-portal.md) (what the session is used for).
