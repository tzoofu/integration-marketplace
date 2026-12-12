# Image Pipeline

- **category**: storage
- **provider**: internal (custom) — built on top of Firebase Storage (see [firebase-storage](firebase-storage.md)) and Next.js Image, neither of which is re-described here
- **reusable**: partial — the ownership-validation, MD5-hash duplicate-detection, and orphan-cleanup patterns are portable to any Storage-backed image app; the record-merge reconciliation logic is domain-specific to whatever "two records get merged" means in your app.
- **docs**: https://nextjs.org/docs/app/api-reference/components/image (framework-level resize/serve) — the lifecycle logic itself has no external docs, it's bespoke

## Overview
The custom lifecycle logic that sits *above* a raw Storage bucket: upload, ownership-scoped mutation, moderation/verification, cross-record duplicate detection via content hash, orphan cleanup, and merge-time reconciliation when two records combine. Reach for this shape once "upload a file to a bucket" (see the firebase-storage entry) stops being enough — i.e. once multiple owners can reference images, images can go stale/orphaned, or two owning records can be merged.

## Playbook

### Prerequisites
- An existing Storage-backed upload/delete layer (raw bucket plumbing) — this pipeline sits on top of it, doesn't replace it.
- A way to read Storage object metadata (MD5 hash, size) — used for duplicate detection, not just upload.
- Records with a stable, prefix-friendly ID so Storage paths can be namespaced per-owner (`{collection}/{id}/{uuid}.ext`).
- `next/image` (or an equivalent framework image component) if you want resizing/optimization for free instead of building a custom thumbnail pipeline.

### Setup steps
1. Namespace every object path under the owning record's ID (`{collection}/{id}/...`) so "does this URL belong to this record" is a prefix check, not a database lookup.
2. Add a pure URL⇄path module with no cloud-SDK dependency (testable, reusable from scripts) — see the firebase-storage entry's `storage-paths.ts` pattern.
3. On every mutation route that accepts client-supplied URLs (add/remove/verify), filter them through the ownership-prefix check before trusting them — never let a client claim another record's image.
4. Add a `verifiedImages`-style secondary field (subset of the main image list) so moderation/verification is tracked independently of raw attachment — lets admins flag reviewed images without touching the underlying array semantics.
5. Build duplicate detection as an admin-only scan: list all Storage objects under the shared prefix, group by MD5 hash, and union-find cross-record hash overlaps into clusters (a hash shared by 2 records is a pairwise dupe; transitively-connected hashes across 3+ records collapse into one cluster).
6. Build orphan cleanup as a diff: every Storage object under the prefix minus every record's known image URLs (converted to paths) = orphans. Always re-verify a specific orphan is still unreferenced immediately before the actual (irreversible) delete — time may have passed since the scan.
7. For merge-time reconciliation: classify each about-to-be-removed image as skip (exact MD5 duplicate of one the surviving record already has), keep-as-is (URL doesn't resolve to a known path — e.g. legacy format — nothing to move), or copy (do a server-side bucket-to-bucket copy into the surviving record's prefix, remembering the URL remap so any secondary fields like "verified" can follow the moved image).
8. Let framework image components (`next/image`) handle resize/format/responsive-serving for display widths — don't build a custom thumbnail/blurhash pipeline unless the framework option is proven insufficient. Do normalize bytes once at upload time (step 9) and set long cache headers (step 10).
9. Normalize every server-side upload (scraper, import, API) with `sharp` before it reaches the bucket: `.rotate()` (apply EXIF, then strip), cap the longest edge at 1600 px with `withoutEnlargement`, re-encode to webp quality 80. Skip GIF/animated images, and fall back to the original bytes if `sharp` throws.
10. For UUID-named (content-addressed) objects, set `cacheControl: "public, max-age=31536000, immutable"` at upload. Objects at fixed paths (avatars, anything overwritten in place) keep a short max-age.
11. Give list/map thumbnails one fixed optimized width via a custom `next/image` loader, and add a one-off backfill script (dry-run by default) that sets `cacheControl` on pre-existing objects.

