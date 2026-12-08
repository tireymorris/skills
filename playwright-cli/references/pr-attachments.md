# Screenshots and videos on PRs

`gh` 2.99+ uploads local files with repeatable `--attach` on `gh pr create`, `gh pr comment`, `gh pr edit`, `gh issue create`, `gh issue comment`, `gh issue edit`.

- Accepted: PNG, JPEG, GIF, WebP, SVG, MP4, MOV, WebM.
  - `screenshot` and `video-start` output attaches as is.
- Attach when it saves the reviewer a checkout:
  - UI fix
  - before/after pair
  - new user-facing flow
  - failure state in a bug report
- Skip for refactors, backend-only changes, and anything the diff already shows.

## Local session

```bash
playwright-cli open http://localhost:3000/settings
playwright-cli screenshot --filename=settings-after.png
playwright-cli video-start settings-flow.webm
playwright-cli click e5
playwright-cli fill e7 "New name" --submit
playwright-cli video-stop

# alt text after "#" (images only)
gh pr create --title "fix(settings): keep name after save" --body-file body.md \
  --attach './settings-after.png#Settings page after saving' --attach ./settings-flow.webm

gh pr comment 123 --body "Recorded the new flow end to end." --attach ./settings-flow.webm
gh issue comment 456 --body "Failure state after submitting the form." --attach ./failure.png
```

- `![alt](./settings-after.png)` in the body places it inline.
  - `gh` rewrites the path to the uploaded URL.
- Unreferenced attachments are appended at the end in flag order.

## Limits

- Images up to 10 MB.
- Videos up to 10 MB (free) / 100 MB (paid).
- No alt text on videos.
- Requires push access.
- GitHub.com and GitHub Enterprise Cloud only.

## From CI

Attach what Playwright Test saves under `test-results` (`screenshot: 'only-on-failure'`, `video: 'retain-on-failure'`):

```yaml
permissions:
  pull-requests: write
steps:
  - run: npx playwright test
  - name: Attach failure screenshots and videos to the PR
    if: failure() && github.event_name == 'pull_request'
    env:
      GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
    run: |
      files=$(find test-results -name '*.png' -o -name '*.webm' | head -20)
      if [ -n "$files" ]; then
        gh pr comment ${{ github.event.pull_request.number }} \
          --body "Failure screenshots and videos from run ${{ github.run_id }}." \
          $(printf -- '--attach %s ' $files)
      fi
```

For a polished walkthrough, record a hero script ([video-recording.md](video-recording.md)) and attach the WebM the same way.
