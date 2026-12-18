Design and operational reference for Gatorcast: how data flows through the
service, how recordings are protected at rest, the data model, the background
jobs, the security model, and how retention works. For setup and day-to-day use,
see [Installation](Installation) and [Configuration](Configuration); for forwarding Gateway logs in, see
[Ingestion Overview](Ingestion-Overview); for search and detection, see
[Search and Detection](Search-and-Detection).

```text
  Twingate Gateway host (k8s pod OR SSH/VM)
  emits gateway / gateway.audit JSON (asciicast v2 chunks + API-request audits)
  to stdout/stderr (Gateway 2.0.0: system / session_recording / audit; newer builds write
  audit and session_recording lines keyed by category instead of logger)
        │  push (operator's choice of shipper)
        │   • rsyslog omhttp  → HTTP POST /ingest
        │   • Docker syslog driver / rsyslog omfwd → syslog TCP
        │   • curl (testing)  → HTTP POST /ingest
        ▼
┌──────────────────────── Gatorcast (single FastAPI container) ────────────────────────────┐
│  Ingest front doors (ingest/)                                                            │
│    • POST /ingest        (NDJSON / JSON over HTTP, bearer-token auth, 200 + JSON counts) │
│    • syslog TCP listener (octet-counted or newline framing; strips <PRI> header)         │
│        │  raw line → normalize (syslog / Docker {"log":…} unwrap) → JSON object          │
│        │  → classify (below) at the front door; counts kept per batch / connection       │
│        ▼  events → in-memory asyncio.Queue → one consumer task                           │
│  Classify & filter (pipeline/classify.py; called by the front doors, not the consumer)   │
│    (format decided per line: a "logger" key → logger-keyed; no "logger" and a            │
│     "category" key → category-keyed; the "logger" key always wins)                       │
│    • recording logger AND asciicast!=null → recording chunk                              │
│      (gateway.audit or session_recording; message=="session finished" → end signal)      │
│    • category "session_recording", version "1", string asciicast → recording chunk       │
│      (asciicast_final==true → end signal; message never read)                            │
│    • audit logger, no asciicast, "API request completed"/"failed"                        │
│      (gateway.audit or audit) → API request (allowlisted metadata; kubectl or web        │
│      URL form per connection)                                                            │
│    • category "audit", version "1", no asciicast: http.response → API request            │
│      (type/system from the line's own resource); http.request → HttpRequestHead          │
│      (3 allowlisted headers, held in memory); http.disconnect → HttpDisconnect           │
│    • start logger "Authenticated connection" (gateway or system) → pending connection +  │
│        target, resource_type, and the optional gwops TLS object on WEB_APP lines         │
│    • (close event if present) → finalize signal                                          │
│    • envelope-format records ("type", no "logger") → same events (legacy, kept)          │
│        ▼                                                                                 │
│  Per-conn_id assembler (pipeline/assembler.py, file-first) + connection lifecycle        │
│    • pending → recording on first chunk; pending → api on first audit;                   │
│        pending → visible error after SESSION_MAX_IDLE_SECONDS with neither;              │
│        a WEB_APP or POSTGRESQL connection with neither expires hidden (empty);             │
│        pending → db on the first pg.* line (POSTGRESQL; db_sessions, db_statements)     │
│    • each chunk → reassemble (header once, events in seq order) →                        │
│        write PLAINTEXT .cast to disk + scan live (durable per append)                    │
│    • seal (sidecar + final scan, encrypt if enabled → complete): on                      │
│        "session finished"/asciicast_final/close (terminal) OR idle backstop (reopenable) │
│    • API request → dedup by request_id → kubectl row + findings, or web row (no rules);  │
│        http.request headers held until the response (join on http.id)                    │
│        ▼                                                                                 │
│  Storage (store/)                                                                        │
│    • SQLite (WAL) /data/gatorcast.db: sessions, findings, connections,                   │
│        api_requests, api_findings                                                        │
│    • Volume /data/casts: <conn_id>.cast (plaintext while recording, encrypted at         │
│        seal) and <conn_id>.txt.enc (search sidecar, written at seal)                     │
│  Scheduler (APScheduler): idle_finalize every 5–30 s · retention_purge every 24 h        │
│  Startup: migrations → startup sweep → background backfill                               │
│        ▲                                                                                 │
│  Web UI (web/: FastAPI + Jinja2 + HTMX + Alpine, vendored asciinema player, Basic auth)  │
│    /dashboard · /search (+ /search/export.csv) · figures link to search                  │
│    /search: one keyset-paged timeline (store/timeline.py, web/params.py, web/kinds.py)   │
│    /systems → /systems/{addr} → /sessions/{id} → /sessions/{id}/cast                     │
│                              └→ /systems/{addr}/activity (kubectl, no player)            │
│                              └→ /systems/{addr}/web (web visit, no player)               │
│                              └→ /systems/{addr}/db (database activity, no player)        │
│                              └→ /db-sessions/{id} → /db-sessions/{id}/statements/{n}     │
│    (activity grouping computed per page view by pipeline/activity.py)                    │
└──────────────────────────────────────────────────────────────────────────────────────────┘
```

