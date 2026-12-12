# Firestore claim/lease work queue (per tenant)

- **category**: database
- **provider**: Firestore (Admin SDK)
- **reusable**: yes — a transactional claim, a `claimedUntil` lease that expires by itself, a deterministic pre-filter and a lean payload are plain TypeScript plus a few index declarations; works for any worker pool (people, agents, jobs) pulling items from a shared pool.
- **docs**: https://firebase.google.com/docs/firestore/manage-data/transactions · https://firebase.google.com/docs/firestore/ttl

A per-tenant work queue stored as one small doc per (tenant, item) in its own collection, so several workers can pull "the next items to evaluate" without double work and without touching the (cached) main item collection. Claims are leases: a worker that disappears simply lets its claim expire.

## Playbook

### Prerequisites
- Firestore (Admin SDK, server side), a `db.runTransaction` capable runtime.
- A main `items` collection and a per-tenant rules object (auto-reject rules, selected areas).

### Setup steps
1. Collection `work_queue`, doc id `${tenantId}__${itemId}`. Fields: `tenantId, itemId, status, claimedBy (name), claimedByAgentId (authoritative id), claimedAt, claimedUntil (ISO), rejectionReason?, duplicateOf?, evaluatedAt?, evaluatedBy?, note?, createdAt (the item's createdAt, queue order), updatedAt`.
2. Statuses: `new | claimed | evaluated | auto_rejected | merged | irrelevant`. Keep state per tenant here, not on the shared item doc: the same item can be `new` for one tenant and `evaluated` for another, and claiming never invalidates the main list cache.
3. Enrol on create with `create()` (not `set`): `ALREADY_EXISTS` (gRPC code 6) means already enrolled, so retries and backfills never reset state.
4. Gate before enqueue: `decideEnrollment(item, tenant)` returns `merged` (flagged duplicate, with `duplicateOf`), `auto_rejected` (a deterministic pre-filter hit, with the rule names in `rejectionReason`), or `new`. The pre-filter is pure and conservative: only configured rules fire, a missing input (no coordinates, no commute value) never rejects, and it only sets the queue status, never the tenant's own status for the item.
5. Claim in a transaction: read the doc, require `isClaimable` (status `new`, or `claimed` with `claimedUntil <= now`), then `tx.set` the claimed record with `claimedUntil = now + ttl` (default 15 min, clamp 1–60). Of N concurrent claimers exactly one sees it claimable inside the transaction.
6. Finish or release in a transaction: only the holder (`claimedByAgentId === me`) may mark `evaluated` or release back to `new`; if another worker re-claimed after expiry the late finisher gets 409. A late finish by the same worker is accepted while nobody re-claimed.
7. Stale-lease reclaim needs no sweeper: `effectiveStatus()` reads an expired claim as `new`, listing queries include expired claims, and the next claim overwrites them lazily.
8. List the queue newest first with two indexed queries and merge them: `status == new` ordered by `createdAt desc`, and `status == claimed AND claimedUntil <= now` ordered by `claimedUntil asc`; sort the union by `createdAt` and slice to the limit (default 15, max 50).
9. Counts for dashboards use `count()` aggregations (about 1 read per 1000 entries), never a list: `new` count is the fresh count plus the expired-claim count; "my live claims" is a four-field query on `tenantId, status == claimed, claimedByAgentId, claimedUntil > now`.
10. Lean payload for evaluators: strip markup and entities from the free text, collapse whitespace, cap length (6000 chars), and return only what a decision needs (text, location, price/size facts, photos, source link, who found it). No contacts, per-tenant state, bookkeeping flags or raw HTML.
11. Terminal states set by other actions (item marked irrelevant, merged away) go through a transaction helper that creates the doc if the item was never enrolled, drops any claim fields and keeps earlier reasons.
12. Declare the composite indexes (below) in `firestore.indexes.json` and deploy them; add TTL policies for docs that expire.

