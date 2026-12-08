---
name: todo
description: >-
  Read and proactively maintain ~/TODO.md, the user's live PR/branch handoff in
  tireymorris/dotfiles. Use for session starts, handoffs, catch-up, TODO status,
  or PR tracking; read it before guessing project state.
---

# TODO handoff

`~/TODO.md` is a one-screen snapshot of live work, not a backlog.

- Keep only in-flight items; delete shipped/closed work.
- Never put it in a work repo.
- Never include secrets.

## Read

Triggers: session start, catch-up ("what's in flight?", "where did we leave off?"), PTO return, numbered TODO/PR status.

1. Read the file before relying on chat memory or project status.
2. Verify its claims against git/GitHub.
3. Summarize **Next** actions first.

## Update

Update in the same turn when you read/referenced it and reality changed (step completed, CI changed, push/rebase/merge/PR state changed).

- Verify with git/gh before writing; never infer from memory.
- Remove merged/closed PRs.
- Update branch, SHA, gates, and date.
- Ask before adding an unlisted live PR.
- Skip when:
  - the work is unrelated and the file was never read
  - the user says not to
  - the file is absent and not requested
- End with `Updated TODO.`; don't repeat the file unless asked.

Verification commands:

- `git branch --show-current`
- `git status -sb`
- `gh pr checks N`
- `gh pr view N --json isDraft,reviewDecision,mergeable` (`mergeable` only means no conflicts)

Merge-ready requires all of: CI green, approved, no outstanding comments, not draft.

## Format

Section order:

1. Header: theme/tickets, date, branch
2. `In flight`
3. `Next`
4. `Later` (optional)
5. `Notes` (optional)

Rules:

- `In flight`: one bullet per open PR with health dot, linked PR, stack index/title, CI, and review/draft/blocker gates. Single source of truth; no Done section.
- `Next`: actions only, not passive waiting.
- Omit empty sections.
- `Notes`: 1–2 lines.

Health: 🟢 merge-ready · 🟡 draft/pending/review/comments · 🔴 failing

Next-action icons: 🔀 merge · 📤 ready · 👤 reviewer · 💬 review · 🔧 fix · 🎥 demo · ✅ ship

Related: `gh-cli` (GitHub operations), `pr-description` (PR prose).
