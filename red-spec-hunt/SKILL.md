---
name: red-spec-hunt
description: >-
  Use for exploratory bug hunting: probe one plausible edge case at a time and
  fix real defects with a focused red-green loop. Use tdd for known changes.
---

# Red-spec hunt

Find defects in existing behavior, not coverage for its own sake.

- Known change: use `tdd`.
- Reported bug: use `repro`.

## Probe loop

1. Read the implementation and existing tests.
2. Choose one plausible, user-visible failure hypothesis grounded in the code, e.g.:
   - empty input
   - boundary size
   - malformed encoding
   - duplicate/order variation
   - partial data
3. State the expected contract before writing the test.
4. Add exactly one focused test through public behavior; run it alone.
5. Classify the result:
   - **Fails on the suspected behavior:** confirm it's a product-behavior assertion failure, not compilation, fixture setup, or a wrong expectation. Keep the test, make the smallest fix, rerun it plus the narrow regression suite.
   - **Passes:** no defect. Delete the test unless it records a previously undocumented contract; if kept, make the contract explicit in its name/assertion.
   - **Invalid test/setup:** fix or discard; not evidence either way.
6. Derive the next hypothesis from the code and result.
   - Don't batch probes.
   - Don't refactor unrelated code.

## Stop when

- three consecutive valid probes find no defect,
- high-risk boundaries are covered, or
- the next hypothesis is speculative or requires unsafe access.

Report which condition applied.

## Output

- A real finding requires a reproducible behavior failure.
- Final diff: confirmed fixes, focused regression tests, deliberately retained contract tests.
- Report:
  - probes run
  - findings fixed
  - checks passed
  - important untested areas
