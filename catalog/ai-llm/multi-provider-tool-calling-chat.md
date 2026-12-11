# Multi-provider LLM chat with tool calling (Claude, OpenAI, Gemini, OpenAI-compatible local)

- **category**: ai-llm
- **provider**: Anthropic (Messages API), OpenAI (Chat Completions), Google (Gemini `generateContent`), any OpenAI-compatible server (Ollama, LiteRT-LM `serve`, llama.cpp)
- **reusable**: yes — one small `Chat` interface with one class per wire format and a provider-independent tool loop; no SDKs, just HTTP + JSON, so it ports to any Kotlin/Java/TS client.
- **docs**: https://docs.anthropic.com/en/docs/build-with-claude/tool-use · https://platform.openai.com/docs/guides/function-calling · https://ai.google.dev/gemini-api/docs/function-calling

A bring-your-own-key "Ask AI" feature where the user picks a provider, pastes a key, and the model can call app-defined tools (read device state, change a setting, show something) in a short loop until it answers in plain text. Every provider keeps its own native message history; the app sees only `Turn(text, calls)` and hands back one string per call. Reach for it when users should choose their own model (cloud or a local server on the LAN) and you don't want three SDKs in the build.

## Playbook

### Prerequisites
- An HTTP client (`HttpURLConnection` is enough on Android) and a JSON library (`org.json`).
- Keys stored encrypted on the device (see [other/secrets-at-rest-aes-gcm](../other/secrets-at-rest-aes-gcm.md), Android Keystore variant).
- For a local server: cleartext HTTP allowed to the LAN/loopback (network security config) and, on Android 17+ (API 37), the `ACCESS_LOCAL_NETWORK` runtime permission.

### Setup steps
1. Define the tools once, provider-neutral: `Tool(name, description, params: JSON Schema object)`.
2. Implement `Chat` per wire format (Claude, OpenAI-compatible, Gemini). Each holds its own `messages` array in that provider's shape.
3. Write one `converse(chat, runTool)` loop with a round cap (5 is plenty for small tool sets).
4. Execute tools in the app (`when (call.name)`), clamp every argument, and return a short string. Turn exceptions into `"error: …"` so the model can recover.
5. Run network on `Dispatchers.IO` and tool bodies on the main thread if they touch UI state.
6. Settings screen: provider picker, key field (stored in the encrypted secrets store, shown as a hint), model id with a per-provider default, base URL for the local provider.

### Core pattern
```kotlin
class Tool(val name: String, val description: String, val params: JSONObject)
class ToolCall(val id: String, val name: String, val args: JSONObject)
class Turn(val text: String, val calls: List<ToolCall>)

interface Chat {
    suspend fun next(): Turn
    fun results(calls: List<ToolCall>, out: List<String>)
    fun close() {}
}

const val MAX_ROUNDS = 5

suspend fun converse(chat: Chat, run: suspend (ToolCall) -> String): String {
    var last = ""
    try {
        repeat(MAX_ROUNDS) {
            val t = chat.next()
            if (t.text.isNotBlank()) last = t.text.trim()
            if (t.calls.isEmpty()) return last.ifEmpty { "…" }
            chat.results(t.calls, t.calls.map { c ->
                try { run(c) } catch (e: CancellationException) { throw e } catch (e: Exception) { "error: ${e.message}" }
            })
        }
        return last.ifEmpty { "…" }
    } finally { chat.close() }
}

fun post(url: String, body: JSONObject, headers: Map<String, String>): JSONObject {
    val c = URL(url).openConnection() as HttpURLConnection
    c.requestMethod = "POST"; c.connectTimeout = 15_000; c.readTimeout = 90_000; c.doOutput = true
    c.setRequestProperty("content-type", "application/json")
    headers.forEach { (k, v) -> c.setRequestProperty(k, v) }
    val bytes = body.toString().toByteArray(); c.setFixedLengthStreamingMode(bytes.size)
    c.outputStream.use { it.write(bytes) }
    val ok = c.responseCode in 200..299
    val text = (if (ok) c.inputStream else c.errorStream)?.bufferedReader()?.readText().orEmpty()
    if (!ok) throw HttpError(c.responseCode,
        runCatching { JSONObject(text).getJSONObject("error").getString("message") }.getOrDefault("HTTP ${c.responseCode}"))
    return JSONObject(text)
}
```

