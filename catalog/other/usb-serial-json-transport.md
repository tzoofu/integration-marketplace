# USB serial JSON-line transport (ESP32-S3 USB-Serial-JTAG ↔ Mac / Android)

- **category**: other
- **provider**: Espressif USB-Serial-JTAG (device); pyserial (Mac); Android USB host API (phone)
- **reusable**: yes — one request per line, reply framed with STX/ETX so it coexists with boot logs on the same port; works from any host that can open a serial port.
- **docs**: https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-guides/usb-serial-jtag-console.html · https://developer.android.com/develop/connectivity/usb/host

A cable-only control channel for an ESP32-S3 device: the host writes `{"m":"POST","p":"/path","b":{…}}\n` and reads back `\x02{json}\x03`. The device feeds it into the same request handler as HTTP and BLE. Used for first provisioning (Wi-Fi + token), recovery, and scripted setup from a laptop or phone.

## Playbook

### Prerequisites
- Device using the built-in USB-Serial-JTAG (not TinyUSB CDC), ESP-IDF 5.x.
- Mac/Linux: `pyserial`. Android: `android.hardware.usb.host` feature (optional) and a USB permission flow.

### Setup steps
1. Device: `usb_serial_jtag_driver_install` with a few KB of rx/tx buffer; one task reads bytes, builds a line (ignore `\r`, cap at e.g. 32 KB), parses JSON on `\n`, runs the handler, writes `\x02` + reply + `\x03\n`.
2. Host: open the port at 115200 (the baud is ignored by USB-Serial-JTAG but keep it standard), write one line, read until a complete `\x02…\x03` block, ignore everything else (logs).
3. Android: find the bulk IN/OUT endpoints (CDC data interface if present), claim it, send CDC `SET_LINE_CODING` and `SET_CONTROL_LINE_STATE`, write in `maxPacketSize` chunks.
4. Decide the trust model: physical access usually counts as authenticated, so USB requests skip the token. Keep dangerous actions (enter bootloader, wipe) USB-only.

### Core pattern
**Device (C++)**
```cpp
static void usb_task(void*) {
  std::string line; uint8_t buf[256];
  for (;;) {
    int n = usb_serial_jtag_read_bytes(buf, sizeof buf, pdMS_TO_TICKS(100));
    for (int i = 0; i < n; i++) {
      char c = buf[i];
      if (c == '\r') continue;
      if (c != '\n') { if (line.size() < 32768) line += c; continue; }
      std::string reply = handle_json_line(line, Transport::USB); // {"m","p","b"} → same router as HTTP/BLE
      line.clear();
      std::string out = "\x02" + reply + "\x03\n";
      usb_serial_jtag_write_bytes(out.data(), out.size(), pdMS_TO_TICKS(1000));
    }
  }
}
```

**Mac (Python)**
```python
import json, time, serial, glob

def usb_call(method, path, body=None, port=None, timeout=10):
    port = port or glob.glob("/dev/cu.usbmodem*")[0]
    with serial.Serial(port, 115200, timeout=0.2) as s:
        s.reset_input_buffer()
        s.write((json.dumps({"m": method, "p": path, "b": body or {}}) + "\n").encode())
        buf, end = b"", time.time() + timeout
        while time.time() < end:
            buf += s.read(4096)
            a = buf.find(b"\x02"); b = buf.find(b"\x03", a + 1)
            if a >= 0 and b > a:
                return json.loads(buf[a + 1:b])
    raise TimeoutError(path)
```

**Android (Kotlin) — open and permission**
```kotlin
val mgr = ctx.getSystemService(UsbManager::class.java)
val dev = mgr.deviceList.values.first { it.vendorId == 0x303A } // Espressif
if (!mgr.hasPermission(dev)) {
    val flags = if (Build.VERSION.SDK_INT >= 31) PendingIntent.FLAG_MUTABLE else 0
    val pi = PendingIntent.getBroadcast(ctx, 0, Intent(ACTION_USB_PERM).setPackage(ctx.packageName), flags)
    // register a RECEIVER_NOT_EXPORTED receiver for ACTION_USB_PERM, then:
    mgr.requestPermission(dev, pi) // await EXTRA_PERMISSION_GRANTED
}
val conn = mgr.openDevice(dev)
val intf = (0 until dev.interfaceCount).map(dev::getInterface)
    .first { it.interfaceClass == UsbConstants.USB_CLASS_CDC_DATA || it.endpointCount >= 2 }
conn.claimInterface(intf, true)
conn.controlTransfer(0x21, 0x20, 0, 0, byteArrayOf(0x00, 0xC2.toByte(), 0x01, 0x00, 0, 0, 8), 7, 1000) // 115200 8N1
conn.controlTransfer(0x21, 0x22, 0x03, 0, null, 0, 1000) // DTR+RTS on
```

### Env vars
None.

### Gotchas
- **Frame the reply.** The same port prints boot logs and panics; a client that reads "the next line" picks up log noise. STX/ETX makes it unambiguous.
- Only one process can hold a serial port. Check `lsof /dev/cu.usbmodem*` before blaming the device.
- Toggling DTR/RTS on USB-Serial-JTAG can reset the chip (that's how esptool enters the bootloader). Set them once, don't pulse.
- After any reset the device re-enumerates: on Android, the old connection is dead and USB permission must be requested again.
- The USB transport usually bypasses the token; document it as "physical access = admin" and keep it off any port that could be exposed (e.g. a USB-over-network bridge).
- Cap the line length on the device; a missing newline otherwise grows the buffer until memory runs out.

### Playbook confidence: medium
Extracted from one real implementation (device, Mac and Android sides); not yet cross-checked against a second adopter.

## Adoption
Used in **1** repo in this marketplace. Same JSON API as [other/ble-gatt-json-transport](ble-gatt-json-transport.md).
