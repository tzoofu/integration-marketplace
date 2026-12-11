# Client performance monitor (real-user timings + admin latency panel)

- **category**: other
- **provider**: internal (custom): a browser `fetch` wrapper, one Postgres table, one aggregating RPC and an admin panel
- **reusable**: yes. The wrapper, the trust rules for timings, the percentile RPC and the verdict/format module are app-agnostic. Only the friendly names for endpoints and screens are app-specific.
- **docs**: n/a (internal pattern)

Measures how long requests, screen transitions and named user actions really take on users' devices, stores them, and shows an admin a ranked table of what is slow: a verdict per row, a plain-language legend and a filter by layer (backend vs frontend). It answers "which screen or call hurts users", which server-side query stats cannot show.

## Playbook

### Prerequisites
- A Postgres database with RLS (the examples use Supabase-style `auth.uid()`).
- A single place that runs once in production builds (the app entry point).
- An admin-only page to show results.

### Setup steps
1. **Create `client_perf_events(id, created_at, kind, name, duration_ms, status, route, meta, user_id default auth.uid())`.** `kind` is `request | navigation | action`. RLS: an authenticated user may insert only rows with their own `user_id`; only admins may select. Delete rows older than 30 days with a daily job.
2. **Wrap `window.fetch` once** (production only). Time each call to your backend origin and classify it into a short name such as `GET rest:orders`, `POST fn:send-report` or `auth:token`. Ignore the telemetry endpoint itself.
3. **Record selectively.** Always record navigations and named actions. Record requests only when slow (over about 800 ms) plus a small random sample (about 2%) of fast ones, so volume stays low.
4. **Apply the trust rules** (core pattern). A duration is only recorded if the tab stayed visible for the whole request and it took at most 60 seconds.
5. **Measure screen transitions** by starting a timer on route change and stopping it after the app has been quiet (no in-flight requests) for about 400 ms. Cap it at 20 seconds and tag the capped ones `timeout`.
6. **Wrap hot user actions** in `measureAction('area.verb', fn)` to time save/submit flows end to end.
7. **Batch and flush**: buffer up to 200 events, flush every 30 seconds and when the page goes hidden, drop silently on failure (telemetry must never break the app).
8. **Aggregate in SQL** with an admin-only RPC returning, per `(kind, name)` over a chosen window (1 h, 24 h, 7 d): event count, median, p95 and max.
9. **Build the panel** from a pure view module: friendly title per name (fall back to the raw name), a verdict from the median, readable durations, a short note for unreliable rows, worst-first ordering, and filters by verdict and by layer.

### Core pattern

Trust rules and wrapper:
```ts
const SLOW_MS = 800, SAMPLE = 0.02, MAX_TRUSTED_MS = 60_000;
let hiddenEpoch = 0;
document.addEventListener('visibilitychange', () => {
  if (document.visibilityState === 'hidden') { hiddenEpoch++; void flush(); }
});

export const isTrustworthyDuration = (ms: number, wasHidden: boolean) => !wasHidden && ms <= MAX_TRUSTED_MS;

const original = window.fetch.bind(window);
window.fetch = async (input, init) => {
  const name = describeRequest(input);               // null for non-backend URLs
  if (!name) return original(input, init);
  const start = performance.now();
  const epoch = hiddenEpoch;
  const hiddenAtStart = document.visibilityState === 'hidden';
  let status = 0;
  try { const res = await original(input, init); status = res.status; return res; }
  finally {
    const ms = performance.now() - start;
    const wasHidden = hiddenAtStart || epoch !== hiddenEpoch;
    if (isTrustworthyDuration(ms, wasHidden) && (ms >= SLOW_MS || Math.random() < SAMPLE)) push({ kind: 'request', name, duration_ms: Math.round(ms), status });
  }
};
```

Percentile RPC:
```sql
create function perf_client_summary(hours int default 24)
returns table(kind text, name text, events bigint, p50_ms int, p95_ms int, max_ms int)
language sql security definer set search_path = public as $$
  select kind, name, count(*),
         percentile_cont(0.5)  within group (order by duration_ms)::int,
         percentile_cont(0.95) within group (order by duration_ms)::int,
         max(duration_ms)
  from client_perf_events
  where created_at > now() - make_interval(hours => hours) and is_admin()
  group by kind, name order by 5 desc;
$$;
```

Verdict and formatting (pure, unit-tested):
```ts
export const verdictFor = (median: number) => median >= 3000 ? 'very_slow' : median >= 1000 ? 'slow' : 'ok';
export function formatDuration(ms: number) {
  if (ms < 1000) return `${ms}ms`;
  if (ms < 60_000) return `${(ms / 1000).toFixed(1)} s`;
  if (ms < 3_600_000) return `${Math.round(ms / 60_000)} min`;
  return `${(ms / 3_600_000).toFixed(1)} h`;
}
// sort: verdict rank first, then events * median (total time users spent waiting)
```

### Env vars
None beyond the backend URL and anon key the app already has. The RPC and RLS enforce admin-only access.

### Gotchas
- **Hidden tabs and sleeping devices create absurd durations.** A request started before a phone sleeps "finishes" hours later. Drop any sample that overlapped a hidden period and anything over a sane cap (60 s here), or maxima and p95 are meaningless.
- **Screen-transition timers need a cap, and capped rows are not load times.** A transition stuck at exactly the cap means background requests (polling, realtime refetches) never went quiet. Surface it as a note, and fix the polling rather than the screen.
- **Sampling biases the median.** Recording every slow request but only a fraction of fast ones pushes p50 upward. Compare rows against each other rather than against absolute targets, or record everything when volume allows.
- **Rank by impact, not just speed.** `events × median` surfaces the call that wastes the most total user time (often a refetch storm) above a rare slow one.
- **Attribute by layer, honestly.** Requests map to the backend; transitions and actions mix frontend work and many requests, so label them "frontend" and tell the reader to read them together with the request rows.
- **Telemetry must be invisible.** Skip the telemetry endpoint in the wrapper (no feedback loop), swallow flush errors, and only install in production builds.
- **Fix the findings, not just the chart.** The common real causes found this way: every mounted hook opening its own realtime channel and refetching on each event, whole-table aggregations done in the browser, repeated auth/role lookups on every focus event, and an auth network call used only to read the current user id.

### Playbook confidence: high

## Adoption
Used in **1** repo in this marketplace. The implementation pairs a production-only fetch wrapper with action timers, a 30-day table, an admin-only aggregating RPC and a pure view module for titles, verdicts and notes.