**Key points:**

- Single FastAPI process: ingestion, assembly, storage, scheduler, and UI all in one container.
- State: SQLite (WAL mode) for metadata; a named Docker volume for `.cast` files and their search sidecars (`.txt.enc`).
- APScheduler drives two background jobs: the idle backstop sweep (seals data-bearing sessions reopenably; expires pending connections that delivered neither chunks nor API audits to a visible `error` session) and the retention purge, which runs every 24 hours. See [Background Jobs](Architecture#background-jobs).
- Three wire formats are classified, and the format is decided per line from its keys. The stock Gateway's logger-keyed lines (a `logger` field; preview and 2.0.0, and the system lines of every build) are one supported path. Category-keyed audit and session-recording lines from newer Gateway builds (no `logger`, a `category` field) are the other, and map onto the same recording and request events. Envelope-format records from the retired Gateway fork (a `type` field and no `logger`) are still mapped onto the same events for compatibility; that code is kept but not extended.
- kubectl activity: the Gateway's API-request audits are stored as allowlisted metadata (`store/activity.py`), their URLs normalized and sanitized by `pipeline/urlnorm.py` and `pipeline/classify.py`, and grouped per user and cluster into activity sessions and commands on each page view by `pipeline/activity.py`. Nothing is cached. See the [kubectl Activity](kubectl-Activity).
- Web apps: requests to a `WEB_APP` resource arrive as the same `API request completed` lines as kubectl requests. The assembler tells them apart by the connection's `resource_type` (joined by `conn_id`), stores them with a different, stricter-on-queries policy, and the UI shows them as a separate `web` kind with the app's configured TLS posture. See [Web-app flow](Architecture#web-app-flow).
- Search: `/search` is one query engine over every event kind (`store/timeline.py`), not a recordings-only filter. Recordings, failed connections, kubectl commands and web connections are merged into one keyset-paged timeline. See [Unified search engine](Search-Engine).
- Push-based: Gatorcast exposes endpoints and waits. It never reaches back into the Gateway, Docker, or Kubernetes.
- All frontend assets (HTMX, Alpine.js, asciinema player, CSS) are vendored under `web/static/`. No CDN or external JS at runtime.

## Data flow

1. **Front door.** `POST /ingest` takes a bearer token. An `application/json` body is parsed as one object or an array; any other content type is split into lines on `\n` only (one trailing `\r` is dropped), so a Unicode line separator such as U+2028 inside a JSON string cannot tear a line apart. The syslog TCP listener accepts RFC 6587 octet-counted frames and newline-delimited lines, auto-detected per message. Both paths hand each raw line to `normalize`.
2. **Normalize** (`ingest/normalize.py`). A syslog `<PRI>` header is stripped by parsing from the first `{`. A collector wrapper such as Docker's `{"log": "...", "stream": "stdout"}` is unwrapped. A line that does not reduce to a JSON object is dropped with a `normalize.drop` warning that logs the length only, and is counted as `not_json`; the rest of its batch is unaffected. This is how non-JSON lines in a batch (a Go `http: proxy error: …` message, for example) are tolerated. A length near 49152 means journald's `LineMax` split a large chunk; see the [Troubleshooting](Troubleshooting).
3. **Classify and count** (`pipeline/classify.py`, `ingest/counts.py`). Each front door classifies every object itself, before queueing, and turns it into an event or drops it. Every non-blank input ends in exactly one outcome, and the outcome is counted: accepted (by event type) or dropped, with one reason:

   | Drop reason | Meaning |
   | --- | --- |
   | `not_json` | The line did not reduce to a JSON object. |
   | `noise` | Valid JSON that is not a kind of line Gatorcast keeps (service lines, SSH audit events, category-keyed SSH audit events, and `pg.*` events Gatorcast does not recognise). A non-string `logger` or `message` lands here too. Noise is also split by `logger` (`noise_by_logger`; a non-string `logger` is `missing`), and the category-keyed share of it by `category` (`noise_by_category`: `audit`, `session_recording` or `other`). |
   | `rejected` | A recognised recording, audit or start line (the logger and message, or the category and event, identify a kept type) that was malformed, such as a missing `conn_id` or a bad sequence number, or a category-keyed line whose `version` is not `"1"`. A likely lost recording or request. Not split by logger or category. |
   | `classify_error` | `classify` raised on that line. |
   | `normalize_error` | `normalize` (or the collector unwrap) raised on that line. |

   An exception on one line is isolated to that line, so one bad line never fails a batch or a syslog connection. `/ingest` answers `200` with those counts as JSON whether or not lines were dropped, and logs the same counts as one `ingest.http` line. The handler yields to the event loop every 256 lines, so a large batch does not stall the UI, the syslog listener or the consumer. The syslog listener has no response; it logs an `ingest.syslog` line every 1000 messages or 60 seconds (whichever comes first, checked as a message arrives) and once more when the connection closes, so a long-lived shipper connection is visible. No count key or log field carries line content: an unknown `logger` or `category` value is reported as `other`. A category-keyed noise line has no `logger`, so it is also counted `missing` in `noise_by_logger`; every noise line is counted once there, and `noise_by_category` is a breakdown of its category-keyed share. The `noise_by_category` map is always present and is `{}` when empty.

   | Input | Event |
   | --- | --- |
   | Recording logger (`gateway.audit` or `session_recording`) with a string `asciicast` and an integer `asciicast_sequence_num` | `RecordingChunk` (`is_final` when `message == "session finished"`; carries `request_id` on k8s exec/attach lines; on 2.0.0 SSH lines carries `ssh.channel.id`, a UUID string) |
   | No `logger`; `category` `session_recording`, `version` `"1"`, a string `asciicast` and an integer `asciicast_sequence_num` | The same `RecordingChunk`, with `is_final` when `asciicast_final` is JSON `true` (`message` is never read) |
   | Audit logger (`gateway.audit` or `audit`), no `asciicast`, `message` of `API request completed` or `API request failed` | `ApiRequest` (allowlisted fields only; carries both the Kubernetes and the web URL form) |
   | No `logger`; `category` `audit`, `version` `"1"`, no `asciicast`, `event` `http.response` (Gatorcast 0.9.0) | The same `ApiRequest`, built from the `http` object (`id`, `method`, `path`, `query`, `duration_ms`, `status_code`) and the line's own `resource.type` and `resource.address`; `error` of `internal_error` makes it `failed`. Response headers and trailers are never read |
   | The same, `event` `http.request` | `HttpRequestHead`: `conn_id`, `http.id`, the time, the user and the three allowlisted headers (`User-Agent`, `Kubectl-Command`, `Kubectl-Session`), which are hidden from `repr` |
   | The same, `event` `http.disconnect` | `HttpDisconnect`: `conn_id` and `http.id` only |
   | Start logger (`gateway` or `system`), `Authenticated connection` | `SessionStart` (user if the line has one, target address and normalized `resource_type` from the nested `resource` object when there is one, otherwise from `resource_address` and `resource_type` (0.9.0), and for `WEB_APP` the validated `gwops` object) |
   | Start logger (`gateway` or `system`), `Connection closed` or `Closed connection` | `SessionEnd` (the stock Gateway logs none) |
   | No `logger`; `category` `audit`, `version` `"1"`, no `asciicast`, `event` one of the ten PostgreSQL events (`pg.connect`, `pg.disconnect`, `pg.cancel`, `pg.query`, `pg.parse`, `pg.bind`, `pg.execute`, `pg.function_call`, `pg.result`, `pg.ready`) | `DbEvent` (counted as `DbEvent` in `accepted_by_kind`), stored in `db_sessions` and `db_statements`. A malformed line (bad `conn_id` or time, a missing or wrong `resource`, a missing `postgresql` object, SQL over 65,536 characters, and similar) is `rejected`. No UI, search kind or CSV reads these rows yet. |
   | Anything else, including 2.0.0 and category-keyed SSH audit events, the retired category-keyed `API request completed` and `API request failed`, category-keyed `pg.*` events not in that list, logger-keyed `pg_*` lines and Gateway service lines | Dropped (`noise`) |

   The preview names (`gateway.audit`, `gateway`) and the Gateway 2.0.0 names (`session_recording`, `audit`, `system`) are both accepted, so a fleet that mixes Gateway versions needs no configuration. A Gatorcast older than 0.6.0 knows only the preview names and drops every 2.0.0 line while still returning success; upgrade Gatorcast before the Gateway.

   **Format detection.** `classify` decides each line's format from its keys, before anything else is read. A line with a `logger` key (any value) is logger-keyed and is classified exactly as before. A line with no `logger` key and a `category` key is category-keyed. A line with neither goes to the envelope check and then to noise. On a category-keyed line `message`, `logger`, `levelname` and `caller` are never read, and a recognised candidate must carry `version == "1"` or it is `rejected`. `asciicast_final` is never read on a logger-keyed line. Connection start lines are always logger-keyed, so one Gateway's start line and its chunks cross formats; both produce the same events, so the assembler is unaware of the format.

   `conn_id` names the `.cast` file, so it is used as sent only when it `fullmatch`es `[A-Za-z0-9_.-]{1,128}`. Any other string is replaced by `unsafe-` plus the first 32 hex characters of its SHA-256, on every line (start, request, recording, `pg.*`), so the connection is stored together under the derived id and the raw value never leaves `classify`. A missing or non-string `conn_id` is dropped here and counted as `rejected`. An HTTP method that is not a token is stored as `INVALID`, and a path with no leading `/` gets one. It is client-supplied: the Gateway takes it from the client's `X-Connection-Id` header without validating it, so Gatorcast does not assume it is unique across connections. Lone surrogate code points in any free-text string are replaced with U+FFFD, since SQLite and the `.cast` files cannot encode them.
4. **Queue.** Events go onto one in-memory, unbounded `asyncio.Queue`; one consumer task hands each to the assembler. An exception in the consumer is logged by type only and never stops it. Events still queued when the process dies are lost.
5. **Assemble** (`pipeline/assembler.py`). The assembler demuxes by `conn_id` under one lock, so every state transition is serialized with chunk handling. See the lifecycle below. For the newest Gateway builds' `http.*` events, the assembler holds each `HttpRequestHead` in a bounded in-memory buffer (`pipeline/httpjoin.py`, no I/O: 16,384 requests, 16 MiB, 24 hours, oldest first) keyed by `http.id`. When the response arrives it copies the held headers and request time onto the `ApiRequest`, stores it with the existing `INSERT OR IGNORE` on `request_id`, and drops the held entry after the insert commits. A request that is already stored gets its headers filled in if it has none and is not held. An `HttpDisconnect` marks the stored request `failed` and keeps its status, or is counted and ignored when none is stored. The idle sweep expires old entries and logs `assembler.http_counters` (`evicted`, `expired`, `oversize`, `unjoined`, `disconnect_unmatched`) when any is non-zero.
6. **Store.** Metadata goes to SQLite through `SessionRepository`, `ActivityStore`, `DbStore` (PostgreSQL) and `SearchStore`; the UI reads it back through those and the `store/timeline.py` query engine. Recording bytes go to the volume through `CastStore`. Recording content is never written to SQLite or to application logs.

## Session lifecycle: provisional → complete (file-first)

Gatorcast is **file-first**: as each chunk arrives it is reassembled (the header kept once, event lines concatenated in `asciicast_sequence_num` order — the Gateway repeats the header in every chunk) and the growing document is written to `<conn_id>.cast` **as plaintext on every append**. So the recording is durable on disk from the first chunk, playable while in progress, and scanned for findings live. A connection starts as a hidden **pending connection** (the Gateway's `Authenticated connection` line creates only that); its first recording chunk creates the session row, and the session is **provisional** while it is still recording. A connection that only makes API requests never becomes a session.

The recording is **sealed** to **complete** in one of two ways. Sealing writes the search sidecar, runs a final detection pass over the plaintext, encrypts the `.cast` (if enabled), and marks the row `complete`:

- **Terminal seal**, on the Gateway's final flush (`message == "session finished"` on a logger-keyed line, or `asciicast_final` of `true` on a category-keyed one, emitted by the recorder's `Stop()`) or a connection-close event. This is the normal, immediate path: the final flush is appended and scanned first, then the recording is sealed the moment that line is processed. Late or redelivered chunks for a terminally sealed `conn_id` are ignored, including after a restart (see [Sealed sessions and late chunks](Architecture#sealed-sessions-and-late-chunks)).
- **Reopenable seal**, on the idle backstop: an in-progress recording silent for `SESSION_MAX_IDLE_SECONDS` (default 3600 s) is sealed anyway, assuming the Gateway died without its final flush. If a later chunk *does* arrive for that `conn_id`, the sealed file is decrypted back to plaintext, appended to, and re-sealed — so a long interactive pause never loses or splits the recording.

`IDLE_TIMEOUT_SECONDS` (default 120 s) is not a finalize trigger — it only sets the idle-sweep cadence (`max(5, min(IDLE_TIMEOUT_SECONDS, 30))` seconds) and the startup-sweep cutoff. A pending connection that delivers neither a recording chunk nor an API audit within `SESSION_MAX_IDLE_SECONDS` becomes a visible `error` session at the backstop; a genuinely-late chunk reverts it and records, and a late API audit removes the error row. `SESSION_MAX_IDLE_SECONDS` must therefore exceed the Gateway's flush interval, since a quiet-but-active session is legitimately chunkless until its first flush.

On restart, Gatorcast re-adopts each provisional row from its on-disk plaintext `.cast` as an in-progress session (so continuation chunks keep appending and it seals normally) with a fresh idle clock; a provisional row with no `.cast` older than the idle timeout is an abandoned start and is swept away. A clean shutdown does not seal in-progress sessions. They stay provisional and are re-adopted the same way on the next start.

**Encryption note:** because recordings are written plaintext while in progress and only encrypted at seal, an in-progress recording is plaintext at rest until it seals (see [Encryption at Rest](Encryption-at-Rest)).

**One recording per SSH channel.** A Gateway 2.0.0 SSH connection can open several shell channels, and the Gateway records each one separately, with its own `asciicast_sequence_num` series. Each chunk line carries its channel id (`ssh.channel.id`, a UUID string), and Gatorcast stores every channel as its own recording, so two shell channels on one connection no longer overwrite each other.

- **Recording id.** A recording is keyed by its *recording id* (the `sessions.conn_id` column, the `<recording id>.cast` file name, and the `/sessions/{id}` URL). The first channel to record on a connection, every Kubernetes recording and every pre-2.0.0 SSH recording keep the Gateway connection id as the recording id. Each later channel gets a stable recording id derived from the connection id and the channel id, so it is the same after a restart or a redelivery. Which channel owns the connection id is read back from the `sessions` row (`stream`), so it survives a restart.
- **Connection id.** The real Gateway connection id of a derived recording is kept in `sessions.parent_conn_id`, and the channel in `sessions.stream`. The session page shows **Connection id** (always the Gateway connection id), **SSH channel** (the Gateway's channel id string, when it sent one) and **Recording id** (only when it differs from the connection id). The `connections` table, start lines and API audits always use the real connection id.
- **Redeliveries and conflicts.** Within one recording a sequence number is stored once, and the first text wins. A repeated chunk with identical text is ignored as a redelivery, also after a restart (it is recognised by its event lines already being in the stored recording). A redelivery that arrives after the idle backstop has sealed the recording is checked against the sealed document and leaves it sealed: nothing is rewritten, so under encryption the `.cast` is never left as plaintext by a redelivery. A repeated sequence number with different text keeps the first and logs `assembler.seq_conflict` with the recording id, the sequence number and the two lengths, never content. Lines that carry no channel id (Kubernetes, pre-2.0.0) can still conflict this way. A final (`session finished`) chunk seals only the recording it was stored in or redelivered to: one dropped as a conflict seals nothing, and it never seals another channel's recording.
- **Upgrade.** `parent_conn_id` and `stream` are added to `sessions` automatically on first start. Existing rows keep both empty.

### Connection and session states

Two tables track a connection. `connections.state` is the hidden lifecycle. `sessions.status` is what the UI shows.

| `connections.state` | Meaning | Moves to |
| --- | --- | --- |
| `pending` | `Authenticated connection` seen. No session row. | `recording` on the first chunk; `api` on the first API audit; `db` on the first `pg.*` line (`POSTGRESQL` connection); `error` when `last_seen_at` is older than `SESSION_MAX_IDLE_SECONDS` (`empty` instead, for a `WEB_APP` or `POSTGRESQL` connection) |
| `recording` | A chunk arrived and a `sessions` row exists. `has_api` is also set if audits arrive on the same connection. | Stays |
| `api` | API audits only (kubectl or web). No session row, ever. Never expired. | `recording` if a chunk arrives later |
| `error` | Expired while pending. A visible `error` session row was created. | `recording` on a late chunk (the row reverts to `provisional`); `api` on a late API audit (the phantom row is deleted) |
| `db` | A `POSTGRESQL` connection delivered at least one `pg.*` line (from `pending`, or from `empty` if the line arrived after expiry). Its `pg.*` lines go to `db_sessions` and `db_statements`, and create no `sessions` row. Never expired. Shown as a database session in the UI. | Stays `db`; a later request or chunk does not change the state |
| `empty` | A `WEB_APP` or `POSTGRESQL` connection expired while pending, with no request, no chunk and no `pg.*` line. Hidden: no session row is created and nothing in the UI shows it. | `api` on a late request (there is no row to delete) |

| `sessions.status` | UI label | Meaning |
| --- | --- | --- |
| `provisional` | in progress | Chunks are arriving. The plaintext `.cast` is playable and scanned live. |
| `complete` | complete | Sealed. The `.cast` is encrypted when encryption is enabled. |
| `error` | error | Either a connection that never delivered a chunk or audit (backstop), or a sealed document with no valid asciicast v2 header (the raw `.cast` is kept for inspection). |

A chunk that arrives before its start line creates a minimal `recording` connection, and a start line arriving later never leaves it `pending`. An `http.request` line counts as an audit line for this: it moves `pending` or `empty` to `api` and removes a start-only `error` row, so a long watch whose response has not arrived is not expired. A connection with no stored user takes it, once, from the first recording, `http.*`, API or `pg.*` line that has one. A request that arrives before its start line creates a minimal `api` connection with no identity and no type; see [Web-app flow](Architecture#web-app-flow) for how such requests are stored. The expiry of pending connections uses SQLite wall-clock time (`last_seen_at`), so it holds across restarts. The silence timer for in-progress recordings uses a monotonic clock in memory.

### Sealed sessions and late chunks

The seal mode is stored on the session row in `sessions.sealed_terminal`: `1` for a terminal seal, `0` for a reopenable (idle backstop) seal, and `NULL` for an unsealed row or one sealed before the column existed. An in-memory map of sealed `conn_id` values is only a cache. It holds at most 10,000 entries, is cleared when it overflows, and is empty after a restart.

When a chunk arrives for a `conn_id` with no in-memory buffer and no cache entry, the session row decides what it may do (one primary-key lookup per session, not per chunk). A chunk never reaches the "new connection" path for a row that already exists, so it can never replace a sealed `.cast`:

| Row | `.cast` on disk | Action |
| --- | --- | --- |
| None | None | Promote: a new connection's first chunk |
| None | Non-empty | Ignore with a warning (`assembler.orphan_cast_skip`). An orphan file is never overwritten. |
| `provisional` | Non-empty | Adopt the file as the baseline and keep appending (`assembler.adopt`) |
| `provisional` | None | Promote |
| `error`, no `cast_path` (a failed connection) | None | Promote, which recovers it through `revert_error_to_provisional` |
| `complete`, or `error` with a `cast_path`, sealed reopenably (`0`) | Present | Reopen: decrypt, append, re-seal |
| `complete`, or `error` with a `cast_path`, sealed terminally (`1`) or `NULL` | Present | Ignore. The file is left byte-identical. `NULL` is treated as terminal because the likely cause is a shipper redelivering its buffer, and reopening would append duplicate events. |
| `complete`, or `error` with a `cast_path` | Missing | Ignore with a warning (`assembler.sealed_cast_missing`). Nothing is written. |
| Any other status | Any | Ignore with a warning (`assembler.unknown_status_skip`) |

A sealed `error` row that has a `.cast` (a document with no valid header) now reopens on a late chunk when it was sealed reopenably. Before this fix such a row stayed stuck.

### Reassembly

Each Gateway flush is self-contained: the recorder prepends the asciicast header to every flush and resets its event buffer, so a chunk is the header plus only the events since the previous flush. `reassemble_asciicast` splits every chunk into lines and classifies each by JSON shape. The first object line is the header and is kept once. Every array line is an event and is kept. Blank lines, non-JSON fragments and scalars are dropped. Raw string concatenation would repeat the header mid-stream and fuse chunk boundaries, since chunks carry no trailing newline.

Chunks are held per `conn_id` in a map keyed by `asciicast_sequence_num` and reassembled in ascending order on every append, so arrival order does not matter and a redelivered `seq` overwrites itself. Two limits follow from that design:

- The per-`seq` map exists only while the session is in memory. After a restart or a reopen, the prior document is held as a single baseline, and a redelivered chunk is appended after it rather than deduplicated.
- Event offsets are absolute seconds, so concatenation preserves playback timing.

After each reassembly the session row is refreshed from the document: dimensions from the header, the header `user` as `shell_user` (secondary detail, never identity), `started_at` from the header timestamp only when the row has none, `duration_seconds` as the largest event offset, `ended_at` from the latest chunk timestamp, `chunk_count` and `size_bytes`. Identity is the envelope `user.username`; the system is the start line's `resource_address`. The `request_id` of the first k8s exec/attach chunk is stored on the session and is the only link to its API audit line.

## Web-app flow

A web app is a `WEB_APP` resource that the Gateway proxies at Layer 7. Its connection produces an `Authenticated connection` line and then one `API request completed` line per HTTP request, on the same `conn_id`. There are no recording chunks and no bodies. The request line has no resource fields, so everything depends on the join to the start line. (The newest Gateway builds write `http.request` and `http.response` events instead, and an `http.response` names its own resource; see step 2. Gatorcast 0.9.0, not yet released, reads them.)

```text
Authenticated connection (resource_type WEB_APP, optional gwops object)
   │  classify: normalize resource_type; read gwops only here, only listed keys
   ▼
connections row: state pending, resource_type, gwops snapshot (written once)
   │  first request                                  │  nothing within SESSION_MAX_IDLE_SECONDS
   ▼                                                 ▼
state api  ──►  api_requests rows, api_kind 'web'    state empty (hidden; a later request → api)
                 (URL: unmasked path + masked query, User-Agent only,
                  TLS modes copied from the connection, no detection rules)
```

1. **Classify.** The start line yields a `SessionStart` with the normalized `resource_type` (upper-cased and validated; a present but unusable value becomes the internal `invalid` marker, which is routed as a non-Kubernetes type) and, for `WEB_APP` only, a `gwops` model validated key by key. A bad `gwops` object never changes the rest of the event; the connection is stored with TLS unknown and one warning carrying a reason code and the `conn_id`. Each request line yields an `ApiRequest` that carries both URL forms, the Kubernetes form and the web form, computed in `classify` so the raw URL never leaves it.
2. **Choose the policy by connection, or by the line's own resource.** The assembler reads the connection row first. If the request is an `http.response` (0.9.0) whose `resource` names both a usable type and an address, that line decides: `KUBERNETES` is stored as `kubectl` with rules, any other type as `web` with no rules, under the line's address. Configured TLS is copied from the connection only when its type and address both equal the line's, otherwise it is unknown. `conn_id` is client-supplied, so a connection row cannot be trusted to say what a request was for. Every other request follows the connection, by the first matching row:

   | Connection row when the request is processed | Stored as | URL | Headers kept | Kubernetes rules |
   | --- | --- | --- | --- | --- |
   | `resource_type` `KUBERNETES` | `kubectl` | Kubernetes form | `User-Agent`, `Kubectl-Command`, `Kubectl-Session` | yes |
   | Start line processed, `resource_type` absent (including a pre-upgrade connection) | `kubectl` | Kubernetes form | same | yes |
   | `WEB_APP`, or any other non-null type, including `invalid` | `web` | Web form | `User-Agent` only | no |
   | No row, or only the minimal row an earlier request created (the request beat its start line) | `kubectl` (provisional) | Provisional form, the stricter of both | all four | yes |

3. **Web form.** The path is normalized (fragment dropped, percent-decoded once, `//` collapsed, trailing `/` removed, an encoded `?` or `#` cuts the path and drops the query) and kept as is. There is no `proxy` truncation, no query allowlist and no path masking. Query keys that match `[A-Za-z0-9_.\[\]-]{1,64}` stay in plaintext; every value, every bare item and every other key is masked to at most a quarter of its characters (never more than four) plus its length, for example `token=ab…6(12)`. The result is capped at 4,096 characters. This stored form is what is displayed, searched with `q`, and exported. `pipeline/webmask.py` holds the masking and the provisional form.
4. **Fail closed before the start line.** A request that arrives before its start line is stored in the **provisional form**: the Kubernetes path cut and key allowlist (`command=` is never stored) with the remaining values masked as above. When the start line then arrives, and only on its first processing, a non-`KUBERNETES` type converts that connection's earlier rows to `web`: the kubectl headers are cleared, the TLS modes are copied from the connection and the rows' `kube-api` findings are deleted. The URL is not re-derived (the raw URL is not kept), so a converted row keeps the provisional form. A `KUBERNETES` start line leaves the rows as stored. Under gwops the start line always comes first, so this path is for other shippers and for a lost start line.
5. **First write wins.** `resource_type` and the `gwops` snapshot are written only on the first processing of a connection's start line, meaning no row exists or only the minimal row does. A repeated, redelivered or forged start line can neither change a stored type, fill a missing one or rewrite the snapshot, so it cannot turn a `KUBERNETES` connection into a `WEB_APP` one. At-least-once delivery from gwops replays identical bytes, so the rule changes nothing there.
6. **Snapshot and TLS columns.** The validated `gwops` values (match, gateway id, app, managed flag, both TLS modes and ports) are stored on the `connections` row. The two modes are copied onto each of the connection's `api_requests` rows so the `scheme` and `upstream` filters need no join. `none`, `ambiguous`, an absent object and a rejected object all leave the modes NULL, which the UI shows as TLS unknown. The values are configured state at authentication, not proof of the negotiated mode.
7. **Empty connections.** The idle sweep expires a `pending` connection with `resource_type = 'WEB_APP'` or `'POSTGRESQL'` to `empty` instead of `error`, so a browser pre-connect or a refused `CONNECT` tunnel never becomes a visible failed connection. A `POSTGRESQL` connection expires this way only when it delivered no `pg.*` line; once one arrives, even after the expiry, the connection is in state `db` and is not expired again. It logs `assembler.web_pending_hidden` (a count, debug level). SSH and Kubernetes behaviour is unchanged.
8. **Detection scope.** `ApiRule.resource_types` defaults to `KUBERNETES`, and the assembler runs the API rules only on the Kubernetes-policy rows above. Web requests produce no findings. Kubectl discovery (`gc_is_discovery`) appears only in kubectl-source SQL, and the web visit grouping passes a predicate that is never true.
9. **Views.** A web connection is one search row (`web_conns` source), keyed like a kubectl command by `c:<conn_id>` and placed by its first request. A **visit** (one user and one system, split by `KUBECTL_ACTIVITY_GAP_SECONDS` and `KUBECTL_ACTIVITY_MAX_SECONDS`) is computed on page view, as for kubectl activity, and nothing is cached. The visit view reads the request rows between its bounds and the connection snapshots of the connections involved.

## PostgreSQL flow

PostgreSQL audit lines are category-keyed `pg.*` events (Gateway #725 and later). See [PostgreSQL](PostgreSQL) for what the pages show.

1. **Classify.** `classify` validates a `pg.*` line strictly: `resource.type` must be `POSTGRESQL`, `postgresql.process_id` a uint32, and SQL, names and parameters within the Gateway's 64 KiB caps. It builds a `DbEvent` whose secret-grade fields are excluded from `repr`. A line that fails a check is counted `rejected`; an unknown `pg.*` event is noise.
2. **Assemble.** `Assembler._on_db` first checks the connection and the session. A line on a connection whose start line typed it other than `POSTGRESQL`, or one that contradicts the session's pinned `resource.id`, `process_id`, user id or kind, is dropped, counted in `connections.db_dropped_lines`, and logged as a warning with the `conn_id` and a field name only. Otherwise it upserts the `db_sessions` row (first write wins) and moves a `pending` or `empty` connection, or one with no row, to state `db`.
3. **Correlate.** Statements are stored as they arrive (`simple`, `prepare`, `execute`, `function`). The Gateway's `pg.result` and `pg.ready` lines carry no statement reference, so `pipeline/dbstate.py` matches results to statements by order, using in-memory, bounded state: statement and portal maps and a queue of statements awaiting a result. The state is lost at restart (the prepare lookup then falls back to the database). A lost result line can misattribute later outcomes in the same session.
4. **View.** Session status (Open, Ended, No disconnect recorded) and database activity (one user on one system, split by `KUBECTL_ACTIVITY_GAP_SECONDS` and `KUBECTL_ACTIVITY_MAX_SECONDS`) are computed when a page is viewed; nothing is cached. A `pg.cancel` is stored on its own connection and joined to its target session at view time by `resource.id`, `process_id` and time, never by user.
5. **Purge.** Retention deletes `db_statements`, then `db_sessions`, then connections, by the time Gatorcast stored each row.

No detection rule reads database sessions.

## Background Jobs

Two APScheduler jobs run on the in-process asyncio scheduler. Both use `max_instances=1` and `coalesce=True`, so a slow run never overlaps itself and missed runs collapse into one.

| Job id | Trigger | What it does |
| --- | --- | --- |
| `idle_finalize` | Every `max(5, min(IDLE_TIMEOUT_SECONDS, 30))` seconds | Seals reopenably every in-progress recording silent for at least `SESSION_MAX_IDLE_SECONDS`. Then expires `pending` connections whose `last_seen_at` is older than `SESSION_MAX_IDLE_SECONDS` into visible `error` session rows. |
| `retention_purge` | Every 24 hours | Runs the age and size policies below. The first run is 24 hours after the process starts, not at startup, and the schedule is not persisted, so each restart resets the timer. |

Startup runs, in order: schema creation and migrations, the startup sweep (re-adopt or remove provisional rows), then the ingest queue and consumer, the scheduler, and the syslog listener. The backfill is a one-off background task, not a scheduled job. It is started after the startup sweep and runs only when both `BACKFILL_ON_STARTUP` and `DETECTION_ENABLED` are true (see [Detecting on pre-existing recordings](Detection-Rules#detecting-on-pre-existing-recordings)). Shutdown stops the syslog listener, the backfill, the consumer and the scheduler, then closes the database.
