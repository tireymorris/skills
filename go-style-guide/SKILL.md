---
name: go-style-guide
description: Use when writing or reviewing Go; emphasizes idiomatic tools, simple control flow, explicit errors, small interfaces, and clear concurrency ownership.
---

# Go style guide

The repo's Go version, package layout, and conventions take precedence; otherwise use these defaults.

After changes:

- `gofmt` changed files
- `go test ./path/to/package`
- `go vet ./path/to/package` when available

## Naming

- Package names: short, lowercase, no underscores.
- Don't repeat the package name in exported identifiers (`http.Server`, not `http.HTTPServer`).
- MixedCaps, not underscores.
- Export only identifiers needed for the public API.

## Design

- Keep packages and functions focused.
- Use the zero value when valid and intentional.
- Standard library first; add a dependency only when it materially reduces complexity or provides required behavior.

## Errors

- Handle each error once:
  - return it to a caller that can act, or
  - wrap with `%w` when callers need `errors.Is`/`errors.As`.
- Don't log and return the same error unless both are deliberately required.
- Don't panic for expected input, I/O, or cancellation failures.

## Interfaces

- Define in the consuming package, with only the methods it needs.
- Return concrete types by default.
- Never use `*interface`.

## Context

- First parameter in request-scoped functions.
- Never store it in a struct, pass `nil`, or use it for optional parameters.
- Propagate cancellation and deadlines downstream.

## Concurrency

- For every goroutine, define:
  - owner
  - termination condition
  - cancellation path
  - error/result collection
- No fire-and-forget goroutines unless intentionally process-wide and documented.
- Protect shared mutable state with a clear synchronization strategy.

## Data and resources

- Slices and maps reference mutable storage:
  - copy at API boundaries that promise isolation
  - otherwise document shared mutation
- `defer` the release immediately after successful acquisition.

## Tests

- Table-driven tests for multiple input/output cases of one behavior; descriptive subtest names.
- Test observable behavior, not private implementation.

## Review checklist

- formatting
- package and exported names
- every error path
- context cancellation
- goroutine shutdown
- shared slice/map mutation
- resource cleanup

Use `staticcheck` only if the repo already has it or the user requests it.
