---
name: tdd
description: Default for behavior changes and bug fixes when a useful automated test can express the contract; adapt when test-first is impractical or contrary to the user's scope.
---

# TDD

Use test-first for behavior changes and bug fixes when an automated test can express the contract. For exploratory hunting in existing behavior, use `red-spec-hunt`. Do not discard working code just because its test was written later.

## Red–green–refactor procedure

1. **State the contract:** identify the input/precondition and externally observable expected result. Find the existing test location and test command before adding a test.
2. **Red:** add one focused test for that contract and run it alone. Confirm it fails because the behavior is absent or wrong. A compile error, broken fixture, or failing unrelated assertion is not a valid red result; fix the test/setup first.
3. **Green:** make the smallest production change that satisfies the test. Do not bundle unrelated cleanup or speculative behavior.
4. **Verify:** rerun the new test, then the narrow relevant test suite. Run formatter/linter or other checks required by the repository. Record any skipped check and why.
5. **Refactor:** only after tests pass, improve structure without changing the contract. Rerun the same checks after refactoring.

## Test design and exceptions

- Assert public behavior and boundary effects; avoid asserting private call sequences unless those are the contract.
- Use real components for the behavior under test. Mock only external boundaries, and do not let a mock replace the behavior the test claims to verify.
- Add boundary/error cases when required by the stated contract or risk; avoid unrelated coverage expansion.
- If behavior is unclear, inspect callers/docs and ask or state the assumption before locking it into a test.
- For generated files, configuration-only changes, or behavior with no practical automated test, use the closest static/manual check and report what it does not prove. State explicitly when work was not test-first.
- Respect user scope and repository conventions. For test-double failure modes, consult `testing-anti-patterns.md` if present.
