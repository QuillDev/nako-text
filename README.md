# Nako Text

Reads font files, places letters and draws them, in [Blood](https://github.com/anomalyco/blood). It needs no window, UI kit or system library.

It handles Latin, Greek, Cyrillic, Chinese, Japanese and Korean, from TrueType and OpenType fonts and collections. It doesn't yet handle right-to-left text, combining marks, scripts such as Devanagari, or emoji: `Font.line` returns `.None` for those. Variable fonts draw at their default weight.

## Use

Requires Blood 0.0.24. Add this to `deps` in `package.blood`, then run `blood pkg lock`:

```blood
Dep { name: "nako.text", source: .Git { url: "https://github.com/QuillDev/nako-text.git", tag: "v0.1.0" }, allow_ffi: true, allow_callbacks: ["nako_text_draw", "nako_text_place"] }
```

```blood
let font = nako.text.Font.open(bytes, 0) ?? return .None
let items = font.line(bytes, "Hello") ?? return .None
let picture = font.draw(bytes, items[0].g, 16.0, 0.0, 256) ?? return .None
```

`bytes` is the whole font file, and the number after it picks a font from a collection. `line` gives glyphs with their steps and offsets in font units. `draw` gives one byte of coverage per pixel, and where the picture sits from the pen.

C code can call `nako_text_place` and `nako_text_draw`, described in `host.blood`.

## Check

```sh
blood check
blood test
```
