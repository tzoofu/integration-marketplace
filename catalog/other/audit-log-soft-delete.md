# Append-only audit log and restorable soft delete

- **category**: other
- **provider**: internal (custom, Firestore Admin SDK)
- **reusable**: yes — an audit collection with three read indexes, a snapshot-before-delete helper with a restore path, a daily purge cron behind a secret and a small admin UI shape; swap the entity type and it fits any app where automated actors can delete data.
- **docs**: https://firebase.google.com/docs/firestore/query-data/indexing

Gives automated actors (agents, scripts) a safe write surface: every action appends a row to an audit log, and a delete never destroys data directly. The whole doc is snapshotted into a deleted-items collection first, an admin can restore it for 30 days, and a daily cron purges expired snapshots and old audit rows.

## Playbook

### Prerequisites
- Firestore Admin SDK; a main `items` collection; a hosting cron (e.g. Vercel Cron) and a shared secret env var.
- Admin-gated routes and a place in the admin UI.

### Setup steps
1. Audit collection `audit_logs`, append-only (never updated). Fields: `at` (ISO), `actorId`, `actorName`, `ownerEmail`, `action` (closed enum: `login`, `login_failed`, `add`, `update`, `delete`, `merge`, `restore`, `purge`, `denied`, `batch`, `budget_warn`, …), `ok`, `itemId?`, `detail?` (≤ 500 chars), `ipHash?`, `runTag?`, `trusted?`, `country?`, `city?`. Build rows through one `buildEntry()` that drops empty keys (Firestore rejects `undefined`) and truncates strings.
2. Indexes: `(ownerEmail ASC, at DESC)`, `(actorId ASC, at DESC)`, `(runTag ASC, at DESC)`. They serve "my agents' activity", "one agent's activity" and "everything one run did", each paged by cursor on `at`.
3. Write audit rows through a helper that never throws into the response (log and continue). Denials and failed logins are rows too.
4. Soft delete = snapshot then delete: write `deleted_items/{id} = { id, item: <whole doc>, deletedAt, deletedBy }`, then delete the original, then fix references (clear pending-duplicate flags that point at it) and invalidate list caches. Images, comments and activity stay in place so a restore brings everything back.
5. Add a single-field index exemption on the snapshot field (`deleted_items.item`, `indexes: []`): the embedded doc has dozens of fields and would otherwise create an index entry for each one on every write.
6. Restore: refuse if no snapshot or if an item with that id already exists; otherwise upsert the snapshot back through the normal writer (so derived fields are re-stamped), remove the snapshot, invalidate caches.
7. Purge (permanent): hard-delete the item's dependents (storage files, comments, activity, calendar entries) unless an item with that id exists again, then remove the snapshot.
8. Daily cron route `GET /api/cron/cleanup`: guard with a constant-time `Authorization: Bearer $CRON_SECRET` check that fails closed when the env var is missing; purge snapshots older than 30 days (`where("deletedAt","<",cutoff).limit(100)`) and prune audit rows older than 90 days in pages of 400 using `select()` and batched deletes, with a page cap per run.
9. Admin UI ("Deleted items" panel): newest-first list (cursor paging, 50 per page) showing name/summary, who deleted it, when and how many days remain, with Restore and Delete-permanently buttons behind a confirm dialog; an audit tab with filters for actor, run tag and owner. Both actions write their own `restore`/`purge` audit rows.

