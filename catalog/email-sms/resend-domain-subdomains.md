# Resend — split sending subdomains (transactional vs marketing)

- **category**: email-sms
- **provider**: Resend
- **reusable**: yes — the DNS layout is the same for any product that sends email from its own domain.
- **docs**: https://resend.com/docs/dashboard/domains/introduction

Send transactional mail (receipts, password resets, welcome) from one subdomain and marketing mail (newsletters, promos) from another, each verified separately in Resend. If the marketing stream earns spam complaints, the damage stays on its own subdomain and doesn't touch the root domain or the mail users actually need. Set this up on the day you buy the domain, before the first email goes out.

## Playbook

### Prerequisites
- A domain you control in a DNS provider (Vercel DNS, Cloudflare, Route 53, etc.).
- A Resend account and API key.
- `resend` npm package (Node) or the matching SDK for your language.

### Setup steps
1. Pick two subdomains, e.g. `mail.example.com` (transactional) and `news.example.com` (marketing). Keep the root domain out of sending entirely.
2. In Resend → Domains, add each subdomain as its **own** domain (not the root). Pick the region closest to your servers; it can't be changed later without re-adding.
3. Copy the DNS records Resend shows for each subdomain into your DNS provider. Per subdomain they look like:
   - `MX send.mail` → `feedback-smtp.<region>.amazonses.com` (priority 10): bounce/complaint return path.
   - `TXT send.mail` → `v=spf1 include:amazonses.com ~all`: SPF.
   - `TXT resend._domainkey.mail` → the DKIM public key Resend gives you.
   - Paste names **without** the root domain; most DNS UIs append it automatically.
4. Add a DMARC record for each sending subdomain, starting in monitor mode: `TXT _dmarc.mail` → `v=DMARC1; p=none; rua=mailto:<reports-address>`. Tighten to `quarantine` once reports look clean.
5. Click Verify in Resend (or check with `nslookup -type=TXT resend._domainkey.mail.example.com`). Propagation can take minutes to hours.
6. Send transactional mail from `...@mail.example.com` and broadcasts from `...@news.example.com`. Never cross them.
7. Hosting side, keep the marketing site on the root domain and the app on `app.example.com` (see `hosting-deploy/vercel-hosting.md` Gotchas), so web and mail subdomains are all planned up front.

### Core pattern
```ts
import { Resend } from "resend";

const resend = new Resend(process.env.RESEND_API_KEY);

const FROM = {
  transactional: process.env.EMAIL_FROM_TRANSACTIONAL!,
  marketing: process.env.EMAIL_FROM_MARKETING!,
} as const;

export async function sendTransactional(to: string, subject: string, html: string) {
  const { data, error } = await resend.emails.send({
    from: FROM.transactional,
    to,
    subject,
    html,
  });
  if (error) throw new Error(`email send failed: ${error.name}`);
  return data!.id;
}

export async function sendMarketing(to: string, subject: string, html: string, unsubscribeUrl: string) {
  const { data, error } = await resend.emails.send({
    from: FROM.marketing,
    to,
    subject,
    html,
    headers: {
      "List-Unsubscribe": `<${unsubscribeUrl}>`,
      "List-Unsubscribe-Post": "List-Unsubscribe=One-Click",
    },
  });
  if (error) throw new Error(`email send failed: ${error.name}`);
  return data!.id;
}
```
For bulk newsletters prefer Resend Broadcasts, which inserts `{{{RESEND_UNSUBSCRIBE_URL}}}` for you.

### Env vars
- `RESEND_API_KEY`
- `EMAIL_FROM_TRANSACTIONAL` (e.g. `App <noreply@mail.example.com>`)
- `EMAIL_FROM_MARKETING` (e.g. `App News <hello@news.example.com>`)

### Gotchas
- **Resend's return-path records live under `send.<your-subdomain>`**, so adding `mail.example.com` yields `send.mail.example.com`. That MX does not conflict with the root domain's inbox MX (Google Workspace etc.), since MX records only apply to their exact name.
- **Adding the root domain to Resend instead of a subdomain** puts every email stream on one reputation; you can't split it later without changing every `from` address.
- **Gmail and Yahoo require one-click unsubscribe** (RFC 8058 `List-Unsubscribe` + `List-Unsubscribe-Post`) for bulk senders; missing it gets marketing mail filtered.
- **Don't send marketing from the transactional subdomain "just once."** One complaint-heavy blast can push password-reset mail into spam.
- **DMARC `p=reject` on day one** can silently drop legit mail from tools you forgot (CRM, support desk). Start with `p=none` and read the reports.
- Synthesized from a short-form tutorial plus Resend's docs; no local adopter source was available.

### Playbook confidence: low

## Adoption
Used in **0** repo(s) in this marketplace.
