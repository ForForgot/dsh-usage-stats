# Usage Statistics · dsh-usage-stats

**English** | [中文](README.zh.md)

A usage dashboard plugin for the DeepSeek Harness desktop Web UI: the sidebar gains a
**Usage Statistics** panel, and opening it gives a full-page usage view — six lifetime
metric cards, a one-year activity heatmap, a daily token trend (bars or monotone lines),
a model-share donut, a token composition breakdown, and a call-detail table (the last
100 calls, 20 per page), with workspace/task filters, a refresh button, and CSV / JSON
export.

The layout and information structure follow
[lanlandeli/dsh-usage-stats](https://github.com/lanlandeli/dsh-usage-stats) (MIT); the
data layer is rewritten against the current dsh 0.2.x / 0.3.x / 0.4.x interfaces and
does not depend on that project's legacy runtime.

## Data sources

- Aggregates (lifetime / heatmap / trend / model share) come from session logs: every
  `assistant/message` event carries the provider-reported `usage` (input / output /
  cache-read / cache-write) and `source.model`.
- **The call table is not produced by a scan**: it comes from the Host's live
  `session/event` feed and is a rolling window of 100 calls (described below).
- Tokens = input + output + cache read + cache write; reasoning is already inside output
  and is not counted twice.
- Forked sessions skip their inherited prefix via `inheritedEventCount`, so a parent and
  its fork are never double counted.
- Everything is computed locally; configuration and index files are written only under
  the local `$DSH_HOME` and never uploaded anywhere.

## Credentials and privacy

- The plugin **reads no credentials**: it does not touch `~/.dsh/.credentials.yaml` and
  does not read `ANTHROPIC_*` / `OPENAI_*` / `XTOOLTECH_*` API-key environment variables.
  It uses exactly one environment variable, `DSH_HOME`, to locate its state directory;
  everything else comes from `sessionQuery` and `session/event`.
- The only files it writes are two JSON files under `$DSH_HOME/usage-stats/`:
  `folds.json` (per-session aggregates) and `recent-calls.json` (the last 100 calls).
  Files are written with mode 0600 and the directory with 0700 (honoured on POSIX;
  on Windows permissions come from the ACL inherited from the user profile directory,
  so only you can read them).
- There is exactly one read-only HTTP route, and it is fenced by the Host's own
  authorization. The fence follows the Host: DSH 0.2 requires the plugin to call
  `connection.requestRejection` (unauthenticated requests get 401); DSH 0.3 removed
  that method and authorizes the route itself at registration (a missing `auth` policy
  already means `required`). So the newer Host rejects centrally and the older one lets
  the plugin reject — neither leaves the route unfenced.
- The repository ships `npm run check:secrets` (run by CI and by `npm test`), which
  scans tracked files for npm/GitHub tokens, private-key blocks, `_authToken` and
  `*_key`/`secret`/`password` assignments, and **absolute Windows user paths** (to keep
  local usernames out of a public repository). `.gitignore` excludes `.npmrc`, `.env*`,
  `*.pem`, `*.key`, and similar.

## Structure

| Path | Purpose |
|---|---|
| `index.js` (Host half) | Registers `GET /usage-stats/summary`: incremental aggregation (live events plus revision-gated rescans and `folds.json` persistence), the rolling call window, export and filter options |
| `client.js` (browser half) | Adds the sidebar icon in `sidebar.panellist`, registers the full-page `usage-stats` panel in `main`, and renders the dashboard |
| `cordis.patch.yml` | Assembles one Host entry row; the browser half is discovered through the `dsh.client` declaration |

The route answers only after the Host has authorized the request, behind the same
Host/Origin and session-token fence as the other `/api` routes.

## Install

From npm (published):

```powershell
dsh plugin --profile desktop add @forforgot/dsh-usage-stats -w
```

From a local directory (development / before publishing):

```powershell
dsh plugin --profile desktop add "<this directory>" -w
```

Either way, **fully quit Harness Desktop and start it again** (the Host half is an
in-process module), then refresh the browser once with `Ctrl+F5`.

Compatibility is declared in `package.json` `peerDependencies`
(`>=0.2.0-0 <0.5.0-0`, covering 0.2.x, 0.3.x, and 0.4.x and their prereleases). When
the runtime major does not match, the plugin manager refuses at install time instead
of breaking after installation. The manifest's `dsh.client.inject` lists only packages
that must load first (layout / sidebar); the `slots` / `locale` / `layout` services the
browser half uses come from the client runtime, and the plugin declares them in its own
`inject` and waits for them.

Verified runtimes (Windows Desktop):

| Version | Result |
|---|---|
| 0.2.1-rc.2, 0.2.1-rc.3, 0.2.2-rc.1, 0.2.2-rc.3, 0.2.2-rc.5 | Works |
| 0.3.0-rc.1, 0.3.0-rc.4 | Works (from 3.0.0). 2.x is refused: its peer range is `<0.3.0-0` and `ctx.connection.requestRejection` was removed |
| 0.4.0-rc.1 | Works (from 3.0.2). Earlier 3.0.x is refused: its peer range is `<0.4.0-0` |

Each upgrade was checked on the live installation: the Loader row reports
`fiberPhase: active`, the route fence rejects unauthenticated requests, the
`sidebar.panellist` and `main` slot registrations are active, the metric cards have
data, and the call table picks up calls made after the upgrade. On 0.3 and 0.4 the
`sessionPersistence` / `sessionQuery` contracts, the JSONL revision format, the
`(session, event)` event signature, and all theme tokens are unchanged from 0.2, so the
revision gate needed no changes.

## Semantics and details

- **Aggregation is maintained incrementally; opening the panel never rescans**: the Host
  subscribes to `session/event` and folds each committed `assistant/message` into its
  session (`applyEventToCell`, the same logic `foldSession` uses for a full fold —
  including the detail that a message without usage still counts toward `messages`).
  Therefore:
  - During a run there is **no periodic full scan** (older versions did one every 5
    minutes; that is gone).
  - Opening the panel reads the in-memory folds and **does not read logs**; one request
    costs `O(sessions + active days × models)`, not a constant (about 2 ms for 24
    sessions).
  - **A restart no longer re-reads unchanged logs**: each start first asks
    `sessionPersistence.list()` for one revision per session (directory metadata plus
    the log's header frame, without decompressing the body) and compares it with the one
    stored in `folds.json`; a match is skipped. Measured on 24 sessions: a full read
    (137 MB plaintext, 38k events) takes about 2.3 s, the metadata scan about 4 ms.
  - The decision is **trust by default off**: skipping is allowed only when
    `location.kind === 'jsonl'` and both `revision` and `sizeBytes` are present; any
    mismatch falls back to reading. A different backend, an older Host, or a missing
    service therefore behaves exactly like 2.1.x.
  - A running (`live`) session's file may trail its memory, so it is judged by
    `observeSession()`'s `cursor` instead: skip when the fold cursor already reaches the
    end of the log (that call copies no events and touches no disk).
  - Backstops: `?refresh=1`, a change of the fold semantics version (see
    `FOLD_LOGIC_VERSION`), and **more than 7 days since the last full pass** all force
    one complete re-fold. Revision comparability across processes is a property of the
    JSONL backend's implementation, not a promise of the service contract; those 7 days
    exist for that reason.
  - A session that first appears during a run is rescanned by itself (parallel batches,
    `BATCH_SIZE = 4`).
  - Folded results are mirrored to `$DSH_HOME/usage-stats/folds.json` (about 1 KB per
    session, 2 s debounce, flushed on unload and exit), so **the first open after a
    restart shows numbers immediately**. **A revision is written only together with the
    fold it describes**: a session whose read failed or was skipped never carries a new
    revision, otherwise the next start would believe the log had already been folded and
    silently lose usage.
  - Live events arriving during a fold are neither lost nor double counted: the whole
    "reading → result published" window for that session is marked as folding, events
    are buffered per session (`tail`), and replayed in `event.seq` order during the
    synchronous commit (`commitFold`). A newer in-memory result is never overwritten by
    an older snapshot either. In a parallel batch a slow session does not cost a fast one
    its events.
- The toolbar's **Refresh** button is a real **full re-fold** (`?refresh=1` ignores the
  "already folded" cache and re-reads everything), for when you suspect the numbers are
  off. While the session list is not yet available the toolbar shows
  `Reading session list…`; during a rescan it shows `Summarizing n/m sessions…`. Neither
  ever claims "no usage data to show" — as long as the live call window has entries, the
  table keeps showing them.
- **The range selector governs the charts**: the trend chart, model usage (donut plus
  the model rows beside it) and token composition are computed for the chosen range
  (last 7 or 30 days); **the six cards stay lifetime totals** ("most used model" ranks
  over all history too), and the heatmap is always the last year. Switching the range
  moves the donut's centre total and every model share together (`rangeTokens` is the
  range total, `summary.totalTokens` on the cards is the lifetime total; the two are not
  supposed to be equal).
