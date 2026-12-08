---
name: regression
description: >-
  Check whether a change broke existing behavior by tracing affected paths and
  comparing affected flows with a known-good baseline. Use for regression
  reviews of PRs, branches, or releases; report evidence and limits.
---

# Regression check

Determine whether a change broke existing behavior.

- Scope: changed code and the paths it affects.
- Not: general code review, single-bug reproduction, or fixing.

## Map the change

1. Inspect the diff, stated intent, relevant CI, and target branch.
2. Establish the baseline commit and changed revision when possible.
3. Don't merge, rebase, reset, or alter the checkout without authorization.
4. Trace changed entry points through callers, data transformations, state transitions, and user-visible/external boundaries.
5. Read relevant tests and contracts. Keep the code map small and bounded.
6. Identify at-risk behavior:
   - directly changed behavior
   - adjacent callers/consumers
   - persisted state
   - compatibility
   - high-impact edge cases
7. Prioritize a few representative flows; state what's not covered.

## Compare behavior

- Run the same focused checks/flows on the changed revision and a safe known-good baseline.
  - Keep inputs, setup, and environment comparable.
  - State any differences.
- Tests and CI are evidence, not proof.
- UI/workflow changes: use real interactions where available and check consequential saved state. Scripted setup is fine if identified.
- Use safe synthetic data. No production mutations or external side effects unless requested.
- Screenshots/video only when they strengthen evidence; protect private data.
- Without a testable baseline, distinguish confirmed regression vs. suspected risk vs. new-code bug. Reproducing on the changed revision alone doesn't prove it used to work.
- Don't fix findings unless asked.
- Related skills:
  - `repro`: one reported symptom
  - `verify`: changed-behavior validation without baseline comparison

## Report

Lead with one result:

- **regression found**
- **no regression observed in tested scope**
- **inconclusive**

Per finding:

- severity
- affected behavior
- reproduction steps
- expected vs. actual
- baseline and changed-revision evidence
- confirmed or suspected

Summary: flows/checks covered, gaps, environment differences, cleanup.

Never claim no regressions without describing the evidence and its limits.
