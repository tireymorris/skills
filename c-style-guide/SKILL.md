---
name: c-style-guide
description: >-
  C guidance: C99, fixed-width types, strict warnings, sanitizers/debugging,
  length-aware arrays and strings, index references, and arena allocation.
  Use for C implementation, reviews, project setup, or memory-bug debugging.
---

# C style guide

Project conventions take precedence.

## Core

- C99+:
  - Declare variables near use.
  - Use designated initializers.
  - Use `<stdint.h>` types/constants when width matters.
- Build with `-Wall -Wextra -Werror -g`.
- Use AddressSanitizer in local/test builds; never ship sanitizer builds.
- Debug crashes with a debugger and sanitizer when available.
- Use the project's build system.
  - Small projects: a single translation unit (`#include` implementation `.c` files into one source) avoids build-system overhead.
  - Don't impose it on an established multi-unit project.
- Arrays: `{data, len, cap}`; bounds-check access.
- Strings: `{data, len}` slices; convert to NUL-terminated only at C/OS boundaries.
- Reference resizable-array objects by index, not raw pointer; add generation counters if deletion/reuse can stale an index.
- Allocate by lifetime:
  - Arenas for task/frame-scoped data.
  - Ordinary allocators when ownership/lifetime is not arena-shaped.

Review checklist:

- Widths and bounds explicit
- Strings carry lengths
- References and ownership valid
- Warnings, sanitizers, debugger, and relevant tests used where available

## Embedded C conventions

Adapted from Mirza Fahad's Embedded C Style Guide. Apply when they fit the repo and target; project formatting and platform requirements take precedence.

### Formatting and control flow

- Line width: repo setting, else 80 columns.
- Spaces, not tabs; consistent indentation.
- Brace all conditional and loop bodies, including single statements.
- Parenthesize where precedence could be misread.
- Keep control flow shallow.
- Avoid:
  - assignments in conditions
  - undocumented fallthrough
  - magic loop limits (use a named limit tied to the data structure)
  - empty loop bodies without a comment
- `switch`:
  - always include a deliberate `default`
  - brace case-local declarations
  - document intentional fallthrough
- Use `goto`/`continue` only when they simplify error cleanup or loop logic.
- Locals:
  - initialize before reading
  - declare near first use, one per line
  - initialize unused pointers to `NULL`
- Static-storage objects are zero-initialized; explicit initializers may still document intent or satisfy project rules.

### Functions, names, comments

- One responsibility per function.
- `const` for pointee data a function does not modify.
- Prefer functions (or `static inline`) over function-like macros.
- `static` for module-private functions/objects; keep public APIs small.
- Keep the project's naming scheme; common conventions are module-prefixed public names and `snake_case`.
- Name task/thread entry points and ISRs distinctly when the RTOS/platform requires or benefits from it.
- Keep ISR implementation and registration target-appropriate.
- Document near the declaration: public contracts, units, ownership, side effects, hardware assumptions, non-obvious reasons.
- Comments explain why, not how.
- Delete commented-out code.
- Use the project's TODO/WARNING markers consistently.

### Modules and headers

- Pair one interface header with its implementation when that matches project structure.
- Include the paired header from its `.c` file so the compiler checks declarations against definitions.
- Headers:
  - include guards (or project equivalent)
  - only declarations clients need
  - no storage allocation
  - public headers don't depend on private headers
  - `<>` for system headers, `""` for project headers
  - `extern "C"` guards when included from C++
- Source files:
  - self-contained
  - no `.c` includes
  - no unused or absolute-path includes
  - implementation details private

### Types, constants, hardware data

- Fixed-width `<stdint.h>` types when a protocol, register, file format, or arithmetic requires a width.
- `size_t` for sizes/lengths; `char` for characters; `bool` for Boolean state.
- No mixed signed/unsigned without an explicit, range-safe conversion.
- Unsigned types for bit masks and register bit operations.
- Prefer `const` objects or enums for typed constants.
- Macros, when required (e.g., array bounds, preprocessor conditions):
  - uppercase names
  - parenthesize the body and each parameter
  - avoid repeated parameter evaluation
  - wrap multi-statement macros safely
- Floating point only when target and precision justify it:
  - check for non-finite results when relevant
  - no exact equality tests
  - `float32_t`/`float64_t` are not standard C99; use project types or `float`/`double`
- Struct layout, padding, alignment, endianness, and bit-field order are ABI/compiler/target-dependent. For registers or wire formats, verify with target docs, compiler guarantees, and compile-time checks.
- `volatile` is for memory-mapped I/O or values that must be observably accessed.
  - It is not atomic and does not synchronize.
  - Use platform atomics, critical sections, or sync primitives for shared state.

Embedded review checklist (in addition to the above):

- visibility/linkage
- initialization
- signedness and integer promotions
- macro side effects
- stack/lifetime limits
- ISR/task sharing
- target-specific layout assumptions

Also:

- Use compiler warnings and static analysis.
- Don't default to Yoda (constant-first) comparisons; match the project.
