# Web security headers (Next.js) and scanner-finding triage

- **category**: other
- **provider**: internal (custom), Next.js `headers()` config
- **reusable**: yes — the header set and the triage table apply to any Next.js app; only the CSP source list is app-specific.
- **docs**: https://nextjs.org/docs/app/guides/content-security-policy · https://nextjs.org/docs/app/api-reference/config/next-config-js/headers · https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP

A baseline set of security response headers for a Next.js app, plus how to answer the usual findings of a passive web scanner (ZAP-style reports): which have a cheap fix, which are trade-offs, and which are expected.

## Playbook

### Prerequisites
- Next.js App Router. The baseline needs no extra packages.

### Setup steps
1. List every third-party origin the browser loads from or calls (auth popups and iframes, analytics, CDN-injected beacons, image hosts).
2. Add the headers in `next.config.ts` and turn off `X-Powered-By`.
3. Make bare redirects (such as `/` to a locale) route handlers, not pages.
4. Run a production build locally and check the headers with `curl -D - -o /dev/null`.
5. Exercise sign-in, analytics and images with the browser console open; every blocked load shows up there.
6. Deploy, then rescan.

### Core pattern
```ts
// next.config.ts — static-rendering variant (no per-request nonce)
const isDev = process.env.NODE_ENV !== "production";

const CSP = [
  "default-src 'self'",
  `script-src 'self' 'unsafe-inline'${isDev ? " 'unsafe-eval'" : ""}`, // add third-party script origins
  "style-src 'self' 'unsafe-inline'",
  "img-src 'self' data:",
  "font-src 'self' data:",
  "connect-src 'self'",
  "frame-src 'self'",
  "object-src 'none'",
  "base-uri 'self'",
  "form-action 'self'",
  "frame-ancestors 'none'",
].join("; ");

export default {
  poweredByHeader: false,
  async headers() {
    return [{
      source: "/(.*)",
      headers: [
        { key: "Content-Security-Policy", value: CSP },
        { key: "X-Frame-Options", value: "DENY" },
        { key: "X-Content-Type-Options", value: "nosniff" },
        { key: "Referrer-Policy", value: "strict-origin-when-cross-origin" },
        { key: "Strict-Transport-Security", value: "max-age=63072000; includeSubDomains" },
      ],
    }];
  },
};
```

```ts
// app/route.ts — replaces a redirect-only app/page.tsx
import { redirect } from "next/navigation";

export async function GET() {
  redirect("/en"); // resolve the target here (cookie, Accept-Language, …)
}
```

#### Nonce variant (no `'unsafe-inline'` in `script-src`)
Pages get a per-request policy from `proxy.ts`; paths that cannot carry a nonce keep a static one from `next.config.ts`. Both come from one function. Remove the page-wide CSP entry from `headers()`, keep the other headers there.

```ts
// lib/csp.ts — pure, imported by next.config.ts (relative path) and proxy.ts
export const cspHeaderName = () =>
  process.env.CSP_REPORT_ONLY === "1" ? "Content-Security-Policy-Report-Only" : "Content-Security-Policy";

export function buildCsp(nonce?: string): string {
  const scriptSrc = nonce
    ? `'self' 'nonce-${nonce}' 'strict-dynamic'`
    : "'self' 'unsafe-inline' https://trusted-sdk.example"; // paths without a nonce
  return [`default-src 'self'`, `script-src ${scriptSrc}`, /* other directives */].join("; ");
}
```

```ts
// proxy.ts — production only (development needs 'unsafe-eval')
function pageResponse(req: NextRequest) {
  if (process.env.NODE_ENV !== "production" || req.nextUrl.pathname.startsWith("/api/")) return NextResponse.next();
  const nonce = Buffer.from(crypto.randomUUID()).toString("base64");
  const csp = buildCsp(nonce);
  const headers = new Headers(req.headers);
  headers.set("x-nonce", nonce);
  headers.set(cspHeaderName(), csp); // Next reads this to nonce its own scripts
  const res = NextResponse.next({ request: { headers } });
  res.headers.set(cspHeaderName(), csp);
  return res;
}
```

```tsx
// app/layout.tsx
const nonce = (await headers()).get("x-nonce") ?? undefined;
<script nonce={nonce} suppressHydrationWarning dangerouslySetInnerHTML={{ __html: INIT }} />
<Script src="https://vendor.example/tag.js" nonce={nonce} />
```

```ts
// next.config.ts — only the paths that can't take a nonce
const STATIC_CSP_SOURCES = ["/api/:path*", "/__/auth/:path*", "/vendor-worker/:path*"];
```

Roll out with `CSP_REPORT_ONLY=1`, check production, then remove it.

