---
name: tautology-hunt
description: >-
  Audit tests for self-reference and low ability to detect incorrect behavior.
  Probe one suspicious test at a time; strengthen it only when a plausible
  incorrect implementation demonstrates the gap. Use for test-quality audits,
  not ordinary feature implementation.
---

# Tautology hunt

Find tests that pass without independently checking the behavior they claim to protect.

- Simple tests, duplicated values, or implementation-detail tests are not tautological by themselves.
- Show a concrete way incorrect behavior survives the test.

## Hunt loop

1. Pick one test or tightly related group. Read the test and the behavior; identify the external contract or invariant.
2. Look for circular or vacuous oracles:
   - expected values computed by the code under test
   - assertions that only confirm a call with the same supplied input
   - mocks replacing the claimed behavior
   - weak checks (truthy, non-null, call count) that accept wrong results
   - fixtures/constants sharing the implementation's source of truth
3. Form one plausible **mutant** that violates the contract, e.g.:
   - ignore a filter
   - reverse an order
   - drop a field
   - mishandle a boundary
   - return the wrong result
4. Apply the mutant:
   - Prefer an existing mutation-testing tool.
   - Otherwise reason from the test, or mutate minimally and temporarily in an isolated clean worktree/copy.
   - Never overwrite user changes, commit a mutant, or leave production code changed.
5. Run the focused test against the mutant:
   - Passes → blind spot confirmed.
   - Fails → mutant killed; record it; try another high-value hypothesis only if warranted.
6. Strengthen a surviving test with an independent, behavior-focused oracle and discriminating inputs.
   - It must pass on the real implementation and fail on the mutant.
   - Keep only changes that detect the targeted incorrect behavior.
7. Repeat one probe at a time. Stop when high-risk behavior is protected, mutants are killed, or remaining hypotheses are speculative.

## Good oracles

- Derive expectations from a requirement, invariant, public contract, or independent example; never by calling the implementation under test.
- Assert results, state transitions, or externally visible effects.
- Use inputs that distinguish correct behavior from plausible mistakes.
- Use real collaborators for the behavior under test; mock only external boundaries.
- Never mock the subject and then assert the mock did what it was told.
- Don't overspecify private structure. An implementation-aware test isn't tautological if it fails on a relevant regression.

## Report

Per finding:

- test location
- claimed contract
- surviving mutant/counterexample
- smallest useful test improvement

Also:

- separate confirmed blind spots from suspicions
- commands/tools used
- untested risks

Don't change production behavior or delete tests unless asked.
