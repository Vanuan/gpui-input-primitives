---

# Research

Background research informing the specification. Covers the Zed codebase audit, survey of existing GPUI-based implementations, and mapping to W3C specifications.

---

## Zed codebase audit

Zed is the primary reference — its editor and terminal are the most battle-tested GPUI text controls in existence. The audit focused on what exists, where it lives, and whether it belongs in gpui-core.

### Text buffer and offsets

Zed's editor uses UTF-16 offsets at the `InputHandler` trait boundary, consistently across all platforms. This is not accidental — `InputHandler` is explicitly modeled after macOS `NSTextInputClient`, and all platform IME APIs speak UTF-16. The conversion between internal byte offsets and UTF-16 happens at this boundary in `EntityInputHandler`.

Windows IME uses `ImmGetCompositionStringW` and works in UTF-16. Linux X11 and Wayland both call `replace_and_mark_text_in_range` and `replace_text_in_range` through the same `InputHandler` interface. The boundary is consistent and in the right place.

### Cursor blinking

`BlinkManager` is implemented independently by both the editor (`crates/editor`) and terminal view (`crates/terminal_view`). There is no shared blink scheduler in gpui-core. Both implementations manage enable/disable on focus in/out and expose a `visible()` state for rendering. Whether blink reset on keypress is implemented in either is not confirmed by the reviewed code.

This is the clearest gap between what exists and what should be a primitive — identical logic, duplicated across two widgets, with no shared foundation.

### IME composition

IME composition is fully implemented via `EntityInputHandler::replace_and_mark_text_in_range`. Composition state is tracked as a marked range (used for underline rendering) and grouped into a single undo transaction. Multi-cursor composition is supported — the marked range is fanned out across all cursors independently, with ranges tracked relative to each cursor's marked region rather than absolute document offsets. This is tested behavior with explicit test cases covering invalid ranges, undo during composition, and multi-cursor finalization.

### Focus

GPUI uses a window-level subscriber model — `focus_listeners` and `focus_lost_listeners` as `SubscriberSet` instances on `Window`. Focus changes via `Window::focus()` defer observer notifications to the end of the effect cycle. `FocusHandle.is_focused()` exposes state only. There is no bubbling mechanism.

`Div` supports `in_focus()` — reactive styling when the element is inside a focused ancestor. This is styling-only, not event-driven, but it demonstrates that ancestor focus awareness is a recognized need.

The terminal view's `focus_in` / `focus_out` methods show the manual wiring that should be automatic — each calls `blink_manager.update()` and other focus-dependent state changes independently. This pattern is repeated across widgets.

### Intent pipeline

`DispatchTree` and `Window::dispatch_keystroke` handle keyboard shortcut dispatch. Keystrokes are converted to semantic actions through the dispatch tree. The pending input mechanism handles multi-keystroke sequences with a timeout. This is the natural extension point for the intent pipeline — mouse and IME events would slot in alongside keyboard actions rather than bypassing the dispatch mechanism.

---

## Existing GPUI implementations

### gpui-component (longbridge)

Provides `InputState` for single-line input and a multi-line `Editor` backed by a rope (ropey) with Tree-sitter syntax highlighting. Tracks the same model as Zed — buffer content, cursor offset, selection range, marked range for IME. Selection is exposed via a `.selectable(true)` flag on text views, enabling drag selection across multiple text elements. Focus, cursor movement, clipboard, and IME are all reimplemented independently on top of GPUI's event system.

### adabraka-ui / kael

Built on a fork of GPUI. Documents an `Editor` with multi-line editing, syntax highlighting, drag selection, clipboard, and `EntityInputHandler` for OS-level text input. Follows the same model as Zed's editor. The fork (rebranded as kael) has gone furthest in extending the rendering layer — radial gradients and additional shader-based primitives are implemented, driven by the needs of OpenReel Video and the adabraka-ui component library.

### gpuikit

Advertises an input widget but implementation details were not available for review at the time of writing. Assumed to follow the same GPUI event model.

### Common pattern

All implementations converge on the same model independently:
- Numeric offsets for cursor and selection
- Anchor/focus pair (or offset plus reversed flag) for selection direction
- Marked range for IME uncommitted text
- Intention-based keyboard handling mapped from raw key events

This convergence is the strongest evidence that these are the right primitives — they are what everyone reaches for when building on GPUI.

---

## W3C specification mapping

GPUI has no legacy DOM or `<input>` problem. The W3C specifications were used as a source of proven abstract models, not as constraints. DOM-specific quirks were excluded.

### Selection API

The W3C Selection API models a selection as anchor and focus points — where the selection started and where it currently ends. This is direction-aware without a separate flag. Zed's `UTF16Selection` uses a range plus a `reversed` boolean, which is equivalent but less explicit. The primitive adopts anchor/focus directly.

The Selection API also defines the selection as a document-level concept — there is always at most one selection, and it is owned by the document, not by individual elements. This maps cleanly to GPUI's window-level focus model.

### InputEvent / beforeinput

The W3C `beforeinput` event model normalizes physical input into semantic intentions — `insertText`, `deleteContentBackward`, `formatBold`, etc. — before they reach the content model. GPUI's action pattern is conceptually identical for keyboard input. The gap is that mouse and IME do not currently flow through the same pipeline. The intent pipeline proposal closes this gap, extending the existing `DispatchTree` rather than replacing it.

### CompositionEvent

W3C defines `compositionstart`, `compositionupdate`, and `compositionend` for IME input. During composition, intermediate text is present in the document but uncommitted — browsers typically underline it. Zed's `replace_and_mark_text_in_range` / `unmark_text` / `replace_text_in_range` sequence maps directly to these three events. The primitive formalizes this mapping.

### Pointer Events

The W3C Pointer Events spec includes a capture model — once a pointer drag begins, events continue routing to the capturing element even if the pointer leaves its bounds. This is necessary for drag selection to work correctly. All reviewed implementations handle this implicitly (the selecting element continues receiving move events during a drag), but none formalize it as a primitive. The Selection primitive should make this explicit.

### Focus events

W3C defines four focus events: `focus` and `blur` (do not bubble, fire on the element itself) and `focusin` and `focusout` (bubble up the tree). The distinction exists because containers often need to know whether any descendant is focused — a form group showing validation state, a popover closing when focus leaves — without being notified of every focus change within their subtree. GPUI currently has no equivalent to `focusin`/`focusout`. This is the one area where the W3C model requires genuinely new design in GPUI rather than formalization of existing behavior.
