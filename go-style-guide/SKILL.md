---
name: go-style-guide
description: Use when writing or reviewing Go; emphasizes idiomatic tools, simple control flow, explicit errors, small interfaces, and clear concurrency ownership.
---

# Go style guide

Follow the repository's Go version, package layout, and local conventions. If none exist, use the defaults below. Run `gofmt` on changed Go files and test the affected package (`go test ./path/to/package`); run `go vet ./path/to/package` when available.

## Defaults

- Use short, lowercase package names without underscores; avoid package-name repetition in exported identifiers (for example, `http.Server`, not `http.HTTPServer`). Use MixedCaps for Go identifiers, not underscores. Export only identifiers that form a needed public API.
- Keep packages and functions focused. Prefer the zero value when it is valid and intentional. Use the standard library before adding a dependency; add one only when it materially reduces complexity or provides required behavior.
- Handle each error once. Return it to a caller that can act, or add context with `%w` when callers need `errors.Is`/`errors.As`; do not log and then return the same error unless both actions are deliberately required. Do not panic for expected input, I/O, or cancellation failures.
- Define an interface in the package that consumes it, keep it to the methods that consumer needs, and return concrete types by default. Do not use `*interface`.
- Put `context.Context` first in a request-scoped function signature. Do not store it in a struct, pass `nil`, or use it for optional parameters. Propagate cancellation and deadlines to downstream work.
- For every goroutine, identify its owner, termination condition, cancellation path, and how errors/results are collected. Do not start fire-and-forget goroutines unless their lifetime is intentionally process-wide and documented. Protect shared mutable state with a clear synchronization strategy.
- Treat slices and maps as references to mutable storage. Copy them when crossing an API boundary that promises isolation; otherwise document shared mutation. Use `defer` immediately after successful acquisition of a resource that must be released.
- Prefer table-driven tests when the same behavior has several input/output cases; use subtests with descriptive names. Test externally observable behavior rather than private implementation details.

## Review checklist

Check formatting, package and exported names, each error path, context cancellation, goroutine shutdown, shared slice/map mutation, and resource cleanup. Use `staticcheck` only if the repository already has it or the user requests it.