- The trend chart defaults to bars for 7 days and monotone lines for 30; the top-right
  control toggles between the two for the current range only.
- **Every visit to the panel starts at "last 7 days + bars"**: range and chart type are
  transient panel state, so leaving and coming back does not remember 30 days / lines
  (the component remounts on a panel switch; verified on 0.2.x and 0.3.0-rc.1). A
  remount also fetches once, but because aggregation is incremental that request only
  reads memory.
- The "Tokens" card's main number is `input + output + cache read + cache write`, and
  its subtitle spells all three out, so the total is not mistaken for "input+output"
  (with caching sessions, cache reads are usually the bulk).
- The donut and the model rows on its right share **one slice list**: Top 3 plus "Other
  models", colours matched one to one — you never get six models listed while the donut
  has three sectors.
- The trend chart's model series come from the **current range** (not the historical top
  N): a model active only in recent days still gets a line and a legend entry; models
  beyond the palette are merged into one "Other models" series so they do not share a
  colour.
- The line style follows ZCode and kindred-7: **Fritsch–Carlson monotone cubic
  interpolation** (equivalent to Recharts `type="monotone"`, so it does not overshoot
  like Catmull-Rom), 1.6 px strokes, horizontal dashed grid lines only, a Y-axis
  maximum of the **single-model single-day peak** (not the day total, which would flatten
  multi-model curves), an x-axis date label about every 6 days, and a hover vertical
  rule with each model's value for that day (plus small dots when the range is ≤ 14
  days).
