# SSRF-safe link preview (Open Graph fetch)

- **category**: other
- **provider**: internal (custom)
- **reusable**: yes — a self-contained Go fetcher (dial-time IP filter, size/time limits, redirect cap, regex meta parsing) and a Node/TypeScript image-fetch variant (connect-time DNS lookup filter, per-hop redirect re-validation, magic-byte sniffing), both free of app-specific code; any app that fetches user-supplied URLs server-side can reuse them as is.
- **docs**: https://ogp.me/ · https://owasp.org/www-community/attacks/Server_Side_Request_Forgery

Builds the preview card (title, description, thumbnail) for a URL found in a user's outgoing message by fetching the page server-side. Because the URL is user-controlled, the fetcher refuses to connect to loopback, private, link-local, CGNAT and multicast addresses — checked on the resolved IP at dial time, for the page, its redirects and the image — and caps time, bytes and redirects.

## Playbook

### Prerequisites
- Go 1.18+ (`net/netip`) — or any HTTP client that exposes a pre-connect hook on the resolved IP.
- Somewhere to keep the result: on the message row itself, and a content-addressed media store for the thumbnail.

### Setup steps
1. Extract the first `https?://…` URL from the message text and trim trailing punctuation (`.,;:!?)]}'"`).
2. Build one shared `http.Client` whose `net.Dialer.Control` parses the dialed address with `netip.ParseAddr`, `Unmap()`s it, and rejects anything that isn't a public unicast address. Set `Proxy: nil`.
3. Limit everything: 3s overall timeout (dial, TLS, headers, client), 512 KiB for HTML, 256 KiB for the image, max 3 redirects and only to http/https.
4. GET the page with a browser-like `User-Agent` and `Accept: text/html,application/xhtml+xml,image/*;q=0.8`. Require status 200 and a `text/html` or `application/xhtml+xml` content type.
5. Parse `<meta>` tags with a tolerant regex: `og:title`, `og:description`, `description`, `og:image`/`og:image:url`; fall back to `<title>`. HTML-unescape, collapse whitespace, truncate (title 200, description 300 runes).
6. Resolve `og:image` relative to the page URL, fetch it through the same client, and keep it only if it's `image/jpeg` or `image/png` within the size cap.
7. If there's no title and no description, return "no preview" rather than an empty card.
8. Cache: store the preview (url, title, description, thumbnail hash) with the sent message so it's never re-fetched for display; store the thumbnail by its SHA-256 so repeats dedupe. For high send rates add a small in-memory TTL cache keyed by URL (including negative results).
9. Treat every error as "send without a preview" and log it at debug — never block or fail the send because a preview failed. Respect a per-message "no preview" flag.

### Core pattern
```go
package linkpreview

import (
	"context"
	"errors"
	"fmt"
	"html"
	"io"
	"mime"
	"net"
	"net/http"
	"net/netip"
	"net/url"
	"regexp"
	"strings"
	"syscall"
	"time"
)

const (
	pageLimit  = 512 << 10
	imageLimit = 256 << 10
	timeout    = 3 * time.Second
)

var ErrBlocked = errors.New("address not allowed")

type Preview struct {
	URL, Title, Description string
	Image                   []byte
	ImageMime               string
}

type Fetcher struct{ client *http.Client }

var cgnat = netip.MustParsePrefix("100.64.0.0/10")

func publicOnly(ip netip.Addr) bool {
	return ip.IsValid() && !ip.IsLoopback() && !ip.IsPrivate() && !ip.IsLinkLocalUnicast() &&
		!ip.IsLinkLocalMulticast() && !ip.IsUnspecified() && !ip.IsMulticast() &&
		!ip.IsInterfaceLocalMulticast() && !cgnat.Contains(ip)
}

func New() *Fetcher { return newFetcher(publicOnly) } // tests inject an allow-loopback func for httptest

func newFetcher(allow func(netip.Addr) bool) *Fetcher {
	dialer := &net.Dialer{Timeout: timeout, Control: func(_, address string, _ syscall.RawConn) error {
		host, _, err := net.SplitHostPort(address)
		if err != nil {
			return err
		}
		ip, err := netip.ParseAddr(host)
		if err != nil || !allow(ip.Unmap()) { // Unmap: ::ffff:127.0.0.1 must count as loopback
			return fmt.Errorf("%w: %s", ErrBlocked, host)
		}
		return nil
	}}
	tr := &http.Transport{DialContext: dialer.DialContext, Proxy: nil,
		TLSHandshakeTimeout: timeout, ResponseHeaderTimeout: timeout, MaxIdleConns: 4}
	return &Fetcher{client: &http.Client{Transport: tr, Timeout: timeout,
		CheckRedirect: func(req *http.Request, via []*http.Request) error {
			if len(via) >= 3 {
				return errors.New("too many redirects")
			}
			if req.URL.Scheme != "http" && req.URL.Scheme != "https" {
				return errors.New("redirect to a non-http url")
			}
			return nil // the new host is still dial-checked by Control
		}}}
}

var urlRe = regexp.MustCompile(`https?://[^\s<>"]+`)

