---

# GPUI Input Primitives

Input handling in GPUI is currently unspecified. Every project building on GPUI — Zed's editor, the terminal view, gpui-component, adabraka-ui — independently reimplements cursor management, selection, focus handling, and IME composition. The same logic, written separately, every time.

This document proposes a minimal set of primitives that would live in gpui-core. The goal is not a built-in input element — that belongs in application or component library code. The goal is the layer below: the shared building blocks that make it possible to build an input element without starting from scratch.

The primitives are grounded in an audit of Zed's codebase and cross-referenced against W3C specifications. Most of this already exists in Zed — it just lives at the wrong layer.

---

## TextPosition / TextRange

A position in a text buffer, independent of encoding.

```rust
struct TextPosition {
    byte_offset: usize,
}

struct TextRange {
    anchor: TextPosition,
    focus: TextPosition,
}
```

Byte offsets are the natural internal representation in Rust — all string operations, rope APIs, and cosmic-text work in bytes. Character offsets are ambiguous (Unicode scalars? grapheme clusters? UTF-16 code units?) and more expensive to work with at OS boundaries.

Platform APIs — macOS `NSTextInputClient`, Windows TSF, Linux IME — all speak UTF-16. Zed already handles this at the `InputHandler` trait boundary, consistently across all platforms. That is the right place. The primitive does not move the conversion layer, it just makes byte offsets the internal contract.

```rust
buffer.byte_to_utf16(pos) -> usize
buffer.utf16_to_byte(offset) -> TextPosition
buffer.byte_to_grapheme(pos) -> usize
buffer.grapheme_to_byte(cluster) -> TextPosition
```

Cursor movement should operate on grapheme clusters, not bytes — pressing the right arrow before a flag emoji should move past the whole emoji in one step. Whether cosmic-text already exposes cluster boundaries is an open question; see `open-questions.md`.

---

## Cursor

```rust
struct Cursor {
    position: TextPosition,
    visible: bool,
}
```

A cursor is a position in the buffer plus a blink state. Three responsibilities: tracking position, hit testing (pixel coordinate → TextPosition), and blinking.

GPUI bypasses native widgets entirely, so OS cursor blinking is not available — blink has to be application-driven. Currently both Zed's editor and terminal view implement `BlinkManager` independently. A gpui-core blink scheduler would give all text controls consistent behavior automatically, including:

- enable/disable on focus in/out
- reset to visible on any edit or cursor movement (standard platform behavior — the cursor becomes solid briefly when you type, then resumes blinking)
- respect system blink rate

Hit testing wraps cosmic-text's layout hit test. The primitive surfaces this as a method on the shaped text layout rather than exposing raw layout internals.

---

## Selection

```rust
struct Selection {
    anchor: TextPosition,
    focus: TextPosition,
}
```

Built on top of Cursor and TextPosition. The anchor is where the selection started, the focus is where it currently ends. This matches the W3C Selection API and how Zed tracks selection internally — anchor/focus makes direction explicit without a separate `reversed` flag.

A cursor is just a collapsed selection (anchor == focus), but Selection adds:

- pointer capture for drag selection — once a drag starts, pointer events should continue routing to the selecting element even if the pointer leaves it
- shift-extension — anchor stays fixed, focus moves
- selected text retrieval and replacement

Selection being built on TextPosition means non-editable text (labels, output, read-only fields) can support selection without being an editable input. This is a capability worth having at the primitive level.

Zed's editor implements multi-cursor IME composition — marked ranges are fanned out across all cursors independently. Selection should not preclude this, even if the initial implementation is single-cursor.

---

## Focus

GPUI's current `FocusHandle` exposes state: `is_focused()` tells you whether an element is focused right now. What it does not provide is events — there is no callback when focus arrives or leaves. `Div` has `in_focus()` for styling when an ancestor is focused, which is partial `focusin` semantics, but styling only.

This is insufficient for reusable controls. A tooltip that appears on focus, a form group that shows validation state when any child is focused, a dropdown that closes when focus leaves — all of these require inventing local conventions on top of polling.

The proposal is four focus events matching the W3C model:

```rust
FocusEvent::Focus     // this element gained focus — does not bubble
FocusEvent::Blur      // this element lost focus — does not bubble
FocusEvent::FocusIn   // any descendant gained focus — bubbles
FocusEvent::FocusOut  // any descendant lost focus — bubbles
```

Focus and Blur fire on the element itself. FocusIn and FocusOut bubble up the tree, so a container can observe focus changes in any descendant without manually wiring up each child.

Focus remains a document-level singleton — exactly one element holds focus at any time. The primitive enforces this, it does not change it.

This is the one area where genuinely new design is needed. Everything else is extraction and formalization of what Zed already does.

---

## Intent Pipeline

GPUI already maps keystrokes to semantic actions via `DispatchTree`. The intent pipeline extends this to cover mouse-driven editing and IME composition through the same mechanism, so the text model has one entry point regardless of input source.

```rust
enum EditIntent {
    InsertText(String),
    DeleteBackward,
    DeleteForward,
    MoveCursor(Direction),
    ExtendSelection(Direction),
    Paste(String),
    Copy,
    Cut,
}
```

Physical events — key codes, pointer events, IME commits — normalize into intents before reaching the text model. This decouples editing logic from input source, which is what makes IME, keyboard shortcuts, and accessibility work together without special casing.

The extension point is `DispatchTree` / `Window::dispatch_keystroke`. Mouse-driven selection (drag produces `ExtendSelection`) and IME commit (produces `InsertText`) slot into the existing action dispatch model rather than bypassing it.

---

## IME Composition

IME input produces uncommitted text before a final commit — the intermediate text needs to display (typically underlined) without being written to the buffer yet. This cannot be modeled as a sequence of `InsertText` intents.

```rust
CompositionEvent::Start { locale }
CompositionEvent::Update { text: String, range: TextRange }
CompositionEvent::End { committed: String }
```

Zed already implements this correctly via `EntityInputHandler::replace_and_mark_text_in_range`, with UTF-16 conversion at the `InputHandler` boundary across all platforms. The `InputHandler` trait is modeled after `NSTextInputClient` — a proven shape. The problem is that implementors must wire this manually with no shared marked range management.

The primitive formalizes the composition state (marked range, underline rendering) so it is handled once for all text controls. The UTF-16 conversion layer stays where it is.

`CompositionEvent::Update` range is relative to the marked region, not the absolute document — this is required for multi-cursor composition to work correctly, following Zed's existing behavior.

---

## What this is not

The proposal does not include a built-in input element. Controlled/uncontrolled modes, validation, autocomplete, placeholders, syntax highlighting — these are application-specific and belong in component library code or application code, built on top of these primitives.

A reference input implementation built entirely on the primitives above would be a useful companion artifact, but not part of gpui-core.

---

## Relationship to existing work

Most of this exists in Zed already — `BlinkManager`, `EntityInputHandler`, IME composition, UTF-16 conversion, `DispatchTree`. The work is moving it to the right layer, not rewriting it. Zed's implementations are the reference.

The W3C Selection API, InputEvent, CompositionEvent, and Pointer Events specs informed the design where GPUI has no prior art — particularly focus bubbling and the anchor/focus selection model. GPUI has no legacy `<input>` problem, so it can take the abstract model without the DOM-specific baggage.
