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

- **Authorized by invoking this skill:** creating Linear tickets, pushing new ticket branches, opening draft PRs. Without `--dry-run`, do these as you go; don't stop at local work or ask first.
- **Not authorized:** anything else outward, including merging, marking PRs ready, commenting, deploying, or touching production data.
- Don't pause for approval between bugs. Ask only if the area is missing or too vague to bound.
- Follow the named skills' procedures. Where they differ, this skill's order, stop conditions, and permissions win.

## Dry run

`--dry-run` runs the same loop, including fixes, gates, and local commits, but writes nothing outside this machine: no Linear creates or edits, pushes, or PRs. Reading Linear and GitHub is fine.

- **Ticket:** save the full draft (title, description, team, project, label, priority) beside the state file. If an existing ticket would be reused, record its ID and don't change it.
- **Branch:** local only, named `bug-hunt/<short-slug>`, or the existing ticket's `gitBranchName` if one would be reused.
- **PR:** save the title and body beside the state file.
- **State file:** record the mode.

If a later run without `--dry-run` resumes it, publish each saved fix first:

1. Recheck for duplicate tickets.
2. Create the ticket.
3. Rename the branch to its `gitBranchName`.
4. Rerun the specs.
5. Push and open the draft PR.

## Set up

1. Work in a separate worktree from the freshly fetched default branch, using the repo's worktree tooling if any. Never `git stash`; the stash is shared across worktrees.
2. Run `/code-map` on the area. Read every file needed to understand it.
3. Collect known-intended behavior: repo docs, memory, relevant tickets/PRs, existing specs, code comments.
4. Resolve the Linear destination once:
   - **Team and project:** the ones holding recent tickets for this area, not a guess from the name. Confirm the project is active. If none clearly fits, leave it unset and report that.
   - **Label:** the team's existing bug label; don't create one. List all the team's labels, since filtering by name misses variants like `Bug 🐞`.
5. Write a state file outside version control. If one exists for this area, resume from it. Update it after every step. Include:
   - area and boundary
   - Linear destination
   - intended behaviors
   - hypothesis queue, highest user impact first
   - result per hypothesis

## Loop

Take one hypothesis at a time. For long runs, give each to a fresh agent with the state file as its memory, still one at a time.

### 1. Probe

From the default branch, write one failing spec using the `/red-spec-hunt` probe steps. Don't fix yet.

- **Passes or invalid:** remove the spec, log it, take the next hypothesis.
- **Fails on the suspected behavior:** continue.

### 2. Challenge

Give a fresh agent the spec, its failure output, the relevant code paths, and the intended behaviors, but not your own argument. Ask it to refute the bug:

- Can a real user reach the state?
- Is the expectation justified by something other than the spec's author?
- Is the behavior deliberate?

Then:

- **Confirmed:** continue.
- **Refuted:** remove the spec, log why.
- **Intent unclear:** not a confirmed bug; don't ticket or fix it. Remove the spec, log the question for the report, move on.

### 3. Ticket

1. Search Linear for an existing ticket, open or closed:

   | Existing ticket | Action |
   |---|---|
   | Open, unassigned or the user's | reuse it |
   | Open, someone else's | log it and move on; don't duplicate or take over |
   | Closed as intended/won't fix | treat as refuted |

2. Otherwise create one, fully, before any other ticket:
   - assignee: `me`
   - team, project, and bug label from setup
   - priority: by user impact, using the team's guide if any
   - title: the user-visible symptom
   - description: steps to reproduce, expected vs. actual, who is affected; outcomes, not implementation
3. Record the ticket ID and `gitBranchName` in the state file. A save that returned no error succeeded; don't repeat it because a later read looks stale.

### 4. Fix

1. Branch from the default branch, named exactly the ticket's `gitBranchName`; don't invent or shorten it. If the fix depends on an earlier one from this run, stack it and note that.
2. With the failing spec as red, make the smallest fix, following `/tdd` and the repo's style guides. No unrelated changes.
3. Run the spec, its neighbors, and the linters on changed files.

Schema changes follow the repo's migration rules. Run migrations only on local databases.

### 5. Gate

- `/regression`: compare affected flows with the default branch.
- `/verify`: exercise the flow for user-visible changes.

If either fails, discard the attempt and try a different fix. After three failed attempts, leave the ticket open, add what was tried to its description, log it, and move on.

### 6. Ship

1. Commit per `/commit`.
2. Open a **draft** PR per `/create-pr`, linked to the ticket. One bug per PR.
3. Log the result. Queue new hypotheses the bug suggests, such as the same mistake in sibling code.

## Stop when

These replace the `/red-spec-hunt` stop conditions. The user can override the numbers.

- the queue is empty and the code suggests no further grounded hypotheses,
- five consecutive valid probes find no bug,
- ten bugs are fixed, or
- the environment is broken and can't be repaired locally.

## Report

Lead with the count of bugs fixed, why the run stopped, and whether it was a dry run. Then:

- per bug: symptom, ticket, draft PR (dry run: local branch and paths to the ticket and PR drafts)
- ticketed but not fixed, and why
- unclear-intent questions for the user
- high-risk parts not probed, and checks that couldn't run
- worktree and state file locations

Don't claim the area is bug-free.
