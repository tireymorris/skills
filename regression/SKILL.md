---
name: regression
description: >-
  Check whether a change broke existing behavior by tracing affected paths and
  comparing affected flows with a known-good baseline. Use for regression
  reviews of PRs, branches, or releases; report evidence and limits.
---

# Regression check

Determine whether a change has caused existing behavior to fail. Focus on changed code and the paths it can affect; this is not a general code review, a single-bug reproduction, or a request to fix issues.

## Map the change

1. Inspect the diff, stated intent, relevant CI, and target branch. Establish the baseline commit and changed revision when possible. Do not merge, rebase, reset, or alter the checkout without authorization.
2. Trace the changed entry points through important callers, data transformations, state transitions, and user-visible or external boundaries. Read relevant tests and contracts; use a small, bounded code map rather than cataloging the whole repository.
3. Identify existing behavior most at risk: directly changed behavior, adjacent callers/consumers, persisted state, compatibility, and high-impact edge cases. Prioritize a few representative flows and state what you are not covering.

## Compare behavior

- Prefer running the same focused checks or user flows against both the changed revision and a safe known-good baseline. Keep inputs, setup, and environment as comparable as practical; state any differences.
- Use existing automated tests and CI as evidence, not proof by themselves. For UI/workflow changes that affect user-visible behavior, exercise real interactions where available and check consequential saved state. Scripted setup is fine if identified.
- Use safe, synthetic data. Avoid production mutations and external side effects unless explicitly requested. Use screenshots or video only when they materially strengthen evidence; protect private data.
- If a baseline cannot be tested, distinguish a confirmed regression from a suspected risk or a new-code bug. Reproduction on the changed revision alone does not establish that behavior used to work.
- Do not fix findings unless asked. For one reported symptom, use `repro`; for general changed-behavior validation without a baseline comparison, use `verify`.

## Report

Lead with a calibrated result: **regression found**, **no regression observed in tested scope**, or **inconclusive**. For each finding, include severity, affected behavior, concise reproduction steps, expected vs actual, baseline and changed-revision evidence, and whether it is confirmed or suspected. Summarize flows/checks covered, gaps, environment differences, and cleanup. Never claim that there are no regressions without describing the evidence and its limits.
