---
name: verify
description: >-
  Risk-based verification of a change through affected user flows. Use
  for /verify, PR or feature validation, and manual verification.
  Report evidence and gaps; don't imply exhaustive proof.
---

# Verification

Build confidence in changed behavior through realistic user interaction. Scale depth to impact, reach, and environment; automated tests/CI are inputs, not substitutes for checks of affected user flows.

## Plan

1. Inspect the relevant diff and claims; check linked context, CI, and merge state when they affect the test plan.
2. Trace the changed entry points and consequential callers/consumers. Prioritize reachable, high-risk paths and representative roles/data; don't map the entire codebase by default or access sensitive production data for completeness.
3. For UI/workflow changes that affect user-visible behavior, list the highest-risk flows and conditions (actor, entry point, lifecycle/state, edge, rollout). Cover the changed path and high-impact combinations; note exclusions. Small/non-UI changes need no exhaustive matrix.
4. Use safe test data. Start only needed app components. Record state you may alter; avoid external side effects unless explicitly requested.

## Exercise and compare

- Use real clicks/typing/reload for user-flow proof; scripted setup is fine if identified.
- Verify user-visible outcomes and saved state affected by the change. Reload/reopen after saves; follow created/edited data into the next consequential user step when relevant.
- Compare against a baseline when assessing regressions and when comparison is safe and comparable. If unavailable, distinguish a new-code bug from a confirmed regression. Consider the merge result if the branch is behind, but do not merge/rebase/alter checkout without authorization.
- Use production-shape evidence only when already available and safe. Use screenshots/video only when they add evidence; follow those skills and protect private data.

Classify findings as **regression** (baseline worked), **new-code bug**, **edge-case risk**, **pre-existing**, or **intended**. Give concise reproduction steps and expected/actual results.

## Report and cleanup

Lead with a calibrated verdict: verified for tested scope, verified with caveats, or not verified/concerns found. Recommend merge safety only when evidence supports it. State:

- Findings, severity, steps, and evidence.
- Flows covered, which used real interaction, and any baseline comparison.
- Gaps not covered and their likely impact; don't chase exhaustive coverage indefinitely.
- Test data, tabs, or environment changes left behind; restore what you changed.

Never claim “no bugs” without describing the evidence and its limits. For a single reported bug reproduction, use `repro`; `screenshot` and `video` are optional evidence helpers.
