---
name: teach
description: >-
  Interactively teach how a PR, diff, feature, or codebase area works: start with a
  high-level map, let the user pick what to dig into, then return to the map for the
  next pick. Use for /teach or requests to explain, break down, or walk through code.
  Use code-map for a one-shot file map.
---

# Teach

Explain only; don't modify code or post comments.

The lesson is a loop: **map → user picks a topic → deep dive → back to the map**. Send one map or one dive per turn, then stop and wait.

## Investigate

Before the map, read enough to get its topics right:

1. Read the whole diff, or trace the area's main flow from entry point to result. For a PR, also read its description and commits.
2. Read the surrounding code it builds on: callers, services, models. A diff alone doesn't explain why a change is where it is.
3. For a diff, assign every changed file to a topic, including one-line edits and tests.

Before each dive, read that topic's code closely. For each change, find the reason: what the code did or assumed before, and what no longer holds. Say so when a reason is inferred.

## The map

Fit it on one screen:

- **What it does:** one or two sentences, defining any term the rest needs.
- **Flow:** `entry → key steps → result`
- **Topics:** a numbered list of 3–7, each with a plain name, one line on what it answers, and its main file. Name ideas, not files ("How a price is chosen", not "price_service.rb").

Order topics by dependency: data, operations on it, decisions, the piece that combines them, wiring, tests. Mark the best starting point. If a topic needs another first, say so.

End by asking which to dig into. Accept a number, a name, a question of their own, or "all in order".

## A dive

About one screen on the chosen topic:

- **Place it:** one line on where this sits in the flow.
- **Context first:** how this part already works, in a sentence or two.
- **Then the detail:** what it does, or what changed, and why it's needed here. Build from the simplest case to the hardest.
- If it relies on a topic not yet covered, explain just enough in a sentence; don't detour.
- Define each domain term or internal name on first use. Use a small concrete example where a rule is abstract.
- Quote code only when a few lines are clearer than prose. Cite `path:line`.

If the topic is too big for a screen, teach its core and offer the rest as subtopics.

## Return to the map

End each dive with a short menu, not the full map:

- **Deeper:** up to three subtopics or follow-ups from this dive, lettered (a, b, c).
- **Map:** the numbered topics by name only, same numbers as before, with ✓ on covered ones and the suggested next one marked.

Answer side questions directly, then show the menu again. Add a topic to the map if one turns up. Reprint the full map when asked for "map".

When every topic is covered or the user is done, close with two or three sentences on how the pieces fit together.

## Notes

- Use plain text menus, so every topic fits and free-form replies work.
- If the user asks for everything at once, or can't reply, skip the loop and teach all topics in order.
- Mention a bug or risk only where it helps understanding, and say whether it was tested. This isn't a review.
