# Tracing

Tracing needs an open browser. Start it before the problem; trace the whole flow, not just the failing step.

```bash
playwright-cli open
playwright-cli tracing-start
playwright-cli goto https://example.com   # use goto to record navigation
playwright-cli click e1
playwright-cli fill e2 "test"
playwright-cli tracing-stop
```

## Output (`.playwright-cli/traces/`)

| File | Contents |
|---|---|
| `trace-{timestamp}.trace` | Actions, DOM snapshots before/after each action, screenshots, timing, console messages, source locations |
| `trace-{timestamp}.network` | Requests/responses with headers and bodies, timing (DNS, connect, TLS, TTFB, download), sizes, failures |
| `resources/` | Images, fonts, stylesheets, scripts, response bodies needed to reconstruct page state |

## Trace vs video vs screenshot

| | Trace | Video | Screenshot |
|---|---|---|---|
| Format | `.trace` | `.webm` | `.png`/`.jpeg` |
| DOM inspection | Yes | No | No |
| Network details | Yes | No | No |
| Replay | Step-by-step | Continuous | Single frame |
| Size | Medium | Large | Small |
| Best for | Debugging | Demos | Quick capture |

## Limits

- Adds overhead.
- Large traces use significant disk.
  - Clean up: `find .playwright-cli/traces -mtime +7 -delete`
- Some dynamic content may not replay perfectly.
