# Test generation (plan → generate → heal)

Every `playwright-cli` action prints equivalent Playwright TypeScript; that code is the raw material for tests. Sections work independently.

Plan, generate, and heal all start the same way:

1. Run `npx playwright test --debug=cli` in the background.
2. `playwright-cli attach tw-XXXX`.

See [playwright-tests.md](playwright-tests.md).

## 0. How generation works

```bash
playwright-cli open https://example.com/login
playwright-cli snapshot
# e1 [textbox "Email"], e2 [textbox "Password"], e3 [button "Sign In"]
playwright-cli fill e1 "user@example.com"
# Ran Playwright code:
# await page.getByRole('textbox', { name: 'Email' }).fill('user@example.com');
playwright-cli fill e2 "password123"
playwright-cli click e3
# await page.getByRole('button', { name: 'Sign In' }).click();
```

```typescript
import { test, expect } from '@playwright/test';

test('login flow', async ({ page }) => {
  await page.goto('https://example.com/login');
  await page.getByRole('textbox', { name: 'Email' }).fill('user@example.com');
  await page.getByRole('textbox', { name: 'Password' }).fill('password123');
  await page.getByRole('button', { name: 'Sign In' }).click();
  await expect(page).toHaveURL(/.*dashboard/);
});
```

- Generated code uses role locators where possible (`getByRole(...)`).
  - Prefer those over CSS (`locator('#submit-btn')`).
- Snapshot before recording actions to learn the page structure.

### Assertions

Generated code has no assertions; add them manually.

| Matcher | Checks |
|---|---|
| `toBeVisible()` | Rendered and visible |
| `toHaveText(text)` | Text content |
| `toHaveValue(value)` / `toBeEmpty()` | Input/select value |
| `toBeChecked()` / `not.toBeChecked()` | Checkbox state |
| `toMatchAriaSnapshot(snapshot)` | Partial accessibility snapshot of page or locator |

- For text assertions, the locator must not contain the element's own text.
  - `getByTestId()` or `getByLabel()` usually work.
  - With a text-based locator, use `toBeVisible()` instead.
- Aria snapshots need only what the assertion requires.
  - Use regexps for unstable values.

```bash
playwright-cli --raw generate-locator e5          # getByRole('button', { name: 'Submit' })
playwright-cli --raw eval "el => el.textContent" e5
playwright-cli --raw eval "el => el.value" e5
playwright-cli --raw snapshot                     # or: snapshot e5 to scope
```

```typescript
await expect(page.getByRole('alert', { name: 'Success' })).toBeVisible();
await expect(page.getByTestId('main-header')).toHaveText('Welcome, user');
await expect(page.getByRole('textbox', { name: 'Email' })).toHaveValue('user@example.com');
await expect(page.getByRole('checkbox', { name: 'Enable notifications' })).toBeChecked();
await expect(page).toMatchAriaSnapshot(`
  - heading "Welcome, user"
  - link /\\d+ new messages?/
  - button "Sign out"
`);
await expect(page.getByRole('navigation')).toMatchAriaSnapshot(`
  - link "Home"
  - link /\\d+ new messages?/
  - link "Profile"
`);
```

## 1. Plan

Goal: a spec file (`specs/<feature>.plan.md`) listing scenarios. Always write it to a file.

### 1.1 Workspace

```bash
test -f playwright.config.ts || test -f playwright.config.js
npx --no-install playwright --version
```

No Playwright install → `npm init playwright@latest`; let the user pick defaults.

### 1.2 Seed test

A seed test lands the page in every scenario's starting state (navigation, login, feature flags). `--debug=cli` pauses inside it. If none exists, create one that at least navigates.

Minimal:

```ts
// tests/seed.spec.ts
import { test } from '@playwright/test';

test('seed', async ({ page }) => {
  await page.goto('https://example.com/');
});
```

Preferred: navigation in a fixture that scenario tests reuse.

```ts
// tests/fixtures.ts
import { test as baseTest } from '@playwright/test';
export { expect } from '@playwright/test';

export const test = baseTest.extend({
  page: async ({ page }, use) => {
    await page.goto('https://example.com/');
    await use(page);
  },
});
```

```ts
// tests/seed.spec.ts
import { test } from './fixtures';

test('seed', async ({ page }) => {
  // Fixture already navigates. This empty body tells agents where to start.
});
```

### 1.3 Explore

```bash
PLAYWRIGHT_HTML_OPEN=never npx playwright test tests/seed.spec.ts --debug=cli   # background
# wait for "Debugging Instructions" and tw-XXXX
playwright-cli attach tw-XXXX
playwright-cli resume                  # let the seed run fully
playwright-cli snapshot
playwright-cli click e5
playwright-cli eval "location.href"
playwright-cli show --annotate         # ask the user to point at something
```

Map:

- Interactive surfaces (forms, buttons, lists, filters, modals)
- Primary journeys end-to-end
- Edge cases: empty states, validation errors, very long input, boundary values
- Persistence: reload, local/session storage, URL fragments
- Navigation: which controls change the URL, back/forward behaviour

- Always go through the test, not a bare `open <url>`, to capture its custom setup.
- Stop the background test when done.

