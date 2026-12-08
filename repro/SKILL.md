---
name: repro
description: Reproduce one reported bug faithfully and safely, then report exact steps, evidence, and gaps without fixing it unless asked. Use verify for broad changed-behavior validation or regression for baseline comparisons.
---

# Reproduce a bug

Reproduce one reported symptom without fixing it. This is not root-cause analysis or broad regression testing. Use `verify` for validation of changed behavior; use `regression` to compare against a known-good baseline.

## Procedure

1. Write down the reported expected result, observed result, exact steps, inputs, environment/version, and frequency. Mark each missing item as unknown; do not silently invent it.
2. Inspect the smallest likely code path and its prerequisites. Record the current branch/commit and relevant configuration. Do not alter application code to force reproduction.
3. Choose the closest safe environment: local/test first, staging only if authorized. Use synthetic data; do not trigger production writes, payments, messages, or irreversible actions.
4. Execute the reported steps once without changing them. Record the actual result and evidence. If timing or nondeterminism is plausible, repeat the same sequence once. If it still differs, change only one plausible prerequisite per follow-up attempt; stop after two such variations and report the gap rather than guessing.
5. If it reproduces, repeat the successful sequence once and remove irrelevant setup steps while preserving the failure. Do not infer root cause or regression from reproduction alone. Compare a baseline only if one is identified and comparison is safe.
6. Restore temporary state, remove test artifacts, and list anything that could not be restored. Do not fix unless asked.

## Report format

Start with exactly one status: **Reproduced**, **Not reproduced**, or **Partially reproduced**. Then provide: environment/commit; shortest steps; expected versus observed; evidence path or test output; assumptions and deviations; supported cause (or “unknown”); cleanup performed; and remaining gaps. A failed reproduction does not prove the report false. Use `screenshot` or `video` only when it adds evidence and the capture path is available.
