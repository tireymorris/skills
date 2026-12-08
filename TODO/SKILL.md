---
name: todo
description: >-
  Read and proactively maintain ~/TODO.md, the user's live PR/branch handoff in
  tireymorris/dotfiles. Use for session starts, handoffs, catch-up, TODO status,
  or PR tracking; read it before guessing project state.
---

# TODO handoff

`~/TODO.md` is a one-screen snapshot of live work, not a backlog. Keep only in-flight items; delete shipped/closed work. Never put it in a work repo or include secrets.

## Read

At session start/catch-up (“what's in flight?”, “where did we leave off?”, PTO return, numbered TODO/PR status), read this file before relying on chat memory or project status. Verify its claims against git/GitHub, then summarize **Next** actions first.

## Update

If you read/reference it, update it in the same turn when reality changed (step completed, CI changed, push/rebase/merge/PR state changed). Verify with git/gh before writing; never infer from memory. Remove merged/closed PRs, update branch/SHA/gates/date, and don't add an unlisted live PR without asking. Skip if unrelated and never read, user says not to, or file is absent and not requested. End with `Updated TODO.`; don't repeat the file unless asked.

Verify as needed: `git branch --show-current`, `git status -sb`, `gh pr checks N`, `gh pr view N --json isDraft,reviewDecision,mergeable`. `mergeable` only means no conflicts. Call a PR merge-ready only when CI is green, approved, no outstanding comments, and not draft.

## Format

Order: header (theme/tickets, date, branch), `In flight`, `Next`, optional `Later`, optional `Notes`. Use one bullet per open PR with health dot, linked PR, stack index/title, CI and review/draft/blocker gates. `Next` contains actions, not passive waiting; omit empty sections. Keep notes to 1–2 lines; one single-source-of-truth in-flight list, no Done section.

Health: 🟢 merge-ready, 🟡 draft/pending/review/comments, 🔴 failing. Next actions: 🔀 merge · 📤 ready · 👤 reviewer · 💬 review · 🔧 fix · 🎥 demo · ✅ ship.

Related: `gh-cli` for GitHub operations; `pr-description` for PR prose.
