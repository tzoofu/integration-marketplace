# Joining a device's Wi-Fi hotspot from an Android app (WifiNetworkSpecifier, user-initiated only)

- **category**: other
- **provider**: Android platform (`WifiNetworkSpecifier`, `ConnectivityManager.requestNetwork`)
- **reusable**: yes — one function; the standard way for a companion app to reach an IoT device's SoftAP without making the user leave the app.
- **docs**: https://developer.android.com/develop/connectivity/wifi/wifi-bootstrap

When the device isn't on the home network (setup, travel, failed join), the app asks Android to connect to its hotspot SSID with the known WPA2 password, binds the app's process to that network so sockets go through it, and talks to the device at its fixed AP address (e.g. `192.168.4.1`). The phone keeps its normal internet route for everything else.

## Playbook

### Prerequisites
- Android 10+ (API 29).
- Permissions: `ACCESS_WIFI_STATE`, `CHANGE_WIFI_STATE`, `CHANGE_NETWORK_STATE`, `ACCESS_NETWORK_STATE`; on API 37+ also the `ACCESS_LOCAL_NETWORK` runtime permission.
- The hotspot SSID and password (shown on the device or saved during provisioning).

### Setup steps
1. Build a `WifiNetworkSpecifier` with the SSID and `setWpa2Passphrase`.
2. Request a network with `TRANSPORT_WIFI` and **without** `NET_CAPABILITY_INTERNET` (the hotspot has none; leaving it in makes Android reject or drop it).
3. On `onAvailable`, `bindProcessToNetwork(network)`; on `onLost`/when done, unbind and `unregisterNetworkCallback`.
4. Only call this from a user action ("Connect via hotspot"). Background polling uses BLE or the LAN instead.

### Core pattern
```kotlin
suspend fun joinHotspot(ctx: Context, ssid: String, pass: String, timeoutMs: Int = 30_000): Network {
    if (!Perms.request(*Perms.localNet)) throw LocalNetworkDenied()
    val cm = ctx.getSystemService(ConnectivityManager::class.java)
    val spec = WifiNetworkSpecifier.Builder().setSsid(ssid).setWpa2Passphrase(pass).build()
    val req = NetworkRequest.Builder()
        .addTransportType(NetworkCapabilities.TRANSPORT_WIFI)
        .removeCapability(NetworkCapabilities.NET_CAPABILITY_INTERNET)
        .setNetworkSpecifier(spec)
        .build()
    val got = CompletableDeferred<Network>()
    val cb = object : ConnectivityManager.NetworkCallback() {
        override fun onAvailable(n: Network) { cm.bindProcessToNetwork(n); got.complete(n) }
        override fun onUnavailable() { got.completeExceptionally(IOException("Hotspot not joined")) }
        override fun onLost(n: Network) { cm.bindProcessToNetwork(null) }
    }
    cm.requestNetwork(req, cb, Handler(Looper.getMainLooper()), timeoutMs)
    return try { got.await() } catch (e: Exception) { cm.unregisterNetworkCallback(cb); throw e }
}

fun leaveHotspot(ctx: Context, cb: ConnectivityManager.NetworkCallback) {
    val cm = ctx.getSystemService(ConnectivityManager::class.java)
    cm.bindProcessToNetwork(null); cm.unregisterNetworkCallback(cb)
}
```

### Env vars
None.

### Gotchas
- **Never join from background code.** Each request shows a system dialog and can knock the phone off its current Wi-Fi; doing it from polling makes the phone flap between networks.
- `bindProcessToNetwork` routes *all* the app's sockets through the hotspot (no internet). Unbind as soon as you're done, or cloud calls (AI, updates) fail.
- On API 37+, without `ACCESS_LOCAL_NETWORK` the join succeeds but sockets to `192.168.4.1` time out.
- The approval dialog appears every time unless the user ticks "remember"; tell them what to expect.
- Joining the hotspot changes the phone's Wi-Fi, which also changes the wireless-adb port during development.
- Cleartext HTTP must be allowed for the AP address (network security config); restrict it to private ranges in your HTTP client.

### Playbook confidence: medium
Extracted from one real implementation; not yet cross-checked against a second adopter.

## Adoption
Used in **1** repo in this marketplace.
