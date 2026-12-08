---
name: ts-style-guide
description: >-
  Use for TypeScript design or review: strict checks, runtime validation at
  boundaries, precise types, and simple control flow.
---

# TypeScript style guide

Follow project conventions. Prefer strict checking (`strict: true` for new projects), formatting, and TS-aware linting.

- Avoid casual `any`; use `unknown` at uncertain boundaries and narrow it. Types are erased: validate API, JSON, env, file, and user input at runtime.
- Let locals infer; annotate public contracts and ambiguous values. Prefer readable types over type-level cleverness.
- Model mutually exclusive states with discriminated unions; use exhaustive switches when every case matters. Keep assertions and `!` rare and local to proven invariants.
- Prefer small functions, explicit inputs/outputs, and immutable transformations when clearer. A loop or local mutation is fine when simpler.
- Treat caught values as `unknown`; handle async failures and avoid unhandled fire-and-forget promises. Use result unions for expected failures and exceptions for exceptional ones.

Review types against runtime invariants, async/error behavior, and whether abstraction improves readability.
