---
name: ts-style-guide
description: >-
  Use for TypeScript design or review: strict checks, runtime validation at
  boundaries, precise types, and simple control flow.
---

# TypeScript style guide

Project conventions take precedence.

Tooling: strict checking (`strict: true` for new projects), a formatter, and TS-aware linting.

## Types

- No casual `any`; use `unknown` at uncertain boundaries and narrow it.
- Types are erased: validate API, JSON, env, file, and user input at runtime.
- Let locals infer; annotate public contracts and ambiguous values.
- Readable types over type-level cleverness.
- Discriminated unions for mutually exclusive states; exhaustive switches when every case matters.
- Keep assertions and `!` rare and local to proven invariants.

## Code

- Small functions with explicit inputs/outputs.
- Immutable transformations when clearer; loops or local mutation when simpler.

## Errors and async

- Treat caught values as `unknown`.
- Handle async failures; no unhandled fire-and-forget promises.
- Result unions for expected failures; exceptions for exceptional ones.

## Review

- types vs. runtime invariants
- async/error behavior
- whether abstraction improves readability
