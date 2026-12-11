# Android runtime permissions from non-UI code (suspend `Perms` helper)

- **category**: other
- **provider**: Android platform (Activity Result API, `RequestMultiplePermissions`)
- **reusable**: yes — one ~60-line object; lets ViewModels and connection code `await` a permission and degrade quietly in the background.
- **docs**: https://developer.android.com/training/permissions/requesting

A process-wide `Perms` object that the activity installs once. Any code (ViewModel, transport layer) calls `Perms.request(perms)` as a suspend function and gets `true`/`false`. When no activity is up (background work), it returns `false` at once instead of prompting. Reach for it when permission needs come from deep in the data layer (Bluetooth scans, local-network sockets, notifications), not from one button.

## Playbook

### Prerequisites
- An `ComponentActivity` (the Activity Result API registers launchers before `STARTED`).

### Setup steps
1. Call `Perms.install(this)` in `onCreate` before `setContent`, and `Perms.uninstall()` in `onDestroy`.
2. Define permission sets per feature, gated by SDK level.
3. In user-started flows, `if (!Perms.request(Perms.ble)) throw PermissionDenied(...)`. In background flows, use `Perms.has(...)` and skip the feature.

### Core pattern
```kotlin
object Perms {
    private var launcher: ActivityResultLauncher<Array<String>>? = null
    private var app: Context? = null
    private var pending: CompletableDeferred<Map<String, Boolean>>? = null
    private val lock = Mutex()

    fun install(a: ComponentActivity) {
        app = a.applicationContext
        launcher = a.registerForActivityResult(ActivityResultContracts.RequestMultiplePermissions()) { pending?.complete(it) }
    }

    fun uninstall() { launcher = null; pending?.complete(emptyMap()); pending = null }

    fun has(vararg p: String) = app?.let { c -> p.all { ContextCompat.checkSelfPermission(c, it) == PERMISSION_GRANTED } } ?: false

    suspend fun request(vararg p: String): Boolean = lock.withLock {
        if (p.isEmpty() || has(*p)) return true
        val l = launcher ?: return false // no activity: never prompt from the background
        val d = CompletableDeferred<Map<String, Boolean>>().also { pending = it }
        withContext(Dispatchers.Main) { l.launch(arrayOf(*p)) }
        val r = d.await(); pending = null
        p.all { r[it] == true || has(it) }
    }

    val ble: Array<String> get() =
        if (Build.VERSION.SDK_INT >= 31) arrayOf(BLUETOOTH_SCAN, BLUETOOTH_CONNECT) else arrayOf(ACCESS_FINE_LOCATION)
    val localNet: Array<String> get() =
        if (Build.VERSION.SDK_INT >= 37) arrayOf("android.permission.ACCESS_LOCAL_NETWORK") else emptyArray()
    val notify: Array<String> get() =
        if (Build.VERSION.SDK_INT >= 33) arrayOf(POST_NOTIFICATIONS) else emptyArray()
}
```

### Env vars
None.

### Gotchas
- Serialise requests with a `Mutex`: two concurrent `launch` calls on one launcher lose a result.
- Complete any pending request with "denied" in `uninstall`, or a coroutine waits forever after the activity is destroyed.
- **Android 17 (API 37) local network access**: any socket to a LAN/loopback address (an IoT device, a local AI server, a LAN scan) needs `ACCESS_LOCAL_NETWORK`, in the "Nearby devices" group. Without it, connections just time out; nothing tells you it's a permission problem. Ask in the user-started path and skip LAN work in the background.
- `BLUETOOTH_SCAN` should be declared with `android:usesPermissionFlags="neverForLocation"` when you don't derive location; otherwise scans on Android 12+ silently return nothing unless location is also granted.
- Ask at the moment of use, once per launch at most, and remember "denied" so background polling doesn't keep re-asking.

### Playbook confidence: medium
Extracted from one real implementation; not yet cross-checked against a second adopter.

## Adoption
Used in **1** repo in this marketplace (native Android, Compose, single activity).