func FirstURL(text string) string {
	return strings.TrimRight(urlRe.FindString(text), ".,;:!?)]}'\"")
}

func (f *Fetcher) Fetch(ctx context.Context, raw string) (*Preview, error) {
	u, err := url.Parse(raw)
	if err != nil || (u.Scheme != "http" && u.Scheme != "https") || u.Host == "" {
		return nil, errors.New("not an http(s) url")
	}
	ctx, cancel := context.WithTimeout(ctx, timeout) // one budget for page + image
	defer cancel()
	body, ctype, err := f.get(ctx, u.String(), pageLimit)
	if err != nil {
		return nil, err
	}
	if mt, _, _ := mime.ParseMediaType(ctype); mt != "text/html" && mt != "application/xhtml+xml" {
		return nil, errors.New("not an html page")
	}
	p, imgURL := parse(string(body))
	p.URL = raw
	if p.Title == "" && p.Description == "" {
		return nil, errors.New("page has no title")
	}
	if imgURL != "" {
		if iu, err := u.Parse(imgURL); err == nil && (iu.Scheme == "http" || iu.Scheme == "https") {
			if data, it, err := f.get(ctx, iu.String(), imageLimit); err == nil &&
				(strings.HasPrefix(it, "image/jpeg") || strings.HasPrefix(it, "image/png")) {
				p.Image, p.ImageMime = data, strings.SplitN(it, ";", 2)[0]
			}
		}
	}
	return &p, nil
}

func (f *Fetcher) get(ctx context.Context, u string, limit int64) ([]byte, string, error) {
	req, err := http.NewRequestWithContext(ctx, http.MethodGet, u, nil)
	if err != nil {
		return nil, "", err
	}
	req.Header.Set("User-Agent", "Mozilla/5.0 (compatible; AppLinkPreview/1.0)")
	req.Header.Set("Accept", "text/html,application/xhtml+xml,image/*;q=0.8")
	resp, err := f.client.Do(req)
	if err != nil {
		return nil, "", err
	}
	defer resp.Body.Close()
	if resp.StatusCode != http.StatusOK {
		return nil, "", fmt.Errorf("status %d", resp.StatusCode)
	}
	if resp.ContentLength > limit {
		return nil, "", errors.New("too large")
	}
	data, err := io.ReadAll(io.LimitReader(resp.Body, limit+1))
	if err != nil {
		return nil, "", err
	}
	if int64(len(data)) > limit {
		if strings.HasPrefix(resp.Header.Get("Content-Type"), "text/html") {
			data = data[:limit] // the <head> of a big page still has its meta tags
		} else {
			return nil, "", errors.New("too large")
		}
	}
	return data, resp.Header.Get("Content-Type"), nil
}

var (
	metaRe  = regexp.MustCompile(`(?is)<meta\s+[^>]*>`)
	attrRe  = regexp.MustCompile(`(?is)([a-z:_-]+)\s*=\s*("([^"]*)"|'([^']*)')`)
	titleRe = regexp.MustCompile(`(?is)<title[^>]*>(.*?)</title>`)
)

