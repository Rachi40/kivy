ColorPicker: read hsv as HSV, and keep colors that are set before the first frame

**Before:** two ways to set the color from code don't work:

- `picker.hsv = (0, 1, 1)` should select red, but selects cyan. The three numbers are stored as red, green and blue.
- `picker = ColorPicker()` followed directly by `picker.hex_color = '#ff0000'` has no effect, and the picker stays white. The same goes for `hsv`. It only works after a frame has been drawn.

**After:** both work, and the color stays exactly as it was set.

For the second one: while the picker is built, its input fields schedule an update for the next frame, and until then the setters returned early. They no longer do. A new color now cancels that update, because it would write back the value of a single field.

The new tests fail without the change. I also set random colors before and after the first frame, and typed into all the input fields: typing works as before.

Assisted by Claude Code
