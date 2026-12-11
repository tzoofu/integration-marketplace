# Integration health monitor (scheduled checks + dashboard + alerts)

- **category**: other
- **provider**: internal (custom): a scheduled serverless function, one Postgres table, a shared alert sender and an admin dashboard
- **reusable**: yes. The check wrapper, status model, cooldown, grouping and platform-attribution modules are app-agnostic. Only the list of checks and their labels are app-specific.
- **docs**: n/a (internal pattern)

An admin page that answers two questions at a glance: "is anything broken?" and "whose problem is it: our database, our worker server, our hosting, an external service, or our own business data?". A scheduler runs independent checks every few minutes and stores one row per check. The dashboard reads the latest run and groups it. A shared alert sender emails or messages an operator when a check turns bad.

## Playbook

### Prerequisites
- A Postgres database with a scheduler (e.g. `pg_cron`) able to call a serverless function.
- One serverless function with service-role access to the database.
- An alert channel (email or chat) and a small `alert_state` table.
- If you run a self-hosted worker VM: an authenticated heartbeat endpoint, and a cloud API credential limited to power actions (restart, stop, start) for self-healing.

### Setup steps
1. **Create the results table** `system_health_checks(id, run_at, check_key, label, status, message, metric, details)`. `status` is `ok | warn | fail`. Index `(check_key, run_at desc)`. Enable RLS so only admins can read it.
2. **Write the monitor function.** It runs every check, collects the results into an array, and inserts them in one batch with a shared `run_at`. After inserting, delete rows older than 30 days.
3. **Wrap every check in `safe()`** so a thrown error becomes a `fail` row for that check instead of aborting the run (core pattern below). Each check returns `{ check_key, label, status, message, metric?, details? }`.
4. **Pick check types** that catch real outages, not just "is the server up":
   - *Freshness*: age of the newest row from each external feed (webhooks, syncs). Use stricter thresholds in business hours than at night.
   - *Heartbeat*: age of the last heartbeat row from each worker VM, plus CPU, memory and disk from the same payload.
   - *Integrity*: counts of impossible states (negative stock, orphaned rows, stuck workflows).
   - *Switch-aware checks*: read the on/off setting first. A feature that is switched off, or only used in a sandbox environment, must report `ok` with the reason, not `fail`.
5. **Schedule it** every 10 minutes (`cron.schedule` → `net.http_post` to the function). Also expose a "run now" button for admins.
6. **Alert on transitions with a cooldown** (below). Store the last alert time per integration in `alert_state`. A persistent failure sends one message per cooldown window, not one per run.
7. **Self-healing for worker VMs** (optional): the VM posts a heartbeat every 5 minutes; a local watchdog restarts the service on a failed `/health`; the monitor can restart the service or power-cycle the VM through the cloud API. Keep the decision logic in a pure module that takes the cooldown from an **audit table** (every restart is a row), so manual and automatic restarts cannot loop.
8. **Build the dashboard** from three pieces, all pure modules plus thin components:
   - A summary header: overall status (any fail → "needs attention"), counts of fail / warn / ok, time of the last run.
   - A "needs attention" list: every non-ok check, failures first.
   - Domain sections: a `groupChecks()` function maps `check_key` prefixes to sections (infrastructure, banks, inventory, …), sorts worst-first, and puts **unknown keys in an "other" bucket** so a new check is never hidden.
9. **Add platform attribution** (the "who is responsible" strip). A pure `platformOfCheck(key)` maps each check to one platform. Render one card per platform with its fail/warn count and a one-line description, and a small badge on each check row. See the core pattern. A platform with no automated check (e.g. your frontend host) must say "not monitored automatically" instead of showing green.
10. **Show errors, never silence.** When a card's own query fails or is blocked by RLS, render the error text. An empty result must not render as "off" or "no heartbeat".

### Core pattern