#### Origins for common browser SDKs
Add only what the app loads.

| Feature | Directives |
|---|---|
| reCAPTCHA Enterprise | `script-src` `www.google.com` `www.gstatic.com`; `frame-src` `www.google.com` `recaptcha.google.com`; `connect-src` `www.google.com` |
| Firebase popup sign-in | `script-src` `apis.google.com`; `frame-src` `*.firebaseapp.com` (or the custom auth domain); `connect-src` `*.googleapis.com` |
| FCM service worker that uses `importScripts` | `script-src` `www.gstatic.com` |
| Google Analytics | `script-src` `www.googletagmanager.com`; `connect-src` `www.googletagmanager.com` `*.google-analytics.com` `*.analytics.google.com` |
| Map library with a CDN-hosted worker | `worker-src` `blob:` plus the CDN; the CDN in `script-src`; tile and style hosts in `connect-src` and `img-src` |
| Uploaded video or audio on object storage | `media-src` with the storage host (images need `img-src`) |

### Env vars
None. If the CSP names an environment-specific origin (such as an auth domain), build that entry from the same env var the client uses.

### Gotchas
Common findings and how to answer them:

| Finding | Answer |
|---|---|
| `X-Powered-By` leaks the framework | Fix: `poweredByHeader: false`. |
| "Big redirect" (redirect with a large body) | A page that only calls `redirect()` can still send HTML. Move it to `route.ts`, and read the body to confirm nothing sensitive was in it. |
| `script-src 'unsafe-inline'` | Trade-off. A nonce policy forces dynamic rendering, so static pages and CDN caching of HTML are lost. Inline bootstrap scripts (framework hydration, theme no-flash) need the nonce too. Decide it as its own task. |
| `style-src 'unsafe-inline'` | Needed while the UI uses `style={{…}}` attributes; removing it means moving to classes. |
| `img-src` allows a scheme (`https:`) | Replace it with the real image hosts (storage, avatars, map tiles, analytics and ad pixels). Check existing stored image URLs first, and roll out report-only. |
| Missing SRI on a `<link rel="preload">` | `next/script` with `afterInteractive` can emit a preload; `lazyOnload` does not. The script itself still has no integrity hash. |
| CORS `*` on hashed static assets | Usually expected for public CSS, JS and fonts. Check that no API route or per-user response sends it. |
| CORS `*` on HTML pages | Some static hosts add it to static and prerendered responses. Setting `Access-Control-Allow-Origin` to the site's own origin in `headers()` is meant to override it; confirm on the deployed URL, since a local server never adds the `*`. |
| Missing SRI on a vendor tag script | Scripts the vendor updates in place (analytics tags) break under a pinned hash. Use SRI for versioned CDN files. |

Nonce variant:
- No page may be prerendered (`force-static` included): its scripts carry no nonce and are blocked. Check the build output.
- If `proxy.ts` also does the login check, its matcher has to widen to cover public pages. Move the old "needs login" pattern unchanged into a pure predicate and test both lists, so access rules don't shift with the CSP work.
- `'strict-dynamic'` makes browsers ignore host allowlists in `script-src`; trusted scripts may load others.
- Inline analytics bootstraps are easier to move into a `useEffect` than to nonce. The `gtag` stub must push `arguments`, not an array, and its effect must run before the page-view tracker's (earlier sibling).
- An auth handler proxied through a rewrite has its own inline scripts: exclude it from the proxy and give it the static policy. A local `next start` may add no `headers()` entries to external rewrites, so confirm on the deployed URL.
- A web worker loaded from its own URL follows the CSP of its own response, not the page's.
- Google documents AdSense under a strict CSP only with `'unsafe-eval'`. Decide that explicitly if the app shows ads.

General:
- Removing a redirect page can leave generated route types under `.next/` pointing at the old file, which fails the type check inside `next build`. Delete `.next/dev/types` and rebuild.
- A CDN or proxy in front of the app can inject its own script; allow its origin or it is blocked.
- A scanner report with no evidence URL for a finding needs reproducing with `curl` before you change anything.
- To catch blocked loads in an automated browser run, add a `securitypolicyviolation` listener before navigation and log `violatedDirective` and `blockedURI`.
- A feature hidden by a flag, a closed state or a login never loads its third parties during a page crawl. Inject the script, fetch the host or start the worker directly under the policy, and list whatever stayed untested.
- Only the rescan after a deploy confirms a fix.

### Playbook confidence: medium
Extracted from real implementations; the nonce variant comes from a single one and is not cross-checked.

## Adoption
Used in **2** repos in this marketplace. The CSP source list follows each app's third parties.