### 1.4 Spec format

```markdown
# <Feature> Test Plan

## Application Overview

<One paragraph describing what the feature does and why it matters.>

## Test Scenarios

### 1. <Group Name>

**Seed:** `tests/seed.spec.ts`

#### 1.1. <kebab-case-scenario-name>

**File:** `tests/<group>/<kebab-case-scenario-name>.spec.ts`

**Steps:**
  1. <Concrete user step>
    - expect: <observable outcome>
    - expect: <another observable outcome>
  2. <Next step>
    - expect: <outcome>

#### 1.2. <next-scenario>
...

### 2. <Next Group>

**Seed:** `tests/seed.spec.ts`
...
```

- Scenarios are independent and start from the seed's fresh state.
  - Never chain them.
- Scenario names are kebab-case and match the file (`should-add-single-todo` → `should-add-single-todo.spec.ts`).
- Cover happy path, edge cases, validation, negative flows, persistence.
- Write user-level steps ("Type 'Buy milk' into the input"), not API-level ("call `fill`").
- Each `- expect:` becomes an assertion.

## 2. Generate

Inputs:

- spec file
- target: a scenario (`1.2`), a group (`1`), or all
- seed file from the group's `**Seed:**` line

### 2.1 One scenario

Run scenarios in sequence, never in parallel; they share the seed session.

```bash
PLAYWRIGHT_HTML_OPEN=never npx playwright test <seed-file> --debug=cli   # background
playwright-cli attach tw-XXXX
playwright-cli resume
```

1. Go through the test, not a bare `open <url>`.
2. Walk the `Steps:` with `playwright-cli`.
   - The spec is the plan; the live app is the source of truth.
   - If a step is vague, references a missing element, or contradicts the app, update the spec and continue.
3. Add an assertion for each `- expect:`.
4. Write the test at the spec's path.
5. Close the CLI session.
6. Stop the background test before the next scenario.

```ts
// spec: specs/basic-operations.plan.md
// seed: tests/seed.spec.ts
import { test, expect } from './fixtures';   // or '@playwright/test' if no fixtures file

test.describe('Signing in and out', () => {
  test('should sign in', async ({ page }) => {
    // 1. Navigate to the application
    // (handled by the seed fixture)

    // 2. Type 'John Doe' into the username field
    await page.getByRole('textbox', { name: 'username' }).fill('John Doe');

    // 3. Type password
    await page.getByRole('textbox', { name: 'password' }).fill('TestPassword');

    // 4. Press Enter to submit
    await page.getByRole('textbox', { name: 'password' }).press('Enter');

    await expect(page.getByRole('heading')).toContainText('Welcome, John Doe!');
  });
});
```

- One test per file.
- File path, describe name, and test name come verbatim from the spec, minus the ordinal.
- Prefix each step's actions with `// N. <step text>`.
- Import from `./fixtures` if present; otherwise `@playwright/test`.

### 2.2 Several scenarios

- Loop 2.1 one scenario at a time.
- Restart the seed between scenarios.
- Stop each run before starting the next.

### 2.3 Run

```bash
PLAYWRIGHT_HTML_OPEN=never npx playwright test tests/<group>/<scenario>.spec.ts
```

Failures → Heal.

## 3. Heal

1. Find failures: `PLAYWRIGHT_HTML_OPEN=never npx playwright test`.
   - Record the `<file>:<line>` entries.
   - Fix them one at a time, never in parallel.
2. Debug one:

   ```bash
   PLAYWRIGHT_HTML_OPEN=never npx playwright test tests/<group>/<scenario>.spec.ts:<line> --debug=cli
   playwright-cli attach tw-XXXX
   ```

   - Step or run to just before the failing action or assertion.
   - Then inspect:

   ```bash
   playwright-cli snapshot          # element changed / moved / renamed?
   playwright-cli console           # app errors?
   playwright-cli requests          # failed request? wrong payload?
   playwright-cli show --annotate   # ask the user to point somewhere
   ```

   - Common causes:
     - selector drift
     - new wrapper element
     - label/ARIA rename
     - timing (transition, async load)
     - changed assertion text
     - test data leaking between runs
   - Rehearse the fix with `playwright-cli`; paste the generated code into the test.
3. Apply the fix to the locator, assertion, step order, or inputs.
   - Stop the debug run.
   - Rerun the single test.
   - Never skip hooks or add sleeps.
   - Never use `networkidle`.
4. Reconcile with the spec (from the test's `// spec:` header):

   | Fix | Action |
   |---|---|
   | Technical only (locator drift, better assertion); user-level behaviour unchanged | Leave spec |
   | Changed user-visible steps, inputs, order, or outcomes | Update spec; keep scenario id and file path |
   | Unclear: intentional change or regression | Stop and ask the user, giving the scenario id (`2.3`), the mismatched spec lines, and the observed behaviour (snapshot excerpt or outcome) |

   After the user answers, update the spec or flag the test as covering a bug.
5. Rerun after each fix.
6. App is wrong and the user confirmed a bug → `test.fixme(...)` with a comment linking the decision or issue.
   - Never silently skip.
