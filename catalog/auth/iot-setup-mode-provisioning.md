# IoT device setup mode and provisioning (on-screen PIN + hotspot, token and Wi-Fi handoff)

- **category**: auth
- **provider**: internal (custom), ESP-IDF Wi-Fi SoftAP + a small JSON API
- **reusable**: yes — a state machine and three endpoints that bring any Wi-Fi/BLE gadget with a screen from "fresh" to "owned and on the home network".
- **docs**: n/a — internal pattern (compare with Espressif's `wifi_provisioning` component for screenless devices)

A device with no owner token or no known Wi-Fi boots into setup mode: it opens a hotspot with a random password and shows its name, a 6-digit PIN and that password on its screen. In this mode only identity, Wi-Fi scan and `/provision` work, and `/provision` needs the PIN. The companion app reads the PIN from the user, sends a fresh shared token and Wi-Fi credentials, and the device leaves setup mode. Afterwards the same endpoint (authenticated) adds or removes networks.

## Playbook

### Prerequisites
- A device with a display (to show the PIN), Wi-Fi AP+STA, persistent storage that survives firmware updates (LittleFS/NVS data partition).

### Setup steps
1. Store secrets in one file/namespace on the data partition: `{token, networks:{ssid:pw}, ap_pass}`.
2. At boot: if `token` is missing/invalid or `networks` is empty → setup mode. Generate a random 6-digit PIN per boot; create `ap_pass` once (10 random chars from an unambiguous alphabet) and keep it.
3. In setup mode, allow only `GET /info` (name, MAC, version, `setup:true`), `GET /wifi` (scan), `POST /provision` (with `pin`).
4. `POST /provision` validates and merges: `token` (≥ 16 chars), `networks` (merge, or `replace:true`), `remove:[ssid]` (never remove the last one), `hostname`.
5. After provisioning: join the strongest known network in the background; keep the hotspot as a fallback when no known network is reachable.
6. Out of setup mode, `/provision` requires the token (or a trusted transport such as USB).
7. App flow: find the device (BLE or its hotspot) → read `/info` → ask the user for the PIN shown on the device → generate a token on the phone → `POST /provision` → save token encrypted ([secrets-at-rest-aes-gcm](../other/secrets-at-rest-aes-gcm.md)) with the device's MAC.

### Core pattern
```cpp
bool setup_mode() const { return !valid_token(sec.token) || sec.networks.empty(); }
static bool valid_token(const std::string& t) { return t.size() >= 16; }

static bool same(const std::string& a, const std::string& b) {   // constant time, including length
  uint8_t d = a.size() != b.size(); size_t n = std::max(a.size(), b.size());
  for (size_t i = 0; i < n; i++) d |= (i < a.size() ? a[i] : 0) ^ (i < b.size() ? b[i] : 0);
  return d == 0;
}

Reply provision(const Json& b, bool authed) {
  if (!authed) {
    if (!setup_mode()) return {401, "token required"};
    if (locked()) return {429, "try later"};
    if (!same(b.str("pin"), pin_)) { fail(); return {401, "bad pin"}; }
  }
  if (b.has("token")) { if (!valid_token(b.str("token"))) return {400, "token too short"}; sec.token = b.str("token"); }
  if (b.get("replace", false)) sec.networks.clear();
  for (auto& [ssid, pw] : b.obj("networks")) sec.networks[ssid] = pw;
  for (auto& ssid : b.arr("remove")) if (sec.networks.size() > 1) sec.networks.erase(ssid);
  save_secrets(sec);
  net.retry();                   // background join; never block the request or boot on Wi-Fi
  return {200, {{"ok", true}, {"setup", setup_mode()}}};
}

void on_boot() {
  pin_ = random_digits(6);
  if (sec.ap_pass.empty()) { sec.ap_pass = random_from("ABCDEFGHJKLMNPQRSTUVWXYZ23456789", 10); save_secrets(sec); }
  if (setup_mode()) screen.show_setup(name(), pin_, sec.ap_pass);
}
```

### Env vars
None. Device-side secrets live on its data partition; the app keeps its copy in the Keystore-encrypted store.

### Gotchas
- **Don't block startup on Wi-Fi.** Joining out-of-range networks synchronously delayed BLE and the hotspot by about a minute; run joins on the network task.
- Lock out after a few bad PINs/tokens (e.g. 5 → 30 s). A global lockout lets anyone in range lock the owner out briefly; per-client counters are better where the transport tells you who's asking.
- Compare PINs and tokens in constant time and without an early return on length.
- A 6-digit PIN is fine only with lockout and only in setup mode; rotate it every boot.
- With the hotspot active, many ESP32 Wi-Fi scans return nothing; drop the AP briefly to scan, but not while a phone is connected to it (you'd cut off the client doing the setup).
- Most of these chips are 2.4 GHz only: warn users not to pick a `-5G` SSID.
- Keep the secrets file on a data partition that OTA and USB app reflashes never erase, so updates don't put the device back into setup mode.
- Treat a trusted physical transport (USB) as the recovery path: it can re-provision without the token.

### Playbook confidence: medium
Extracted from one real implementation (ESP32-S3 + Android companion); not yet cross-checked against a second adopter.

## Adoption
Used in **1** repo in this marketplace. Request auth after setup: [auth/device-shared-token](device-shared-token.md).