### Core pattern
```ts
export const CLAIM_TTL_MINUTES = 15;
export const docId = (tenantId: string, itemId: string) => `${tenantId}__${itemId}`;

export const isClaimExpired = (r: { status: string; claimedUntil?: string }, now: Date) =>
  r.status === "claimed" && (!r.claimedUntil || Date.parse(r.claimedUntil) <= now.getTime());
export const effectiveStatus = (r: { status: string; claimedUntil?: string }, now: Date) =>
  isClaimExpired(r, now) ? "new" : r.status;
export const isClaimable = (r: { status: string; claimedUntil?: string }, now: Date) =>
  effectiveStatus(r, now) === "new";

const col = () => db.collection("work_queue");

export async function enrol(rec: QueueRecord): Promise<boolean> {
  try { await col().doc(rec.id).create(rec); return true; }
  catch (e) { if ((e as { code?: number }).code === 6) return false; throw e; }
}

export async function claim(tenantId: string, itemId: string, worker: { id: string; name: string }, now: Date, ttlMin: number) {
  const ref = col().doc(docId(tenantId, itemId));
  return db.runTransaction(async (tx) => {
    const snap = await tx.get(ref);
    if (!snap.exists) return null;
    const rec = snap.data() as QueueRecord;
    if (!isClaimable(rec, now)) return null;
    const at = now.toISOString();
    const claimed: QueueRecord = {
      ...rec, status: "claimed", claimedBy: worker.name, claimedByAgentId: worker.id,
      claimedAt: at, claimedUntil: new Date(now.getTime() + ttlMin * 60_000).toISOString(), updatedAt: at,
    };
    tx.set(ref, claimed);
    return claimed;
  });
}

export async function listNew(tenantId: string, limit: number, now: Date) {
  const base = () => col().where("tenantId", "==", tenantId);
  const [fresh, expired] = await Promise.all([
    base().where("status", "==", "new").orderBy("createdAt", "desc").limit(limit).get(),
    base().where("status", "==", "claimed").where("claimedUntil", "<=", now.toISOString()).orderBy("claimedUntil", "asc").limit(limit).get(),
  ]);
  return [...fresh.docs, ...expired.docs].map((d) => d.data() as QueueRecord)
    .sort((a, b) => b.createdAt.localeCompare(a.createdAt)).slice(0, limit);
}
```

```json
{
  "indexes": [
    { "collectionGroup": "work_queue", "queryScope": "COLLECTION", "fields": [
      { "fieldPath": "tenantId", "order": "ASCENDING" },
      { "fieldPath": "status", "order": "ASCENDING" },
      { "fieldPath": "createdAt", "order": "DESCENDING" } ] },
    { "collectionGroup": "work_queue", "queryScope": "COLLECTION", "fields": [
      { "fieldPath": "tenantId", "order": "ASCENDING" },
      { "fieldPath": "status", "order": "ASCENDING" },
      { "fieldPath": "claimedUntil", "order": "ASCENDING" } ] },
    { "collectionGroup": "work_queue", "queryScope": "COLLECTION", "fields": [
      { "fieldPath": "tenantId", "order": "ASCENDING" },
      { "fieldPath": "status", "order": "ASCENDING" },
      { "fieldPath": "claimedByAgentId", "order": "ASCENDING" },
      { "fieldPath": "claimedUntil", "order": "ASCENDING" } ] }
  ],
  "fieldOverrides": [
    { "collectionGroup": "usage_daily", "fieldPath": "expireAt", "ttl": true, "indexes": [] }
  ]
}
```

### Env vars
None.

### Gotchas
- Always claim inside a transaction that re-reads the doc; a query-then-update claim lets two workers win the same item.
- Use `create()` for enrolment so re-runs are idempotent; `set()` would silently reset a claimed or evaluated record.
- Compare expiry on read (`effectiveStatus`) instead of running a sweeper; the lease is correct even if every worker crashes.
- Keep the holder check on the stable id (`claimedByAgentId`), not on the display name, which can be reused.
- Every read must be an indexed, limited query or a by-id `getAll`; a "list the queue" implemented as a collection scan multiplies read cost.
- A range filter on `claimedUntil` combined with equality filters needs the composite index with the equality fields first; a missing index fails at runtime with a console link, not at deploy.
- TTL policies delete asynchronously (typically within a day); the field must be a Firestore `Timestamp`/Date, not an ISO string. Put TTL on high-churn counter/usage docs, and use a cron prune for docs that need an exact cutoff.
- Keep the pre-filter conservative and explain every rejection in `rejectionReason`; a silent auto-reject is indistinguishable from a bug.
- Clamp client-supplied TTL and limit values server-side.

### Playbook confidence: high

## Adoption
Used in **1** repo in this marketplace. Related: [computer-use-agent-portal](../other/computer-use-agent-portal.md) (the workers), [firestore-read-cost-discipline](firestore-read-cost-discipline.md).
