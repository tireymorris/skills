---
name: screenshot
description: Capture useful, privacy-safe screenshots for debugging, reproduction, review, or testing; use when visual evidence helps.
---

# Screenshot evidence

Use this skill when a screenshot would make a UI state, bug, or visual change easier to verify. The task skill defines what behavior to test; this skill defines how to capture and report the image.

## Capture procedure

1. Identify the UI and existing test/browser driver. Prefer the project's established capture path; do not install or add a new dependency just to take one screenshot.
2. Select the path:
   - **TravelJoy Rails:** follow `.claude/skills/screenshot-feature` and its temporary RSpec/Capybara + Cuprite/Ferrum flow.
   - **Playwright:** use `page.screenshot()` in the existing test/browser context. Use `fullPage: true` only if content outside the viewport is relevant.
   - **Other web app:** use its existing browser automation. Use CDP only if the current driver requires it.
   - **Native UI or browser chrome:** use OS capture only when browser automation cannot show the target state.
   - **No supported capture path/tool:** state that a screenshot could not be captured; do not imply one exists or introduce an unapproved tool.
3. Reproduce the target state with safe test data. Capture enough surrounding UI to identify the page and state. For before/after comparisons, keep viewport, zoom, inputs, and app state equivalent.
4. Do not expose credentials, tokens, personal data, or unrelated private content. Redact only outside the evidence relevant to the claim; if redaction would change that evidence, use synthetic data and recapture.
5. Save with a descriptive filename under the task's requested evidence path, otherwise a scratch path outside unexplained product artifacts. Open the saved file and confirm it is readable and shows the intended state. Remove temporary captures unless the user asked to keep them.

## Report

Give the file path, the visible state it supports, how the state was set up (scripted or manual), and any limitation. Never claim a capture or visual verification that was not performed.
