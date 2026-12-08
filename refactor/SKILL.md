---
name: refactor
description: Use for focused structural changes intended to preserve behavior; follow clean-code for design principles and local conventions.
---

# Refactor

Use when code structure impedes understanding or likely changes. This skill covers safe sequencing; `clean-code` covers general design. If behavior also changes, identify and verify it separately.

## Safe process

1. State the reason and behavior to preserve. Inspect nearby code, tests, working-tree changes, and local conventions.
2. If behavior is unclear or untested, add characterization coverage where practical. Do not require tests that cannot detect the targeted regression.
3. Make one cohesive, reviewable structural change at a time; don't mix feature work or drive-by cleanup.
4. Run the focused checks after each meaningful step, then relevant regression checks. If automated tests are unavailable, use manual/static verification and report limits.
5. Review the diff for accidental behavior changes, unrelated edits, and increased complexity. Do not commit unless asked.

## Refactoring choices

Extract a function/type when it names a distinct concept, separates reasons to change, enables reuse, or provides a test seam—not only to reduce line count. Keep control flow and data ownership clear. Move behavior near the invariants it relies on; remove duplication only when the rule is truly shared. Use domain types for distinct domain meanings and named constants for domain-specific values. Prefer less-indirect code over design patterns or abstractions that add indirection.

Avoid refactoring stable code without a concrete benefit, combining refactor and feature changes, or using a structural rewrite where a small additive change is safer. High-risk code with unclear behavior needs a characterization/verification strategy before restructuring.

## Completion check

- Intended behavior remains unchanged (or behavior changes are stated).
- Relevant tests/checks pass; gaps are disclosed.
- The diff is focused, readable, and simpler to reason about.