### Core pattern

Ownership-scoped mutation (reject client-supplied URLs that don't resolve to this record's own prefix):
```ts
export function ownedUrls(id: string, urls: string[] | undefined): string[] {
  if (!urls?.length) return [];
  return urls.filter((url) => imageUrlToStoragePath(url)?.startsWith(`entities/${id}/`));
}

// in the PATCH route:
const addOwned = ownedUrls(id, body.add);          // never trust raw `add` URLs
const owned = new Set(existing.images ?? []);
const verifyOwned = body.verify?.filter((u) => owned.has(u)) ?? []; // verify only what's already attached
```

Cross-record duplicate detection via content hash (admin scan, not a live check on every upload):
```ts
const [files] = await bucket.getFiles({ prefix: "entities/" });
const byHash = new Map<string, Ref[]>();
for (const f of files) {
  const ref = pathToOwningRecord.get(f.name);
  if (!ref) continue; // orphan — handled by the separate orphan-cleanup pass
  const hash = f.metadata.md5Hash;
  if (!hash) continue;
  (byHash.get(hash) ?? byHash.set(hash, []).get(hash)!).push(ref);
}
const groups = [...byHash.entries()]
  .filter(([, refs]) => refs.length > 1)
  .map(([hash, refs]) => ({ hash, refs, crossRecord: new Set(refs.map((r) => r.recordId)).size > 1 }));
```

Merge-time classification (pure, no I/O — keeps the actual copy/delete calls separately parallelizable):
```ts
type MergeAction =
  | { kind: "skip"; url: string; hash: string }      // exact duplicate already on the survivor
  | { kind: "keepAsIs"; url: string }                // unresolvable URL — no bytes to move
  | { kind: "copy"; url: string; path: string };      // move into survivor's prefix

function classifyMergeImages(
  removeImages: string[],
  hashes: Map<string, string>,
  seenHashes: Set<string>
): MergeAction[] {
  const actions: MergeAction[] = [];
  for (const url of removeImages) {
    const path = imageUrlToStoragePath(url);
    const hash = path ? hashes.get(path) : undefined;
    if (hash && seenHashes.has(hash)) { actions.push({ kind: "skip", url, hash }); continue; }
    if (!path) { actions.push({ kind: "keepAsIs", url }); continue; }
    actions.push({ kind: "copy", url, path });
    if (hash) seenHashes.add(hash);
  }
  return actions;
}
```

Orphan cleanup (scan is informational and can use a stale/cached record list; the delete step must re-verify fresh):
```ts
// GET: informational — cached list is fine, nothing is destroyed
const orphans = files.filter((f) => !knownPaths.has(f.name));

// DELETE: re-verify against a FRESH read right before the irreversible call
const { known } = await knownGoodPaths(await readFreshRecords());
const toDelete = requestedPaths.filter((p) => !known.has(p));
await deleteStorageObjectsByPath(toDelete);
```

Upload with immutable cache headers (UUID-named objects only):
```ts
await bucket.file(path).save(buffer, {
  contentType,
  public: true,
  metadata: { cacheControl: "public, max-age=31536000, immutable" },
});
```

Server-side normalization before upload:
```ts
import sharp from "sharp";

export async function normalizeImage(buffer: Buffer, contentType: string) {
  if (contentType === "image/gif") return { buffer, contentType, ext: "gif" };
  try {
    const meta = await sharp(buffer).metadata();
    if ((meta.pages ?? 1) > 1) return { buffer, contentType, ext: extOf(contentType) }; // animated
    const out = await sharp(buffer)
      .rotate()
      .resize({ width: 1600, height: 1600, fit: "inside", withoutEnlargement: true })
      .webp({ quality: 80 })
      .toBuffer();
    return { buffer: out, contentType: "image/webp", ext: "webp" };
  } catch {
    return { buffer, contentType, ext: extOf(contentType) }; // never fail an upload on re-encode
  }
}
```

