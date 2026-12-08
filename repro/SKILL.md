---
name: repro
description: Reproduce one reported bug faithfully and safely, then report exact steps, evidence, and gaps without fixing it unless asked. Use verify for broad changed-behavior validation or regression for baseline comparisons.
---

# Reproduce a bug

Reproduce one reported symptom without fixing it.

- Not root-cause analysis or broad regression testing.
- `verify`: changed-behavior validation.
- `regression`: baseline comparison.

## Procedure

1. Record from the report: expected result, observed result, exact steps, inputs, environment/version, frequency. Mark missing items "unknown"; don't invent them.
2. Inspect the smallest likely code path and its prerequisites.
   - Record current branch/commit and relevant config.
   - Don't alter application code to force reproduction.
3. Environment:
   - local/test first; staging only if authorized
   - synthetic data only
   - no production writes, payments, messages, or irreversible actions
4. Run the reported steps once, unchanged; record the result and evidence.
   - If timing/nondeterminism is plausible, repeat once.
   - If still different, vary one plausible prerequisite per attempt; stop after two variations and report the gap.
5. If reproduced:
   - repeat the successful sequence once
   - strip irrelevant setup while preserving the failure
   - don't infer root cause or regression from reproduction alone
   - compare a baseline only if one is identified and comparison is safe
6. Restore temporary state, remove test artifacts, and list anything not restored.
7. Don't fix unless asked.

## Report

Start with one status: **Reproduced**, **Not reproduced**, or **Partially reproduced**. Then:

- environment/commit
- shortest steps
- expected vs. observed
- evidence path or test output
- assumptions and deviations
- supported cause, or "unknown"
- cleanup performed
- remaining gaps

Notes:

- A failed reproduction doesn't prove the report false.
- Use `screenshot`/`video` only when they add evidence and a capture path exists.
