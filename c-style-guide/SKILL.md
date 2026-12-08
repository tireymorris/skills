---
name: c-style-guide
description: >-
  C guidance: C99, fixed-width types, strict warnings, sanitizers/debugging,
  length-aware arrays and strings, index references, and arena allocation.
  Use for C implementation, reviews, project setup, or memory-bug debugging.
---

# C style guide

Follow project conventions first. Otherwise prefer simple, bounds-aware C:

- Use C99+; declare near use, use designated initializers, and use `<stdint.h>` types/constants when width matters.
- Build with `-Wall -Wextra -Werror -g`; use AddressSanitizer in local/test builds. Debug crashes with a debugger and sanitizer when available; never ship sanitizer builds.
- Prefer the project's build system. For small projects, a single translation unit (`#include` implementation `.c` files in one source) can avoid build-system overhead; don't force it on an established multi-unit project.
- Represent arrays as `{data, len, cap}` and bounds-check access. Represent strings as `{data, len}` slices; convert to NUL-terminated strings only at C/OS boundaries.
- Reference resizable-array objects by index rather than raw pointers; use generation counters if deletion/reuse can stale an index.
- Allocate by lifetime. Arenas suit task/frame-scoped data; use ordinary allocators where ownership or lifetime is not arena-shaped.

Review: widths and bounds are explicit; strings retain lengths; references and ownership remain valid; warnings, sanitizers, debugger, and relevant tests are used where available.

## Embedded C conventions

These are a paraphrased adaptation of Mirza Fahad's Embedded C Style Guide. Apply them when they fit the repository and target; project formatting and platform requirements take precedence.

### Readability and control flow

- Keep lines at the repository's configured width (80 columns by default when no convention exists); use spaces rather than tabs and keep indentation consistent.
- Always brace conditional and loop bodies, including single statements. Make precedence explicit with parentheses when precedence could be misread; keep `&&`/`||` conditions easy to scan.
- Keep control flow shallow. Avoid assignments in conditions, unexplained fallthrough, magic loop limits, and empty loop bodies without an explanatory comment. Use a named limit tied to the data structure. Give every `switch` a deliberate `default`; scope case-local declarations with braces and document intentional fallthrough.
- Prefer direct control flow. Avoid `goto` or `continue` when they make reasoning harder, but allow a construct when it simplifies error cleanup or loop logic.
- Initialize locals before reading them. Declare them near first use, one declaration per line; initialize an unused pointer to `NULL`. Static-storage objects are zero-initialized by C, but explicit initializers may still document intent or satisfy project rules.

### Functions, names, and comments

- Give functions one clear responsibility. Use `const` for pointee data a function does not modify. Prefer an ordinary function (or `static inline` where appropriate) over a function-like macro.
- Give module-private functions and objects internal linkage with `static`; keep public APIs small. Module-prefixed public names and descriptive `snake_case` names are common conventions; retain the project's established naming scheme.
- Name task/thread entry points and ISRs distinctly when the RTOS or platform convention requires or benefits from it. Keep ISR implementation and registration appropriate to the target.
- Document public contracts, units, ownership, side effects, hardware assumptions, and non-obvious reasons near the relevant declaration/code. Comments should explain why, not restate how. Remove dead commented-out code; use the project's TODO/WARNING markers consistently.

### Modules and headers

- Keep one module interface header paired with its implementation when that matches project structure. Include the paired header from its `.c` file so the compiler checks declarations against definitions.
- Give headers include guards (or the project's equivalent). Expose only declarations needed by clients; do not allocate storage in headers, and avoid public headers depending on private headers. Use angle brackets for system headers and quotes for project headers.
- Keep source files self-contained: don't include `.c` files, avoid unused or absolute-path includes, and keep implementation details private. For headers intended to be included from C++, wrap public declarations in `extern "C"` guards when required.

### Types, constants, and hardware data

- Use `<stdint.h>` fixed-width integers when the protocol, register, file format, or arithmetic requires a specific width. Use `size_t` for object sizes and lengths, `char` for character data, and `bool` for Boolean state. Avoid mixing signed and unsigned values without an explicit, range-safe conversion; use unsigned types for bit masks and bitwise register operations.
- Prefer `const` objects or enums for typed constants where suitable. If a macro is necessary, use uppercase names and parenthesize its body and each parameter; avoid repeated parameter evaluation and multi-statement macros unless wrapped safely. Do not rely on `const` as a drop-in replacement for every macro (for example, array bounds or preprocessor conditions may require macros).
- Use floating point only when the target and precision requirements justify it. Check for non-finite results when relevant and avoid exact equality tests. `float32_t`/`float64_t` are not standard C99 types; use project-defined types or standard `float`/`double` deliberately.
- Treat struct layout, padding, alignment, endianness, and bit-field ordering as ABI/compiler/target-dependent. For memory-mapped registers or wire formats, verify layout with target documentation, compiler guarantees, and compile-time checks; do not assume packing or bit-field layout is portable.
- Use `volatile` for memory-mapped I/O or values that must be observably accessed under the platform's rules. It does **not** make accesses atomic or provide thread synchronization; use the platform's atomics, critical sections, or synchronization primitives for shared state.

Review: also check visibility/linkage, initialization, signedness and integer promotions, macro side effects, stack/lifetime limits, ISR/task sharing, and target-specific layout assumptions. Use compiler warnings and static analysis to catch defects early. Avoid Yoda-style constant-first comparisons as a default; modern warnings and review are clearer, and the style should match the project.