**Claude (Messages API)**
```kotlin
class ClaudeChat(val key: String, val model: String, val system: String, val tools: List<Tool>, user: String) : Chat {
    private val messages = JSONArray().put(JSONObject().put("role", "user").put("content", user))
    override suspend fun next(): Turn {
        val body = JSONObject().put("model", model).put("max_tokens", 400).put("system", system).put("messages", messages)
            .put("tools", JSONArray(tools.map { JSONObject().put("name", it.name).put("description", it.description).put("input_schema", it.params) }))
        val j = post("https://api.anthropic.com/v1/messages", body, mapOf("x-api-key" to key, "anthropic-version" to "2023-06-01"))
        val content = j.getJSONArray("content")
        messages.put(JSONObject().put("role", "assistant").put("content", content)) // keep the whole array, tool_use blocks included
        val text = StringBuilder(); val calls = mutableListOf<ToolCall>()
        for (i in 0 until content.length()) { val b = content.getJSONObject(i)
            when (b.getString("type")) {
                "text" -> text.append(b.getString("text"))
                "tool_use" -> calls += ToolCall(b.getString("id"), b.getString("name"), b.optJSONObject("input") ?: JSONObject())
            } }
        return Turn(text.toString(), calls)
    }
    override fun results(calls: List<ToolCall>, out: List<String>) {
        messages.put(JSONObject().put("role", "user").put("content", JSONArray(calls.zip(out).map { (c, r) ->
            JSONObject().put("type", "tool_result").put("tool_use_id", c.id).put("content", r) })))
    }
}
```

**OpenAI and OpenAI-compatible (`{base}/chat/completions`)**
```kotlin
// tools: {type:"function", function:{name, description, parameters}}
// reply: choices[0].message; tool_calls[].function.arguments is a JSON *string* → JSONObject(it)
// append the assistant message as-is, then one {role:"tool", tool_call_id, content} per result
// headers: Authorization: Bearer <key> — omit the header entirely when the key is empty (local servers)
```

**Gemini (`v1beta/models/{model}:generateContent`)**
```kotlin
// header x-goog-api-key (keep the key out of the URL so it never lands in logs)
// body: systemInstruction{parts:[{text}]}, contents[], tools:[{functionDeclarations:[{name, description, parameters?}]}]
// reply: candidates[0].content.parts[] → text | functionCall{name, args}; skip parts with thought=true
// append the model content (default role "model" if missing), then a user content of
//   parts:[{functionResponse:{name, response:{result: "<string>"}}}]
// surface promptFeedback.blockReason when there are no candidates
```

**Tool side**
```kotlin
suspend fun runTool(c: ToolCall): String = when (c.name) {
    "set_brightness" -> { val v = c.args.optInt("value", 50).coerceIn(0, 100); device.setBrightness(v); "ok, brightness $v" }
    "show_text" -> { val t = c.args.optString("text").take(200); device.show(t); "shown" }
    "get_status" -> device.status().toString().take(1500)
    else -> "error: unknown tool ${c.name}"
}
```

### Env vars
None. Keys are entered by the user and stored in the encrypted on-device secrets store, one entry per provider.

### Gotchas
- **Many local OpenAI-compatible servers reject `tools`** (HTTP 400–422). Retry once without tools and with a tool-free system prompt instead of failing the chat.
- OpenAI `arguments` is a JSON string, Claude `input` and Gemini `args` are objects. Normalise into one `JSONObject` in each `Chat`.
- Claude needs the full assistant `content` array (including `tool_use` blocks) in history before the `tool_result` message, or the next call is rejected.
- Gemini tools with no parameters must omit `parameters`. An empty object schema is rejected.
- Clamp and validate every tool argument; treat model output like user input. Keep the tool set small and side effects reversible. Cap rounds so a confused model can't loop.
- Tool results go to a third-party provider: truncate them and leave out anything you wouldn't send there (tokens, addresses, other users' data).
- A local server URL is user-supplied and often plain HTTP. Warn the user before sending a key to a non-HTTPS host, or send none (most local servers need no key).
- Keep the system prompt tight when the output goes to a tiny screen or TTS ("≤ 20 words, plain text, the user's language").
- Rethrow `CancellationException` from the tool wrapper, or cancelling the chat turns into an "error:" round trip.

### Playbook confidence: medium
Extracted from one real implementation; not yet cross-checked against a second adopter.

## Adoption
Used in **1** repo in this marketplace (native Android, `HttpURLConnection` + `org.json`, no provider SDKs). An on-device engine plugs into the same `Chat` interface: see [ai-llm/litert-lm-on-device](litert-lm-on-device.md).
