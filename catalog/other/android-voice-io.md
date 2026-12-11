# Android voice input and read-aloud (RecognizerIntent + TextToSpeech, Hebrew/English)

- **category**: other
- **provider**: Android platform (`RecognizerIntent`, `android.speech.tts.TextToSpeech`)
- **reusable**: yes — two small pieces with no dependencies and no `RECORD_AUDIO` permission; drops into any app that takes free text or reads replies aloud.
- **docs**: https://developer.android.com/reference/android/speech/RecognizerIntent · https://developer.android.com/reference/android/speech/tts/TextToSpeech

Dictation through the system speech recognizer (the user's own speech app shows its UI, so the app needs no microphone permission) and spoken replies through the system TTS engine, with a separate saved voice per language and automatic Hebrew/English selection by script.

## Playbook

### Prerequisites
- A speech recognizer and a TTS engine on the phone (Google's are standard; Hebrew voices may need downloading in system settings).

### Setup steps
1. Declare package visibility (Android 11+), or `resolveActivity` and voice lookups come back empty:
   ```xml
   <queries>
     <intent><action android:name="android.speech.RecognitionService"/></intent>
     <intent><action android:name="android.speech.action.RECOGNIZE_SPEECH"/></intent>
     <intent><action android:name="android.intent.action.TTS_SERVICE"/></intent>
   </queries>
   ```
2. Voice input: an activity-result launcher for `ACTION_RECOGNIZE_SPEECH`; read `EXTRA_RESULTS[0]`.
3. TTS: one lazily created `TextToSpeech`, awaited with a timeout; voice picker per language; speak with `QUEUE_FLUSH`.
4. Settings: voice per language, speech rate, mic language (or "follow phone").

### Core pattern
```kotlin
// Voice input (Compose)
val mic = rememberLauncherForActivityResult(ActivityResultContracts.StartActivityForResult()) { r ->
    r.data?.getStringArrayListExtra(RecognizerIntent.EXTRA_RESULTS)?.firstOrNull()?.let { text = it }
}
fun listen(lang: String?) = mic.launch(Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEECH).apply {
    putExtra(RecognizerIntent.EXTRA_LANGUAGE_MODEL, RecognizerIntent.LANGUAGE_MODEL_FREE_FORM)
    putExtra(RecognizerIntent.EXTRA_PROMPT, "Say your message")
    lang?.let { putExtra(RecognizerIntent.EXTRA_LANGUAGE, it) } // e.g. "he-IL"
})

// Read aloud
class Speech(private val ctx: Context) {
    private var tts: TextToSpeech? = null
    private var ready = CompletableDeferred<Boolean>()

    private suspend fun engine(): TextToSpeech? {
        if (tts == null) tts = TextToSpeech(ctx.applicationContext) { ready.complete(it == TextToSpeech.SUCCESS) }
        return if (withTimeoutOrNull(8_000) { ready.await() } == true) tts else null
    }

    suspend fun voices(hebrew: Boolean): List<Voice> = engine()?.voices.orEmpty()
        .filter { v -> v.locale.language in (if (hebrew) setOf("he", "iw") else setOf("en")) }
        .filterNot { TextToSpeech.Engine.KEY_FEATURE_NOT_INSTALLED in it.features }
        .sortedWith(compareBy<Voice>({ it.isNetworkConnectionRequired }, { -it.quality }, { it.locale.toLanguageTag() }, { it.name }))

    suspend fun speak(text: String, heVoice: String?, enVoice: String?, rate: Float = 1f) {
        val t = engine() ?: return
        val hebrew = text.any { it in '֐'..'׿' }
        val saved = (if (hebrew) heVoice else enVoice)?.let { n -> t.voices?.firstOrNull { it.name == n } }
        if (saved != null) t.voice = saved else t.language = if (hebrew) Locale("he", "IL") else Locale.US
        t.setSpeechRate(rate)
        t.speak(text, TextToSpeech.QUEUE_FLUSH, null, "reply")
    }

    fun shutdown() { tts?.shutdown(); tts = null; ready = CompletableDeferred() }
}
```

### Env vars
None.

### Gotchas
- `RecognizerIntent` needs no `RECORD_AUDIO` permission: the recognizer app records. Use `SpeechRecognizer` only if you need in-app UI, and then you do need the permission.
- Hebrew's legacy language code is `iw`; match both `he` and `iw` when filtering voices.
- Skip voices flagged `notInstalled`; selecting one silently falls back to another voice. Sort offline voices first so speech works without a network.
- `TextToSpeech` init is asynchronous; speaking before `onInit` is dropped. Await it, with a timeout for phones with no engine.
- Voice names aren't human-friendly (`he-il-x-heb-local`); show "country · voice N · offline/online" instead.
- Shut the engine down in `onDestroy` (or the ViewModel's `onCleared`) to avoid a leaked service connection.

### Playbook confidence: medium
Extracted from one real implementation; not yet cross-checked against a second adopter.

## Adoption
Used in **1** repo in this marketplace (native Android, Compose).
