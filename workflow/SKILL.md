---
name: workflow
description: Choose and sequence the general engineering skills for a task. Use when planning a feature, bug fix, refactor, investigation, or validation; invoke only the steps that fit.
---

# Workflow guide

Route work to the smallest set of skills needed.

- This is a map, not a checklist; skip steps that don't fit.
- Avoid duplicate validation.
- Follow the user's scope.
- Specialist skills own their detailed procedures.

## Paths

### Known feature or behavior change

1. `/code-map` if the area is unfamiliar.
2. `/tdd` when an automated test can express the contract.
3. `/tautology-hunt` when the test protects a subtle, high-impact, or easily misimplemented rule.
4. `/verify`, with depth matched to impact and risk.

### One reported bug

1. `/repro` to confirm the symptom.
2. If behavior or cause is unclear: `/red-spec-hunt` before implementing.
3. If asked to fix: `/tdd` for the fix, then `/verify` for the changed flow.

Use `/regression` when the question is whether behavior changed vs. a known-good baseline.

### Exploratory defect hunt

1. `/red-spec-hunt`, one plausible failure at a time.
2. For a confirmed finding: keep a failing test covering it; fix with a focused red-green loop (or `/tdd` for a known change).
3. Run relevant regression checks.

Report unconfirmed/speculative findings separately.

To hunt and fix a whole feature area unattended, with Linear tickets and draft PRs: `/bug-hunt <area>`. Add `--dry-run` to keep everything local.

### Refactor

1. `/code-map` if needed.
2. Establish the behavior and the checks that protect it.
3. `/refactor`, with `/clean-code` for design.
4. `/regression` when a known-good baseline can be compared; `/verify` for user-impacting changed flows that comparison misses.

No unrelated behavior changes.

### Validate a change or PR

- `/verify`: risk-based validation of user-impacting changed behavior.
- `/regression`: when baseline comparison is part of the question.
- `/repro`: one reported symptom; not a substitute for broad validation.

### Audit test strength

1. `/tautology-hunt` on a selected test or related group.
2. If it exposes a gap, strengthen the test and verify the change.
3. `/tdd` when implementing behavior under a clarified contract.

## Supporting skills

- Language/library guides (e.g., `/c-style-guide`, `/clay`) when that technology is involved.
- `/screenshot`/`/video` only when visual state, timing, animation, or multi-step behavior benefits from evidence; the task skill decides what to test.
- Tool skills (`/gh-cli`, `/commit`, `/create-pr`) for those operations.
- `/rewrite` to condense skills, docs, or other long prose.
- Don't push, publish, or make external changes unless asked.

## Handoffs

| Skill | Use for |
|---|---|
| `/red-spec-hunt` | uncertain behavior |
| `/bug-hunt` | autonomous find-ticket-fix loop over a feature area |
| `/tdd` | known contract or confirmed defect |
| `/repro` | confirming one report, without fixing |
| `/verify` | user-impacting changed flows |
| `/regression` | comparison against a known-good baseline |
| `/clean-code` | design principles |
| `/refactor` | behavior-preserving structural change process |

Tests and CI are evidence, not proof. State what was covered, what was skipped, and why; never claim exhaustive confidence without evidence.