func parse(page string) (p Preview, imageURL string) {
	var desc string
	for _, tag := range metaRe.FindAllString(page, -1) {
		attrs := map[string]string{}
		for _, a := range attrRe.FindAllStringSubmatch(tag, -1) {
			attrs[strings.ToLower(a[1])] = a[3] + a[4]
		}
		switch strings.ToLower(attrs["property"] + attrs["name"]) {
		case "og:title":
			p.Title = clean(attrs["content"], 200)
		case "og:description":
			p.Description = clean(attrs["content"], 300)
		case "description":
			desc = clean(attrs["content"], 300)
		case "og:image", "og:image:url":
			if imageURL == "" {
				imageURL = strings.TrimSpace(html.UnescapeString(attrs["content"]))
			}
		}
	}
	if p.Title == "" {
		if m := titleRe.FindStringSubmatch(page); m != nil {
			p.Title = clean(m[1], 200)
		}
	}
	if p.Description == "" {
		p.Description = desc
	}
	return p, imageURL
}

func clean(s string, max int) string {
	s = strings.Join(strings.Fields(html.UnescapeString(s)), " ")
	if r := []rune(s); len(r) > max {
		s = string(r[:max]) + "…"
	}
	return s
}
```

Caller (never fails the send):

```go
func (s *Sender) previewFor(ctx context.Context, text string, noPreview bool) *linkpreview.Preview {
	u := linkpreview.FirstURL(text)
	if noPreview || u == "" {
		return nil
	}
	if p, ok := s.cache.Get(u); ok { // optional TTL cache, caches misses as nil too
		return p
	}
	p, err := s.previews.Fetch(ctx, u)
	if err != nil {
		s.log.Debug("link preview", "err", err) // debug only: URLs can be private
		p = nil
	}
	s.cache.Set(u, p, 10*time.Minute)
	return p
}
```

### Variant: Node image-fetch fallback (TypeScript)
Same defence in a Node server that downloads a user- or agent-supplied image URL as a fallback to uploaded bytes. The check runs at connect time through a custom `lookup`, redirects are handled manually so every hop is re-validated, one deadline covers the whole operation, and the body is accepted only if its first bytes say JPEG, PNG or WebP.

```ts
import http from "node:http";
import https from "node:https";
import dns from "node:dns";
import { isIP } from "node:net";

const MAX_BYTES = 5 * 1024 * 1024, MAX_REDIRECTS = 3, TIMEOUT_MS = 8000;

// isBlockedIp(): reject 0/8, 10/8, 127/8, 100.64/10, 169.254/16, 172.16/12, 192.168/16, 224+/4 and
// IPv6 outside 2000::/3 (map ::ffff:a.b.c.d to its IPv4 first); unparseable input is blocked.

const safeLookup: NonNullable<http.RequestOptions["lookup"]> = (host, opts, cb) => {
  dns.lookup(host, { ...(typeof opts === "object" ? opts : {}), all: true }, (err, addrs) => {
    const list = (addrs ?? []) as dns.LookupAddress[];
    if (err) return cb(err, "", 4);
    if (!list.length || list.some((a) => isBlockedIp(a.address)))
      return cb(Object.assign(new Error("blocked address"), { code: "EBLOCKED" }) as NodeJS.ErrnoException, "", 4);
    if (typeof opts === "object" && opts.all) return (cb as any)(null, list);
    return cb(null, list[0].address, list[0].family);
  });
};

function hop(url: URL, deadline: number): Promise<{ status: number; location?: string; body?: Buffer }> {
  return new Promise((resolve, reject) => {
    const lib = url.protocol === "https:" ? https : http;
    const req = lib.request(url, { method: "GET", lookup: safeLookup, agent: false, timeout: TIMEOUT_MS,
        headers: { Accept: "image/jpeg,image/png,image/webp,*/*;q=0.5" } }, (res) => {
      const status = res.statusCode ?? 0;
      if (status >= 300 && status < 400) { res.resume(); return resolve({ status, location: res.headers.location as string | undefined }); }
      if (status !== 200) { res.resume(); return resolve({ status }); }
      if (Number(res.headers["content-length"] ?? 0) > MAX_BYTES) { req.destroy(); return reject(new Error("too large")); }
      const chunks: Buffer[] = []; let total = 0;
      res.on("data", (c: Buffer) => { total += c.length; if (total > MAX_BYTES) { req.destroy(); return reject(new Error("too large")); } chunks.push(c); });
      res.on("end", () => resolve({ status, body: Buffer.concat(chunks) }));
      res.on("error", reject);
    });
    req.on("timeout", () => req.destroy(new Error("timed out")));
    req.on("error", reject);
    setTimeout(() => req.destroy(new Error("timed out")), Math.max(0, deadline - Date.now())); // whole-hop deadline
    req.end();
  });
}

