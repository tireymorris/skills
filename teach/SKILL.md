---
name: teach
description: >-
  Teach how a PR, diff, feature, or codebase area works, starting with the most
  fundamental idea and building up, with the surrounding context that explains why
  each change is where it is. Use for /teach or requests to explain, break down, or
  walk through code. Use code-map for a quick file map.
---

# Teach

Explain only; don't modify code or post comments.

## Investigate

1. Read the whole diff or area. For a PR, also read its description and commits.
2. Read the surrounding code it builds on: callers, the services it calls, the models it touches. A diff alone doesn't explain why a change is where it is.
3. For each change, find the reason: what the code did or assumed before, and what no longer holds. Say so when a reason is inferred.
4. Account for every changed file, including one-line edits and tests.

## Order

Sort by dependency, not by file, diff, or execution order. Each step may use only ideas from earlier steps.

1. The data: what the things are and how they're stored.
2. Single operations on that data: reading, then choosing or computing.
3. Decisions between those operations.
4. The piece that combines them, from its simplest case to its hardest.
5. Wiring: registration, configuration, prompts, UI.
6. Tests.

Skip steps that don't apply. Put each change in the step where its reason first makes sense.

## Write each step

- **Context first:** how this part of the app already works, in a sentence or two.
- **Then the change:** what it does and why it was needed here.
- Define each domain term or internal name on first use.
- Use a small concrete example where a rule is abstract.
- Quote code only when a few lines are clearer than prose.

## Format

- Open with one line saying what the whole thing does, then go straight into step 1.
- Numbered headings, short paragraphs, few bullets. Aim for one to two screens.
- If it won't fit, list the steps, teach the first, and continue when asked.
- Mention a bug or risk only where it helps understanding, and say whether it was tested. This isn't a review.
