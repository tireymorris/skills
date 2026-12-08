# Running Playwright code

```bash
playwright-cli run-code "async page => {
  // page.context() for browser context operations
}"
playwright-cli run-code --filename=./my-script.js
```

## Constraints

- Code must be a single function expression; it is wrapped in `(...)` and evaluated.
- No `import`/`export`/`require`.
- Runs in an isolated context, not full Node.js.
  - Unavailable: `require`, `process`, Node modules.
  - Available: `setTimeout`, `setInterval`, `fetch`, `URL`, `Buffer`, `crypto`, `AbortController`, `TextEncoder`, `TextDecoder`.
- Event listener errors are reported as console errors.

## Snippets

Bodies below go inside `playwright-cli run-code "async page => { ... }"`.

| Task | Body |
|---|---|
| Geolocation | `await page.context().grantPermissions(['geolocation']); await page.context().setGeolocation({ latitude: 37.7749, longitude: -122.4194 });` |
| Clear geolocation | `await page.context().clearPermissions();` |
| Grant permissions | `await page.context().grantPermissions(['geolocation', 'notifications', 'camera', 'microphone']);` |
| Permission for origin | `await page.context().grantPermissions(['clipboard-read'], { origin: 'https://example.com' });` |
| Color scheme | `await page.emulateMedia({ colorScheme: 'dark' });` (or `'light'`) |
| Reduced motion | `await page.emulateMedia({ reducedMotion: 'reduce' });` |
| Print media | `await page.emulateMedia({ media: 'print' });` |
| Wait for network idle | `await page.waitForLoadState('networkidle');` |
| Wait for element hidden | `await page.locator('.loading').waitFor({ state: 'hidden' });` |
| Wait for condition | `await page.waitForFunction(() => window.appReady === true);` |
| Wait with timeout | `await page.locator('.result').waitFor({ timeout: 10000 });` |
| Click in iframe | `const frame = page.locator('iframe#my-iframe').contentFrame(); await frame.locator('button').click();` |
| List frames | `return page.frames().map(f => f.url());` |
| Read clipboard | `await page.context().grantPermissions(['clipboard-read']); return await page.evaluate(() => navigator.clipboard.readText());` |
| Write clipboard | `await page.evaluate(text => navigator.clipboard.writeText(text), 'Hello clipboard!');` |
| Title / URL / HTML / viewport | `return await page.title();` · `return page.url();` · `return await page.content();` · `return page.viewportSize();` |
| Evaluate with arg | `const multiplier = 5; return await page.evaluate(m => document.querySelectorAll('li').length * m, multiplier);` |

Download:

```bash
playwright-cli run-code "async page => {
  const downloadPromise = page.waitForEvent('download');
  await page.getByRole('link', { name: 'Download' }).click();
  const download = await downloadPromise;
  await download.saveAs('./downloaded-file.pdf');
  return download.suggestedFilename();
}"
```

Error handling:

```bash
playwright-cli run-code "async page => {
  try {
    await page.getByRole('button', { name: 'Submit' }).click({ timeout: 1000 });
    return 'clicked';
  } catch (e) {
    return 'element not found';
  }
}"
```

Login and save state:

```bash
playwright-cli run-code "async page => {
  await page.goto('https://example.com/login');
  await page.getByRole('textbox', { name: 'Email' }).fill('user@example.com');
  await page.getByRole('textbox', { name: 'Password' }).fill('secret');
  await page.getByRole('button', { name: 'Sign in' }).click();
  await page.waitForURL('**/dashboard');
  await page.context().storageState({ path: 'auth.json' });
  return 'Login successful';
}"
```

Scrape several pages:

```bash
playwright-cli run-code "async page => {
  const results = [];
  for (let i = 1; i <= 3; i++) {
    await page.goto(\`https://example.com/page/\${i}\`);
    const items = await page.locator('.item').allTextContents();
    results.push(...items);
  }
  return results;
}"
```