- Days are split in the Host's local timezone (the same clock as the desktop client).
- The heatmap's window length comes from the Host (the payload's `heatmapWeeks`); the
  client no longer hard-codes 53 columns, and the weekday abbreviations on the left are
  generated by `Intl.DateTimeFormat` for the current language.
- **Main task / subtask** follows DSH's semantics: only `origin === 'subagent'` or a
  positive `delegationDepth` makes a subtask; **a session you forked yourself is still a
  main task** (it carries `parentSession`, but that is a fork marker used only to dedupe
  the inherited prefix, not for this classification).
- Keyboard accessibility: the heatmap is exposed to screen readers as one image
  (`role="img"` plus a one-sentence summary); its 371 cells and the chart bars are not
  in the Tab order, so you do not need hundreds of Tabs to reach the pagination buttons;
  the call table has `scope="col"` headers and its pager buttons have a focus outline;
  scan progress is not announced cell by cell (`aria-live` only applies once a scan has
  finished); and tooltips are clamped inside the viewport so a corner cell does not float
  off screen. **Known limitation**: per-day values in the heatmap and trend chart are
  mouse-hover only; keyboard and screen-reader users get the whole-chart summary rather
  than daily numbers.
- CSV export adds a UTF-8 BOM (so Chinese paths open correctly in Excel) and prefixes
  cells starting with `= + - @` with `'` so model names or paths are not evaluated as
  formulas.
