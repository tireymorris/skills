---
name: gh-cli
description: >-
  Use GitHub CLI (`gh`) for repository, pull request, review, API, and CI tasks.
  Covers safe inspection and explicitly authorized GitHub mutations.
---

# GitHub CLI

Use `gh` for GitHub-native work. Confirm the repository with `gh repo view --json nameWithOwner -q .nameWithOwner` and authentication with `gh auth status`. Respect user authorization before creating PRs, pushing, or changing GitHub metadata.

## Pull requests

Inspect with `gh pr view N`, `gh pr diff N`, and `gh pr checks N`. For stacked PRs, inspect `baseRefName`/`headRefName`; the base may be another branch, not the default branch. Compare local state using `git fetch` and `git diff origin/<base>...HEAD`.

When asked to create a PR, review status/diff/commits, follow the repository's PR template, use a short temp body file for `--body-file`, push only if needed and authorized, then return the PR URL. Useful commands:
```sh
gh pr list --author @me --state open
gh pr view N --json title,body,baseRefName,headRefName,commits,files
gh pr diff N --name-only
gh pr checks N
gh api repos/OWNER/REPO/pulls/N/files --jq '.[].filename'
```

Use `gh pr edit` for ordinary updates, then verify with `gh pr view`. If GraphQL-backed editing fails, use the relevant REST endpoint via `gh api`. Use `--body-file` for long/backtick-heavy bodies. `-F body=@file` reads a file; `-f` sends a literal. For reviewer requests, distinguish user reviewers (`reviewers[]`) from organization teams (`team_reviewers[]`) and verify the resulting review requests.

## Checks and CI

`gh pr checks N` may exit nonzero while checks are pending; capture output with `|| true` before filtering. Status rollups can mix check runs (`name`) and commit statuses (`context`), so query `(.context // .name) // ""` before jq filtering. Prefer the repository's configured CI integration for deep logs/timings. Poll the PR number rather than a SHA if its head may change.

## Files and screenshots

Read a remote file without checkout:
```sh
gh api 'repos/OWNER/REPO/contents/path?ref=branch' --jq -r '.content' | base64 -d
```
Use GitHub's rendered user-attachment URLs for inline PR images; don't invent URLs or create releases, image-only commits, or branches only to host screenshots. Capture locally and ask the user to upload via GitHub UI, or omit inline media.

## Safe GitHub workflow

- Fetch and verify the actual base before describing what will merge.
- Use `--force-with-lease`, not blind `--force`; update only the requested branch(es).
- Verify that metadata mutations were applied; do not suppress API errors.
- Large recursive tree/API reads can be expensive; request only what is needed.
- GitHub operations require network and auth. Report limitations rather than implying success.
