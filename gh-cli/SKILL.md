---
name: gh-cli
description: >-
  Use GitHub CLI (`gh`) for repository, pull request, review, API, and CI tasks.
  Covers safe inspection and explicitly authorized GitHub mutations.
---

# GitHub CLI

- Confirm repo: `gh repo view --json nameWithOwner -q .nameWithOwner`
- Confirm auth: `gh auth status`
- Get user authorization before creating PRs, pushing, or changing GitHub metadata.

## Inspect PRs

- `gh pr view N`, `gh pr diff N`, `gh pr checks N`
- Stacked PRs: check `baseRefName`/`headRefName`; the base may be a non-default branch.
- Compare local state: `git fetch`, then `git diff origin/<base>...HEAD`.

```sh
gh pr list --author @me --state open
gh pr view N --json title,body,baseRefName,headRefName,commits,files
gh pr diff N --name-only
gh pr checks N
gh api repos/OWNER/REPO/pulls/N/files --jq '.[].filename'
```

## Create a PR

For PR body content, follow `/create-pr`.

1. Review status, diff, and commits.
2. Follow the repo's PR template.
3. Write the body to a short temp file for `--body-file`.
4. Push only if needed and authorized.
5. Return the PR URL.

## Edit a PR

- Use `gh pr edit`; verify with `gh pr view`.
- If GraphQL-backed editing fails, use the REST endpoint via `gh api`.
- Use `--body-file` for long or backtick-heavy bodies.
- `gh api` flags: `-F body=@file` reads a file; `-f` sends a literal.
- Reviewer requests:
  - users → `reviewers[]`
  - org teams → `team_reviewers[]`
  - verify the resulting requests

## Checks and CI

- `gh pr checks N` exits nonzero while checks are pending; capture with `|| true` before filtering.
- Status rollups mix check runs (`name`) and commit statuses (`context`); filter on `(.context // .name) // ""`.
- Use the repo's CI integration for deep logs/timings.
- Poll by PR number, not SHA, if the head may change.

## Files and screenshots

Read a remote file without checkout:

```sh
gh api 'repos/OWNER/REPO/contents/path?ref=branch' --jq -r '.content' | base64 -d
```

- Inline PR images use GitHub's user-attachment URLs; never invent URLs.
- Don't create releases, image-only commits, or branches to host screenshots.
- Capture locally and ask the user to upload via the GitHub UI, or omit inline media.

## Safety

- Fetch and verify the actual base before describing what will merge.
- Use `--force-with-lease`, never blind `--force`.
- Update only requested branches.
- Verify metadata mutations applied; don't suppress API errors.
- Limit large recursive tree/API reads to what's needed.
- GitHub operations need network and auth; report limitations instead of implying success.
