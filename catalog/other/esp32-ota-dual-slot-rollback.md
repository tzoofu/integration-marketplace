# ESP32 over-the-air firmware update with automatic rollback (app-driven, chunked HTTP)

- **category**: other
- **provider**: Espressif ESP-IDF (`esp_ota_ops`, app rollback), a phone/desktop client as the update source
- **reusable**: yes — a three-endpoint protocol (status, chunk, commit) plus a "settle" rule; works for any ESP32 device updated from a companion app instead of a cloud server.
- **docs**: https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-reference/system/ota.html#app-rollback

The companion app ships the firmware image in its assets, uploads it in base64 chunks to the inactive OTA slot over the LAN, the device verifies a SHA-256 and reboots into it, and the new image stays "pending verify" until it proves itself (enough uptime plus one successful authenticated request). If it crashes or never settles, the bootloader returns to the previous slot and the device reports `rolled_back`.

## Playbook

### Prerequisites
- ESP-IDF 5.x, `CONFIG_BOOTLOADER_APP_ROLLBACK_ENABLE=y`.
- A partition table with `otadata`, `ota_0`, `ota_1` (and data partitions such as LittleFS/NVS that OTA never touches).
- A companion client that can reach the device over HTTP.

### Setup steps
1. Partition table, e.g. 8 MB flash: `nvs`, `otadata`, `phy_init`, `ota_0` 3 MB, `ota_1` 3 MB, `storage` (LittleFS) for the rest.
2. Device endpoints:
   - `GET /ota/files` → `{chunk, running_sha, slot, next_slot, pending}`.
   - `POST /ota` `{b64, offset, first}` → write a chunk; `first` calls `esp_ota_begin` on `esp_ota_get_next_update_partition`; reply `{size}`, `dup:true` for an already-written offset, an error with the current size for a gap.
   - `POST /ota/commit` `{sha, version}` → compare the running SHA-256, `esp_ota_end`, `esp_ota_set_boot_partition`, persist `{state:"pending", from, to}`, reply, *then* reboot.
   - `POST /ota/abort` → `esp_ota_abort`.
3. At boot: if `esp_ota_get_state_partition(running)` is `PENDING_VERIFY`, start the settle clock; if `esp_ota_get_last_invalid_partition()` names the slot we tried, record `rolled_back`.
4. Settle rule in the main loop: uptime ≥ 30 s **and** ≥ 1 successful authenticated request (or uptime ≥ 120 s as a fallback) → `esp_ota_mark_app_valid_cancel_rollback()`, state `ok`.
5. Build pipeline: copy the image and a `bundle.json` (version, sha256, release notes, flash offsets) into the client's assets; refuse to bundle when the image header version doesn't match the source version constant (stale build).
6. Client: abort → chunks with retry/backoff → commit → poll `/info` until the new version (or the old one = rolled back) → poll `/ota/files` until `pending:false` → done.

### Core pattern
**Device (C++)**
```cpp
esp_ota_handle_t h; const esp_partition_t* target; mbedtls_sha256_context sha; size_t written;

Json ota_chunk(const Json& b) {
  size_t off = b["offset"]; std::string data = b64decode(b["b64"]);
  if (b["first"]) {
    target = esp_ota_get_next_update_partition(nullptr);
    ESP_ERROR_CHECK(esp_ota_begin(target, OTA_WITH_SEQUENTIAL_WRITES, &h));
    mbedtls_sha256_init(&sha); mbedtls_sha256_starts(&sha, 0); written = 0;
  }
  if (off + data.size() <= written) return {{"ok", true}, {"dup", true}, {"size", written}};
  if (off != written) return {{"error", "bad offset"}, {"size", written}};
  esp_ota_write(h, data.data(), data.size());
  mbedtls_sha256_update(&sha, (const uint8_t*)data.data(), data.size());
  written += data.size();
  return {{"ok", true}, {"size", written}};
}

Json ota_commit(const Json& b) {
  if (hex(sha_finish(sha)) != b["sha"].str()) { esp_ota_abort(h); return {{"error", "sha mismatch"}}; }
  if (esp_ota_end(h) != ESP_OK || esp_ota_set_boot_partition(target) != ESP_OK) return {{"error", "ota end"}};
  save_state({{"state", "pending"}, {"from", running_label()}, {"to", target->label}});
  schedule_reboot_after_reply(1000);
  return {{"ok", true}};
}

void net_tick() { // main loop
  if (pending && ((uptime_s() > 30 && authed_ok > 0) || uptime_s() > 120)) {
    esp_ota_mark_app_valid_cancel_rollback(); pending = false; save_state({{"state", "ok"}});
  }
}
```

**Client (Kotlin) — sequence**
```kotlin
suspend fun runOta(img: ByteArray, sha: String, version: String) {
    val info = call("GET", "/ota/files"); val chunk = info.getInt("chunk")
    runCatching { call("POST", "/ota/abort") }
    var off = 0
    while (off < img.size) {
        val part = img.copyOfRange(off, minOf(off + chunk, img.size))
        retry(times = 4, backoffMs = 500) {
            call("POST", "/ota", JSONObject().put("b64", Base64.encodeToString(part, NO_WRAP)).put("offset", off).put("first", off == 0))
        }
        off += part.size; progress(off.toFloat() / img.size)
    }
    call("POST", "/ota/commit", JSONObject().put("sha", sha).put("version", version))
    val now = waitForVersion(target = version, oldVersion = current, timeoutMs = 100_000) // old version after ~12 s = rolled back
    if (now != version) throw RolledBack()
    poll(every = 3_000, timeoutMs = 150_000) { !call("GET", "/ota/files").getBoolean("pending") }
}
```

### Env vars
None.

### Gotchas
- **Reply before rebooting.** Schedule the restart ~1 s after the commit response, or the client sees a dropped connection and can't tell success from failure.
- The settle rule should require proof that the new image can do its real job (an authenticated request through the network stack), not just "it booted". Uptime alone marks a broken-network image as valid.
- Test rollback on purpose: build an image that aborts at boot (a compile-time flag), push it, confirm `rolled_back`. Then **erase that slot** (`esptool erase_region <slot offset> <slot size>`): if the good slot ever becomes unbootable, the bootloader falls back to the crash image and the device boot-loops.
- Keep user data (secrets, settings) in a separate data partition; OTA and USB app reflashes don't touch it.
- Make chunk writes idempotent by offset so a retried chunk after a lost reply doesn't corrupt the image.
- Don't run OTA over slow/fragile links (BLE): reject the endpoints there and tell the client to use Wi-Fi.
- One version source of truth: put it in the build (`PROJECT_VER`) and have the bundler compare it with the image's `esp_app_desc_t` (at offset 0x30 of the app image) so a stale binary can't ship with new notes.

### Playbook confidence: medium
Extracted from one real implementation, rollback verified on hardware; not yet cross-checked against a second adopter.

## Adoption
Used in **1** repo in this marketplace (client: native Android app with the image bundled in assets).
