---
name: commit
description: Use for /commit or when asked to write or review a commit message.
---

# Commit message

Use this skill when writing or reviewing a commit subject.

## Write a subject

1. Identify the change in the staged diff; if nothing is staged, inspect the working-tree diff. Do not infer the change from the branch name alone.
2. Write exactly one subject line that describes this change, not the overall project or PR.
3. Enforce this format: lowercase, imperative verb first, no final period, no `feat:`/`fix:` prefix, and no body or trailer.
4. Check that the subject is specific enough to distinguish the change from nearby commits.

Good: `parse empty input as zero-length token list`
Bad: `Fix: parser bug.` (uppercase, prefix, period, and vague wording)
