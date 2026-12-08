---
name: rust-style-guide
description: Use when writing or reviewing Rust; focuses on ownership, explicit errors/states, safe code, proportionate abstractions, and concurrency lifecycles.
---

# Rust style guide

The repo's edition, MSRV, naming, and dependency conventions take precedence; otherwise use standard Rust conventions.

## Commands

- `cargo fmt --check`
- the relevant `cargo test`
- `cargo clippy --all-targets --all-features` when supported

If a command is unavailable or MSRV-incompatible, report it; don't silently skip it.

## Naming

- `snake_case`: crates, modules, functions, variables
- `UpperCamelCase`: types, traits, variants
- `SCREAMING_SNAKE_CASE`: constants, statics
- Descriptive names; no unexplained abbreviations.

## Ownership

- `&T`: read-only.
- `&mut T`: mutation.
- Owned `T`: stored, consumed, or transferred.
- Clone only when an independent owned value is required.

## Errors and state

- `Option<T>` for absence; `Result<T, E>` for recoverable failure.
- Propagate with `?`; add context at abstraction boundaries.
- `panic!`/`unwrap()` only for tests, proven invariants, or unrecoverable programmer errors; never for input or I/O failures.
- Enums/dedicated types for states beyond true/false.
- Replace boolean parameters with a named enum or separate function when it clarifies the call.

## Abstraction

- Concrete types by default; add traits/generics only for multiple implementations or reusable behavior.
- Iterators when they clarify a transformation; loops when they clarify state or early exits.
- Use the smallest design that satisfies the caller's contract; don't add abstraction just to avoid a short clone or loop.

## Concurrency

- Keep `Rc`/`Arc`, interior mutability, and locks local to code that needs them.
- For spawned work, define who cancels it, waits for it, and observes its errors.

## Docs and unsafe

- `///` docs on public APIs when callers need contract, panic, error, or safety info.
- Every `unsafe` operation gets a `// SAFETY:` comment stating the invariant that makes it valid.
- Keep unsafe blocks minimal.

## Review checklist

- ownership and lifetimes
- public API clarity
- error paths
- panic sites
- integer conversions
- unsafe invariants
- task/thread cleanup
