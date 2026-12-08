---
name: clean-code
description: >-
  Language-agnostic guidance for readable, well-factored code. Use when designing,
  implementing, reviewing, or refactoring; pair with language/framework guidance.
---

# Clean code

Precedence: task contract and local conventions → language/framework guidance → this skill.

Goals: comprehension; low change amplification.

## Principles

- **Visible intent**
  - domain-specific names
  - direct control flow
  - cohesive modules
  - comments explain why, not what
- **Abstractions by contract**
  - group behavior around clear contracts/invariants
  - hide details callers don't need
  - deduplicate shared rules, not merely similar-looking code
  - no speculative layers or line-count rules
- **Localized knowledge**
  - keep decisions near the data/invariants they depend on
  - make dependencies, ownership, mutation, and side effects explicit
  - validate/translate external data at boundaries
- **Deliberate behavior preservation**
  - account for defaults, ordering, guards, failures, and side effects
  - handle errors where there's context to recover or add information
  - never silently discard errors
- **Verified contracts**
  - test observable results/state/effects at the lowest layer that exercises the contract
  - avoid tests coupled to private structure and duplicate coverage
  - for refactors, establish behavior first and keep changes focused

## Review

Priority:

1. Correctness risks.
2. Design issues that increase cognitive load or change risk.

- Label required fixes vs. preferences.
- Honor local conventions.

Warning signs (investigate; not automatic rules):

- scattered policy
- broad interfaces
- unclear ownership
- repeated decisions
- mixed responsibilities
- tests asserting implementation details

Use the smallest design that solves the real problem. Don't refactor unrelated code.
