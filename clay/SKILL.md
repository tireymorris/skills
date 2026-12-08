---
name: clay
description: >-
  Build or debug C/C++ UIs with Clay's immediate-mode layout library. Covers
  setup, layout/sizing, text, scrolling, floating elements, interaction, rendering,
  and common sizing failures. Pair with c-style-guide.
---

# Clay UI in C

Clay computes layout; it does not draw. Each frame, declare the whole UI tree, get a flat render-command array, and draw it with a renderer. App state (selection, open menus, keyboard focus) lives outside Clay and determines next frame's declarations.

## Check the vendored API first

Clay macros/config changed between releases. Inspect the project's `clay.h`; do not copy examples without checking the vendored API. v0.12+ uses `CLAY({ ... }) { children }`; older versions use separate config macros. `.clip` is newer than `.scroll`.

## Setup and frame order

Define `CLAY_IMPLEMENTATION` in exactly one translation unit. Allocate an arena using `Clay_MinMemorySize()` (after setting any larger element limit), initialize Clay and an error handler, and register the renderer's text-measure function/fonts before layout.

Each frame, in order:

```c
Clay_SetLayoutDimensions(window_size);
Clay_SetPointerState(mouse_position, left_button_down);
Clay_UpdateScrollContainers(false, wheel_delta, delta_time);
Clay_BeginLayout();
BuildUi(&app);                 // CLAY tree, rebuilt from app state
Clay_RenderCommandArray cmds = Clay_EndLayout();
Render(cmds);
```

Missing dimension updates breaks resize; missing pointer state breaks hover/click/scroll; missing scroll update leaves containers clipped but stationary.

## Layout essentials

- `CLAY(...) { ... }` scopes children; braces are required. Components are ordinary functions; loops/conditionals are ordinary C.
- Axes use `FIT(min,max)` (default, wrap content), `GROW(min,max)` (share remaining space), `FIXED(px)`, or `PERCENT(0..1)`. A spacer with `GROW` pushes siblings apart. Fixed children do not shrink; overflow needs a clip/scroll container.
- Layout is nested flexbox: fit sizes derive from children, grow/shrink uses remaining space, text wraps after width is known, then positions/alignment are assigned. If size is wrong, inspect sizing constraints; if position is wrong, inspect alignment/floating attachment.
- Use stable unique IDs for queried or stateful elements; duplicate IDs call the error handler. Use `CLAY_IDI("Item", i)` for repeated rows.
- Hoist repeated config to `static const` structs. Colors use 0–255 RGBA; padding/alignment are plain structs/macros.

## Text, scroll, and floating UI

- `CLAY_STRING()` is for literals. Runtime strings need a `Clay_String` `{length, chars}`; Clay does not copy bytes, so storage must survive through rendering.
- Text needs a measure function and font IDs. Without a bounded-width ancestor, long text won't wrap. Text is a leaf; wrapping changes height after width is resolved.
- Clip/scroll containers mask children. Give scroll containers stable IDs and update pointer + wheel state each frame. `Clay_GetScrollContainerData` supports custom scrollbar/offset behavior.
- Floating elements leave normal flow; set attachment points, offset, z-index, and optionally attach-to-element/root for menus or dialogs. They capture pointer events by default.

## Interaction and rendering

- `Clay_Hovered()` and `Clay_OnHover()` belong inside the element they describe. Pointer queries use the previous completed frame's layout (one-frame latency).
- Use `PRESSED_THIS_FRAME` for click actions; `PRESSED` fires every held frame. Pass indexes, not pointers, through `userData`, and bounds-check them.
- Render commands are already in draw order. Handle rectangles, text, borders, images, custom commands, and push/pop scissor commands; use the project's renderer unless there is a reason to build one.
- Toggle `Clay_SetDebugModeEnabled(true)` before guessing at computed boxes/config. Handle Clay errors (duplicate IDs, exhausted arena, missing measurer) visibly and break in debug builds.

## Common failure checks

- Zero/stale layout or resize: update dimensions before `BeginLayout`.
- No hover/click/scroll: update pointer state before declaration.
- Scroll clipping without motion: call `Clay_UpdateScrollContainers` with wheel delta/time.
- Text overflow: constrain width; ensure runtime string memory survives render.
- Wrong API field/macro: inspect the vendored header version.
- Bad click behavior: act on `PRESSED_THIS_FRAME`; ensure hover handlers are inside the element.

Also follow `c-style-guide`: one implementation unit, checked indexes, length-carrying strings, ASan/debugger when available.
