# Hardened localhost web dashboard (Python `http.server`, strict CSP, anti-DNS-rebinding)

- **category**: other
- **provider**: internal (custom), Python standard library `http.server`
- **reusable**: yes — a handful of checks that make any "local web UI for a CLI tool" safe against malicious web pages in the same browser.
- **docs**: https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP · https://en.wikipedia.org/wiki/DNS_rebinding

A small dashboard for a local tool, served on `127.0.0.1` with no framework. Because any website the user visits can make requests to `localhost`, the server checks `Host`, `Origin` and a custom header on every API call, serves only a fixed list of static files, and sends a CSP that allows nothing but its own scripts. The front end is vanilla JS with delegated event handlers (no inline scripts).

## Playbook

### Prerequisites
- Python 3 (standard library only).

### Setup steps
1. Bind to `127.0.0.1`, never `0.0.0.0`.
2. Serve static files from a hard-coded map (`/` → `index.html`, `/app.js`, `/app.css`, fonts by regex); 404 everything else.
3. On every API request: `Host` must be `127.0.0.1:<port>` or `localhost:<port>`; `Origin`, if present, must match; require a custom header (`X-App: 1`), which a cross-site form can't send and which forces a CORS preflight the server never approves.
4. Validate every name/action against an allow-list; cap body sizes.
5. Send security headers on every response, including errors.
6. Front end: no inline `<script>` or `on*=` attributes; buttons carry `data-a="action"`, one delegated listener dispatches.

### Core pattern
```python
import json, re
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from pathlib import Path

PORT = 8080
STATIC = {"/": ("index.html", "text/html"), "/app.js": ("app.js", "text/javascript"), "/app.css": ("app.css", "text/css")}
FONT = re.compile(r"^/fonts/[a-z0-9-]+\.woff2$")
HOSTS = {f"127.0.0.1:{PORT}", f"localhost:{PORT}"}
CSP = ("default-src 'none'; script-src 'self'; style-src 'self'; font-src 'self'; img-src 'self'; "
       "connect-src 'self'; base-uri 'none'; form-action 'none'; frame-ancestors 'none'")
ROOT = Path(__file__).parent / "static"

class H(BaseHTTPRequestHandler):
    def send(self, code, body: bytes, ctype="application/json"):
        self.send_response(code)
        for k, v in {"Content-Type": ctype, "Content-Security-Policy": CSP, "X-Frame-Options": "DENY",
                     "X-Content-Type-Options": "nosniff", "Cache-Control": "no-store",
                     "Content-Length": str(len(body))}.items():
            self.send_header(k, v)
        self.end_headers(); self.wfile.write(body)

    def api_ok(self):
        origin = self.headers.get("Origin")
        return (self.headers.get("Host") in HOSTS
                and (origin is None or origin in {f"http://{h}" for h in HOSTS})
                and self.headers.get("X-App") == "1")

    def do_GET(self):
        if self.headers.get("Host") not in HOSTS: return self.send(403, b"{}")
        if self.path in STATIC:
            name, ctype = STATIC[self.path]; return self.send(200, (ROOT / name).read_bytes(), ctype)
        if FONT.match(self.path): return self.send(200, (ROOT / self.path.lstrip("/")).read_bytes(), "font/woff2")
        if self.path.startswith("/api/") and self.api_ok(): return self.send(200, json.dumps(status()).encode())
        self.send(404, b"{}")

    def do_POST(self):
        if not self.api_ok(): return self.send(403, b"{}")
        n = int(self.headers.get("Content-Length", 0))
        if n > 64 * 1024: return self.send(413, b"{}")
        body = json.loads(self.rfile.read(n) or b"{}")
        action = self.path.removeprefix("/api/")
        if action not in ALLOWED: return self.send(404, b"{}")
        self.send(200, json.dumps(ALLOWED[action](body)).encode())

ThreadingHTTPServer(("127.0.0.1", PORT), H).serve_forever()
```

```js
// app.js — delegated handlers, no inline JS
document.addEventListener("click", e => {
  const el = e.target.closest("[data-a]"); if (!el) return;
  actions[el.dataset.a]?.(el.dataset.c, el);
});
const api = (p, body) => fetch(`/api/${p}`, { method: body ? "POST" : "GET",
  headers: { "X-App": "1", "Content-Type": "application/json" }, body: body && JSON.stringify(body) }).then(r => r.json());
```

### Env vars
None.

### Gotchas
- **DNS rebinding** is the real threat: a site can point its own hostname at `127.0.0.1` and become same-origin with your server. The `Host` check stops it; apply it to every route, static and preview images included.
- Binding to `localhost` alone is not protection: the browser on the same machine is the attacker's vantage point.
- Avoid `style-src 'unsafe-inline'`: use classes and CSS custom properties set from JS (`el.style.setProperty` is allowed by CSP) instead.
- If an action shells out (e.g. to a CLI), pass user text as an argv element, never through a shell, and cap its length.
- `ThreadingHTTPServer` handles requests in parallel; guard shared state (device clients, caches) with locks.
- No cookies or sessions are needed when the server only answers same-host requests with the custom header.

### Playbook confidence: medium
Extracted from one real implementation; not yet cross-checked against a second adopter.

## Adoption
Used in **1** repo in this marketplace.
