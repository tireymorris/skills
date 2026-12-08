# Testing anti-patterns

Load when writing/changing tests, adding mocks, or considering test-only methods in production code.

Rules:

1. Test real behavior, not mock behavior.
2. Never add test-only methods to production classes.
3. Never mock without understanding the dependency.

## 1. Asserting on mocks

```typescript
// ❌ BAD: asserts the mock exists
test('renders sidebar', () => {
  render(<Page />);
  expect(screen.getByTestId('sidebar-mock')).toBeInTheDocument();
});
```

- Verifies mock presence, not behavior.
- Passes when the mock is present, fails when absent; says nothing about real behavior.

```typescript
// ✅ GOOD: test the real component
test('renders sidebar', () => {
  render(<Page />);  // sidebar not mocked
  expect(screen.getByRole('navigation')).toBeInTheDocument();
});
// If the sidebar must be mocked for isolation, assert Page's behavior, not the mock.
```

Before asserting on a mock element: does this assert real behavior or mock existence? If mock existence, delete the assertion or unmock the component.

## 2. Test-only methods in production

```typescript
// ❌ BAD: destroy() only used in tests
class Session {
  async destroy() {
    await this._workspaceManager?.destroyWorkspace(this.id);
  }
}
afterEach(() => session.destroy());
```

- Pollutes the production class.
- Dangerous if called in production.
- Violates YAGNI and separation of concerns.
- Confuses object lifecycle with entity lifecycle.

```typescript
// ✅ GOOD: cleanup lives in test-utils/
export async function cleanupSession(session: Session) {
  const workspace = session.getWorkspaceInfo();
  if (workspace) {
    await workspaceManager.destroyWorkspace(workspace.id);
  }
}
afterEach(() => cleanupSession(session));
```

Before adding a production method:

- Only used by tests? → put it in test utilities.
- Does this class own the resource's lifecycle? If not → wrong class.

## 3. Mocking without understanding

```typescript
// ❌ BAD: mock removes the config write the test depends on
test('detects duplicate server', () => {
  vi.mock('ToolCatalog', () => ({
    discoverAndCacheTools: vi.fn().mockResolvedValue(undefined)
  }));
  await addServer(config);
  await addServer(config);  // should throw, but won't
});
```

- The mocked method had a side effect the test needed.
- The test passes or fails for the wrong reason.

```typescript
// ✅ GOOD: mock only the slow part
test('detects duplicate server', () => {
  vi.mock('MCPServerManager'); // slow server startup only
  await addServer(config);  // config written
  await addServer(config);  // duplicate detected
});
```

Before mocking:

1. Identify the real method's side effects.
2. Determine whether the test depends on them.
   - If yes: mock a lower level (the slow/external operation) or use a double that preserves the needed behavior.
3. If unsure: run with the real implementation first, observe required behavior, then add minimal mocking at the right level.

Red flags:

- "I'll mock this to be safe"
- "This might be slow, better mock it"
- mocking without understanding the dependency chain

## 4. Incomplete mocks

```typescript
// ❌ BAD: partial mock
const mockResponse = {
  status: 'success',
  data: { userId: '123', name: 'Alice' }
  // missing metadata used downstream (response.metadata.requestId)
};
```

- Hides structural assumptions.
- Downstream code may use omitted fields; failures are silent or misleading.
- Tests pass while integration fails.

```typescript
// ✅ GOOD: mirror the real API
const mockResponse = {
  status: 'success',
  data: { userId: '123', name: 'Alice' },
  metadata: { requestId: 'req-789', timestamp: 1234567890 }
};
```

Before creating a mock response:

1. Check the real response in docs/examples.
2. Include every field the system may consume downstream; if uncertain, every documented field.
3. Verify the mock matches the real schema.

## 5. Tests as an afterthought

Implementation isn't complete without tests. Cycle:

1. Write a failing test.
2. Implement to pass.
3. Refactor.
4. Then claim complete.

## Over-complex mocks

Warning signs:

- setup longer than test logic
- mocking most dependencies to force a pass
- mocks missing methods real components have
- test breaks when the mock changes

Ask whether the mock is necessary; integration tests with real components may be simpler.

## How TDD prevents these

1. Test first → defines the behavior under test.
2. Watch it fail → confirms the failure is the behavior gap, not mock wiring.
3. Minimal implementation → no test-only production methods.
4. Real dependencies first → shows what's needed before mocking.

A test asserting mock behavior means mocks were added before observing failure against real code.

## Quick reference

| Anti-pattern | Fix |
|---|---|
| Assert on mock elements | Test the real component or unmock it |
| Test-only methods in production | Move to test utilities |
| Mock without understanding | Understand dependencies first; mock minimally |
| Incomplete mocks | Mirror the real API completely |
| Tests as afterthought | Tests first |
| Over-complex mocks | Consider integration tests |

## Red flags

- assertions on `*-mock` test IDs
- methods only called in test files
- mock setup >50% of the test
- test fails when the mock is removed
- mock necessity can't be explained
- mocking without a demonstrated need
