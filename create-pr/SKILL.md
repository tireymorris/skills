---
name: create-pr
description: Use for /create-pr or when asked to open a pull request. Writes a minimal summary, red/green spec evidence for bug fixes, and UI screenshots/demos for user-facing changes.
---

# Create PR

Get user authorization before pushing or creating the PR. Use `/gh-cli` for `gh` mechanics.

## Gather

1. Find the base: the repo's default branch (`master` or `main`) unless stacked. `git fetch`, then review `git diff origin/<base>...HEAD` and the commits.
2. Classify the change:
   - **Bug fix**: needs red/green spec output.
   - **UI change**: needs screenshots or demos.
   - Both can apply.
3. Follow the repo's PR template if one exists; put these sections in its matching slots.

## Body

### `## Summary`

- First section, always.
- As short as possible: one sentence, or a few bullets if the change has distinct parts.
- State what changed and why. No restating the diff, file lists, or test plans.

### `## Red / Green` (bug fixes only)

Show the spec covering the fix failing on the base and passing on the branch.

1. Identify the spec(s) added or changed for the fix. If none exists, stop and ask; offer `/tdd`.
2. Red: run those specs against base code without touching the working tree:
   ```sh
   git worktree add /tmp/pr-base origin/<base>
   # copy the branch's spec files (and new fixtures/support files they need) into /tmp/pr-base
   ```
   Run only those specs there. Confirm they fail for the bug's reason, not a load error, missing file, or setup problem.
3. Green: run the same specs on the branch; confirm they pass.
4. Remove the worktree (`git worktree remove /tmp/pr-base`).
5. In the body, include the exact command and trimmed output for each: failure message/expectation diff for red, the pass summary for green. Wrap long output in `<details>`.

If red can't be produced (e.g., the spec depends on code that doesn't exist on base), say why instead of faking it.

### `## Screenshots` (UI changes only)

1. List the important user flows the change affects. Cover those, not every screen.
2. Use `/screenshot` for static states; `/video` when timing, animation, or multi-step interaction matters. Show before/after when the change alters an existing view.
3. `gh` can't upload images. Save captures locally, create the PR with a labeled placeholder per flow, then give the user the file paths and placeholders to replace by dragging the files into the PR description. Never invent image URLs.

## Create

1. Title: same conventions as `/commit` unless the repo uses another style.
2. Write the body to a temp file; `gh pr create --base <base> --body-file <file>`.
3. Return the PR URL and any pending uploads.
