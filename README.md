# Keyboard Layout Switcher

## Who is this for

For those who somehow don't want to install Punto, Caramba on their computer — and all they need is to quietly and calmly type their "prayers" in their (probably already beloved) AI chat in VS Code.

---

Fork of [crim50n/vs-code-kb-layout-switcher](https://github.com/crim50n/vs-code-kb-layout-switcher). See the original README for full documentation.

## Changes

### `de-ru` layout — German QWERTZ ↔ Russian ЙЦУКЕН

The original extension only had `ru-en`, `ua-en`, and `de-qwertz` layouts. The new `de-ru` layout supports users who switch between German and Russian keyboards.

Key differences from `ru-en`:
- `z` and `y` are swapped (QWERTZ vs QWERTY)
- German umlauts map to their positional Russian equivalents: `ä→э`, `ö→ж`, `ü→х`, `ß→-`
- Reverse direction (`ru→de`) works automatically

`de-ru` is set as the default layout.

### `switchClipboard` command

The original `keyswitch.switch` command only works inside the VSCode text editor — not in chat inputs, quick input boxes, or other non-editor fields. This became especially relevant with the rise of AI chat panels (Copilot, Claude, etc.) built into the IDE.

`keyswitch.switchClipboard` reads text from the clipboard, transforms it, and writes the result back.

**Simple fix:** select wrong text, then `Ctrl+C` → `Ctrl+Pause` → `Ctrl+V` — keep `Ctrl` held throughout. Done.
