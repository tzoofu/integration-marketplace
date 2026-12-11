# Rendering Hebrew/RTL text on the client for a font-less display (pixel spans)

- **category**: other
- **provider**: Pillow + python-bidi (desktop); Android `StaticLayout` (phone)
- **reusable**: yes — any small LCD/e-ink device without the right fonts or a bidi engine can show any script this way; the device only draws horizontal runs.
- **docs**: https://pillow.readthedocs.io/en/stable/reference/ImageDraw.html · https://python-bidi.readthedocs.io/ · https://developer.android.com/reference/android/text/StaticLayout

Microcontroller displays usually have bitmap fonts for Latin only and no bidi algorithm. Instead of sending text, the client lays it out (word wrap, right-to-left order, shaping) with a real text engine, rasterises it to a 1-bit image at the device's resolution, run-length-encodes each row into `[y, x, width]` spans, and posts the spans in chunks. The device fills rectangles.

## Playbook

### Prerequisites
- Desktop: `pillow`, `python-bidi`, a TTF that covers the script (bold reads better on small LCDs).
- Android: a bundled TTF with Hebrew glyphs (e.g. IBM Plex Sans Hebrew Bold) in `res/font`.
- Device endpoint: `POST /spans {c: 0xRRGGBB, s: [[y, x, w], …]}` that draws each span as a 1-px-tall rect, plus a clear/background step.

### Setup steps
1. Render white text on black at the exact device size (e.g. 135×240), with a small margin.
2. Threshold (≈ 110/255) to 1-bit; for each row, emit a span per run of "on" pixels.
3. Send in chunks of ~250 spans per request (keeps JSON bodies small for the device's HTTP/BLE buffers).
4. Choose direction per message: if most letters are Hebrew/Arabic, treat it as RTL.

### Core pattern
**Desktop (Python)**
```python
from PIL import Image, ImageDraw, ImageFont
from bidi.algorithm import get_display

W, H, MARGIN = 135, 240, 3

def is_rtl(t): letters = [c for c in t if c.isalpha()]; return letters and sum('֐' <= c <= 'ۿ' for c in letters) / len(letters) > 0.5

def wrap(text, font, width, draw):
    lines, cur = [], ""
    for word in text.split():
        trial = f"{cur} {word}".strip()
        if draw.textlength(trial, font=font) <= width: cur = trial
        else: lines.append(cur); cur = word
    return lines + [cur] if cur else lines

def spans(text, font_path, size=22, color=0xFFFFFF):
    img = Image.new("L", (W, H), 0); d = ImageDraw.Draw(img); font = ImageFont.truetype(font_path, size)
    rtl = is_rtl(text); y = MARGIN
    for line in wrap(text, font, W - 2 * MARGIN, d):          # wrap in logical order, then reorder each line
        shown = get_display(line) if rtl else line
        x = W - MARGIN - d.textlength(shown, font=font) if rtl else MARGIN
        d.text((x, y), shown, font=font, fill=255); y += int(size * 1.25)
    px, out = img.load(), []
    for yy in range(H):
        xx = 0
        while xx < W:
            if px[xx, yy] > 110:
                start = xx
                while xx < W and px[xx, yy] > 110: xx += 1
                out.append([yy, start, xx - start])
            else: xx += 1
    return {"c": color, "s": out}

def send(call, payload):
    for i in range(0, len(payload["s"]), 250):
        call("POST", "/spans", {"c": payload["c"], "s": payload["s"][i:i + 250]})
```

**Android (Kotlin)** — `StaticLayout` does wrapping and bidi itself
```kotlin
fun textSpans(ctx: Context, text: String, w: Int = 135, h: Int = 240, sizePx: Float = 22f): List<IntArray> {
    val paint = TextPaint(Paint.ANTI_ALIAS_FLAG).apply {
        color = Color.WHITE; textSize = sizePx; typeface = ResourcesCompat.getFont(ctx, R.font.hebrew_bold)
    }
    val layout = StaticLayout.Builder.obtain(text, 0, text.length, paint, w - 6)
        .setTextDirection(TextDirectionHeuristics.FIRSTSTRONG_LTR)
        .setAlignment(Layout.Alignment.ALIGN_NORMAL)       // "normal" = right edge for RTL paragraphs
        .setLineSpacing(0f, 1.25f).build()
    val bmp = Bitmap.createBitmap(w, h, Bitmap.Config.ARGB_8888)
    Canvas(bmp).apply { drawColor(Color.BLACK); translate(3f, 3f); layout.draw(this) }
    val row = IntArray(w); val out = mutableListOf<IntArray>()
    for (y in 0 until h) {
        bmp.getPixels(row, 0, w, 0, y, w, 1); var x = 0
        while (x < w) { if (Color.red(row[x]) > 110) { val s = x; while (x < w && Color.red(row[x]) > 110) x++; out += intArrayOf(y, s, x - s) } else x++ }
    }
    return out
}
```

### Env vars
None.

### Gotchas
- **Wrap first, reorder per line.** Running bidi on the whole paragraph and then wrapping puts words on the wrong lines. Pillow needs `get_display` per line; `StaticLayout` handles both itself.
- Anti-aliased glyph edges become ragged at a hard threshold; use a bold font and a size ≥ 18 px on a 135-px-wide screen.
- Span count grows with text density; chunk requests so the device's JSON parser and HTTP/BLE buffers stay small (and keep the device's request body limit in mind).
- Hard-coding a system font path (e.g. a macOS Arial) breaks on other machines; ship the TTF with the tool.
- Keep a "say" helper that always goes through spans when the text might contain RTL characters, and use the device's own text endpoint only for ASCII.
- Colour is per request (`0xRRGGBB`); draw the background first, then spans.

### Playbook confidence: medium
Extracted from one real implementation (desktop and Android renderers); not yet cross-checked against a second adopter.

## Adoption
Used in **1** repo in this marketplace.