- If a session log **cannot be read** (corrupt, mid-migration, temporarily locked), that
  session keeps its previous numbers instead of erasing already counted usage, and is
  retried after a 15 s cooldown; if a session is **deleted** (no longer in
  `listSessions`), its fold is removed on the next rescan/refresh — statistics follow
  the conversation.
- **The call table** is a live rolling window that never takes part in a log scan: the
  Host subscribes to `session/event` and records each committed `assistant/message` that
  carries `usage`; capacity comes from the Host (the payload's `callsLimit`, currently
  100 — beyond that the oldest row rolls out).
  - The window is mirrored to `$DSH_HOME/usage-stats/recent-calls.json` (about 20 KB,
    atomic write, 1.5 s debounce, plus one flush when the plugin unloads for a
    disable/upgrade). Note this is a **global file** shared by multiple profiles; a hard
    kill loses at most the last 1.5 s of records.
  - The page shows 20 rows at a time, columns: time / model / input / output / cache rate
    / **step duration** / provider, with no filtering, sorting, or grouping. Duration is
    `step/start` → `assistant/message`, i.e. **the wall-clock time of the whole step
    (including tool execution and retries)**, not a single request's latency. When the
    two model names differ, the model column shows `requested model → upstream-reported
    model`.
  - **The upstream model name is best-effort**: it comes from
    `assistant/message`'s `source.replayState.response.responseModel`, the raw response
    field the llm-pi-ai adapter keeps. In that envelope `model` is by contract **the
    requested model** (`model: requestedModel`), so only `responseModel` proves what the
    upstream answered; when it is absent the column shows only the requested route, each
    record carries `modelSource: 'upstream' | 'route'`, and hovering the model column
    shows the source. ⚠️ **DSH 0.3 stopped writing this field**: of the 264
    `assistant/message` events recorded on this machine since 2026-12-11, zero carry it
    (the gateway used to report `deepseek-flash`), so logs from the new version show only
    the route name — the upstream/adapter no longer provides the information, it is not
    something the plugin fails to read. Calls recorded before the upgrade keep their real
    model names.
  - **Clearing the history**: fully quit Harness, then delete the file. Deleting it while
    running does not help — the in-memory window writes it back together with new records
    on the next flush.
- When the plugin version and the Host interface do not match (for example right after
  an update before a restart), the page says "Plugin updated, please restart"; when only
  the call table is stale, that block alone asks for a restart and the rest still renders.
- A failed scan never masquerades as a refresh: `updatedAt` advances only when a fold
  **succeeds** or a live event changes the numbers; on failure the last successful time
  is kept (empty if the first attempt failed), an error banner is shown, and after a
  15 s cooldown the page's polling retries automatically — or click **Retry** to try
  again immediately. `lastScanMs` in the payload is the duration of the last successful
  fold, for judging the cost of the corpus size.
- **The UI shows no "updated at xx:xx"**: aggregation is maintained live, and a timestamp
  would only make the numbers look stale. The toolbar shows progress text only while a
  rescan runs and is blank otherwise; `updatedAt` remains in the payload for
  troubleshooting. To force a reconcile, use the toolbar's **Refresh**.
- **A failed request is retried automatically**: the Host HTTP server keeps Node's
  default **5 s keep-alive**, while the browser holds idle connections much longer, so
  the first request after leaving the panel for a while can reuse a connection the
  server has already closed; the browser reports `Failed to fetch` (the request never
  reached the Host). The client retries **transport-level failures** once immediately
  (250 ms) and does not retry `HTTP 4xx/5xx` (those are real answers); it also shortened
  the post-error retry from 60 s to 3 s, so such glitches heal themselves while a real
  failure still shows up as `HTTP 500` and so on.
- `filters.scopes` counts and `summary.sessions` use the same predicate (sessions with
  usage), so they never contradict each other.

