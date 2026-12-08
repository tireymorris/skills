# Running and debugging Playwright tests

## Run

`PLAYWRIGHT_HTML_OPEN=never` skips the interactive HTML report.

```bash
PLAYWRIGHT_HTML_OPEN=never npx playwright test
PLAYWRIGHT_HTML_OPEN=never npm run special-test-command
```

## Debug

1. Run the test with `--debug=cli` in the background.
   - It pauses at the start and prints debugging instructions.
2. Poll its output until "Debugging Instructions" and a session name (`tw-XXXX`) appear.
3. Attach:

   ```bash
   PLAYWRIGHT_HTML_OPEN=never npx playwright test --debug=cli
   # ... debugging instructions for "tw-abcdef" session ...
   playwright-cli attach tw-abcdef
   ```

4. Step over (`step-over`) or run to the suspect location (`pause-at <file>:<line>`, `resume`).
5. Explore with `playwright-cli`.
   - Each action prints Playwright TypeScript to paste into the test.
   - Usually a locator or expectation needs updating; it may also be an app bug.
6. Stop the background test run.
7. Rerun to confirm the test passes.
