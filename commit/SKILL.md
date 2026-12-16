---
name: commit
description: Use for /commit or when asked to write or review a commit message.
---

# Commit message

1. Identify the change from the staged diff, or the working-tree diff if nothing is staged. Don't infer it from the branch name.
2. Write exactly one subject line describing this change, not the project or PR:
   - lowercase, imperative verb first
   - no trailing period, `feat:`/`fix:` prefix, body, or trailer
   - specific enough to distinguish from nearby commits

Good: `parse empty input as zero-length token list`

Bad: `Fix: parser bug.` (uppercase, prefix, period, vague)
