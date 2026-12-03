# agent-browser

Use `agent-browser` from bash when you need visual verification in the sandbox.

## When To Use It

- Capture screenshots of a UI before or after a change
- Record short interaction videos that upload to the session
- Compare two states with a visual diff
- Inspect accessibility structure or page snapshots

## Core Commands

```bash
agent-browser screenshot --json /tmp/current.png
agent-browser screenshot --full --json /tmp/full-page.png
agent-browser screenshot --annotate --json /tmp/annotated.png
agent-browser diff screenshot --baseline /tmp/before.png -o /tmp/diff.png
```

Prefer `--json` when you need machine-readable output such as a saved path.

## Console, Network and Page Speed

`agent-browser` records console messages, errors and network requests from the moment it opens a
page: no setup, and no reload.

```bash
agent-browser console                          # console messages (--json for raw arguments)
agent-browser errors                           # uncaught exceptions
agent-browser network requests --type xhr,fetch --status 4xx   # also --filter <url part>, --method POST
agent-browser network request <requestId> --json   # one request in full, response body included
agent-browser network har start                # record a flow, text response bodies included
agent-browser network har stop /tmp/flow.har
agent-browser vitals                           # reloads the page, then LCP, CLS, INP, TTFB, FCP
```

`vitals` measures a fresh load: it reloads the current page (or opens the URL you give it), which
discards unsaved input and the state you clicked into, so run it last. Without `--json`,
`network request` prints only the URL. A recording of a busy page runs to many megabytes: query it
with `jq` rather than reading it whole.

## Why a Page Is Slow, Memory, Lighthouse and CSS: Chrome DevTools

Use `chrome-devtools` (preinstalled) only when the numbers above aren't enough: to see why a page is
slow, take a memory snapshot, run a Lighthouse audit, or inspect CSS rules. It attaches to
agent-browser's Chrome and records only what happens after it attaches, so it never shows earlier
console messages or requests.

```bash
chrome-devtools start --wsEndpoint="$(agent-browser get cdp-url)" --no-performance-crux
chrome-devtools list_pages      # your page's id
chrome-devtools performance_start_trace <page-id> --reload true --autoStop true   # reloads the page
chrome-devtools performance_analyze_insight <page-id> <insight-set-id> <insight>  # e.g. NAVIGATION_0 LCPBreakdown
chrome-devtools stop            # detaches; agent-browser's Chrome stays open
```

Anything that reloads or navigates the page loses unsaved input: `vitals`, `navigate_page`, the
trace unless started with `--reload false`, and `lighthouse_audit` unless given `--mode snapshot`
(both reload by default). To look at the page as it is, use
`lighthouse_audit <page-id> --mode snapshot`, or run
`performance_start_trace <page-id> --reload false --autoStop false`, act on the page, then run
`performance_stop_trace <page-id>`. The trace prints the insight set ids and the insights available
in each: pass those to `performance_analyze_insight` rather than the example values. Always `start`
it as above first. Here it can only attach: it has no Chrome of its own, so its guide's advice to
skip `start` ends in an error. That guide covers memory snapshots, Lighthouse and CSS rules:
`/opt/openinspect/tools/node_modules/chrome-devtools-mcp/skills/chrome-devtools-cli/SKILL.md`. It
sends nothing to Google here: usage statistics are off in `~/.config/cd4a/config.json`, and
`--no-performance-crux` keeps trace URLs from Google's field-data service.

## Uploading Screenshots

Screenshots only appear in the Open-Inspect session after upload.

```bash
upload-media /tmp/current.png --caption "Dashboard after fix"
upload-media /tmp/full-page.png --full-page
upload-media /tmp/annotated.png --annotated
upload-media /tmp/current.png \
  --source-url "http://127.0.0.1:3000" \
  --viewport '{"width":1440,"height":900}'
```

## Working Pattern

1. Capture the current state with `agent-browser screenshot`.
2. Make or verify the UI change.
3. Upload the screenshot with `upload-media`.
4. When useful, upload before/after/diff images as separate artifacts.

## Recording Videos

Use `agent-browser record` for browser recordings. Record to an `.mp4` path so `agent-browser`
encodes a silent MP4, then probe actual dimensions/duration with `ffprobe` and upload with
`upload-media`.

```bash
set -e
agent-browser open "http://127.0.0.1:3000/checkout"
agent-browser set viewport 1440 900
agent-browser snapshot -i
STARTED_AT_MS=$(date +%s%3N)
agent-browser record start /tmp/opencode/checkout-flow.mp4
recording_started=1
trap 'if [ "${recording_started:-0}" = "1" ]; then agent-browser record stop || true; fi' EXIT

interaction_exit_code=0
agent-browser click "[data-testid=continue]" || interaction_exit_code=$?
agent-browser wait 1000 || interaction_exit_code=$?

agent-browser record stop
recording_started=0
trap - EXIT
ENDED_AT_MS=$(date +%s%3N)
exit "$interaction_exit_code"
```

When recording manually, always pair `agent-browser record start /tmp/opencode/demo.mp4` with
`agent-browser record stop`, then probe and upload the resulting MP4. Use the `record-video` skill
when you need the complete metadata and upload command pattern.

```bash
ffprobe -v error -print_format json -show_streams -show_format /tmp/opencode/demo.mp4
```

Use stable selectors like `[data-testid=...]`, `[data-clear-completed]`, or `#todo-title` when
possible. Run `agent-browser snapshot -i` before recording if labels or selectors are uncertain. Do
not leave a recording active after completing the interaction.
