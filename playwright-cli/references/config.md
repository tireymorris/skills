# Configuration

## Sources and precedence

Highest first:

1. Command-line options
2. Environment variables
3. Workspace or explicit config: `.playwright/cli.config.json` (auto-loaded) or `--config <path>`
4. Global config: `~/.playwright/cli.config.json`

- Config files are JSON or INI.
- Relative paths in a config file resolve against that file's directory.
- Env var and CLI paths resolve against the current working directory.
- Session names come from `--session` or `PLAYWRIGHT_CLI_SESSION`.
- Automatic snapshots always use full mode.

```bash
playwright-cli --config path/to/config.json open example.com
```

INI uses dot-separated names:

```ini
browser.browserName=chromium
browser.launchOptions.headless=true
browser.contextOptions.viewport=1280x720
```

## Schema

| Key | Type | Default / notes |
|---|---|---|
| `browser.browserName` | `'chromium' \| 'firefox' \| 'webkit'` | |
| `browser.isolated` | boolean | Keep profile in memory |
| `browser.userDataDir` | string | Profile dir; persistent profiles default to the CLI's session data dir |
| `browser.launchOptions` | `playwright.LaunchOptions` | `channel`, `headless`, `executablePath`, … ([launchPersistentContext](https://playwright.dev/docs/api/class-browsertype#browser-type-launch-persistent-context)) |
| `browser.contextOptions` | `playwright.BrowserContextOptions` | e.g. `viewport` |
| `browser.cdpEndpoint` | string | CDP endpoint (Chromium family) |
| `browser.cdpHeaders` | `Record<string, string>` | CDP connect headers |
| `browser.cdpTimeout` | number | 30000; `0` disables |
| `browser.remoteEndpoint` | `string \| (ConnectOptions & { endpoint })` | Playwright server; forwards `exposeNetwork`, `headers`, `slowMo`, `timeout` |
| `browser.initPage` | `string[]` | TypeScript init files for the Playwright page |
| `browser.initScript` | `string[]` | JS run in every page before page scripts |
| `extension` | boolean | Connect to running Edge/Chrome; needs Playwright Extension |
| `tabGroup` | boolean | true; group extension-controlled tabs |
| `sessionColor` | string | blue, red, yellow, green, pink, purple, cyan, orange; default first unused |
| `background` | boolean | false; don't activate tabs or focus window (extension) |
| `saveSession` | boolean | Save session log to output dir |
| `webmcp` | boolean | true |
| `secrets` | `Record<string, string>` | Replace matching plain text in responses with secret names; not a security feature |
| `redactUrlParams` | `string[]` | Query/fragment params (`access_token`, `code`) shown as `<redacted>`; not a security feature |
| `outputDir` | string | `.playwright-cli` where the session was opened/attached; only auto-named files (explicit names resolve against the command's cwd) |
| `outputMaxSize` | number | Bytes before old output files are evicted |
| `console.level` | `'error' \| 'warning' \| 'info' \| 'debug'` | `info`; each level includes more severe ones |
| `network.allowedOrigins` | `string[]` | Allow all; full origins or wildcard ports (`http://localhost:*`) |
| `network.blockedOrigins` | `string[]` | Matching both lists → blocked |
| `testIdAttribute` | string | `data-testid` |
| `timeouts.action` | number | 5000 |
| `timeouts.navigation` | number | 60000 |
| `timeouts.expect` | number | 5000 |
| `timeouts.settle` | number | 500; wait after each action for triggered work |
| `timeouts.idle` | number | 1 hour for launched headless; none for headed/attached; `0` disables |
| `imageResponses` | `'allow' \| 'omit' \| 'only'` | `allow`; `only` prints `undefined` for screenshots without an explicit filename |
| `filePaths` | `'relative' \| 'absolute'` | `relative` to the command's cwd |
| `snapshot.boxes` | boolean | Add `[box=x,y,width,height]` (viewport CSS pixels) |
| `allowUnrestrictedFileAccess` | boolean | Blocked by default; `file://` navigation only; guardrail, not a security boundary |
| `codegen` | `'typescript' \| 'python' \| 'java' \| 'csharp' \| 'none'` | Code generation language |

## Environment variables

- Set before `open` or `attach`; changes don't reconfigure a running session.
- Booleans accept `true`/`1` or `false`/`0`.

| Variable | Effect |
|---|---|
| `PLAYWRIGHT_CLI_SESSION` | Default session name |
| `PLAYWRIGHT_MCP_ALLOWED_ORIGINS` | `;`-separated trusted origins; default all. Not a security boundary; doesn't affect redirects |
| `PLAYWRIGHT_MCP_BLOCKED_ORIGINS` | `;`-separated blocked origins; evaluated before allowlist; alone, non-matching requests pass. Not a security boundary; doesn't affect redirects |
| `PLAYWRIGHT_MCP_ALLOW_UNRESTRICTED_FILE_ACCESS` | Allow `file://` navigation |
| `PLAYWRIGHT_MCP_BACKGROUND` | Extension: don't activate tabs or focus window |
| `PLAYWRIGHT_MCP_BLOCK_SERVICE_WORKERS` | Block service workers |
| `PLAYWRIGHT_MCP_BROWSER` | Browser or channel: chrome, chromium, firefox, webkit, msedge |
| `PLAYWRIGHT_MCP_CDP_ENDPOINT` | CDP endpoint |
| `PLAYWRIGHT_MCP_CDP_HEADERS` | One `"Name: value"` header (use `browser.cdpHeaders` for several) |
| `PLAYWRIGHT_MCP_CDP_TIMEOUT` | CDP connect timeout ms; 30000; `0` disables |
| `PLAYWRIGHT_MCP_CODEGEN` | typescript, python, java, csharp, none; default typescript or `PW_LANG_NAME` |
| `PLAYWRIGHT_MCP_CONFIG` | Config file path |
| `PLAYWRIGHT_MCP_CONSOLE_LEVEL` | error, warning, info, debug |
| `PLAYWRIGHT_MCP_DEVICE` | Device, e.g. "iPhone 15" |
| `PLAYWRIGHT_MCP_EXECUTABLE_PATH` | Browser executable |
| `PLAYWRIGHT_MCP_EXTENSION` | Connect via Playwright Extension (Edge/Chrome) |
| `PLAYWRIGHT_MCP_FILE_PATHS` | relative (default) or absolute |
| `PLAYWRIGHT_MCP_GRANT_PERMISSIONS` | Comma list, e.g. "geolocation,clipboard-read,clipboard-write" |
| `PLAYWRIGHT_MCP_HEADLESS` | Headless (default) |
| `PLAYWRIGHT_MCP_IDLE_TIMEOUT` | Idle shutdown ms; 1 hour launched headless, never headed/attached; `0` disables |
| `PLAYWRIGHT_MCP_IGNORE_HTTPS_ERRORS` | Ignore HTTPS errors |
| `PLAYWRIGHT_MCP_IMAGE_RESPONSES` | allow (default), omit, only |
| `PLAYWRIGHT_MCP_INIT_PAGE` | TypeScript file evaluated on the Playwright page |
| `PLAYWRIGHT_MCP_INIT_SCRIPT` | One JS init script (use `browser.initScript` for several) |
| `PLAYWRIGHT_MCP_ISOLATED` | In-memory profile |
| `PLAYWRIGHT_MCP_MOBILE` | Generic mobile (Pixel 10 / iPhone 17); not with `DEVICE`; no Firefox |
| `PLAYWRIGHT_MCP_NO_TAB_GROUP` | Don't group extension tabs |
| `PLAYWRIGHT_MCP_SANDBOX` | Enable browser sandbox |
| `PLAYWRIGHT_MCP_OUTPUT_DIR` | Dir for auto-named output files |
| `PLAYWRIGHT_MCP_OUTPUT_MAX_SIZE` | Output eviction threshold, bytes |
| `PLAYWRIGHT_MCP_PROXY_SERVER` | e.g. "http://myproxy:3128", "socks5://myproxy:8080" |
| `PLAYWRIGHT_MCP_PROXY_BYPASS` | Comma list, e.g. ".com,chromium.org,.domain.com" |
| `PLAYWRIGHT_MCP_REDACT_URL_PARAMS` | Comma list, e.g. "access_token,code" |
| `PLAYWRIGHT_MCP_REMOTE_HEADERS` | One `"Name: value"` header for remote endpoint (use `browser.remoteEndpoint.headers` for several) |
| `PLAYWRIGHT_MCP_SECRETS_FILE` | dotenv-format secrets file |
| `PLAYWRIGHT_MCP_SESSION_COLOR` | Extension tab group color |
| `PLAYWRIGHT_MCP_STORAGE_STATE` | Storage state file for isolated sessions |
| `PLAYWRIGHT_MCP_TEST_ID_ATTRIBUTE` | Test id attribute; `data-testid` |
| `PLAYWRIGHT_MCP_TIMEOUT_ACTION` | ms; 5000 |
| `PLAYWRIGHT_MCP_TIMEOUT_NAVIGATION` | ms; 60000 |
| `PLAYWRIGHT_MCP_TIMEOUT_SETTLE` | ms; 500 |
| `PLAYWRIGHT_MCP_USER_AGENT` | User agent |
| `PLAYWRIGHT_MCP_USER_DATA_DIR` | Profile dir; without it `--persistent` uses the CLI session data dir |
| `PLAYWRIGHT_MCP_VIEWPORT_SIZE` | e.g. "1280x720" |
| `PLAYWRIGHT_MCP_WEBMCP` | Expose WebMCP tools; enabled by default |
