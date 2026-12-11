# Shared-token auth for a LAN/BLE device API (header token + lockout + identity gate)

- **category**: auth
- **provider**: internal (custom)
- **reusable**: yes — a ~40-line dispatcher check that every transport (HTTP, BLE, USB) goes through; fits any single-owner gadget controlled from a phone or laptop.
- **docs**: n/a — internal pattern

Each client holds the one owner token the device was provisioned with and sends it on every request (`X-Token` over HTTP, a `tok` field in BLE JSON). The device checks it in one place before routing, with a short lockout after repeated failures. One unauthenticated identity endpoint (`GET /info`: name, MAC, version) lets clients confirm *which* device they reached before they send the token.

## Playbook

### Prerequisites
- A provisioning step that sets the token ([auth/iot-setup-mode-provisioning](iot-setup-mode-provisioning.md)).
- Clients that can store a secret safely (Keystore-encrypted on Android, a `0600` file on a laptop).

### Setup steps
1. Generate the token on the client: `secrets.token_urlsafe(24)` (Python) / 24 random bytes base64url (Kotlin). Store it next to the device's MAC.
2. Device dispatcher order: identity endpoint → trusted transport → lockout → constant-time compare → setup-mode exceptions → 401.
3. Count failures; after 5, answer 429 for 30 s. Reset on success.
4. Client: before using a remembered IP, call `GET /info` without the token and continue only if the reported MAC equals the stored MAC ([other/lan-mac-gated-discovery](../other/lan-mac-gated-discovery.md)).

### Core pattern
```cpp
Reply dispatch(const std::string& method, const std::string& path, const Json& body,
               const std::string& tok, Transport tr) {
  if (method == "GET" && path == "/info") return handle(method, path, body, false, tr);
  bool authed = tr == Transport::USB;                       // physical access = owner
  if (!authed) {
    if (locked_until_ > now()) return {429, "locked"};
    if (!tok.empty()) {
      if (!same(tok, sec.token)) { if (++fails_ >= 5) { locked_until_ = now() + 30; fails_ = 0; } return {401, "bad token"}; }
      authed = true; fails_ = 0;
    } else if (!(setup_mode() && (path == "/wifi" || path == "/provision"))) {
      return {401, setup_mode() ? "setup mode: provision first" : "token required"};
    }
  }
  return handle(method, path, body, authed, tr);
}
```
```python
# laptop client
import os, secrets, stat
def init_token(path=".device_token"):
    tok = secrets.token_urlsafe(24)
    with open(path, "w") as f: f.write(tok)
    os.chmod(path, stat.S_IRUSR | stat.S_IWUSR)   # 0600; add the file to .gitignore
    return tok
```

### Env vars
None. The laptop client reads the token from a git-ignored `0600` file.

### Gotchas
- **The token is only as private as the transport.** Plain HTTP and unencrypted BLE characteristics send it in the clear to anyone on the same network or in radio range. Mitigate with the MAC identity gate and a private-IP-only client, and consider TLS (self-signed + pinned) or BLE bonding if the threat model includes other people on the LAN.
- **Never send the token to an address you haven't identified.** DHCP reuses IPs: the old address may now be someone else's device. Fail closed when either MAC is missing.
- Constant-time compare must not return early on a length mismatch (that leaks the token length).
- A global lockout counter lets any client lock the owner out; prefer per-peer counters where the transport exposes a peer (IP, BLE connection handle).
- Keep the unauthenticated identity endpoint minimal (no config, no network list).
- Rotate by re-provisioning (`/provision {token}` with the old token, or over USB); update every client's stored copy.

### Playbook confidence: medium
Extracted from one real implementation; not yet cross-checked against a second adopter.

## Adoption
Used in **1** repo in this marketplace. Distinct from [personal-api-tokens](personal-api-tokens.md) (many hashed per-user tokens for a server API): here one owner secret is shared by the device and its clients.
