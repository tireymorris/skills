---
name: video
description: Record a short UI clip when timing, animation, or multi-step behavior is hard to establish with screenshots.
---

# UI video evidence

Use only when timing, animation, or multi-step interaction is material and a screenshot or log can't establish it. For static states, use `screenshot`.

## Record

1. Use the existing test/browser driver's supported capture path; don't add a recorder dependency.
   - **TravelJoy Rails:** follow `.claude/skills/record-demo-video` (headed Capybara/Cuprite/Ferrum screencast + ffmpeg).
   - **Playwright:** enable browser-context video in the existing context; close the context to finalize the file.
   - **CDP/OS capture:** only when the driver or native UI requires it; confirm the recorder/protocol is available first.
   - **No supported path:** report it; fall back to screenshots/logs only if they establish the behavior.
2. Plan one short clip: initial state → action → visible outcome.
   - Keep scripted setup short and disclose it.
   - Use real interaction for the claimed behavior.
3. Local/test data only. No production changes, messages/payments, private-info exposure, or other external side effects.
4. Save to the requested evidence location, else a descriptively named scratch path outside product artifacts.
5. Finalize, open/play it, and confirm the full sequence is present.
6. Delete temporary clips unless asked to keep them.
7. Don't infer persistence, backend state, or unshown steps from a clip.
8. Uploading/attaching to a PR is a separate outward action; do it only when requested.

## Report

- path
- duration
- actions shown
- scripted setup
- limitations

Never claim a recording or behavior the clip doesn't establish.