Fixed-width thumbnail loader (one billed transformation per photo, whatever the device):
```ts
// 128 must be listed in next.config images.imageSizes
export const thumbLoader = ({ src, quality }: { src: string; width: number; quality?: number }) =>
  `/_next/image?url=${encodeURIComponent(src)}&w=128&q=${quality ?? 75}`;
// next.config: images: { minimumCacheTTL: 2678400, formats: ["image/avif", "image/webp"], imageSizes: [128, ...] }
```

### Env vars
Same bucket var as the underlying Storage layer (see firebase-storage entry) — this pipeline introduces no new env vars of its own.

### Gotchas
- **A server-side bucket copy does not carry over ACLs** — after copying an object into the surviving record's prefix during a merge, you must re-apply the public/access ACL explicitly, or the merged image silently 403s.
- **Never derive "belongs to this record" from anything except a prefix match on the actual Storage path.** Matching on substring of the URL, or trusting a client-supplied "this is mine" flag, reopens the same cross-record injection the ownership check exists to close.
- **A `verified`/moderation flag needs its own remap during merges.** When an image is classified `skip` (an exact duplicate of one the survivor already owns), the removed record's own "verified" flag has no image of its own to attach to anymore — resolve it by mapping the hash back to whichever surviving-record URL carries it, or the flag silently disappears even though the underlying bytes survive.
- **Orphan-scan staleness is asymmetric.** A GET/list of orphans can tolerate a cached/stale record snapshot (nothing is destroyed by looking). The DELETE step must not reuse that same stale snapshot — always re-fetch immediately before deleting, since an image could have been re-attached in between.
- **Union-find, not pairwise grouping, for cross-record duplicate clusters.** If record A and B share a hash, and B and C share a different hash, a naive pairwise grouping produces two disconnected cards instead of one 3-way cluster — collapse transitively-connected hash-groups before rendering to an admin.
- **Don't build a custom thumbnail/srcset pipeline if the framework already does it, but do normalize on upload.** `next/image` (or equivalent) covers responsive serving of display widths at read time. It does not cover (a) bulk thumbnails marked `unoptimized`, which stream the full original from origin for a tiny box, or (b) scraper/server-side uploads that arrive as multi-megabyte originals and bloat storage and egress. A single server-side normalize step on upload (bounded longest edge, webp) is justified; bespoke per-width thumbnail generation still is not.
- **Default public object-store caching is short (Google Cloud Storage defaults to `max-age=3600`).** For UUID-named objects whose bytes never change, set a one-year `immutable` Cache-Control at upload, and backfill existing objects once.
- **The framework image optimizer's default cache TTL is short too**, so transformations get rebuilt from origin often. Raise `images.minimumCacheTTL` (e.g. 31 days) when URLs are content-immutable, and set `formats` explicitly.
- **Never give thumbnails a `sizes`/srcset that fans out into several width buckets.** Each `(url, width, quality)` is a separately billed transformation; a custom loader with one fixed width keeps it to one per photo.
- **Re-encoding breaks MD5 exact-duplicate checks** between new (normalized) and old (original) copies of the same photo. A perceptual hash (dHash) still matches, so keep both checks.
- **Delete the surviving record's write only after it succeeds, and clean up the losing record's Storage objects only after that.** Reversing the order risks orphaning a live image if the metadata write fails midway.
- **Phone photos arrive as HEIC, which most browsers can't display and many pipelines reject.** Convert and downscale client-side before upload (a lazy-loaded `heic-to`-style converter, JPEG output, capped long edge) so the server only ever stores widely-supported formats and request-size limits aren't hit.

### Playbook confidence: high

## Adoption
Used in **1** repo(s) in this marketplace. No cross-adopter variation to report — the full lifecycle (ownership-scoped mutation, moderation/verification tracking, cross-record duplicate detection via content hash, orphan cleanup, and merge-time reconciliation) is implemented by the one adopter that layers this on top of its Storage-backed image uploads; image resize/serving itself is left entirely to the framework's image component rather than a custom pipeline.
