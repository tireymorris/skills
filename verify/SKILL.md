---
name: verify
description: >-
  Risk-based verification of a change through affected user flows. Use
  for /verify, PR or feature validation, and manual verification.
  Report evidence and gaps; don't imply exhaustive proof.
---

# Verification

Build confidence in changed behavior through realistic user interaction.

- Scale depth to impact, reach, and environment.
- Automated tests/CI are inputs, not substitutes for checking affected user flows.

## Plan

1. Inspect the diff and claims. Check linked context, CI, and merge state when they affect the plan.
2. Trace changed entry points and consequential callers/consumers.
   - Prioritize reachable, high-risk paths and representative roles/data.
   - Don't map the whole codebase or access sensitive production data for completeness.
3. For user-visible UI/workflow changes, list the highest-risk flows and conditions:
   - actor
   - entry point
   - lifecycle/state
   - edge
   - rollout

   Cover the changed path and high-impact combinations; note exclusions. Small/non-UI changes need no matrix.
4. Prepare:
   - safe test data
   - only the needed app components
   - a record of state you may alter
   - no external side effects unless requested

## Exercise and compare

- Real clicks/typing/reload for user-flow proof; scripted setup is fine if identified.
- Verify user-visible outcomes and affected saved state:
  - reload/reopen after saves
  - follow created/edited data into the next consequential user step when relevant
- Compare against a baseline for regressions when safe and comparable; otherwise distinguish new-code bug from confirmed regression.
- If the branch is behind, consider the merge result; don't merge/rebase/alter the checkout without authorization.
- Use production-shape evidence only when already available and safe.
- Screenshots/video only when they add evidence; follow those skills; protect private data.

Classify findings:

- **regression** (baseline worked)
- **new-code bug**
- **edge-case risk**
- **pre-existing**
- **intended**

Include reproduction steps and expected/actual results.

## Report and cleanup

Lead with a verdict:

- verified for tested scope
- verified with caveats
- not verified / concerns found

Recommend merge safety only when evidence supports it. State:

- findings, severity, steps, evidence
- flows covered, which used real interaction, any baseline comparison
- gaps and likely impact (don't chase exhaustive coverage)
- test data, tabs, or environment changes left behind; restore what you changed

Never claim "no bugs" without the evidence and its limits.

Related: `repro` for a single reported bug; `screenshot`/`video` as optional evidence helpers.