export async function fetchPublicImage(raw: string) {
  const deadline = Date.now() + TIMEOUT_MS;
  let current = raw;
  for (let i = 0; i <= MAX_REDIRECTS; i++) {
    const url = checkUrlShape(current); // http(s) only, no credentials, no private-looking host, IP literals via isBlockedIp
    const res = await hop(url, deadline);
    if (res.status >= 300 && res.status < 400) { if (!res.location) throw new Error("bad redirect"); current = new URL(res.location, url).href; continue; }
    if (res.status !== 200 || !res.body) throw new Error(`status ${res.status}`);
    const type = sniff(res.body);
    if (!type) throw new Error("not a JPEG, PNG or WebP image");
    return { buffer: res.body, type };
  }
  throw new Error("too many redirects");
}

function sniff(b: Uint8Array) {
  if (b[0] === 0xff && b[1] === 0xd8 && b[2] === 0xff) return "image/jpeg";
  if (b.length >= 8 && b[0] === 0x89 && b[1] === 0x50 && b[2] === 0x4e && b[3] === 0x47) return "image/png";
  const a = (f: number, t: number) => String.fromCharCode(...b.slice(f, t));
  if (b.length >= 12 && a(0, 4) === "RIFF" && a(8, 12) === "WEBP") return "image/webp";
  return null;
}
```

Notes on this variant: judge every address `dns.lookup` returns (`all: true`) and fail if any one is non-public; use `agent: false` so a keep-alive socket is never reused across validated hosts; the socket `timeout` only covers idle time, so add a timer for the total deadline (slow-drip bodies); trust the sniffed type, never the `Content-Type` header or file extension.

### Env vars
None.

### Gotchas
- The IP check must run on the resolved address at dial time (`Dialer.Control`), not on the host name before the request: a public-looking host can resolve to `127.0.0.1`, and DNS rebinding can switch answers between a pre-check and the connect. Control also runs for every redirect hop and for the image fetch, so they're covered for free.
- Call `Unmap()` before classifying: IPv4-mapped IPv6 (`::ffff:10.0.0.1`) otherwise slips past `IsPrivate`/`IsLoopback`.
- Block CGNAT `100.64.0.0/10` too — it's not in `IsPrivate` but is internal in practice (and one cloud's metadata endpoint lives there). Link-local covers `169.254.169.254`.
- `Proxy: nil` is required; with an environment proxy the dial goes to the proxy and the filter never sees the real target.
- Cap redirects (3) and allow only http/https schemes on each hop.
- Use one context timeout for the whole operation (page + image) so a slow image can't extend the total past the budget. Keep it short (≈3s) because it runs on the send path.
- Read through `io.LimitReader(limit+1)` and check `Content-Length` first. For oversize HTML, truncate rather than fail — the meta tags are in `<head>`. For oversize images, drop the image.
- Check `Content-Type` before parsing (don't run regexes over a PDF or a video), and only accept JPEG/PNG thumbnails — some clients and messaging protocols reject WebP/SVG thumbnails, and SVG can carry script.
- A regex-based meta parser is intentionally tolerant of broken HTML and avoids a full DOM parse; handle both `property=` and `name=` attributes, both quote styles, and HTML entities.
- Resolve relative `og:image` URLs against the *page* URL (`u.Parse(img)`).
- Return nothing when the page has neither title nor description, and treat every failure as "no preview": previews are best-effort and must never block or fail sending.
- Some platform APIs generate previews themselves (you only pass a "preview URL" flag); use this fetcher only for transports that need you to supply title/description/thumbnail.
- For tests, inject an `allow` func that permits loopback so `httptest` servers work, and add a test that the default fetcher refuses `127.0.0.1`.

### Playbook confidence: high

## Adoption
Used in **2** repos in this marketplace. One implements the Go page-and-thumbnail fetcher for outgoing-message previews; the other a Node image-fetch fallback (custom DNS lookup, manual redirects, size/time caps, magic-byte sniffing).