## Known limitations and future plans

- **Revision comparability across processes is not a contract**: the `sessionPersistence`
  documentation only promises that two revisions from the same service instance are
  comparable. The JSONL backend derives its revision from the file's
  `dev:ino:size:mtimeNs:ctimeNs`, so it stays comparable across a restart — but that is
  an implementation detail that could stop holding with another backend. Hence a skip
  requires `kind === 'jsonl'` with all fields present, and there is a **7-day full
  re-fold** as a backstop. In the worst case a backend's numbers lag up to a week; they
  never stay wrong forever. When changing fold semantics (`applyEventToCell` /
  `foldSession`) you **must also bump `FOLD_LOGIC_VERSION`**, otherwise folds computed
  under the old semantics keep being treated as valid cache.
- **Unmaterialized sessions are never skipped**: for a session that exists but has not
  been written to disk yet, `stat` returns no `location` / `sizeBytes`, so no trusted
  revision can be obtained and it is read as usual — intentional: reading once is better
  than missing once.
- Incremental folding assumes "the session has been folded at least once in full": an
  unfolded session that first receives a live event is only recorded as `pending` and
  rescanned by the next request, never counted from partial events with a too-low
  number. A `pending` entry is cleared only when this round's `listSessions` really
  covers it, so a session created during a scan is not lost. **Residual case**: a
  `pending` id that is absent from the session list 5 times in a row (for example a log
  copied in externally that never produced an event) is dropped, and such a session
  needs one **Refresh** or a restart to enter the statistics.
- Both log-reading calls have a **60 s timeout**: a `listSessions` timeout fails the
  whole pass (releasing `scanning` and retrying after the cooldown); an individual
  `readSession` timeout counts as "unreadable" (keeping the old fold and counting it as
  `unreadable` for retry), so a wedged persistence layer cannot leave the progress
  indicator spinning forever.
- Both the call window and the fold mirror are **global files**, not per-profile; multiple
  profiles share them.
- Scale: a fold is about 760 B per session (18 KB of `folds.json` for 24 sessions). A
  normal request **does not read logs**, but `buildSnapshot` still walks every fold and
  every active day/model (`O(sessions + days × models)`, about 2 ms for 24 sessions), and
  `folds.json` is rewritten whole (about 1 MB every 2 s at a thousand sessions; sharded
  writes are possible if ever needed).

## Self-check

All eight suites are browser-free and need no installed dependencies; run them from the
repository root:

```powershell
npm test                        # runs the eight suites below in order
node test\host.test.mjs         # Host half: fold semantics, fork/subtask classes, filters, route
node test\calls.test.mjs        # call window: cap, newest first, duration, upstream model, scope filter, restart restore
node test\scan.test.mjs         # scan lifecycle: failure reporting, no fake refresh, cooldown retry, unload cleanup
node test\range.test.mjs        # range semantics: donut and composition follow 7/30 days, cards stay lifetime
node test\incremental.test.mjs  # incremental folding: live events no longer re-read logs, result equals a full fold field by field
node test\gate.test.mjs         # revision gate: unchanged skip, changed/size/backend kind/failed read/logic version/7-day backstop/v1 upgrade
node test\consistency.test.mjs  # merge consistency: usage-less messages, live events during/between reads, pending retention, forced re-read, empty corpus
node test\client.test.mjs       # browser half: render smoke, formatting, CSV, tooltip geometry, zh/en dictionary completeness
```

CI lives in `.github/workflows/test.yml` (Ubuntu + Windows × Node 22/24, runs `npm
test`). `client.test.mjs` generates `test/client.probe.mjs` (a copy of the source with
test probes) which can be deleted at any time.

## License

MIT, see `LICENSE`. The layout, CSS metrics, and zh/en copy come from
lanlandeli/dsh-usage-stats (MIT); the original copyright and permission notice is kept
in `NOTICE`. The Host / Client implementation is a rewrite against the DSH 0.2.x–0.4.x
interfaces.
