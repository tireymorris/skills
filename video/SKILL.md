---
name: video
description: Record a short UI clip when timing, animation, or multi-step behavior is hard to establish with screenshots.
---

# UI video evidence

Use video only when timing, animation, or a multi-step interaction is material and a screenshot or text log cannot establish the result. For static states, use `screenshot` instead.

## Record procedure

1. Identify the existing test/browser driver and use the project's supported capture path. Do not add a recorder dependency only for evidence.
   - **TravelJoy Rails:** follow `.claude/skills/record-demo-video` (headed Capybara/Cuprite/Ferrum screencast plus ffmpeg).
   - **Playwright:** enable browser-context video in the existing context, then close that context to finalize the file.
   - **CDP/OS capture:** use only when the existing driver or native UI requires it; verify the recorder/protocol is available before starting.
   - **No supported path/tool:** report that video could not be captured; use screenshots or logs only if they establish the relevant behavior.
2. Plan one short clip that shows the initial state, the action, and the visible outcome. Keep scripted setup short and identify it in the report. Use real interaction for the behavior being claimed.
3. Use local/test data. Avoid production changes, sending messages/payments, exposing private information, or other external side effects.
4. Save to the requested evidence location, otherwise a descriptively named scratch/evidence path outside unexplained product artifacts. Finalize the recording, open/play it, and check that the full sequence is present. Delete temporary clips unless the user asked to retain them.
5. Do not infer persistence, backend state, or unshown steps from a clip. Uploading or attaching it to a PR is a separate outward action; do that only when requested.

## Report

Give the path, duration, actions shown, scripted setup, and limitations. Never claim a recording or behavior that the clip does not establish.
