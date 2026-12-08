---
name: tdd
description: Default for behavior changes and bug fixes when an automated test can express the contract; adapt when test-first is impractical or contrary to the user's scope.
---

# TDD

Test-first for behavior changes and bug fixes an automated test can express.

- Exploratory hunting in existing behavior: use `red-spec-hunt`.
- Don't discard working code because its test came after.

## Red–green–refactor

1. **Contract:** identify the input/precondition and externally observable expected result. Find the existing test location and command.
2. **Red:** add one focused test; run it alone.
   - It must fail because the behavior is absent or wrong.
   - Compile errors, broken fixtures, or unrelated failing assertions are not valid red; fix the test/setup first.
3. **Green:** make the smallest production change that passes. No unrelated cleanup or speculative behavior.
4. **Verify:**
   1. rerun the new test
   2. run the narrow relevant suite
   3. run the repo's required formatter/linter/checks
   4. record skipped checks and why
5. **Refactor:** only after green; preserve the contract; rerun the same checks.

## Test design

- Assert public behavior and boundary effects; assert private call sequences only when they are the contract.
- Use real components for the behavior under test; mock only external boundaries.
- Never let a mock replace the behavior the test claims to verify.
- Add boundary/error cases only when the contract or risk requires.
- If behavior is unclear, inspect callers/docs, then ask or state the assumption before encoding it.

## Exceptions

- Generated files, config-only changes, or no practical automated test: use the closest static/manual check and report what it doesn't prove.
- State explicitly when work wasn't test-first.
- Respect user scope and repo conventions.
- For test-double failure modes, see `testing-anti-patterns.md`.
