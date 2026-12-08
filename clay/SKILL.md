---
name: clay
description: >-
  Build or debug C/C++ UIs with Clay's immediate-mode layout library. Covers
  setup, layout/sizing, text, scrolling, floating elements, interaction, rendering,
  and common sizing failures. Pair with c-style-guide.
---

# Clay UI in C

- Clay computes layout; it does not draw.
- Each frame: declare the whole UI tree → get a flat render-command array → draw it with a renderer.
- App state (selection, open menus, keyboard focus) lives outside Clay and drives the next frame's declarations.

## Check the vendored API

Macros/config changed between releases. Inspect the project's `clay.h` before copying examples.

- v0.12+: `CLAY({ ... }) { children }`
- Older: separate config macros
- `.clip` is newer than `.scroll`

## Setup

1. Define `CLAY_IMPLEMENTATION` in exactly one translation unit.
2. Set any larger element limit, then allocate an arena of `Clay_MinMemorySize()`.
3. Initialize Clay with an error handler.
4. Register the renderer's text-measure function and fonts before layout.

## Frame order

```c
Clay_SetLayoutDimensions(window_size);
Clay_SetPointerState(mouse_position, left_button_down);
Clay_UpdateScrollContainers(false, wheel_delta, delta_time);
Clay_BeginLayout();
BuildUi(&app);                 // CLAY tree, rebuilt from app state
Clay_RenderCommandArray cmds = Clay_EndLayout();
Render(cmds);
```

Missing step → symptom:

- dimensions → broken resize
- pointer state → broken hover/click/scroll
- scroll update → containers clip but don't move

## Layout

- `CLAY(...) { ... }` scopes children; braces are required.
- Components are ordinary functions; loops/conditionals are ordinary C.
- Axis sizing:
  - `FIT(min,max)`: default; wraps content
  - `GROW(min,max)`: shares remaining space; a `GROW` spacer pushes siblings apart
  - `FIXED(px)`: does not shrink
  - `PERCENT(0..1)`
- Overflow requires a clip/scroll container.
- Layout is nested flexbox, resolved in order:
  1. fit sizes from children
  2. grow/shrink into remaining space
  3. text wraps once width is known
  4. positions/alignment assigned
- Wrong size → inspect sizing constraints. Wrong position → inspect alignment/floating attachment.
- Queried or stateful elements need stable unique IDs.
  - Duplicates call the error handler.
  - Use `CLAY_IDI("Item", i)` for repeated rows.
- Hoist repeated config to `static const` structs.
- Colors are 0–255 RGBA; padding/alignment are plain structs/macros.

## Text

- `CLAY_STRING()` is for literals only.
- Runtime strings: `Clay_String {length, chars}`. Clay does not copy bytes; storage must outlive rendering.
- Text requires a measure function and font IDs.
- Long text wraps only under a bounded-width ancestor.
- Text is a leaf; wrapping changes height after width resolves.

## Scroll and floating

- Clip/scroll containers mask children.
- Scroll containers need stable IDs and per-frame pointer + wheel updates.
- `Clay_GetScrollContainerData` supports custom scrollbars/offsets.
- Floating elements:
  - leave normal flow
  - configure attachment points, offset, z-index, and optional attach-to element/root (menus, dialogs)
  - capture pointer events by default

## Interaction

- Call `Clay_Hovered()`/`Clay_OnHover()` inside the element they describe.
- Pointer queries use the previous frame's layout (one-frame latency).
- `PRESSED_THIS_FRAME` for click actions; `PRESSED` fires every held frame.
- Pass indexes, not pointers, through `userData`; bounds-check them.

## Rendering and debugging

- Render commands are already in draw order.
- Handle: rectangles, text, borders, images, custom commands, push/pop scissor.
- Use the project's renderer unless there's a reason to build one.
- Enable `Clay_SetDebugModeEnabled(true)` before guessing at computed boxes/config.
- Surface Clay errors (duplicate IDs, exhausted arena, missing measurer) visibly; break in debug builds.

## Failure checks

| Symptom | Fix |
|---|---|
| Zero/stale layout, broken resize | Update dimensions before `BeginLayout` |
| No hover/click/scroll | Update pointer state before declaration |
| Scroll clips but doesn't move | Call `Clay_UpdateScrollContainers` with wheel delta/time |
| Text overflow | Constrain width; keep runtime string memory alive through render |
| Wrong API field/macro | Check the vendored header version |
| Bad click behavior | Act on `PRESSED_THIS_FRAME`; put hover handlers inside the element |

Also follow `c-style-guide`: one implementation unit, checked indexes, length-carrying strings, ASan/debugger when available.
