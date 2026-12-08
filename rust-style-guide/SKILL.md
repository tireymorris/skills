---
name: rust-style-guide
description: Use when writing or reviewing Rust; focuses on ownership, explicit errors/states, safe code, proportionate abstractions, and concurrency lifecycles.
---

# Rust style guide

Follow the repository's Rust edition, MSRV, naming, and dependency conventions. If none are established, use standard Rust conventions and the commands below.

## Defaults

- Name crates/modules/functions/variables `snake_case`, types/traits/variants `UpperCamelCase`, and constants/statics `SCREAMING_SNAKE_CASE`. Use descriptive names; avoid unexplained abbreviations.
- Run `cargo fmt --check`, the relevant `cargo test` command, and `cargo clippy --all-targets --all-features` when supported by the project. If a command is unavailable or incompatible with the MSRV, report that instead of silently skipping it.
- For input parameters, use `&T` for read-only borrowing, `&mut T` for mutation, and owned `T` when the function stores, consumes, or transfers ownership. Clone only when an independent owned value is actually needed.
- Represent absence with `Option<T>` and recoverable failure with `Result<T, E>`. Use `?` to propagate; attach context at abstraction boundaries. Reserve `panic!`/`unwrap()` for tests, proven invariants, or unrecoverable programmer errors—not ordinary input or I/O failures.
- Use enums or dedicated types for states with more than a simple true/false meaning. Avoid boolean parameters when a named enum or separate function would make a call's meaning clearer.
- Prefer concrete types. Add a trait or generic only when multiple implementations or reusable behavior justify it. Use iterators when they make a transformation clearer; use loops when they make state or early exits clearer.
- Keep shared ownership (`Rc`/`Arc`), interior mutability, and locks local to code that needs them. For spawned work, define who cancels it, waits for it, and observes its errors.
- Add `///` docs to public APIs when callers need contract, panic, error, or safety information. For `unsafe`, write a `// SAFETY:` comment at the operation stating the invariant that makes it valid; keep the unsafe block as small as possible.

## Review checklist

Check ownership and lifetimes, public API clarity, error paths, panic sites, integer conversions, unsafe invariants, and task/thread cleanup. Prefer the smallest design that satisfies the caller's contract; do not add abstraction solely to avoid a short clone or loop.
