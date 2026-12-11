# BLE GATT JSON request/response transport (ESP32 NimBLE ↔ Android)

- **category**: other
- **provider**: Bluetooth LE GATT (ESP-IDF NimBLE on the device, Android `BluetoothGatt` on the phone)
- **reusable**: yes — two characteristics and a 2-byte frame header carry the same JSON API the device serves over HTTP, so any ESP32 gadget can get a phone control channel without Wi-Fi.
- **docs**: https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-reference/bluetooth/nimble/index.html · https://developer.android.com/develop/connectivity/bluetooth/ble/transfer-ble-data

The device exposes one GATT service: the phone writes a JSON request (`{"m","p","b","tok"}`) to an RX characteristic in frames, and the device answers on a TX characteristic by notification, also in frames. The device routes the request into the same handler its HTTP server uses, so BLE is just another transport. Reach for it for setup, offline control, or when the phone and device aren't on the same Wi-Fi.

## Playbook

### Prerequisites
- Device: ESP-IDF 5.x with NimBLE enabled (`CONFIG_BT_NIMBLE_ENABLED`), a request handler shared with the other transports.
- Phone: Android with BLE; permissions `BLUETOOTH_SCAN` (with `neverForLocation`) + `BLUETOOTH_CONNECT` on 12+, `ACCESS_FINE_LOCATION` on ≤ 11.

### Setup steps
1. Generate one random 128-bit base UUID; use `…0001` for the service, `…0002` for RX (write + write-no-response), `…0003` for TX (read + notify).
2. Device: advertise the service UUID, put the device name in the scan response, ~200 ms interval; restart advertising on disconnect.
3. Frame format both ways: `[seq u8][flags u8][payload…]`, flags bit 0 = "more frames follow". `seq` identifies the request; the reply reuses it.
4. Device: reassemble RX writes per `seq`, cap the message size (e.g. 4 KB), push complete messages onto a FreeRTOS queue; a worker task runs the handler and notifies the split reply.
5. Phone: scan with a `ScanFilter` on the service UUID, `connectGatt(..., TRANSPORT_LE)`, `requestMtu(247)`, discover services, enable notifications (write `0x2902` CCCD), then serialise requests behind a mutex with a timeout.
6. Reject large or bulk endpoints over BLE with a clear error ("use Wi-Fi") and have the client fall back.

### Core pattern
**Device (C++) — reassembly**
```cpp
struct Message { uint8_t seq; bool overflow; std::string body; };

class BleAssembler {
  std::string buf_; int cur_ = -1;
 public:
  std::optional<Message> feed(const uint8_t* v, size_t n) {
    if (n < 2) return std::nullopt;
    uint8_t seq = v[0]; bool more = v[1] & 1;
    if (cur_ != seq) buf_.clear();                      // a new request drops a half-received one
    buf_.append((const char*)v + 2, n - 2);
    if (buf_.size() > MAX_MSG) { reset(); return Message{seq, true, ""}; }
    if (more) { cur_ = seq; return std::nullopt; }
    Message m{seq, false, std::move(buf_)}; reset(); return m;
  }
  void reset() { buf_.clear(); cur_ = -1; }
};

// reply: split at max(20, mtu - 5) payload bytes, notify each frame,
// retry ble_gatts_notify_custom on ENOMEM (~20 × 20 ms), small delay between frames
std::vector<std::string> ble_split(uint8_t seq, const std::string& body, size_t room) {
  std::vector<std::string> out; size_t i = 0;
  do { size_t n = std::min(room, body.size() - i);
       std::string f; f += (char)seq; f += (char)(i + n < body.size() ? 1 : 0); f.append(body, i, n);
       out.push_back(std::move(f)); i += n; } while (i < body.size());
  return out;
}
```

**Phone (Kotlin) — framing and one request**
```kotlin
suspend fun call(method: String, path: String, body: JSONObject?, token: String?): JSONObject = lock.withLock {
    val s = (seq++ and 0xFF)
    val data = JSONObject().put("m", method).put("p", path).put("b", body ?: JSONObject()).apply { token?.let { put("tok", it) } }
        .toString().toByteArray()
    val room = maxOf(20, mtu - 3) - 2
    reply = CompletableDeferred(); want = s; acc.reset()
    var i = 0
    do {
        val n = minOf(room, data.size - i)
        val frame = byteArrayOf(s.toByte(), if (i + n < data.size) 1 else 0) + data.copyOfRange(i, i + n)
        writeWithRetry(rx, frame) // write-with-response; retry on busy, one outstanding GATT op at a time
        i += n
    } while (i < data.size)
    JSONObject(withTimeout(8_000) { reply.await() })
}

// onCharacteristicChanged: ignore frames whose seq != want; append payload; complete on flags & 1 == 0
```

### Env vars
None. Pick the UUIDs once and hard-code them on both sides.

### Gotchas
- **One GATT operation at a time on Android.** Await each write/descriptor callback (a `CompletableDeferred` per step) before the next, or writes fail with "busy".
- Android 13 changed the `writeCharacteristic`/`writeDescriptor`/`onCharacteristicChanged` signatures; handle both the new and the deprecated overloads for minSdk < 33.
- Make both sides work at the default MTU 23 (payload 18 after the header); the MTU request can be refused.
- The NimBLE GATT write buffer on the device bounds a single frame (≈ 512 bytes); never send frames larger than `mtu - 3`.
- `BLUETOOTH_SCAN` without `usesPermissionFlags="neverForLocation"` makes scans on Android 12+ silently return nothing unless location is granted.
- BLE characteristics without encryption flags are readable by any nearby central. If a token travels in the JSON, either require bonding/encrypted characteristics (`BLE_GATT_CHR_F_WRITE_ENC`, NimBLE security manager) or accept that it's only as private as the radio range.
- Keep an unauthenticated identity endpoint (e.g. `GET /info` with MAC and name) so the phone can confirm it found the right device before sending a token.
- Run the handler on a worker task, not in the NimBLE host callback; heavy work there stalls the BLE stack.

### Playbook confidence: medium
Extracted from one real implementation (device and phone sides); not yet cross-checked against a second adopter.

## Adoption
Used in **1** repo in this marketplace. Pairs with [other/usb-serial-json-transport](usb-serial-json-transport.md) and HTTP as alternative transports for one JSON API.
