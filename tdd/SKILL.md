---
name: tdd
description: Default for behavior changes and bug fixes when an automated test can express the contract. Strict red-green-refactor, one behavioral spec at a time, each spec written before any solution design or production code.
---

# TDD

Strict red–green–refactor for behavior changes and bug fixes an automated test can express. Exploratory hunting in existing behavior: use `red-spec-hunt`.

## Order of work

1. **List the behaviors, not the design.** From the request alone, write a short list of observable outcomes ("when the party outgrows the chosen package, no package is selected"). No file names, functions, props, or data shapes. If a behavior is unclear, ask or state the assumption before encoding it.
2. **Find only the harness.** Read existing specs to learn the test location, render/fixture helpers, and run command. Read production code only as far as the public entry point the spec drives (props, params, routes, events) — not to plan the change.
3. **Loop one behavior at a time** (below). Never write a second spec before the first is green and refactored.
4. **Finish:** run the narrow relevant suite and the repo's formatter/linter/checks; record anything skipped and why.

The design comes out of the specs, not before them. If you catch yourself planning the implementation, writing production code, or adding more than one spec before seeing red — stop, stash or revert that code, and restart at red.

## The loop

1. **Red** — write ONE spec for the next behavior on the list. Run it alone.
   - It must fail on an assertion about the missing or wrong behavior. A load error, missing fixture, typo, or unrelated failure is not red: fix the spec and rerun.
   - If it already passes, the behavior exists: keep it only if it guards something no other spec does; otherwise delete it.
2. **Green** — add the least production code that makes that spec pass. A hard-coded value, a single branch, or an obvious shortcut is fine; the next spec forces generality. Don't add code for behaviors further down the list.
3. **Refactor** — with everything green, remove duplication and clarify names in code and spec. Behavior doesn't change; rerun the spec and its neighbors.
4. Repeat with the next behavior.

## Writing behavioral specs

- Drive the entry point a user or caller uses; assert what they observe: rendered text, emitted events, response body/status, state read back through the public API.
- The spec must survive any reasonable reimplementation. Litmus: if the internals were rewritten (different helpers, state shape, file split) with the same behavior, would it still pass? If not, it's coupled to the implementation.
- Don't assert private functions, internal state, call sequences, CSS classes as outcomes, or translation lookups. Use literal expected values.
- Use real components for the behavior under test; mock only external boundaries (network, time, third-party services), never the behavior the spec claims to verify.
- Before mocking a dependency, check whether the spec relies on its side effects; if so, mock a lower level or don't mock it.
- Give a mock the full shape of the real response, including fields consumed downstream.
- Never add production methods only tests use; put that code in test helpers.
- One behavior per spec, named as the behavior ("drops a package the party outgrows"), not the mechanism.
- Add boundary/error cases only when the contract or risk requires them, each through its own red–green cycle.

## Bug fixes

Reproduce first: a spec that fails on the reported symptom, written before reading the fix site. Then green and refactor as above.

## Report

For each cycle: the spec, why it was red (the actual failure message), and the change that turned it green. Then the suites and linters run, and any checks skipped and why.

## Exceptions

- No practical automated test (generated files, config-only, pure styling): say so up front, use the closest static/manual check, and report what it doesn't prove.
- If any production code was written without a failing spec first, say so explicitly in the report — never present it as test-first.
- Respect user scope and repo conventions.
