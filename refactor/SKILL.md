---
name: refactor
description: Use for focused structural changes intended to preserve behavior; follow clean-code for design principles and local conventions.
---

# Refactor

Use when structure impedes understanding or likely changes.

- This skill: safe sequencing. `clean-code`: design.
- Identify and verify any behavior change separately.

## Process

1. State the reason and the behavior to preserve.
2. Inspect nearby code, tests, working-tree changes, and local conventions.
3. If behavior is unclear or untested, add characterization tests where practical. Skip tests that can't detect the targeted regression.
4. Make one cohesive, reviewable structural change at a time. No feature work or drive-by cleanup.
5. Run focused checks after each meaningful step, then relevant regression checks. Without automated tests, use manual/static verification and report limits.
6. Review the diff for accidental behavior changes, unrelated edits, and added complexity.
7. Don't commit unless asked.

## Choices

- Extract a function/type when it (not just to cut line count):
  - names a distinct concept
  - separates reasons to change
  - enables reuse
  - provides a test seam
- Keep control flow and data ownership clear.
- Move behavior near the invariants it relies on.
- Deduplicate only truly shared rules.
- Domain types for distinct domain meanings; named constants for domain values.
- Prefer less indirection over patterns/abstractions.

Avoid:

- refactoring stable code without a concrete benefit
- mixing refactor and feature changes
- structural rewrites where a small additive change is safer
- restructuring high-risk, unclear code before a characterization/verification strategy exists

## Done when

- Behavior is unchanged, or changes are stated.
- Relevant checks pass; gaps are disclosed.
- The diff is focused and simpler to reason about.
