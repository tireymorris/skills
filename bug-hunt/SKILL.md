---
name: bug-hunt
description: >-
  Autonomously find and fix bugs in a given feature area: map it, probe one
  hypothesis at a time, and for each confirmed bug create a Linear ticket
  assigned to the user, fix it test-first, and open a draft PR. Also
  fixes one reported bug unattended, given its ticket. Use for
  /bug-hunt <ticket|feature area> [--dry-run] or "find and fix bugs in X". Use repro
  to only confirm one bug, without fixing it.
---

# Bug hunt

`/bug-hunt <ticket|feature area> [--dry-run]`

- **Ticket:** fix that bug, plus any related bugs found in the code it touches.
- **Feature area:** find bugs in it, and ticket and fix each confirmed one.

**Run fully autonomously.** Once started, use every skill and subagent below without asking the user to confirm, approve, or choose anything. Skip any step in a called skill that says to stop, ask, or get approval: decide from the evidence, or log it as a question for the report and move on. Tell every subagent this too.

- **Authorized:** creating Linear tickets, pushing new ticket branches, opening draft PRs. Do these as you go, without asking.
- **Nothing else outward:** never merge, mark PRs ready, comment, deploy, or touch production data.
- Autonomy doesn't authorize anything beyond this list.
- The only question allowed is at the start, if the ticket or area is missing or too vague to bound.
- This skill's order, stop conditions, and permissions override those of the skills it calls.

## Set up

1. Create one worktree from the freshly fetched default branch, using the repo's worktree tooling if any. Never `git stash`; it's shared across worktrees.
2. Map the area there with `/code-map`.
3. Collect known-intended behavior from docs, memory, tickets/PRs, specs, and comments.
4. Pick the Linear team and active project holding recent tickets for this area, and the team's existing bug label; don't create labels. List them all; name filters miss variants like `Bug 🐞`. If no project clearly fits, leave it unset and report that.
5. Keep a state file outside version control and the workers' worktrees: mode, area, Linear destination, intended behaviors, hypotheses by user impact, and results. Update it after every step; resume from it if it exists.
6. Add worktrees only if there are enough non-overlapping hypotheses to use them, up to three in total.

## Loop

You coordinate; subagents do the work.

- **You** own the hypothesis queue, the state file, and all Linear writes. Workers report back to you.
- **Workers** each take one hypothesis in their own worktree, up to three at once. Start a fresh worker per hypothesis. Give it the relevant code paths, intended behaviors, and this skill's rules.
- **Overlap:** don't run hypotheses that touch the same code at the same time. Run them in turn.
- **Reuse:** once a hypothesis is finished and its work is committed or discarded, reset the worktree to the default branch for the next one.

For each hypothesis:

1. **Probe** (worker). From the default branch, write one failing spec per `/red-spec-hunt`; don't fix yet. If it passes or is invalid, remove it, log it, and move on. If it fails, save the output for the PR.
2. **Challenge** (separate agent, never the worker). Give it the spec, its failure, the code paths, and the intended behaviors, but not the worker's argument. Ask it to refute the bug: can a real user reach it, does anything besides the spec justify the expectation, is it deliberate?
   - Refuted: remove the spec, log why, move on.
   - Intent unclear: remove the spec, save the question for the report, move on.
3. **Ticket** (you). Search open and closed tickets first. Reuse an open one that's unassigned or the user's. Skip the bug if someone else has it or it was closed as intended/won't fix. Otherwise create one, finishing it before starting another:
   - assigned to `me`, with the team, project, and label from setup, and priority by user impact, using the team's guide if there is one
   - title: the user-visible symptom
   - description: steps, expected vs. actual, who is affected; no implementation
   - if the save returned no error, don't repeat it
4. **Fix** (same worker). Branch from the default branch using the ticket's exact `gitBranchName`; stack only if it depends on an earlier fix, and note that in the PR. Run `/tdd`, starting from the failing spec as red. Make the smallest fix and no unrelated changes. Run the spec, its neighbors, and linters. Schema changes follow the repo's migration rules; run migrations only on local databases.
5. **Style review** (same worker). Before any PR, review the whole diff, app and spec code alike, line by line against the repo's style guide, or the matching language style guide skill if it has none. Fix every violation in the changed lines, then rerun the specs and linters. Repeat until a full pass finds none.
6. **Gate** (same worker). Run `/verify` with the default branch as the baseline, exercising the UI for user-visible changes. If this leads to code changes, repeat the style review. On failure, discard the fix and try another. After three, report what was tried so you can add it to the ticket, leave it open, and move on.
7. **Ship** (same worker). Commit and open a **draft** PR linked to the ticket, one bug per PR. Use the repo's own commit and PR skills if it has them, otherwise `/commit` and `/create-pr`.
   - Show the spec's output failing on the default branch and passing with the fix.
   - For user-visible changes, attach before/after screenshots, or a video when timing or multiple steps matter.
   - Tick only PR template boxes that are true.
   - Only one worker uses Chrome at a time. If it's unavailable, open the PR without the uploads and list the file paths in the report.
   - Report any related hypotheses for the queue, such as the same mistake in sibling code.

## Single ticket

Given a ticket, use one worker. Don't search the wider area for bugs or create a ticket for the reported one.

1. Read the ticket and its comments. Map only the affected flow.
2. Probe by following the reported steps exactly, then write a failing spec for the reported symptom. If it doesn't reproduce, vary one prerequisite at a time, at most twice, then stop and report what was tried.
3. Continue from Challenge through Ship, using the ticket as is. Don't reassign it. If the bug is refuted or its intent is unclear, stop and report why.

Fix related bugs too, without asking. Related means in the code the ticket's flow or fix touches; list anything else in the report.

- Take each through the full loop, from Probe to Ship, with its own ticket and draft PR.
- Use the original ticket's team and project, the team's bug label, and link the two tickets.
- If the reported bug's fix depends on a related one, fix the related one first and stack on it.

## Dry run

`--dry-run` does everything above, including local commits, but writes nothing outside this machine. Reading Linear and GitHub is fine.

- Save ticket and PR drafts, with any screenshots or videos, beside the state file. Don't edit existing tickets; record the ID of any you'd reuse.
- Name branches `bug-hunt/<short-slug>`, or the reused ticket's `gitBranchName`.
- A later run without the flag publishes saved fixes first: recheck for duplicates, create the ticket, rename the branch to its `gitBranchName`, rerun the specs, push, open the draft PR.

## Stop when

- no grounded hypotheses remain,
- five consecutive valid probes find no bug,
- ten bugs are fixed, or
- the environment is broken and can't be repaired locally.

Count results in the order they finish. Once a condition is met, start nothing new and let running workers finish. The user can override the numbers, including the worker limit.

## Report

Lead with bugs fixed, why the run stopped, and whether it was a dry run. Then list:

- each bug's symptom, ticket, and draft PR (dry run: branch and draft paths)
- bugs ticketed but not fixed, and why
- unclear-intent questions
- high-risk parts not probed and checks that couldn't run
- state file location, and any worktrees left behind

Remove the worktrees this run created once their work is committed; keep the branches.

Don't claim the area is bug-free.
