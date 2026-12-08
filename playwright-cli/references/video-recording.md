# Video recording

Produces WebM (VP8/VP9). Requires an open browser.

```bash
playwright-cli open
# --cursor animates a cursor to each action point and paces actions by 800ms
playwright-cli video-start demo.webm --cursor --fps=60
playwright-cli video-chapter "Getting Started" --description="Opening the homepage" --duration=2000
playwright-cli goto https://example.com
playwright-cli snapshot
playwright-cli click e1
playwright-cli video-chapter "Filling Form" --description="Entering test data" --duration=2000
playwright-cli fill e2 "test input"
playwright-cli video-stop
```

Use descriptive filenames (`recordings/login-flow-2024-01-15.webm`).

## Action decorations

| Decoration | Enabled by |
|---|---|
| Cursor | `video-start --cursor` |
| Target highlight box | `--highlight-style` |
| Click point marker | `--point-style` |
| Title callout | `video-show-actions` |

Styles are plain CSS declarations.

```bash
playwright-cli video-show-actions --duration=800 --position=top-right \
  --point-style="width: 20px; height: 20px; border-radius: 50%; background: rgba(255,0,0,.7)" \
  --highlight-style="outline: 2px solid #333; background: rgba(0,128,255,.15)" \
  --title-style="font-size: 16px"
playwright-cli video-hide-actions
```

Programmatic equivalent (better for hero scripts):

```js
await page.screencast.showActions({
  cursor: 'pointer',        // default; animates from previous point. 'none' hides it.
  duration: 800,            // decoration lifetime and action pacing; default 500ms
  position: 'top-right',    // top-left, top, top-right, bottom-left, bottom, bottom-right
  style: {
    // zero-sized, centered on the click point: give it a size or use box-shadow. Hidden when omitted.
    point: 'width: 20px; height: 20px; border-radius: 50%; background: rgba(255, 0, 0, .7)',
    // covers the target. Hidden when omitted. Prefer outline over border (doesn't shrink the box).
    highlight: 'outline: 2px solid #333; background: rgba(0, 128, 255, .15)',
    // 'display: none' keeps the cursor but drops the callout
    title: 'font-size: 16px',
  },
});
```

- Decorations fade out over `duration`; override `animation` in a style to change that.
- The cursor stays at the last action point between actions and across navigations.
  - It travels a slightly curved path.
- `page.screencast.hideActions()` stops annotating and hides the cursor.

## Hero scripts

For videos meant for the user or as proof of work, script the flow and run it with `run-code`.

1. Perform the scenario with the CLI; note every locator and action.
   - Locators are needed to request bounding boxes for highlights.
2. Write the script.
   - Use `pressSequentially` with `delay` for typing.
   - Add reasonable pauses.
3. Run `playwright-cli run-code --filename your-script.js`.

Overlays are `pointer-events: none`; they don't block clicks, fills, or other actions.

```js
async page => {
  await page.screencast.start({ path: 'video.webm', size: { width: 1280, height: 800 }, fps: 60 });
  await page.screencast.showActions({
    duration: 800,
    style: {
      point: 'width: 20px; height: 20px; border-radius: 50%; background: rgba(255, 0, 0, .7)',
      title: 'display: none',
    },
  });
  await page.goto('https://demo.playwright.dev/todomvc');

  // Chapter card: blurs the page, blocks until duration expires, then auto-removes.
  await page.screencast.showChapter('Adding Todo Items', {
    description: 'We will add several items to the todo list.',
    duration: 2000,
  });

  await page.getByRole('textbox', { name: 'What needs to be done?' }).pressSequentially('Walk the dog', { delay: 60 });
  await page.getByRole('textbox', { name: 'What needs to be done?' }).press('Enter');
  await page.waitForTimeout(1000);

  await page.screencast.showChapter('Verifying Results', {
    description: 'Checking the item appeared in the list.',
    duration: 2000,
  });

  // Sticky overlay (no duration) stays during actions.
  const annotation = await page.screencast.showOverlay(`
    <div style="position: absolute; top: 8px; right: 8px;
      padding: 6px 12px; background: rgba(0,0,0,0.7);
      border-radius: 8px; font-size: 13px; color: white;">
      ✓ Item added successfully
    </div>
  `);

  await page.getByRole('textbox', { name: 'What needs to be done?' }).pressSequentially('Buy groceries', { delay: 60 });
  await page.getByRole('textbox', { name: 'What needs to be done?' }).press('Enter');
  await page.waitForTimeout(1500);

  await annotation.dispose();

  // Highlight a locator with a contextual callout.
  const bounds = await page.getByText('Walk the dog').boundingBox();
  await page.screencast.showOverlay(`
    <div style="position: absolute;
      top: ${bounds.y}px;
      left: ${bounds.x}px;
      width: ${bounds.width}px;
      height: ${bounds.height}px;
      border: 1px solid red;">
    </div>
    <div style="position: absolute;
      top: ${bounds.y + bounds.height + 5}px;
      left: ${bounds.x + bounds.width / 2}px;
      transform: translateX(-50%);
      padding: 6px;
      background: #808080;
      border-radius: 10px;
      font-size: 14px;
      color: white;">Check it out, it is right above this text
    </div>
  `, { duration: 2000 });

  await page.screencast.stop();
}
```

## Overlay API

| Method | Use |
|---|---|
| `page.screencast.showChapter(title, { description?, duration?, styleSheet? })` | Full-screen chapter card with blurred backdrop |
| `page.screencast.showOverlay(html, { duration? })` | Custom HTML callouts, labels, highlights |
| `disposable.dispose()` | Remove a sticky overlay (added without duration) |
| `page.screencast.hideOverlays()` / `showOverlays()` | Temporarily hide/show all overlays |
| `page.screencast.showActions({ cursor, duration, position, style })` | Cursor, click point, highlight, title |
| `page.screencast.hideActions()` | Stop annotating, hide cursor |

## Attach to a PR

GitHub accepts WebM as is (`gh` 2.99+):

```bash
gh pr create --title "feat(todo): add items inline" --body-file body.md --attach ./demo.webm
gh pr comment 123 --body "Walkthrough of the new flow." --attach ./demo.webm
gh issue comment 456 --body "Recording of the repro steps." --attach ./repro.webm
```

- Unreferenced attachments are appended to the end of the body.
- Videos are limited to 10 MB (free) / 100 MB (paid).
  - Keep scripts focused.
  - Record at a modest size such as 1280x800.
  - Drop chapters that don't add to the story.
- See [pr-attachments.md](pr-attachments.md).

## Video vs tracing

| | Video | Tracing |
|---|---|---|
| Output | WebM | Trace file (Trace Viewer) |
| Shows | Visual recording | DOM snapshots, network, console, actions |
| Use | Demos, documentation | Debugging, analysis |
| Size | Larger | Smaller |

Recording adds slight overhead; large recordings use significant disk.
