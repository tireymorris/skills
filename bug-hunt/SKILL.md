---
name: bug-hunt
description: >-
  Autonomously find and fix bugs in a given feature area: map it, probe one
  hypothesis at a time, and for each confirmed bug create a Linear ticket
  assigned to the user, fix it test-first, and open a draft PR. Use for
  /bug-hunt <area> [--dry-run] or "find and fix bugs in X". Use repro for one reported bug.
---

# Bug hunt

`/bug-hunt <area> [--dry-run]`: loop until a stop condition. Every confirmed bug gets a Linear ticket and a fix attempt.

- Without `--dry-run`, actually create the tickets, push the branches, and open the draft PRs as you go; don't stop at local work or ask first. Invoking this skill authorizes creating Linear tickets, pushing new ticket branches, and opening draft PRs. Nothing else outward: no merging, marking PRs ready, commenting, deploying, or touching production data.
- Don't pause for approval between bugs. Ask only if the area is missing or too vague to bound.
- Use the named skills for their procedures; this skill's order, stop conditions, and permissions win where they differ.

## Dry run

`--dry-run` runs the same loop, including fixes, gates, and local commits, but writes nothing outside this machine: no Linear creates or edits, no pushes, no PRs. Reading Linear and GitHub is fine.

- **Ticket:** write the full draft (title, description, team, project, label, priority) to a file beside the state file. If an existing ticket would be reused, record its ID and don't change it.
- **Branch:** name it `bug-hunt/<short-slug>`, or the existing ticket's `gitBranchName` if one would be reused. Keep it local.
- **PR:** write the title and body to a file beside the state file.
- Record the mode in the state file. If a later run without `--dry-run` resumes it, first publish each saved fix: recheck for duplicate tickets, create the ticket, rename the branch to its `gitBranchName`, rerun the specs, push, and open the draft PR.

## Set up

1. Work in a separate worktree from the freshly fetched default branch, using the repo's worktree tooling if it has any. Never `git stash`; the stash is shared across worktrees.
2. Run `/code-map` on the area. Read every file needed to understand it.
3. Collect known-intended behavior: repo docs, memory, relevant tickets/PRs, existing specs, code comments.
4. Resolve the Linear destination once:
   - **Team and project:** the ones holding recent tickets for this area; confirm the project is active. Don't guess from the name alone. If none clearly fits, leave the project unset and say so in the report.
   - **Label:** the team's existing bug label. List all the team's labels and pick it; filtering by name misses variants like `Bug 🐞`. Don't create labels.
5. Write a state file outside version control, with: area and boundary, Linear destination, intended behaviors, hypothesis queue (highest user impact first), and a result per hypothesis. Update it after every step. If one exists for this area, resume from it.

## Loop

Take one hypothesis at a time.

### 1. Probe

Start from the default branch. Write one failing spec using the probe steps in `/red-spec-hunt`, but don't fix yet.

- Passes or invalid: remove the spec, log it, take the next hypothesis.
- Fails on the suspected behavior: continue.

### 2. Challenge

Give a fresh agent the spec, its failure output, the relevant code paths, and the intended behaviors. Ask it to refute the bug: is the state reachable by a real user, is the expectation justified by something other than the spec's author, is the behavior deliberate? Don't share your own argument.

- **Confirmed:** continue.
- **Refuted:** remove the spec, log why.
- **Intent unclear:** not a confirmed bug. Remove the spec, log the question for the report, move on. Don't ticket or fix it.

### 3. Ticket

1. Search Linear for an existing ticket, open or closed.
   - Open and unassigned or the user's: reuse it.
   - Open and someone else's: log it and move on; don't duplicate or take over their work.
   - Closed as intended/won't fix: treat as refuted.
2. Otherwise create one, fully, before any other ticket:
   - assignee: `me`
   - team, project, and bug label from setup
   - priority by user impact, using the team's guide if there is one
   - title: the user-visible symptom
   - description: steps to reproduce, expected vs. actual, who is affected. State outcomes, not the implementation.
3. Record the ticket ID and its `gitBranchName` in the state file. A save that returned no error succeeded; don't repeat it because a later read looks stale.

### 4. Fix

1. Create a branch from the default branch, named exactly the ticket's `gitBranchName` from Linear; don't invent or shorten it. If the fix depends on an earlier one from this run, stack it and note that.
2. With the failing spec as red, make the smallest fix, following `/tdd` and the repo's style guides. No unrelated changes.
3. Run the spec, its neighbors, and the linters on changed files.

A fix needing a schema change follows the repo's migration rules. Run migrations only on local databases.

### 5. Gate

- `/regression`: compare affected flows with the default branch.
- `/verify`: exercise the flow for user-visible changes.

If either fails, discard the attempt and try a different fix. After three failed attempts, leave the ticket open, add what was tried to its description, log it, and move on.

### 6. Ship

1. Commit per `/commit`.
2. Open a **draft** PR per `/create-pr`, linked to the ticket: one bug per PR.
3. Log the result. Add new hypotheses the bug suggests, such as the same mistake in sibling code.

## Stop when

- the queue is empty and the code suggests no further grounded hypotheses,
- five consecutive valid probes find no bug,
- ten bugs are fixed, or
- the environment is broken and can't be repaired locally.

The user can override the numbers. These replace the stop conditions in `/red-spec-hunt`.

For long runs, give each hypothesis to a fresh agent with the state file as its memory. Run them one at a time.

## Report

Lead with the count of bugs fixed and why the run stopped; say if it was a dry run. Then:

- per bug: symptom, ticket, draft PR (dry run: local branch and paths to the ticket and PR drafts)
- ticketed but not fixed, and why
- unclear-intent questions for the user
- high-risk parts of the area not probed, and checks that couldn't run
- worktree and state file locations

Don't claim the area is bug-free.
