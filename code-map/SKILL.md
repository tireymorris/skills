---
name: code-map
description: >-
  Explain a bounded codebase area as a compact map of entry points, key files,
  data/control flow, boundaries, and relevant tests. Use for subsystem orientation;
  do not modify code unless asked.
---

# Code map

Orientation only, not review or implementation. Unless asked, don't modify files or run broad tests.

## Investigate

1. Scope to the named feature, directory, or subsystem.
   - If unclear, pick the smallest boundary covering the requested flow and state it.
   - Follow only direct callers/callees as needed.
2. Find the entry point. Trace the main control/data path to its output or external boundary.
3. Read implementation and relevant tests; filenames alone aren't evidence.
4. Select every file needed to explain the flow; no fixed limit. Typically: entry point, core logic, data/model boundary, integration boundary, primary test.
5. Separate confirmed behavior from inference. Name missing evidence or unresolved boundaries instead of guessing.
6. Stop once a reader can navigate the main flow. Omit helper inventories and unrelated architecture.

## Answer format

As short as the area allows; include only applicable sections:

- **Purpose and scope:** one sentence, including the chosen boundary.
- **Flow:** `entry → key transformation(s) → result/boundary`
- **Key files:** paths with one-line roles, grouped by layer when there are many.
- **Contract/gotcha and tests:** primary invariant and the most directly related test location, or "no direct test found."

Cite code claims as `path:line` and test claims by test path/name. Don't imply the map is exhaustive.
