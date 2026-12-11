# On-device LLM on Android with LiteRT-LM (Gemma `.litertlm`)

- **category**: ai-llm
- **provider**: Google AI Edge (LiteRT-LM, `com.google.ai.edge.litertlm:litertlm-android`)
- **reusable**: yes — one engine singleton plus a model "move in" flow; any Android app can offer an offline, keyless model this way.
- **docs**: https://github.com/google-ai-edge/LiteRT-LM · https://ai.google.dev/edge/litert/genai/overview

Runs a Gemma model file (`.litertlm`, the same files Google AI Edge Gallery uses) on the phone, GPU first with CPU fallback, with tool calling handled by the app's own loop so it behaves like the cloud providers in [multi-provider-tool-calling-chat](multi-provider-tool-calling-chat.md). Reach for it for an offline, no-key option, or for private prompts.

## Playbook

### Prerequisites
- A 64-bit ARM phone with roughly 4+ GB free RAM for a ~4B model.
- A `.litertlm` model file (e.g. Gemma E2B/E4B) that the user downloads themselves (licence click-through on the hosting site).

### Setup steps
1. Dependency: `implementation("com.google.ai.edge.litertlm:litertlm-android:<version>")`.
2. Limit ABIs: `android { defaultConfig { ndk { abiFilters += "arm64-v8a" } } }`. The native code is ~22–26 MB per ABI; release with `isMinifyEnabled = true` + `isShrinkResources = true` (final APK ~29 MB).
3. Manifest, inside `<application>`, so the GPU backend can reach OpenCL:
   ```xml
   <uses-native-library android:name="libOpenCL.so" android:required="false"/>
   <uses-native-library android:name="libvndksupport.so" android:required="false"/>
   ```
4. Keep models in `getExternalFilesDir("models")` (`Android/data/<pkg>/files/models`). Offer a "Move a file in" picker that copies the chosen file there.
5. Wrap the engine in a singleton with a `Mutex`, lazy load, and an idle close.
6. Implement the app's `Chat` interface on top of a `Conversation` with `automaticToolCalling = false`.

### Core pattern
```kotlin
@OptIn(ExperimentalApi::class)
object OnDevice {
    private val lock = Mutex()
    private var engine: Engine? = null
    private var path: String? = null
    private var closer: Job? = null

    fun dir(ctx: Context) = File(ctx.getExternalFilesDir(null), "models").apply { mkdirs() }

    suspend fun engine(ctx: Context, model: File): Engine = lock.withLock {
        engine?.takeIf { path == model.path }?.let { return it }
        engine?.close(); engine = null
        val e = runCatching { open(ctx, model, Backend.GPU) }.getOrElse { open(ctx, model, Backend.CPU) }
        engine = e; path = model.path; e
    }

    private fun open(ctx: Context, model: File, backend: Backend) =
        Engine(EngineConfig(model.path, backend, cacheDir = ctx.cacheDir.path)).also { it.initialize() } // ~10 s

    fun touch(scope: CoroutineScope) { // call after each use; frees ~4 GB when idle
        closer?.cancel()
        closer = scope.launch { delay(5 * 60_000); lock.withLock { engine?.close(); engine = null; path = null } }
    }
}

class PhoneChat(engine: Engine, system: String, tools: List<Tool>, private val user: String) : Chat {
    private val conv = engine.createConversation(ConversationConfig(
        systemInstruction = Contents.of(system),
        tools = tools.map { t -> tool(object : OpenApiTool {
            override fun getToolDescriptionJsonString() =
                JSONObject().put("name", t.name).put("description", t.description).put("parameters", t.params).toString()
            override fun execute(paramsJsonString: String) = error("the app runs tools itself")
        }) },
        automaticToolCalling = false,
        maxOutputToken = 400,
    ))
    private var pending: Message? = Message.user(user)

    override suspend fun next(): Turn {
        val m = conv.sendMessage(pending!!)
        return Turn(m.text.orEmpty(), m.toolCalls.map { ToolCall("", it.name, JSONObject(it.arguments)) })
    }
    override fun results(calls: List<ToolCall>, out: List<String>) {
        pending = Message.tool(Contents.of(calls.zip(out).map { (c, r) -> Content.ToolResponse(c.name, r) }))
    }
    override fun close() = conv.close()
}
```

**Move a model in (copy, then delete the original)**
```kotlin
suspend fun importModel(ctx: Context, uri: Uri, name: String, progress: (Float) -> Unit) = withContext(Dispatchers.IO) {
    val size = ctx.contentResolver.openFileDescriptor(uri, "r")!!.use { it.statSize }
    val dir = OnDevice.dir(ctx)
    require(dir.usableSpace > size + 500L * 1024 * 1024) { "Not enough free space" }
    val part = File(dir, ".$name.part"); val dest = File(dir, name)
    try {
        ctx.contentResolver.openInputStream(uri)!!.use { inp -> part.outputStream().use { out ->
            val buf = ByteArray(1 shl 20); var done = 0L
            while (true) { ensureActive(); val n = inp.read(buf); if (n < 0) break
                out.write(buf, 0, n); done += n; progress(done.toFloat() / size) } } }
        check(part.renameTo(dest))
        runCatching { DocumentsContract.deleteDocument(ctx.contentResolver, uri) } // best effort: makes it a move
    } finally { part.delete() }
}
```

### Env vars
None.

### Gotchas
- **The engine opens models by path only.** A SAF file descriptor passed as `/proc/self/fd/N` is resolved back to the real Downloads path and access is denied. Another app's private copy (e.g. AI Edge Gallery's) is unreadable. Copy into the app's own external files dir.
- A file pushed there with `adb push` is owned by `shell`; `chmod 664` it or the app can't read it.
- Model files are 2–4 GB: check free space first (size + margin), copy to a `.part` file, rename at the end, and clean up on cancel.
- With `automaticToolCalling = false` the `OpenApiTool.execute` callback is never used: keep it a stub and run tools in your own loop, so every provider shares one tool implementation. Tool call ids are empty; match results by name and order.
- GPU init can fail on some devices; fall back to CPU. Loading takes ~10 s, so show a "loading model" state and keep the engine warm between turns, but close it after a few idle minutes (it holds ~4 GB).
- arm64-only builds: emulators on x86_64 can't run the app. Add an x86_64 ABI only for local testing.
- The API is marked experimental (`@OptIn(ExperimentalApi::class)`) and changes between minor versions; pin the version.

### Playbook confidence: medium
Extracted from one real implementation; not yet cross-checked against a second adopter.

## Adoption
Used in **1** repo in this marketplace.
