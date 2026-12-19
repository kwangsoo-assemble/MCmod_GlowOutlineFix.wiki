# How it works

## The problem

Vanilla draws the outline of glowing text by drawing the glyph 8 times, nudged in 8 directions (`Font.drawInBatch8xOutline`).
The nudge distance is the glyph's `getShadowOffset()`.
For bitmap glyphs it is always `1.0`, which is one vanilla font pixel.

Some fonts have pixels smaller than that.
One example is a Korean bitmap font added with height 12, where one pixel is about ⅔.
Then gaps open between the nudged copies, and the outline looks broken.

## The fix

- Only while the outline is drawn, the nudge distance is cut down to the pixel size of that glyph.
  Vanilla unihex glyphs do the same thing by returning `0.5`.
- `getShadowOffset()` itself is not touched, so chat and UI shadows do not change.
- Fonts whose pixel is one unit or larger (vanilla ascii and the like) do not change.

## Code

| File | What |
|---|---|
| `mixin/FontOutlineMixin.java` | Wraps the `getShadowOffset()` call in the per-glyph lambda inside `drawInBatch8xOutline` (1.21.8 intermediary `method_37297`) with `@WrapOperation`. |
| `mixin/BitmapGlyphMixin.java` | Attaches `GlyphPixelSize` to the package-private `BitmapProvider$Glyph` to read its pixel size (`scale`). |
| `GlyphPixelSize.java` | That interface. |

⚠ `method_37297` is the 1.21.8 name.
It will not match other versions.
The mixin uses `require = 2`, so the game fails at startup if the target is not found.
