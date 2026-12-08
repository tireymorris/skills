---
name: code-map
description: >-
  Explain a bounded codebase area as a compact map of entry points, key files,
  data/control flow, boundaries, and relevant tests. Use for subsystem orientation;
  do not modify code unless asked.
---

# Code map

Use this for orientation, not a review or implementation. Do not modify files or run broad tests unless asked.

## Investigation

1. Define the scope from the named feature, directory, or subsystem. If unclear, choose the smallest boundary that covers the requested flow, state it in the answer, and follow only its direct callers/callees as needed.
2. Find the entry point, then trace the main control/data path to its output or external boundary. Read implementation and relevant tests; filenames alone are not evidence.
3. Select at most 5 files that explain the flow (entry point, core logic, data/model boundary, integration boundary, primary test). Cite code claims as `path:line` and test claims with the test path/name.
4. Separate confirmed behavior from inference. Name missing evidence or unresolved boundaries instead of guessing. Stop once a reader can navigate the main flow; omit helper inventories and unrelated architecture.

## Answer format

Aim for 100–180 words, using only sections that apply:

- **Purpose and scope:** one sentence, including the boundary chosen.
- **Flow:** `entry → key transformation(s) → result/boundary`.
- **Key files:** 3–5 paths with one-line roles.
- **Contract/gotcha and tests:** state the primary invariant and the most directly related test location, or say no direct test was found.

Include `path:line` citations for factual code claims. Do not imply the map is exhaustive.
