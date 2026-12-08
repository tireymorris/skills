---
name: red-spec-hunt
description: >-
  Use for exploratory bug hunting: probe one plausible edge case at a time and
  fix real defects with a focused red-green loop. Use tdd for known changes.
---

# Red-spec hunt

Use this workflow to find defects in existing behavior, not to increase coverage for its own sake. For a known change or reported bug, use `tdd` or `repro` instead.

## Probe loop

1. Read the behavior's implementation and existing tests. Choose one plausible, user-visible failure hypothesis grounded in that code (for example: empty input, boundary size, malformed encoding, duplicate/order variation, or partial data). State the expected contract before writing the test.
2. Add exactly one focused test that exercises the hypothesis through the public behavior. Run that test alone.
3. Classify the result:
   - **Fails on the suspected behavior:** confirm the failure is an assertion about product behavior, not compilation, fixture setup, or a mistaken expectation. Keep the test, make the smallest fix, and rerun it plus the narrow regression suite.
   - **Passes:** this probe found no defect. Remove it unless it records a previously undocumented contract worth preserving; if retained, make the contract explicit in the test name/assertion.
   - **Invalid test/setup:** correct the test or discard it; do not count it as evidence either way.
4. After each probe, update the next hypothesis from what the code and result show. Do not batch probes or refactor unrelated code.
5. Stop after three consecutive valid probes find no defect, when the high-risk boundaries are covered, or when the next hypothesis is speculative or requires unsafe access. Report which stopping condition applied.

A real finding requires a reproducible behavior failure. Keep the final diff to confirmed fixes and focused regression tests, plus deliberately retained contract tests. Report probes run, findings fixed, checks passed, and important untested areas.
