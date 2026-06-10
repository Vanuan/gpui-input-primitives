# GPUI Input Primitives

A community specification for input primitives in [gpui-ce](https://github.com/gpui-ce/gpui-ce) — the community edition fork of GPUI.

## Why this exists

GPUI does not provide input primitives. Every project building on GPUI — Zed's editor, the terminal view, gpui-component, adabraka-ui — independently reimplements cursor management, selection, focus handling, and IME composition. The same logic, written separately, every time.

This repository proposes a minimal set of primitives that would live in gpui-core, so that input elements can be built outside core without starting from scratch.

## Status

**Stage 0 — Research & Specification**

The spec is grounded in an audit of Zed's codebase, gpui-component, adabraka-ui, and kael, cross-referenced against W3C specifications (Selection API, InputEvent, CompositionEvent, Pointer Events). Several open questions remain — see [open-questions.md](open-questions.md).

## Proposed primitives

- **TextPosition / TextRange** — encoding-agnostic buffer positions with UTF-16 conversion at OS boundaries
- **Cursor** — caret position, hit testing, and a shared blink scheduler (currently reimplemented independently by every Zed text control)
- **Selection** — anchor/focus offsets built on TextPosition, enabling non-editable text selection
- **Focus events** — `FocusIn`/`FocusOut` bubbling on top of GPUI's existing `FocusHandle` state model
- **Intent pipeline** — keyboard, mouse, and IME normalized into semantic editing intents, extending GPUI's existing `DispatchTree`
- **IME composition** — formalization of what `EntityInputHandler` already does in Zed, moved down into gpui-core

## Contents

- [spec.md](spec.md) — full specification with design rationale
- [open-questions.md](open-questions.md) — confirmed gaps and unresolved design decisions
- [research.md](research.md) — Zed codebase findings, W3C spec comparison, survey of gpui-component, kael, adabraka-ui

## Related discussions

- [gpui-ce #49](https://github.com/gpui-ce/gpui-ce/issues/49) — custom elements and the limits of GPUI customizability
- [gpui-ce #50](https://github.com/gpui-ce/gpui-ce/issues/50) — shared vision for the gpui-ce fork
- [zed-industries/zed #43273](https://github.com/zed-industries/zed/issues/43273) — custom shader support upstream

