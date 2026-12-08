---
name: tautology-hunt
description: >-
  Audit tests for self-reference and low ability to detect incorrect behavior.
  Probe one suspicious test at a time; strengthen it only when a plausible
  incorrect implementation demonstrates the gap. Use for test-quality audits,
  not ordinary feature implementation.
---

# Tautology hunt

Find tests that pass without independently checking the behavior they claim to protect. A test is not tautological only because it is simple, duplicates a value, or tests an implementation detail; show a concrete way an incorrect behavior could survive it.

## Hunt loop

1. Pick one test or tightly related test group. Read both the test and the behavior it is supposed to verify; identify the external contract or invariant.
2. Look for circular or vacuous oracles: expected values computed by the code under test, assertions that only confirm a call with the same supplied input, mocks that replace the behavior being claimed, weak checks (`truthy`, non-null, call count) that accept wrong results, or fixtures/constants that share the implementation's source of truth.
3. Form one plausible incorrect implementation (a **mutant**) that violates the contract: ignore a filter, reverse an order, drop a field, mishandle a boundary, or return the wrong result.
4. Prefer an existing mutation-testing tool. Otherwise, reason from the test or make a minimal temporary mutation only in an isolated clean worktree/copy. Never overwrite user changes, commit a mutant, or leave production code changed.
5. Run the focused test against the mutant. If it still passes, the test has demonstrated a blind spot. If it fails, that mutant is killed; record the result and try another high-value hypothesis only if warranted.
6. Strengthen a surviving test with an independent, behavior-focused oracle and realistic discriminating inputs. Run it against both the intended implementation and the mutant: it must pass the former and fail the latter. Keep only changes that detect the targeted incorrect behavior.
7. Repeat one probe at a time. Stop when high-risk behavior is protected, mutants are killed, or remaining hypotheses are speculative.

## Good oracles

- Derive expected behavior from a requirement, invariant, public contract, or independently specified example—not by calling the implementation under test to calculate the expected result.
- Assert meaningful results, state transitions, or externally visible effects. Use inputs that distinguish correct behavior from plausible mistakes.
- Use real collaborators for the behavior under test; mock external boundaries when useful, but don't mock away the subject and then assert the mock did what it was told.
- Avoid overspecifying private structure. A test can be implementation-aware without being tautological if it would fail for a relevant regression.

## Report

For each finding, give the test location, claimed contract, surviving mutant/counterexample, and the smallest useful test improvement. Separate confirmed blind spots from suspicions; report commands/tools used and any untested risks. Do not change production behavior or delete tests as part of this audit unless the user asks.
