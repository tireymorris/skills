---
name: rewrite
description: >-
  Rewrite skills, docs, prompts, or other long prose to be as succinct as
  possible while preserving all objective information. Use for /rewrite or
  requests to condense, tighten, restructure, or de-fluff text.
---

# Rewrite

Make text shorter and easier to scan without losing information.

## Preserve exactly

- commands, flags, code, and examples
- paths, URLs, names, and identifiers
- numbers, limits, thresholds, and versions
- conditions, exceptions, and precedence rules
- frontmatter and other machine-read fields (change only if asked)
- the author's terminology for core concepts

## Remove

- subjective or intensifying words ("really", "materially", "deliberately", "carefully") unless they change meaning
- restated purpose and scope ("Use this skill when…" repeated in the body)
- duplicate statements; keep the clearest single instance
- hedges and filler that carry no condition or fact

## Restructure

- One clause per bullet; split compound sentences joined by `;`, "and", or "then".
- Numbered lists for ordered steps; bullets for unordered items.
- Nest a bullet under a parent when it qualifies the parent.
- Tables for mappings (symptom → fix, skill → use case, option → effect).
- Lead with the action or rule; follow with the condition or reason.
- Short headings that name the section's content.
- Keep a sentence or paragraph where a chain of reasoning would break apart in bullets.

## PR descriptions

PR descriptions are the exception to "preserve all objective information": the code documents the details.

- Cut the body to a short summary of what the PR accomplishes.
- Drop sections that restate the code: change-by-file lists, export tables, copy lists, test notes, behavior the diff shows.
- Keep the ticket, the PR it's stacked on, flag behavior, side effects on other callers, known gaps, red/green output, and demos.
- If the summary can't stay short, the PR likely isn't single-purpose; suggest splitting it.

## Process

1. Read the whole text first; note every objective item from "Preserve exactly."
2. Rewrite section by section.
3. Diff against the original; confirm each noted item survived.
4. Don't silently resolve contradictions or broken references; keep them and flag them.
5. Multiple files: keep structure and phrasing consistent across them.

## Report

- word count before → after (lines may increase; say so)
- what was removed or merged, by category
- contradictions or questionable content found but left in place
- don't commit unless asked
