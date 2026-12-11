# Android share target for text (ACTION_SEND text/plain)

- **category**: other
- **provider**: Android platform (`Intent.ACTION_SEND`)
- **reusable**: yes — one intent filter and one handler; lets any app appear in the system share sheet for text.
- **docs**: https://developer.android.com/training/sharing/receive

Text shared from any app (a browser selection, a chat message) opens this app with the text prefilled for one action, after a confirmation. Reach for it when your app sends or stores short text and users already have it somewhere else.

## Playbook

### Prerequisites
- A single-activity app (Compose or views), ideally `launchMode="singleTask"` so a share reuses the running activity.

### Setup steps
1. Add the filter to the launcher activity:
   ```xml
   <activity android:name=".MainActivity" android:exported="true" android:launchMode="singleTask">
     <intent-filter>
       <action android:name="android.intent.action.SEND"/>
       <category android:name="android.intent.category.DEFAULT"/>
       <data android:mimeType="text/plain"/>
     </intent-filter>
   </activity>
   ```
2. Handle the intent in `onCreate` (fresh start only) and in `onNewIntent` (app already running).
3. Clear the intent action after handling it, so a rotation or process restore doesn't share again.
4. Route the text to the ViewModel, which validates, trims and asks for confirmation before acting.

### Core pattern
```kotlin
class MainActivity : ComponentActivity() {
    private val vm: AppViewModel by viewModels()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent { App(vm) }
        if (savedInstanceState == null) handleShare(intent)
    }

    override fun onNewIntent(intent: Intent) {
        super.onNewIntent(intent)
        handleShare(intent)
    }

    private fun handleShare(i: Intent?) {
        if (i?.action != Intent.ACTION_SEND || i.type?.startsWith("text/") != true) return
        val text = i.getStringExtra(Intent.EXTRA_TEXT)?.trim().orEmpty()
        i.action = null // handled: don't re-trigger on recreate
        if (text.isNotEmpty()) vm.shared(text)
    }
}

// ViewModel
fun shared(raw: String) {
    val text = raw.take(500)
    if (target == null) { toast("Set something up first"); return }
    ask(title = "Send shared text?", body = text.take(240), confirm = "Send") { send(text) }
}
```

### Env vars
None.

### Gotchas
- The activity is exported: shared text is untrusted input from any app. Limit its length, never act on it without a confirm step, and don't interpret it as commands or URLs to open.
- Without the `savedInstanceState == null` check (or clearing `action`), rotating the screen re-shares the same text.
- With `singleTask`/`singleTop`, a share to the running app arrives in `onNewIntent`, not `onCreate`.
- Accept only `text/plain` unless you really handle files; a `*/*` filter puts the app in every share sheet and brings `EXTRA_STREAM` URIs you must read with care.
- `EXTRA_SUBJECT` sometimes carries a title (e.g. from browsers); join it in if useful.

### Playbook confidence: medium
Extracted from one real implementation; not yet cross-checked against a second adopter.

## Adoption
Used in **1** repo in this marketplace (native Android, Compose, single activity).
