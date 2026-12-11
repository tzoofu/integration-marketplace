# Flashing an ESP32-S3 from an Android phone over USB (ROM bootloader protocol)

- **category**: other
- **provider**: Espressif ROM serial bootloader protocol (the one esptool speaks); Android USB host API
- **reusable**: partial — the protocol code is generic for ESP32-S3 over USB-Serial-JTAG; other chips need their own magic values and flash parameters.
- **docs**: https://docs.espressif.com/projects/esptool/en/latest/esp32s3/advanced-topics/serial-protocol.html

Lets the companion app install or recover the device's firmware with no computer: the phone talks to the chip's ROM loader over USB, writes the bootloader, partition table, OTA data and app image with compressed writes, and checks each region's MD5. The desktop equivalent is `esptool` (a Mac variant below adds a one-time full backup and settings migration).

## Playbook

### Prerequisites
- Device with native USB (ESP32-S3 USB-Serial-JTAG, VID `0x303A`).
- Android USB host (see [usb-serial-json-transport](usb-serial-json-transport.md) for open/permission).
- The firmware parts and offsets from the build (`build/flash_args`), bundled in the app's assets.

### Setup steps
1. Enter the ROM loader: either the esptool USB-JTAG reset sequence on DTR/RTS, or an app-level `/bootloader` command (over USB only) that sets force-download and resets.
2. Re-open the port after re-enumeration (and re-request USB permission).
3. `SYNC` until the ROM answers, read the chip magic register to confirm the chip.
4. `SPI_ATTACH`, `SPI_SET_PARAMS` (flash size).
5. For each part: deflate (level 9), `FLASH_DEFL_BEGIN`, 1 KB `FLASH_DEFL_DATA` blocks, then `SPI_FLASH_MD5` over the region and compare.
6. `FLASH_DEFL_END` (no reboot), then reset into the app; re-provision settings saved before flashing.

### Core pattern
```kotlin
const val SYNC = 0x08; const val WRITE_REG = 0x09; const val READ_REG = 0x0A
const val SPI_SET_PARAMS = 0x0B; const val SPI_ATTACH = 0x0D
const val FLASH_DEFL_BEGIN = 0x10; const val FLASH_DEFL_DATA = 0x11; const val FLASH_DEFL_END = 0x12
const val SPI_FLASH_MD5 = 0x13; const val BLOCK = 0x400

fun slip(p: ByteArray) = ByteArrayOutputStream().apply {
    write(0xC0)
    for (b in p) when (b.toInt() and 0xFF) { 0xC0 -> { write(0xDB); write(0xDC) }; 0xDB -> { write(0xDB); write(0xDD) }; else -> write(b.toInt()) }
    write(0xC0)
}.toByteArray()

fun checksum(d: ByteArray) = d.fold(0xEF) { a, b -> a xor (b.toInt() and 0xFF) }

fun words(vararg w: Int) = ByteBuffer.allocate(w.size * 4).order(ByteOrder.LITTLE_ENDIAN).apply { w.forEach(::putInt) }.array()

fun command(op: Int, data: ByteArray, chk: Int = 0) =
    slip(byteArrayOf(0, op.toByte()) + ByteBuffer.allocate(6).order(ByteOrder.LITTLE_ENDIAN).putShort(data.size.toShort()).putInt(chk).array() + data)

suspend fun sync() = repeat(10) {
    send(SYNC, byteArrayOf(0x07, 0x07, 0x12, 0x20) + ByteArray(32) { 0x55 }, timeout = 200)?.let { drain(); return }
}

suspend fun writePart(raw: ByteArray, offset: Int) {
    val z = Deflater(9).run { setInput(raw); finish(); ByteArrayOutputStream().also { o -> val b = ByteArray(8192); while (!finished()) o.write(b, 0, deflate(b)) }.toByteArray() }
    val blocks = (z.size + BLOCK - 1) / BLOCK
    send(FLASH_DEFL_BEGIN, words((raw.size + BLOCK - 1) / BLOCK * BLOCK, blocks, BLOCK, offset, 0)) // ESP32-S3: 5th word = encrypted (0)
    for (seq in 0 until blocks) {
        val block = z.copyOfRange(seq * BLOCK, minOf(z.size, (seq + 1) * BLOCK))
        send(FLASH_DEFL_DATA, words(block.size, seq, 0, 0) + block, chk = checksum(block), timeout = 10_000)
    }
    val md5 = send(SPI_FLASH_MD5, words(offset, raw.size, 0, 0), timeout = 30_000)
    check(md5.hex() == MessageDigest.getInstance("MD5").digest(raw).hex()) { "MD5 mismatch at 0x${offset.toString(16)}" }
}
```

**Mac variant (esptool + safety net)**
```python
# 1) once per device: full flash backup, refuse to continue if it fails
subprocess.run([py, "-m", "esptool", "--chip", "esp32s3", "read_flash", "0", "ALL", backup_path], check=True)
# 2) save settings from the old firmware over serial, 3) write_flash with build/flash_args, 4) re-provision over the USB JSON transport
# --restore <backup.bin>: write_flash 0x0 <backup.bin>
```

### Env vars
None.

### Gotchas
- **The final reset from Android may not boot the new app.** RTS pulses and clearing force-download had no visible effect from a phone in practice; ask the user to press the reset/power button once and say so in the UI.
- Clear the force-download bit before resetting (on ESP32-S3: `RTC_CNTL_OPTION1` `0x6000812C`, bit 0); it survives resets and sends the chip straight back to the ROM loader.
- **Never use an RTC watchdog reset** to reboot from the loader: its configuration survives resets, it keeps firing inside the ROM loader and cuts the next install short.
- Write all four parts (bootloader `0x0`, partition table `0x8000`, OTA data `0xE000`, app `0x10000`/`0x20000`) the first time; later OTA updates touch only an app slot. Take offsets from `flash_args`, and have the bundler refuse if they changed.
- `DEFL_BEGIN` takes the *uncompressed* size rounded up to the erase block, and the *compressed* block count.
- Re-enumeration after entering the loader changes the USB device: reopen it and expect a new permission prompt.
- Keep a full backup before the first flash of a device that came with vendor firmware; it's the only way back.

### Playbook confidence: medium
Extracted from one real implementation (phone flasher plus esptool-based desktop tool); the Android final-reset issue is unresolved.

## Adoption
Used in **1** repo in this marketplace.
