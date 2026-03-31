# KeySwitch — Additional Changes

## New: `de-ru` layout (German QWERTZ ↔ Russian ЙЦУКЕН)

The original extension only had `ru-en`, `ua-en`, and `de-qwertz` layouts.
A new `de-ru` layout was added for users who switch between German and Russian keyboards.

**Key differences from `ru-en`:**
- `z` and `y` are swapped (QWERTZ vs QWERTY)
- German umlauts are mapped to their positional Russian equivalents:
  - `ä` / `Ä` → `э` / `Э` (same key position: `'`)
  - `ö` / `Ö` → `ж` / `Ж` (same key position: `;`)
  - `ü` / `Ü` → `х` / `Х` (same key position: `[`)
  - `ß` → `?` (same key position: `-`)
- Reverse direction (ru → de) is auto-generated, so `э→ä`, `ж→ö` etc. also work.

**`de-ru` is set as the default layout.**

---

## New: `switchClipboard` command

**Problem:** The original `keyswitch.switch` command only worked inside the VSCode text editor.
It did not work in chat inputs, quick input boxes, or any other non-editor fields.

**Solution:** A second command `keyswitch.switchClipboard` was added.
It reads text from the clipboard, transforms it, and writes the result back.

**Workflow:**
1. Select wrong text in any input → `Ctrl+C`
2. Press `Ctrl+Pause` — clipboard content is transformed
3. Select the wrong text again → `Ctrl+V`

**Keybinding:** `Ctrl+Pause`
