---
name: commit
description: Use for /commit or when asked to write or review a commit message.
---

# Commit message

1. Identify the change from the staged diff; if nothing is staged, use the working-tree diff. Don't infer it from the branch name.
2. Write exactly one subject line describing this change, not the project or PR.
3. Format:
   - lowercase
   - imperative verb first
   - no trailing period
   - no `feat:`/`fix:` prefix
   - no body or trailer
4. Make it specific enough to distinguish from nearby commits.

Good: `parse empty input as zero-length token list`

Bad: `Fix: parser bug.` (uppercase, prefix, period, vague)
