# Session management

## Named sessions

Each session has independent cookies, localStorage/sessionStorage, IndexedDB, cache, history, and tabs.

```bash
playwright-cli -s=auth open https://app.example.com/login
playwright-cli -s=public open https://example.com
playwright-cli -s=auth fill e1 "user@example.com"
playwright-cli -s=public snapshot
```

- Omitting `-s` uses the default session.
- Name sessions by purpose (`-s=github-auth`, `-s=docs-scrape`), not `-s=s1`.
- Profiles are in memory by default.
  - `open --persistent` saves to an auto-generated location.
  - `open --profile=/path/to/profile` uses a custom directory (only when requested).

## Lifecycle

```bash
playwright-cli list
playwright-cli close                    # default session
playwright-cli -s=mysession close
playwright-cli close-all
playwright-cli kill-all                 # stale/zombie daemons
playwright-cli delete-data              # default session profile
playwright-cli -s=mysession delete-data
```

- Close sessions when done.
- Delete stale session data to free disk space.

## Concurrent sessions

```bash
playwright-cli -s=site1 open https://site1.com &
playwright-cli -s=site2 open https://site2.com &
wait
playwright-cli -s=site1 snapshot
playwright-cli -s=site2 snapshot
playwright-cli close-all
```

## Attach by channel (CDP)

The target browser needs remote debugging: open `chrome://inspect/#remote-debugging` and check "Allow remote debugging for this browser instance".

```bash
playwright-cli attach --cdp=chrome
playwright-cli attach --cdp=chrome-canary
playwright-cli attach --cdp=msedge
playwright-cli attach --cdp=msedge-dev
playwright-cli attach --cdp=http://localhost:9222   # any CDP endpoint
```

- Channels: `chrome`, `chrome-beta`, `chrome-dev`, `chrome-canary`, `msedge`, `msedge-beta`, `msedge-dev`, `msedge-canary`.
- Without `--session`, the session is named after the channel (`--cdp=msedge` → `msedge`).
  - Parallel Chrome and Edge attaches don't collide on `default`.

## Attach via extension

Uses the user's everyday profile (tabs, logins, cookies). Requires the Playwright Extension.

```bash
playwright-cli attach --extension=chrome
# colors: blue, red, yellow, green, pink, purple, cyan, orange
playwright-cli attach --extension=msedge --session=finance --session-color=blue
playwright-cli -s=finance goto https://example.com
playwright-cli -s=finance snapshot
```

- Name the browser; the extension may be in Edge and not Chrome.
- Not installed → `Playwright Extension not found in "<profile path>"`.
  - Try the other browser, or ask the user to install it.
- The session controls only the tabs the user picked on the connect page plus tabs it opened.
- Those tabs form a tab group titled with the session name.
- Without `--session`, the name is the browser (`chrome`, `msedge`).
- Without `--session-color`, the group takes the first color no other session uses.
- `--no-tab-group` leaves tabs where the user has them.

## Detach

The external browser keeps running.

```bash
playwright-cli detach                         # default attached session
playwright-cli -s=msedge detach
playwright-cli -s=finance detach              # tabs stay; group turns gray
playwright-cli -s=finance detach --close-tabs # close all session tabs
```

- `detach` works only on `attach` sessions; use `close` for `open` sessions.
- `--close-tabs` works only on `attach --extension` sessions.
  - It closes user-picked session tabs too, never other user tabs.

## Open options

```bash
playwright-cli open https://example.com --config=.playwright/my-cli.json
playwright-cli open https://example.com --browser=firefox
playwright-cli open https://example.com --headed
playwright-cli open https://example.com --persistent
```
