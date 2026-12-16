---
name: verify
description: >-
  Risk-based verification of a change through affected user flows, including
  regression checks against a known-good baseline. Use for /verify, PR, branch,
  release, or feature validation, manual verification, and "did this break
  anything?". Report evidence and gaps; don't imply exhaustive proof.
---

# Verification

Check that a change works and didn't break existing behavior. For a single reported bug, use `repro`. Not general code review; don't fix findings unless asked.

- Scale depth to impact, reach, and environment.
- Tests and CI are evidence, not proof or a substitute for checking affected user flows.

## Plan

1. Inspect the diff, stated intent, and target branch. Check linked context, CI, and merge state when they affect the plan.
2. Trace changed entry points through consequential callers/consumers, data transformations, state transitions, and user-visible/external boundaries. Read relevant tests and contracts. Keep the map small; don't access sensitive production data for completeness.
3. Identify at-risk behavior: directly changed behavior, adjacent callers, persisted state, compatibility, high-impact edge cases.
4. Pick the highest-risk reachable flows with representative roles/data. For user-visible UI/workflow changes, list them by actor, entry point, lifecycle/state, edge, and rollout. Small/non-UI changes need no matrix. Note exclusions.
5. Decide whether a baseline is needed: yes when the question is whether something used to work. Establish the baseline commit and changed revision.
6. Prepare safe synthetic data, only the needed app components, and a record of state you may alter.

Don't merge, rebase, reset, or alter the checkout without authorization; if the branch is behind, consider the merge result. No production mutations or external side effects unless requested.

## Exercise

- Use real clicks/typing/reload for user-flow proof. Scripted setup is fine if identified.
- Verify user-visible outcomes and affected saved state: reload/reopen after saves, and follow created/edited data into the next consequential user step when relevant.
- Use production-shape evidence only when already available and safe.
- Use `screenshot`/`video` only when they add evidence; follow those skills; protect private data.

## Compare with a baseline

- Run the same focused checks/flows on the changed revision and a safe known-good baseline. Keep inputs, setup, and environment comparable; state any differences.
- Without a testable baseline, report a suspected regression, not a confirmed one. Reproducing on the changed revision alone doesn't prove it used to work.

## Classify findings

- **regression:** confirmed (baseline worked) or suspected (no baseline)
- **new-code bug**
- **edge-case risk**
- **pre-existing**
- **intended**

## Report and cleanup

Lead with a verdict: verified for tested scope, verified with caveats, or not verified / concerns found. For a regression check, lead with: regression found, no regression observed in tested scope, or inconclusive. Recommend merge safety only when evidence supports it. State:

- per finding: class, severity, affected behavior, reproduction steps, expected vs. actual, evidence (from both revisions when compared)
- flows covered, which used real interaction, any baseline comparison and environment differences
- gaps and likely impact (don't chase exhaustive coverage)
- test data, tabs, or environment changes left behind; restore what you changed

Never claim "no bugs" or "no regressions" without the evidence and its limits.