Check wrapper and result row:
```ts
type Status = 'ok' | 'warn' | 'fail';
interface CheckResult { check_key: string; label: string; status: Status; message?: string; metric?: number | null; details?: unknown }

const results: CheckResult[] = [];
const safe = async (key: string, label: string, fn: () => Promise<CheckResult>) => {
  try { results.push(await fn()); }
  catch (e) { results.push({ check_key: key, label, status: 'fail', message: `check failed: ${(e as Error).message}` }); }
};

await safe('feed_fresh', 'Orders feed', async () => {
  const { data } = await sb.from('feed_events').select('created_at').order('created_at', { ascending: false }).limit(1).maybeSingle();
  const ageH = (Date.now() - new Date(data?.created_at ?? 0).getTime()) / 3.6e6;
  const status: Status = ageH > 12 ? 'fail' : ageH > (businessHours() ? 3 : 12) ? 'warn' : 'ok';
  return { check_key: 'feed_fresh', label: 'Orders feed', status, metric: Number(ageH.toFixed(2)), message: `last event ${ageH.toFixed(1)} h ago` };
});

const runAt = new Date().toISOString();
await sb.from('system_health_checks').insert(results.map(r => ({ ...r, run_at: runAt })));
await sb.from('system_health_checks').delete().lt('run_at', new Date(Date.now() - 30 * 864e5).toISOString());
```

Pure cooldown (unit-testable, no runtime-specific imports):
```ts
export const ALERT_COOLDOWN_MINUTES = 30;
export function shouldSendAlert(lastAlertAt: string | null, now: Date, cooldownMinutes: number): boolean {
  if (!lastAlertAt) return true;
  return now.getTime() - new Date(lastAlertAt).getTime() >= cooldownMinutes * 60_000;
}
```

Grouping that never hides a check:
```ts
const worst = (rows: { status: Status }[]): Status =>
  rows.some(r => r.status === 'fail') ? 'fail' : rows.some(r => r.status === 'warn') ? 'warn' : 'ok';

export function groupChecks<T extends { check_key: string; status: Status }>(rows: T[]) {
  const buckets = new Map<string, T[]>();
  for (const r of rows) {
    const g = GROUPS.find(g => g.match(r.check_key))?.id ?? 'other';
    buckets.set(g, [...(buckets.get(g) ?? []), r]);
  }
  return [...buckets].map(([id, rs]) => ({ id, rows: rs, worst: worst(rs) }));
}
```

Platform attribution (ids are generic; map your own check keys):
```ts
type Platform = 'database' | 'worker-vm' | 'hosting' | 'external' | 'business-data' | 'other';
export function platformOfCheck(key: string): Platform {
  if (key.startsWith('vm_')) return 'worker-vm';
  if (key.startsWith('sync_') || key.endsWith('_feed_fresh')) return 'external';
  if (key.startsWith('inventory_') || key === 'stuck_flows') return 'business-data'; // needs manual care, not a server fault
  if (key === 'role_access_probe') return 'database';
  return 'other'; // new checks are visible until classified
}
```
Keep `hosting` as a card even with zero checks, labelled "not monitored automatically", and remind the operator that a push to the repo does not publish the frontend if your host needs a manual publish.

### Env vars
`SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` (monitor function); a heartbeat token shared with the worker VM; alert-channel credentials (email provider key or chat token); for self-healing, cloud API credentials limited to power actions on the one VM. Names only: values live in the platform's secret store.

### Gotchas
- **One check must never kill the run.** Without `safe()`, one bad query hides every other result and the dashboard shows stale data as current.
- **"Zero rows" is not "off".** If RLS blocks the dashboard's read, or a hook loses its `this` binding (`const f = client.from; f('x')`), the card shows an empty state that looks like "disabled". Render the real error, and show a neutral "no data" for roles that cannot read the table.
- **Health rows are readable by more roles than the tables behind them.** Keep messages and `details` free of personal data and secrets.
- **Check the switch before the feed.** Sandbox or switched-off integrations produce permanent false alarms; read the setting first and report `ok` with the reason.
- **Trading-hours thresholds.** A feed that is quiet at 3 a.m. is normal; use tighter warn thresholds only in business hours.
- **Cooldowns belong in the database, not memory.** Serverless isolates are ephemeral; keep `last_alert_at` and restart history in tables so cooldowns survive cold starts.
- **Unknown check keys go to "other".** New checks appear immediately and are classified later, never silently dropped.
- **Cron submission is not proof of a run.** Confirm health rows with a recent `run_at`, and alert if the newest `run_at` is older than two intervals.
- **Self-healing needs a leash.** Limit cloud credentials to power actions, audit every action, and cap automatic restarts per hour.

### Playbook confidence: high

## Adoption
Used in **1** repo in this marketplace. The implementation spans a scheduled edge function, a shared alert module with a pure cooldown, a heartbeat endpoint for a self-hosted worker, and an admin dashboard with a pure grouping module and a pure platform-attribution module.
