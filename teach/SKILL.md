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

Before each dive, read that topic's code closely, including the callers and callees it depends on, and note exact line numbers. For each change, find the reason: what the code did or assumed before, and what no longer holds. Say so when a reason is inferred.

## The map

Fit it on one screen:

- **What it does:** one or two sentences, defining any term the rest needs.
- **Flow:** `entry → key steps → result`
- **Topics:** a numbered list of 3–7, each with a plain name, one line on what it answers, and its main file. Name ideas, not files ("How a price is chosen", not "price_service.rb").

Order topics by dependency: data, operations on it, decisions, the piece that combines them, wiring, tests. Mark the best starting point. If a topic needs another first, say so.

End by asking which to dig into. Accept a number, a name, a question of their own, or "all in order".

## A dive

Teach from the code: the user should finish able to open the file and recognize what they see. Every dive shows the real code it explains.

- **Place it:** one line on where this sits in the flow.
- **Context first:** how this part already works, in a sentence or two.
- **Show the code, then explain it:** quote the lines that do the work, headed by `path:line`, then say what the important lines do and why. For a change, show a before/after or a diff hunk. Build from the simplest case to the hardest.
- **Trace one real case:** follow a concrete input through the code, naming each method called, each branch taken or early return hit, and the resulting values or rows.
- **Name the real things:** use the actual methods, columns, flags and callers, with `path:line`. Define each on first use. Prose adds the reason; it doesn't replace the code.
- If it relies on a topic not yet covered, explain just enough in a sentence; don't detour.

Keep snippets to about 5-20 lines, copied exactly, with `...` for cuts. Skip boilerplate and code that needs no explanation. For tests, show the key setup and assertion, and say what would make it fail.

Keep the prose to about one screen; code doesn't count toward it. If the topic is still too big, teach its core and offer the rest as subtopics. Never shorten a dive by dropping its code.

## Return to the map

End each dive with a short menu, not the full map:

- **Deeper:** up to three subtopics or follow-ups from this dive, lettered (a, b, c).
- **Map:** the numbered topics by name only, same numbers as before, with ✓ on covered ones and the suggested next one marked.

Answer side questions directly, then show the menu again. Add a topic to the map if one turns up. Reprint the full map when asked for "map".

When every topic is covered or the user is done, close with two or three sentences on how the pieces fit together.

## Notes

- Use plain text menus, so every topic fits and free-form replies work.
- If the user asks for everything at once, or can't reply, skip the loop and teach all topics in order, each as a full dive with its code. If that won't fit in one reply, send as many full dives as fit and continue next turn; don't compress them into summaries.
- Mention a bug or risk only where it helps understanding, and say whether it was tested. This isn't a review.
