---
name: ruby-style-guide
description: Use when writing or reviewing Ruby; favors readable idioms, local mutation, intentional errors, and project/framework conventions.
---

# Ruby style guide

The repo's Ruby version, framework, naming, formatter, and test commands take precedence; otherwise use these defaults.

After changes, run the project's formatter/linter and the smallest relevant test command.

## Naming

- `snake_case`: methods, locals, filenames
- `CamelCase`: classes/modules
- `SCREAMING_SNAKE_CASE`: constants
- `?` suffix: Boolean queries
- `!` suffix: only with a dangerous/destructive counterpart or caller-relevant mutation

## Control flow

- `if`/`case` blocks for multi-step logic.
- Modifier conditionals only for a short single action.
- Avoid nested ternaries, semicolon-packed statements, and DSL syntax that obscures control flow.

## Methods

- One operation per method.
- Keyword arguments for multiple optional or easily confused arguments.
- Don't add options no caller needs.
- Use blocks/`Enumerable` when they make a transformation shorter or more explicit, not just to avoid a loop.

## Mutation

- Keep mutation local and visible.
- Return new values when that clarifies ownership.
- Mutate the receiver when that's the established API (`!` may signal it).
- Avoid global state, core-class monkey patches, and metaprogramming unless the benefit can't be expressed directly.

## Errors

- Raise specific exceptions for exceptional failures.
- Rescue the narrowest expected exception at the layer that can recover, translate, or add context.
- Never rescue `Exception` or silently swallow errors.
- Use `ensure`/block APIs to release resources.

## Types

- Use RBS/Sorbet only if the project has adopted it; keep types aligned with runtime behavior.
- Validate external input at runtime regardless.

## Tests

- Name tests for behavior; use the project's framework.
- Assert public behavior, not method internals.

## Review checklist

- naming
- method size and arguments
- hidden mutation
- rescue scope
- resource cleanup
- metaprogramming cost
- consistency with nearby code
