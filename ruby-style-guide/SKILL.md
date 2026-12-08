---
name: ruby-style-guide
description: Use when writing or reviewing Ruby; favors readable idioms, local mutation, intentional errors, and project/framework conventions.
---

# Ruby style guide

Follow the repository's Ruby version, framework, naming, formatter, and test commands. If no convention is established, use these defaults. Run the project's formatter/linter and the smallest relevant test command after changes.

## Defaults

- Use `snake_case` for methods, local variables, and filenames; `CamelCase` for classes/modules; and `SCREAMING_SNAKE_CASE` for constants. Use predicate suffix `?` for Boolean queries and `!` only when the method has a clearly documented dangerous/destructive counterpart or mutating behavior that matters to callers.
- Prefer ordinary `if`/`case` blocks for multi-step logic. Use modifier conditionals only for a short, single action. Avoid nested ternaries, semicolon-packed statements, and clever DSL syntax when they hide control flow.
- Keep methods focused on one operation. Use keyword arguments when a method has multiple optional or easily confused arguments; avoid adding options that no caller needs. Use blocks and `Enumerable` when they make the transformation shorter and clearer, not merely to avoid a loop.
- Keep mutation local and visible. Return new values when that makes ownership clearer; mutate a receiver when it is the established Ruby API (`!` naming may help signal this). Avoid global state, core-class monkey patches, and metaprogramming unless there is a concrete benefit that cannot be expressed simply.
- Raise a specific exception for exceptional failure. Rescue the narrowest expected exception at the layer that can recover, translate, or add useful context; do not rescue `Exception` or silently swallow errors. Use `ensure`/block APIs for cleanup when a resource must be released.
- Use RBS or Sorbet only when the project adopts it. Keep declared types aligned with runtime behavior, and still validate external input at runtime.
- Name tests for behavior, use the project's test framework, and prefer assertions on public behavior over method internals.

## Review checklist

Check naming, method size and arguments, hidden mutation, rescue scope, resource cleanup, metaprogramming cost, and consistency with nearby code. Run the formatter/linter and focused tests used by the repository.
