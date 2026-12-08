---
name: screenshot
description: Capture privacy-safe screenshots for debugging, reproduction, review, or testing when visual evidence is needed.
---

# Screenshot evidence

Use when a screenshot makes a UI state, bug, or visual change easier to verify. The task skill decides what to test; this skill covers capture and reporting.

## Capture

1. Identify the UI and existing test/browser driver. Use the project's capture path; don't add a dependency for one screenshot.
2. Select the path:
   - **TravelJoy Rails:** follow `.claude/skills/screenshot-feature` (temporary RSpec/Capybara + Cuprite/Ferrum flow).
   - **Playwright:** `page.screenshot()` in the existing context; `fullPage: true` only if off-viewport content matters.
   - **Other web app:** existing browser automation; CDP only if the driver requires it.
   - **Native UI or browser chrome:** OS capture, only when browser automation can't show the state.
   - **No supported path:** say so; don't imply a capture or add an unapproved tool.
3. Reproduce the state with safe test data. Include enough surrounding UI to identify the page and state.
4. Before/after comparisons: match viewport, zoom, inputs, and app state.
5. Privacy:
   - Never expose credentials, tokens, personal data, or unrelated private content.
   - Redact only outside the relevant evidence; if redaction would alter the evidence, use synthetic data and recapture.
6. Save with a descriptive filename to the requested evidence path, else a scratch path outside product artifacts.
7. Open the file; confirm it's readable and shows the intended state.
8. Delete temporary captures unless asked to keep them.

## Report

- file path
- visible state it supports
- setup method (scripted or manual)
- limitations

Never claim a capture or visual verification that wasn't performed.