### Core pattern
```ts
export const DELETED_RETAIN_DAYS = 30;
export const AUDIT_RETAIN_DAYS = 90;

export async function softDelete(item: Item, deletedBy: { name: string; actorId: string }) {
  await db.collection("deleted_items").doc(item.id).set({ id: item.id, item, deletedAt: new Date().toISOString(), deletedBy });
  await db.collection("items").doc(item.id).delete();
  await clearReferencesTo([item.id]).catch(console.error);
  invalidateLists([{ id: item.id, createdAt: item.createdAt }]);
}

export async function restore(id: string): Promise<{ ok: true } | { ok: false; error: string }> {
  const snap = await db.collection("deleted_items").doc(id).get();
  if (!snap.exists) return { ok: false, error: "No deleted snapshot with this id" };
  if ((await db.collection("items").doc(id).get()).exists) return { ok: false, error: "An item with this id already exists" };
  await upsertItem((snap.data() as DeletedRecord).item); // normal writer re-derives computed fields
  await snap.ref.delete();
  return { ok: true };
}

export async function purgeExpired(now: Date): Promise<number> {
  const cutoff = new Date(now.getTime() - DELETED_RETAIN_DAYS * 86_400_000).toISOString();
  const expired = await db.collection("deleted_items").where("deletedAt", "<", cutoff).limit(100).get();
  for (const d of expired.docs) {
    const rec = d.data() as DeletedRecord;
    if (!(await itemExists(rec.id))) await hardDeleteWithDependents([rec.item]);
    await d.ref.delete();
  }
  return expired.size;
}

export async function pruneAudit(now: Date, maxPages = 10): Promise<number> {
  const cutoff = new Date(now.getTime() - AUDIT_RETAIN_DAYS * 86_400_000).toISOString();
  let removed = 0;
  for (let p = 0; p < maxPages; p++) {
    const stale = await db.collection("audit_logs").where("at", "<", cutoff).limit(400).select().get();
    if (stale.empty) break;
    const batch = db.batch();
    stale.docs.forEach((d) => batch.delete(d.ref));
    await batch.commit();
    removed += stale.size;
    if (stale.size < 400) break;
  }
  return removed;
}
```

```ts
// app/api/cron/cleanup/route.ts
import { timingSafeEqual } from "crypto";
export const maxDuration = 120;
export function isCronRequest(req: Request): boolean {
  const secret = process.env.CRON_SECRET;
  if (!secret) return false; // fail closed
  const got = Buffer.from(req.headers.get("authorization") ?? "");
  const want = Buffer.from(`Bearer ${secret}`);
  return got.length === want.length && timingSafeEqual(got, want);
}
export async function GET(req: NextRequest) {
  if (!isCronRequest(req)) return NextResponse.json({ error: "unauthorized" }, { status: 401 });
  const now = new Date();
  const [purged, auditPruned] = await Promise.all([purgeExpired(now), pruneAudit(now)]);
  return NextResponse.json({ purged, auditPruned });
}
```

```json
{
  "indexes": [
    { "collectionGroup": "audit_logs", "queryScope": "COLLECTION", "fields": [
      { "fieldPath": "ownerEmail", "order": "ASCENDING" }, { "fieldPath": "at", "order": "DESCENDING" } ] },
    { "collectionGroup": "audit_logs", "queryScope": "COLLECTION", "fields": [
      { "fieldPath": "actorId", "order": "ASCENDING" }, { "fieldPath": "at", "order": "DESCENDING" } ] },
    { "collectionGroup": "audit_logs", "queryScope": "COLLECTION", "fields": [
      { "fieldPath": "runTag", "order": "ASCENDING" }, { "fieldPath": "at", "order": "DESCENDING" } ] }
  ],
  "fieldOverrides": [
    { "collectionGroup": "deleted_items", "fieldPath": "item", "indexes": [] }
  ]
}
```

### Env vars
- `CRON_SECRET` (the platform sends it as `Authorization: Bearer …` to cron routes).

### Gotchas
- Snapshot first, delete second. If the delete fails you have a stale snapshot (harmless, the purge handles it); the reverse order can lose data.
- The index exemption on the snapshot field is required for large embedded docs; without it each write fans out into many index entries and can hit the per-doc index entry limit.
- Restore through the normal upsert path so server-derived fields (archive flags, dedup keys) are recomputed rather than trusting the snapshot.
- Leave dependents (files, comments, activity) in place on soft delete and remove them only on purge; otherwise a restore brings back an item with broken media.
- Store the actor's id and name on every row (names get reused), the run tag for per-run forensics, and only a salted IP hash plus coarse geo, never the address.
- Audit writes must never fail the request and must never log secrets or tokens; cap `detail` length.
- Prune with `select()` (no field payload) in bounded batches and a page cap per run so one cron invocation cannot time out; the next day continues.
- The cron secret check must fail closed when the env var is absent and use a constant-time compare; return 401 without detail.
- Delete in pages from a cursor-less `where(at < cutoff)` query is safe because deleted rows drop out of the next query.

### Playbook confidence: high

## Adoption
Used in **1** repo in this marketplace. Related: [computer-use-agent-portal](computer-use-agent-portal.md), [firestore-claim-lease-queue](../database/firestore-claim-lease-queue.md).
