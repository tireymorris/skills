---
name: workflow
description: Choose and sequence the general engineering skills for a task. Use when planning a feature, bug fix, refactor, investigation, or validation; invoke only the steps that fit.
---

# Workflow guide

Route work to the smallest set of skills needed for the task. This is a map, not a mandatory checklist: skip steps that do not fit, avoid duplicate validation, and follow the user's scope. The specialist skill owns its detailed procedure.

## Choose a path

- **Known feature or behavior change:** use `/code-map` if the relevant area is unfamiliar, then `/tdd` when an automated test can express the contract. Use `/tautology-hunt` when the test protects a subtle, high-impact, or easily-misimplemented rule. Finish with `/verify` at a depth matched to the change's impact and risk.
- **One reported bug:** use `/repro` to confirm the symptom. If asked to fix it, use `/tdd` for the fix and `/verify` for the changed flow. If the behavior or cause is still unclear, investigate with `/red-spec-hunt` before implementing. Use `/regression` when the question is whether the behavior changed relative to a known-good baseline.
- **Exploratory defect hunt:** use `/red-spec-hunt` to probe one plausible failure at a time. For a confirmed finding, preserve a failing test that covers the defect, fix it with a focused red-green loop (or `/tdd` for a known change), then run relevant regression checks. Report unconfirmed or speculative findings separately.
- **Refactor:** use `/code-map` if needed, establish the behavior and checks that protect it, then use `/refactor` with `/clean-code` as design guidance. Use `/regression` when a known-good baseline can be compared; use `/verify` for changed flows with user impact not covered by that comparison. Do not mix unrelated behavior changes into the refactor.
- **Validate a change or PR:** use `/verify` for risk-based validation of changed behavior with user impact. Use `/regression` specifically when comparison with a known-good baseline is part of the question. Use `/repro` for one reported symptom, not as a substitute for broad validation.
- **Audit test strength:** use `/tautology-hunt` on a selected test or related group. If it exposes a gap, strengthen the test and verify the resulting change; use `/tdd` when implementing behavior under a clarified contract.

## Supporting skills

- Apply a relevant language or library guide, such as `/c-style-guide` or `/clay`, when its technology is involved. `/clean-code` is general design guidance; `/refactor` is the safe structural-change process.
- Use `/screenshot` or `/video` only when visual state, timing, animation, or multi-step behavior benefits from evidence. They capture evidence; the task skill determines what to test.
- Use tool-specific skills such as `/gh-cli` or `/commit` when the task involves those operations. Do not push, publish, or make other external changes unless asked.

## Keep the handoffs clear

- `/red-spec-hunt` is for uncertain behavior; `/tdd` is for a known contract or confirmed defect.
- `/repro` confirms one report without fixing it; `/verify` checks changed behavior flows with user impact; `/regression` compares existing behavior against a known-good baseline.
- `/clean-code` gives design principles; `/refactor` gives a process for preserving behavior while changing structure.
- Tests and CI are evidence, not proof by themselves. State what was covered, what was skipped, and why; never claim exhaustive confidence without evidence.
