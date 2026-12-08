---
name: ralph
description: >-
  Ralph v2 desktop app (tireymorris/ralph, branch v2): set up, configure, or
  debug its prompt-to-draft-PR workflow. Use for Ralph, RALPH_RUNNER, or .ralph/.
---

# Ralph v2

Ralph is a desktop app (`ralph`), not a CLI workflow. It runs Proposal → Plan → Build → Result, pausing for human approval at each review gate; each slice uses its own git worktree and can become a draft PR. v1 on `main` behaves differently.

Install/open:
```sh
cargo install --locked --git https://github.com/tireymorris/ralph --branch v2 ralph
ralph [repo]
```

Set up each repo in the app: configure environment, test/check commands, test files/flows, and starter instructions; approve the setup. During a run, approve/request changes at proposal, plan, and result. Send steers a run; Follow up resumes/extends; Stop ends; Discard removes a finished run and its worktree/branches. Publishing is never automatic.

Key files: `.ralph/config.toml` (runner, commands/checks/tests, context, env lifecycle, normalization, publish); `.ralph/bin/` (environment scripts copied to worktrees); `.ralph/flows/*.toml` (visit/click/fill/wait/snapshot/run); `.ralph/fragments/*.md` (agent instructions). Run events/worktrees are under `.ralph/state/`; Ralph keeps `.ralph/` out of git. See repo README for full schema.

Caveats: tests are selected for changed files, not the full suite (CI handles that); `RALPH_RUNNER` overrides repo config; `mock` runner tests without an agent. Publish requires `origin` and `gh`; browser flows need Chrome and env URL; videos need ffmpeg. Without flows, no demo/comparison is recorded. Confirm environment/setup and assumptions in the app before a run.
