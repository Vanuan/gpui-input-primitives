---

# Open Questions

These are gaps in the current specification where the right answer is unknown, the codebase has not been fully audited, or a design decision has been identified but not resolved. Each should become an issue or PR before the relevant primitive is implemented.

---

## Cursor blinking

**Is blink reset on keypress implemented in Zed?**
The standard platform behavior is that the cursor becomes solid briefly on any keystroke or cursor movement, then resumes blinking. Both editor and terminal implement `BlinkManager` independently — whether either correctly implements reset is not confirmed by the reviewed code.

**Is BlinkManager shared within Zed or duplicated?**
If it lives in a shared crate it is a candidate for extraction to gpui-core largely as-is. If it is duplicated, the duplication itself is evidence for the primitive.

**Blink scheduler coupling:**
The blink scheduler needs to be notified on every edit intent and cursor movement. How does this fit the GPUI entity model — does the Cursor primitive own the scheduler, or does the scheduler observe the intent pipeline?

---

## Focus

**Nested focusable components:**
How do nested focusable components currently behave? Who owns focus when a popover opens inside an input, and does focus correctly return on dismiss? This affects whether the document-level singleton invariant is currently enforced or just assumed.

**Keyboard action bubbling:**
Do keyboard actions currently bubble from a focused child to a parent? If not, the intent pipeline extension needs to account for this, not just the focus event model.

**`in_focus()` implementation:**
Is `Div::in_focus()` implemented via the window-level `focus_listeners` subscriber, or through a separate mechanism? This determines whether it is a foundation to build FocusIn/FocusOut on, or an independent path.

---

## TextPosition

**Grapheme cluster boundaries from cosmic-text:**
Does cosmic-text already expose grapheme cluster boundaries from its shaping output, or does the primitive need to derive them independently using `unicode-segmentation`? If cosmic-text exposes them, the conversion helpers are straightforward. If not, there is a question of whether to recompute them or store them alongside the shaped layout.

**Line and column for IME candidate positioning:**
`InputHandler::bounds_for_range` returns screen coordinates for a UTF-16 range — used to position the IME candidate window. Does `TextPosition` need to carry line/column information to support this, or is byte offset sufficient given the shaped layout?

---

## Accessibility

`InputHandler` is modeled after `NSTextInputClient`, which gives macOS accessibility compatibility implicitly. Windows UIA and Linux AT-SPI have their own text range models, both UTF-16.

The current `TextPosition` / `TextRange` design should not make accessibility integration structurally difficult — but this has not been verified for Windows and Linux paths. Before the primitives are stabilized, a brief audit of how Zed's Windows and Linux accessibility integration (if any) uses the `InputHandler` boundary would confirm nothing is being designed out.

---

## Multi-cursor

The spec notes that multi-cursor IME composition should not be precluded. What is less clear is whether the Selection primitive itself needs to be multi-cursor from the start, or whether a single `Selection` struct is sufficient and multi-cursor is a vec of selections at the application layer.

Zed fans out IME composition across cursors at the editor level, not the primitive level. That suggests multi-cursor is application concern — but it should be confirmed that the primitive API does not make it unnecessarily awkward to implement above.
