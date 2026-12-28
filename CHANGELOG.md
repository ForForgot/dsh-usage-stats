# Changelog

All notable changes to this package. Versions follow [semver](https://semver.org/).

## 3.0.3 — 2026-12-28

- **0.2 fence: resolve `connection` per request.** Since 3.0.0 the Host service
  was looked up once in `apply()`. On a DSH 0.2 Host, where `connection` may mount
  after this plugin (it is not a hard dependency), that captured `null` and left
  the route unfenced. The service is now resolved on every request, with the
  direct `connection` property as fallback for a Host without `ctx.get`; 0.3 and
  0.4 still rely on the Host's default `auth: 'required'`.
- Added host tests covering a 0.2 `connection` service that mounts after the
  plugin loads, then refuses and later allows requests.
- Comment and README cleanups: remove a duplicated JSDoc block, correct the stale
  "document-relative route" comments, and include DSH 0.4.x in the README's
  data-layer and licence descriptions (both languages).

## 3.0.2 — 2026-12-28

Runs on DSH 0.4 as well as 0.2 and 0.3. No code change: only the peer ranges that
gate installation had gone stale.

- **Peer ranges widened to `>=0.2.0-0 <0.5.0-0`** for all six declared DSH
  packages. DSH `0.4.0-rc.1` refused 3.0.1 with `incompatible-version` before any
  code was loaded; with the ranges updated the bundle passes the check and the
  existing capability-based fence keeps working unchanged.
- **Verified on `0.4.0-rc.1`** (Windows Desktop): every surface the plugin uses
  is unchanged — `sessionQuery.listSessions` / `readSession` / `observeSession`,
  `sessionPersistence.stat` / `list`, the JSONL revision format and
  `location.kind: 'jsonl'`, `session/event` as `(session, event)`,
  `slots.inject` / `slots.register`, `layout.selectPanel`, the `locale` service
  (`getSnapshot` / `register` / `bind` / `subscribe`), the `sidebar.panellist` and
  `main` slots, the module loader, and all fourteen theme tokens. The 0.4 upgrade
  guides reach none of these surfaces.

## 3.0.1 — 2026-12-15

Documentation only; no code change.

- README is now bilingual: `README.md` is English (and is what npm shows), and the
  Chinese text moved to `README.zh.md`. Both start with a language switch link.
- `README.zh.md` is listed in the package's `files` so it ships and stays reachable
  from the npm page's Chinese link.

## 3.0.0 — 2026-12-14

The DSH 0.3 generation of this plugin. A major release because the Host interface
it targets changed, not because anything was removed: 2.x keeps working on 0.2
releases, and this one runs on both.

- **Route fence follows the Host.** DSH 0.2 requires a Host plugin to call
  `ctx.connection.requestRejection(req)` on every route request; DSH 0.3 deleted
  that method and authorizes the route itself, where a missing `auth` policy
  already means `required`. The plugin now resolves the service through
  `ctx.get('connection')` and fences manually only when it is actually there, so
  the route is never unfenced on either release. This capability check *is* the
  version discriminator: DSH exposes no runtime version to a plugin
  (`APP_IDENTITY.version` is a build constant), and the two releases differ in
  exactly this service.
- **`connection` is no longer a hard dependency.** It is a Client service on 0.3,
  so listing it in `inject` kept the plugin permanently inactive on every 0.3
  Host, whatever its peer range said. `inject` is now
  `['webServer', 'sessionQuery']`.
- **Peer ranges widened to `>=0.2.0-0 <0.4.0-0`.** All six declared DSH packages
  still exist at `0.3.0-rc.1`; only the range string was stale.
- **The call table no longer claims an upstream model name it does not have.**
  A pi-ai replay envelope records the *requested* model in `model` and the
  provider's answer in `responseModel`. DSH 0.3's pi-ai build stopped writing
  `responseModel` — across the 264 assistant messages since the upgrade, zero
  carry it — so the requested name was being read as a provider report and every
  row said "model name reported by the upstream response" while repeating the
  route. Inside a `pi-ai` envelope only `responseModel` counts now; without it the
  row falls back to the route name, which is what the UI already labels as
  "upstream silent". Calls recorded before the upgrade keep their real names.
- **Also verified on 0.3.0-rc.1** (all unchanged, so no data-layer work): 
  `sessionQuery.listSessions` / `readSession` / `observeSession`,
  `sessionPersistence.stat` / `list`, the JSONL revision format
  `dev:ino:size:mtimeNs:ctimeNs` with `location.kind: 'jsonl'`, the
  `observeSession().cursor` formula, `session/event` emitted as
  `(session, event)`, `assistant/message`, `slots.inject` / `slots.register`,
  `layout.selectPanel`, the `sidebar.panellist` and `main` slots, and all fourteen
  theme tokens. `sessionQuery.inspectSession` was removed and was never used here.
- New assertions: the dual fence (a 0.2 Host that refuses, one that allows, a 0.3
  Host with no connection service, a Host without `ctx.get`), and a 0.3-shaped
  call envelope that must not be attributed to the upstream.

## 2.3.0 — 2026-12-14

Runs on DSH 0.3 as well as 0.2. On 0.3 the plugin was refused outright: its peer
ranges stopped at `<0.3.0-0`, and one Host API it used had been deleted.

- **The route fence follows the Host instead of a fixed API.** DSH 0.2 requires a
  Host plugin to call `ctx.connection.requestRejection(req)` on every route
  request; DSH 0.3 removed that method and authorizes the route itself, where a
  missing `auth` policy already means `required`. The plugin now reaches the
  service through `ctx.get('connection')` and fences manually only when it is
  there. On 0.3 the framework does it, so a route registered without an `auth`
  field stays fenced on both releases — and 0.2 never receives a property it does
  not understand.
- **`connection` is no longer a hard dependency.** It is a Client service on 0.3,
  so listing it in `inject` would have kept the plugin permanently inactive on
  every 0.3 Host. `inject` is now `['webServer', 'sessionQuery']`.
- **Peer ranges widened to `>=0.2.0-0 <0.4.0-0`** for all six declared DSH
  packages. All six still exist at `0.3.0-rc.1`; only the range string was stale.
- Verified on `0.3.0-rc.1`: `sessionQuery.listSessions` / `readSession` /
  `observeSession`, `sessionPersistence.stat` / `list`, the JSONL revision format
  (`dev:ino:size:mtimeNs:ctimeNs`) and `location.kind`, the `(session, event)`
  emission, `slots.inject` / `slots.register`, `layout.selectPanel`, the
  `sidebar.panellist` and `main` slots, and all fourteen theme tokens are
  unchanged. `inspectSession` was removed and was never used here.
- New host assertions cover the dual fence: a 0.2 Host that refuses, one that
  allows, a 0.3 Host with no connection service, and a Host without `ctx.get`.

## 2.2.1 — 2026-11-17

Fixes the panel showing `读取用量数据失败：Failed to fetch` after it had been left
alone for a while.

- **A dead pooled connection is retried once.** The Host's HTTP server keeps
  Node's default five-second keep-alive timeout while the browser parks idle
  connections far longer, so the first request after coming back to the panel
  could reuse a socket the server had already closed — reported by the browser as
  `TypeError: Failed to fetch`, without the request ever reaching the Host. The
  client now retries once after 250 ms, which turns that race into a blip.
- **An HTTP status is never retried.** A `401` or `500` is a real answer and is
  surfaced immediately, so a genuine failure still reads as `HTTP 500` rather than
  being masked by a retry.
- **A failed request retries in 3 s, not 60 s.** The idle poll stays at a minute,
  but an error now recovers on its own instead of leaving the panel broken until
  the next idle tick.
- **The route is requested as an absolute path** (`/usage-stats/summary`), which
  is exactly what the Host registers; the previous document-relative form only
  resolved to it while the page sat at the origin root.
- New client assertions cover the retry: one retry on a transport failure, none
  on an HTTP status, and a bounded give-up after the second failure.

## 2.2.0 — 2026-11-16

A restart no longer re-reads session logs that did not change. Requires DSH
`0.2.2-rc.3` or newer for the saving; older hosts keep the previous behaviour.

- **Revision-gated folds.** On each start the host asks `sessionPersistence.list()`
  for one revision per session (directory metadata plus each log's header frame —
  no body decompression) and compares it with the revision stored next to the
  saved fold. Unchanged → skipped. Measured on a 24-session corpus: 2.3 s of
  reading (137 MB plaintext, 38k events) against 4 ms of metadata.
- **Live sessions use their cursor instead.** A running session's artifact may
  trail its memory, so a file revision says nothing about it; `observeSession()`
  answers from `session.seq` without copying the event array or touching disk.
- **Every uncertainty reads.** A skip needs `location.kind === 'jsonl'` plus a
  complete revision and `sizeBytes` on both sides. A different backend, an older
  host, a missing service, a failed or timed-out read, or a malformed stamp all
  fall back to reading, so the worst case is the old cost rather than a frozen
  number.
- **Stamps travel with their fold.** A revision is recorded only beside a fold
  that actually happened; a session that was skipped or failed to read never
  inherits one, because that would tell the next start a log state had been
  folded when it had not.
- **`FOLD_LOGIC_VERSION`.** Changing what a fold means now distrusts every stored
  revision and forces one full re-fold, instead of carrying numbers the current
  code would never produce.
- **Weekly full pass.** Revision comparability across processes is a property of
  the JSONL backend, not a promise of the service contract; after seven days
  without one, the next start re-reads everything.
- **`folds.json` version 2**: adds `logic`, `lastFullAt`, and a per-session
  `rev` / `size` / `kind`. A version 1 file is upgraded in place (its cells still
  warm the first paint, and every session is read once to establish a stamp).
  Downgrading is safe: a 2.1.x build ignores the new file and re-folds.
- New `test/gate.test.mjs` (11 scenarios); `npm test` now runs eight suites.

## 2.1.1 — 2026-10-30

Security and repository hygiene. No behaviour change in the panel, no API change.

- Test fixtures no longer carry a private gateway/provider fingerprint (`provider` /
  `model` identifiers are neutral placeholders).
- `.gitignore` now covers local credential material: `.npmrc`, `.env*`, `*.pem`,
  `*.key`, `*.p12`, `*.pfx`, `credentials*`.
- New `npm run check:secrets` (also part of `npm test` and both CI workflows): scans
  tracked files for npm/GitHub tokens, private-key blocks, `_authToken` and
  `secret`/`password` assignments, bearer headers, and absolute Windows user paths.
- README documents the credential boundary: the plugin reads no credential file and no
  API-key environment variable, and writes only `$DSH_HOME/usage-stats/*.json`.
- Repository history was rewritten so a personal email address no longer appears in any
  commit or tag (commit SHAs change; published artifacts are unaffected).
- CI: `publish.yml` publishes from `v*` tags through npm trusted publishing (OIDC) into
  the staged-publish queue, with tag/version and duplicate-version guards.

## 2.1.0 — 2026-10-30

First release candidate for public distribution on DeepSeek Harness 0.2.1-rc.x.

### Data layer

- **Incremental aggregation.** Usage is now maintained from the live `session/event`
  feed (`applyEventToCell`, shared with the full-log fold) instead of rescanning
  every log on a timer. A normal request reads memory only.
- **Persisted folds.** Per-session folds are mirrored to
  `$DSH_HOME/usage-stats/folds.json` (≈1 KB per session, debounced, atomic,
  flushed on unload/exit), so the first paint after a restart is already populated.
- **One fold pass per process start**, plus a pass for sessions that appear later;
  `?refresh=1` re-reads everything for reconciliation.
- **Concurrency safety.** Live events that land while a log is being read are
  buffered and replayed at commit time (`commitFold`), a fold never rolls an
  advanced cell back, and a batch's slow session can no longer swallow a fast
  session's events.
- **Bounded failures.** `listSessions`/`readSession` time out after 60 s, a failed
  attempt keeps the last good fold, and retries respect a 15 s cooldown.

### Reporting

- Cards are lifetime figures; the trend, model donut and token composition follow
  the selected range (7 / 30 days); the heatmap covers the last year.
- Trend chart: bars for 7 days, monotone lines for 30 days, per-range switch;
  area-free Fritsch–Carlson interpolation, no overshoot.
- Model donut and its rows share one slice list (top 3 + "other models").
- Call details: rolling window of the last 100 observed calls, 20 per page,
  kept across restarts, with the upstream-reported model shown when it differs.
- CSV export carries a UTF-8 BOM and neutralizes formula-looking cells.

### Known limitations

- The first pass after a process start reads every session once: `SessionRecord`
  exposes no lastSeq/mtime, so the plugin cannot tell whether a log grew while the
  app was closed. `folds.json` makes that pass invisible in the UI.
- `folds.json` / `recent-calls.json` are global to `DSH_HOME`, not per profile, and
  `folds.json` is rewritten as a whole.
- The call window never backfills history: it starts with the first call observed
  after installation.
- Charts are mouse-only for per-day values; the heatmap and trend expose a single
  summary to screen readers.

## 2.0.0 — 2026-10-23

- Rebuilt the panel on the layout of lanlandeli/dsh-usage-stats (MIT) for
  DeepSeek Harness 0.2.x: sidebar entry + full-size page, six cards, one-year
  heatmap, daily trend, model donut, token composition, call details, filters and
  export.
- v2 payload contract (`version: 2`) and a version gate in the client.
