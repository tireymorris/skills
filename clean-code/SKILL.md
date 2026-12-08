---
name: clean-code
description: >-
  Language-agnostic guidance for readable, well-factored code. Use when designing,
  implementing, reviewing, or refactoring; pair with language/framework guidance.
---

# Clean code

Follow the task contract and deliberate local conventions first; use language/framework guidance next. Optimize for comprehension and low change amplification.

- **Make intent visible:** use domain-specific names, direct control flow, cohesive modules, and comments that explain why—not what the next line does.
- **Choose abstractions by contract:** group behavior around clear contracts/invariants; hide implementation details callers don't need. Deduplicate shared rules, not only similar-looking code. Avoid speculative layers and line-count rules.
- **Localize knowledge and changes:** keep decisions near the data/invariants they depend on; make dependencies, ownership, mutation, and side effects explicit. Validate/translate external data at boundaries.
- **Preserve behavior deliberately:** account for defaults, ordering, guards, failures, and side effects. Handle errors where there is context to recover or add information; don't silently discard them.
- **Verify contracts:** test observable results/state/effects at the lowest layer that exercises the contract. Avoid tests coupled to private structure or duplicative coverage. For refactors, establish behavior and keep changes focused.

Review priority: consequential correctness risks first; then design issues that materially increase cognitive load or change risk. Distinguish required fixes from preferences and honor local conventions.

Warning signs to investigate—not automatic rules: scattered policy, broad interfaces, unclear ownership, repeated decisions, mixed responsibilities, or tests asserting implementation details. Prefer the smallest design that resolves the real problem; don't refactor unrelated code.
