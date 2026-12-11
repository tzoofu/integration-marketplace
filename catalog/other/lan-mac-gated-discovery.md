# Finding a LAN device after its IP changes (MAC-gated /24 scan, fail-closed identity check)

- **category**: other
- **provider**: internal (custom), plain HTTP probing; optional ARP table + Espressif OUI list on desktop
- **reusable**: yes — two functions (probe, scan) that let any companion app follow a DHCP-addressed gadget without mDNS or a cloud relay.
- **docs**: n/a — internal pattern

The client remembers each device's MAC and last IP. Before every session it probes the saved IP's unauthenticated `GET /info` and uses it only if the reported MAC equals the stored one; otherwise it scans the phone's /24 for the MAC, at most once a minute, and updates the saved IP. Because the token is sent on every request, the MAC check doubles as a safety gate: the token never goes to whatever device now holds an old IP.

## Playbook

### Prerequisites
- Devices that expose an unauthenticated identity endpoint returning their MAC.
- Android API 37+: the `ACCESS_LOCAL_NETWORK` runtime permission (see [android-runtime-perms-helper](android-runtime-perms-helper.md)); cleartext HTTP allowed for private addresses.

### Setup steps
1. On pairing, store `{mac, ip}` for the device (MAC from `/info` over BLE/USB/hotspot).
2. `sameMac(a, b)`: true only if both are non-blank and equal (normalise case and separators).
3. Connect: probe the saved IP; on mismatch or timeout, run a rate-limited /24 scan; on a hit, save the new IP.
4. Reject non-private destinations in the HTTP transport (RFC 1918 + link-local only).
5. Desktop variant: read the ARP table and filter by the vendor's OUI to find candidates fast, then confirm with the probe.

### Core pattern
```kotlin
fun normMac(m: String?) = m?.lowercase()?.replace("-", ":")?.trim().orEmpty()
fun sameMac(a: String?, b: String?) = normMac(a).isNotEmpty() && normMac(a) == normMac(b)

fun isPrivate(ip: String): Boolean {
    val p = ip.split(".").mapNotNull { it.toIntOrNull() }; if (p.size != 4) return false
    return p[0] == 10 || (p[0] == 172 && p[1] in 16..31) || (p[0] == 192 && p[1] == 168) || (p[0] == 169 && p[1] == 254)
}

suspend fun probeInfo(ip: String, timeoutMs: Int = 1_200): JSONObject? = runCatching {
    require(isPrivate(ip)); httpGet("http://$ip/info", timeoutMs)  // no token
}.getOrNull()

private var lastScan = 0L

suspend fun locate(dev: Device): String? {
    probeInfo(dev.ip)?.let { if (sameMac(dev.mac, it.optString("mac"))) return dev.ip }
    if (dev.mac.isNullOrBlank() || System.currentTimeMillis() - lastScan < 60_000) return null
    lastScan = System.currentTimeMillis()
    val prefix = phoneIpv4()?.substringBeforeLast('.') ?: return null
    val gate = Semaphore(32)
    return coroutineScope {
        (1..254).map { h -> async(Dispatchers.IO) { gate.withPermit {
            val ip = "$prefix.$h"; probeInfo(ip)?.takeIf { sameMac(dev.mac, it.optString("mac")) }?.let { ip }
        } } }.awaitAll().firstOrNull { it != null }
    }?.also { store.updateIp(dev.id, it) }
}
```

```python
# desktop: ARP + OUI shortcut
def candidates(oui_prefixes):
    out = subprocess.run(["arp", "-an"], capture_output=True, text=True).stdout
    for ip, mac in re.findall(r"\((\d+\.\d+\.\d+\.\d+)\) at ([0-9a-f:]+)", out):
        mac = ":".join(p.zfill(2) for p in mac.split(":"))
        if mac[:8] in oui_prefixes and ipaddress.ip_address(ip).is_private:
            yield ip, mac
```

### Env vars
None.

### Gotchas
- **Fail closed.** If the stored MAC or the reported MAC is missing, don't use Wi-Fi with the token; fall back to another transport or re-pair.
- Rate-limit scans (once a minute) and cap concurrency (≈ 32); 254 parallel sockets on a phone trip OS limits and look like a port scan to some routers.
- On Android 17+, local sockets without `ACCESS_LOCAL_NETWORK` just time out. Only prompt from user-started actions; in the background skip the scan.
- The phone's own IPv4 and prefix come from `LinkProperties` of the active network; on a hotspot or VPN the /24 guess is wrong, so skip scanning there.
- macOS can't reach a freshly rebooted device for a minute or two while a phone can (ARP/neighbour cache); retry rather than assuming it's gone.
- mDNS would avoid scanning, but many embedded stacks and guest networks drop it; the MAC scan works everywhere the device answers HTTP.

### Playbook confidence: medium
Extracted from one real implementation (Android and Python clients); not yet cross-checked against a second adopter.

## Adoption
Used in **1** repo in this marketplace.
