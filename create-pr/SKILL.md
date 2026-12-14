---
name: create-pr
description: Use for /create-pr or when asked to open a pull request. Writes a minimal summary, red/green spec evidence for bug fixes, and UI screenshots/demos for user-facing changes.
---

# Create PR

Get user authorization before pushing or creating the PR. Use `/gh-cli` for `gh` mechanics.

## Gather

1. Find the base: the repo's default branch (`master` or `main`) unless stacked. `git fetch`, then review `git diff origin/<base>...HEAD` and the commits.
2. Check the change is single-purpose. If it mixes changes a reviewer would judge separately (an incidental bug fix, a side effect on another caller, an extraction, code one PR adds and the next deletes), propose splitting it into stacked PRs before creating anything.
3. Classify the change:
   - **Bug fix**: needs red/green spec output.
   - **UI change**: needs screenshots or demos.
   - Both can apply.
4. Follow the repo's PR template if one exists; put these sections in its matching slots.

## Body

### `## Summary`

- First section, always.
- One short paragraph saying what the PR accomplishes. A single-purpose PR needs no more.
- Rely on the code to document itself. Leave out change-by-file sections, export or API tables, lists of copy or locale files, test notes, and behavior the diff already shows.
- Do include, when they apply:
  - the ticket, and the PR it's stacked on
  - flag behavior (what happens with the flag off)
  - side effects on other callers
  - a known gap, in one line

### `## Red / Green` (bug fixes only)

Show the spec covering the fix failing on the base and passing on the branch.

1. Identify the spec(s) added or changed for the fix. If none exists, stop and ask; offer `/tdd`.
2. Red: run those specs against base code without touching the working tree:
   ```sh
   git worktree add /tmp/pr-base origin/<base>
   # copy the branch's spec files (and new fixtures/support files they need) into /tmp/pr-base
   ```
   Run only those specs there. Confirm they fail for the bug's reason, not a load error, missing file, or setup problem.
   - If a bare worktree can't boot the app (e.g. it needs per-worktree DB/env provisioning), commit the branch first, then swap in base app code over the committed tree: `git checkout origin/<base> -- app/` (plus any other changed non-spec dirs), run the specs, and restore with `git checkout HEAD -- app/`. That restore doesn't remove files that exist only on base (they show as `A` in `git status`); unstage and delete those (`git rm --cached <f> && rm <f>`). Confirm `git status` is clean afterward.
3. Green: run the same specs on the branch; confirm they pass.
4. Remove the worktree (`git worktree remove /tmp/pr-base`).
5. In the body, include the exact command and trimmed output for each: failure message/expectation diff for red, the pass summary for green. Show it inline in fenced code blocks under bold **Red** / **Green** labels; never collapse it in `<details>` accordions.

If red can't be produced (e.g., the spec depends on code that doesn't exist on base), say why instead of faking it.

### `## Screenshots` (UI changes only)

1. List the important user flows the change affects. Cover those, not every screen.
2. Use `/screenshot` for static states; `/video` when timing, animation, or multi-step interaction matters. Show before/after when the change alters an existing view.
3. Attach them yourself; don't hand the user placeholders to fill. `gh` and the API can't upload images; only GitHub's web editor mints `https://github.com/user-attachments/assets/...` URLs. Create the PR with a labeled placeholder per flow, then mint the URLs with Claude in Chrome:
   1. Copy the captures into a folder this session can read (the primary working directory, e.g. `<repo>/tmp/pr-<n>/`); `file_upload` rejects other paths, including other worktrees.
   2. Open the PR in a new tab, open the description's kebab menu → **Edit description**.
   3. GitHub's editor has no `type=file` input in the DOM, so inject one with `javascript_tool` (`document.createElement('input')`, `type='file'`, `multiple`, fixed-positioned, appended to `body`), find it, and `file_upload` the captures to it.
   4. With `javascript_tool`, focus the description `<textarea>`, and for each file dispatch `new ClipboardEvent('paste', {clipboardData: dt, bubbles: true, cancelable: true})` where `dt` is a `DataTransfer` holding that file. Wait ~4s per file, then read the textarea: GitHub appends an `<img ... src="https://github.com/user-attachments/assets/<uuid>" />` per file.
   5. Put those `<img>` tags in place of the placeholders in the body file and update the body via REST (`gh api -X PATCH repos/<owner>/<repo>/pulls/<n> -F body=@<file>`). Don't save from the browser editor.
   6. Leave the unsaved editor with `navigate` (`force: true`) — clicking **Cancel** can raise a native confirm dialog that blocks the browser. Reload and check that each image loads (`naturalWidth > 0`), then close the tab and delete the copied files.
   Never invent image URLs. If Chrome isn't available, fall back to giving the user the file paths and placeholders.

## Create

1. Title: same conventions as `/commit` unless the repo uses another style.
2. Write the body to a temp file; `gh pr create --base <base> --body-file <file>`.
3. Attach screenshots (above), then return the PR URL.
