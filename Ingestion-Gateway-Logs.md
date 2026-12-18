## 1. Background — what you are actually shipping

### 1.1 What the Gateway emits

The Twingate L7 Gateway writes structured JSON audit logs to **stdout/stderr**.
Among those lines are the session-recording chunks:

```json
{"logger":"gateway.audit","message":"session recording","ts":"…Z","user":{"username":"alice@corp"},"conn_id":"<uuid>","asciicast":"<v2 chunk>","asciicast_sequence_num":1}
```

plus the session-start line that carries the target system:

```json
{"logger":"gateway","message":"Authenticated connection","conn_id":"<uuid>","resource_address":"prod-db-01","user":{"username":"alice@corp"}}
```

The Gateway's last chunk for a connection has `"message":"session finished"`. Gatorcast
treats it as the end of the recording and seals it immediately.

**Gateway 2.0.0 renamed the loggers.** The lines above are what a preview Gateway (before
2.0.0) emits. Gateway 2.0.0 emits the same lines under new `logger` values, and Gatorcast
0.6.0 and later accepts both sets, so a fleet that mixes Gateway versions needs no extra
configuration:

| Line | Preview Gateway | Gateway 2.0.0 |
| --- | --- | --- |
| Recording chunk | `gateway.audit` | `session_recording` |
| HTTP request audit (Kubernetes and web app) | `gateway.audit` | `audit` |
| Connection start (`Authenticated connection`) | `gateway` | `system` |

A 2.0.0 recording chunk looks like this:

```json
{"logger":"session_recording","ts":"…Z","user":{"username":"alice@corp"},"conn_id":"<uuid>","asciicast":"<v2 chunk>","asciicast_sequence_num":1}
```

A 2.0.0 Gateway sends an SSH recording in segments: a chunk about every 256 KB or 5 minutes,
then a final chunk with `"message":"session finished"`. Gatorcast reassembles them like
Kubernetes recordings. SSH chunk lines carry an `ssh` object, and Gatorcast reads only
`ssh.channel.id` (a UUID string) from it: each SSH shell channel on a connection is stored as
its own recording (see [Upgrading to 0.6.0](Upgrading#upgrading-to-060-gateway-200)).
2.0.0 SSH audit events (logger `audit`, with an `ssh` object) and the Gateway's service and
proxy-error lines are dropped.

> **Upgrade order.** Upgrade Gatorcast to 0.6.0 **before** you move gwops to
> `twingate/gateway:2.0.0` (gwops commit `b33cf59`) or upgrade any Gateway. A Gatorcast older
> than 0.6.0 silently drops every 2.0.0 line yet still answers `2xx`, and gwops treats any
> `2xx` as delivered, so those lines are lost with no error on either side.

**Newer Gateway builds write audit and session-recording lines a third way**, keyed by
`category` instead of `logger` (see [Category-keyed lines](Ingestion-Gateway-Logs#category-keyed-lines-newer-gateway-builds)
below). Gatorcast 0.7.0 and later accepts them alongside the logger-keyed lines above.

> **Not yet released: Gatorcast 0.9.0.** The newest Gateway builds, which no tagged release
> contains yet, write each HTTP request as `http.request`, `http.response` and sometimes
> `http.disconnect` events, and put a nested `resource` object on `Authenticated connection`.
> Gatorcast 0.9.0 reads them (see [HTTP audit events](Ingestion-Gateway-Logs#http-audit-events-newest-gateway-builds)
> below); 0.8.0 does not. Gateway 2.0.0 and 2.1.0 are unaffected. The line shapes come from the
> Gateway's source, not from captured output.

For Kubernetes access, the Gateway also emits one `gateway.audit` line per API
request (`"message":"API request completed"` or `"API request failed"`, with no
`asciicast`). Gatorcast stores these as allowlisted kubectl activity metadata (see
[kubectl Activity](kubectl-Activity)). The audit line
carries no `resource_address`, so Gatorcast joins each request to its cluster through
the start line's `conn_id`. **Ship both.** If the start line never arrives, the request
is stored with an unknown cluster; a start line that arrives later fills it in.

For web apps, the Gateway acts as a Layer 7 reverse proxy and emits the **same** `API request
completed` line for every HTTP request, on the same `conn_id` as its start line. The start line
for a web app carries `"resource_type":"WEB_APP"`, and it is the only line that does: the request
line has no resource fields (the newest Gateway builds put a nested `resource` on every `http.*`
line instead; see below). Gatorcast joins them by `conn_id` and stores web requests separately
from kubectl ones (see [Web Apps](Web-Apps)). **Ship the start
line**: without it a web request cannot be told from a kubectl request and is stored under the
stricter provisional policy. The Gateway puts no TLS information on any line; the configured TLS
badges come from the `gwops` object described in [§1.4](Ingestion-Gateway-Logs#14-gwops-filtering-and-the-gwops-object).

You do **not** need to filter these out of the Gateway's other output — Gatorcast
classifies and drops everything it does not recognize. **Ship the Gateway's whole log
stream; Gatorcast sorts it out.** The only hard requirement is that **whole lines arrive
intact and untruncated** — asciicast chunks are multi-KB.

What Gatorcast does with each line, as decided by `classify`:

| Line | Match | Result |
| --- | --- | --- |
| Recording chunk | Logger-keyed: `logger` is `gateway.audit` or `session_recording` **and** `asciicast` is a non-null string, with an integer `asciicast_sequence_num`. Category-keyed: no `logger`, `category` is `session_recording`, `version` is `"1"`, `asciicast` is a string, with an integer `asciicast_sequence_num`. | Chunk for that `conn_id`. A `message` of `session finished` (logger-keyed) or `asciicast_final` of `true` (category-keyed) also seals the recording. A chunk with a missing or non-integer sequence number is dropped. |
| Start line | `logger` is `gateway` or `system`, `message` is `Authenticated connection` (logger-keyed in every Gateway generation). The resource comes from `resource_type` and `resource_address`, or, on the newest Gateway builds (0.9.0 and later), from a nested `resource` object. A start line with no `user` is valid. | Hidden pending connection, with the normalized `resource_type` (and, for `WEB_APP`, the optional `gwops` object). Needs a recording chunk (becomes a session) or an API audit line (becomes kubectl or web activity) within `SESSION_MAX_IDLE_SECONDS`, or it becomes a visible `error` session. A `WEB_APP` or `POSTGRESQL` connection with neither expires hidden instead and never becomes an `error` session. A `POSTGRESQL` connection that delivers a `pg.*` line (next row) moves to connection state `db` instead and is not expired. |
| API audit line | Logger-keyed: `logger` is `gateway.audit` or `audit`, no `asciicast`, `message` is `API request completed` or `API request failed`. | Allowlisted metadata, deduplicated by `request_id`: kubectl activity or web activity, chosen from the connection's `resource_type`. |
| `http.response` (0.9.0) | Category-keyed: no `logger`, `category` is `audit`, `version` is `"1"`, no `asciicast`, `event` is `http.response`, and an `http` object with a valid `id`, `method` and `path`. | Counted `ApiRequest`. The same stored request as an API audit line, joined with its `http.request`. Type and system come from the line's own `resource` when it has one. |
| `http.request` (0.9.0) | The same, with `event` `http.request`. | Counted `HttpRequestHead`. Its `User-Agent`, `Kubectl-Command` and `Kubectl-Session` are held in memory until the response arrives. Nothing is stored for it alone. |
| `http.disconnect` (0.9.0) | The same, with `event` `http.disconnect`. | Counted `HttpDisconnect`. Marks the stored request failed. Stores nothing new. |
| Close line | `logger` is `gateway` or `system`, `message` is `Connection closed` or `Closed connection` | Seals the recording. A defensive fallback; the stock Gateway does not log a close event. |
| Envelope record | No `logger`; `type` is `session_start`, `recording_chunk` or `session_end` | Same events as above, from the Gateway fork's recording sink. Additive; the recipes do not need it. |
| PostgreSQL audit line | Category-keyed: no `logger`, `category` is `audit`, `version` is `"1"`, no `asciicast`, `event` is one of `pg.connect`, `pg.disconnect`, `pg.cancel`, `pg.query`, `pg.parse`, `pg.bind`, `pg.execute`, `pg.function_call`, `pg.result`, `pg.ready`, with a `resource` of type `POSTGRESQL` and (except a failed `pg.connect`) a `postgresql` object. | Counted `DbEvent` in `accepted_by_kind` and stored in the `db_sessions` and `db_statements` tables. See **PostgreSQL storage and handling** in the notes below and the [PostgreSQL](PostgreSQL) page. A line that matches but is malformed (bad `resource`, missing `postgresql` object, SQL over 65,536 characters, and similar) is counted `rejected`. |
| Anything else | A category-keyed line that is not one of the kinds above (SSH audit events and errors, a `pg.*` event not listed, the category-keyed `API request completed` and `API request failed` that only unreleased Gateway builds wrote, any other `category`), and every logger-keyed `pg_*` line | Dropped as noise. |

Every recognized line must also carry a string `conn_id`; a line with none, or a non-string
one, is counted `rejected`. The `conn_id` names the `.cast` file, so Gatorcast uses it as sent only
when it is made of letters, digits, `_`, `.` and `-` (at most 128 characters). Any other string is
replaced, on every line of that connection, by a derived id: `unsafe-` plus 32 hex characters
(a hash of the raw value), so the connection is stored and scanned like any other. The raw value is
never stored or logged. The Gateway does not issue the `conn_id`: it takes it verbatim from the
client's `X-Connection-Id` header and does not validate it, so Gatorcast cannot assume it is
unique across connections, and connections that send the same unusual value share one derived id.
See [Troubleshooting](Troubleshooting#connection-ids-beginning-with-unsafe).

Under systemd, the Gateway logs to journald under the identifier `gateway`
(`SYSLOG_IDENTIFIER=gateway`). Confirm on any host with:

```bash
journalctl -t gateway -n 1 -o cat
```

#### Category-keyed lines (newer Gateway builds)

Newer Gateway builds write audit and session-recording lines with a `category` key and no
`logger`, `message`, `levelname` or `caller`. Audit lines carry the event name under `event`.
Both kinds carry a schema `version` of `"1"` (a string; on system lines `version` is still the
Gateway build), plus `device` and `resource` objects. Gatorcast never reads `device`. It reads
`resource.type` and `resource.address` from `http.response`, recording and start lines (0.9.0 and
later), and `resource.id` as well on `pg.*` lines. System lines,
including `Authenticated connection`, are unchanged and stay logger-keyed, so one Gateway emits
both formats.

A recording segment (the last one has `"asciicast_final":true`; there is no `message`):

```json
{"ts":"…Z","category":"session_recording","version":"1","conn_id":"<id>","user":{"username":"alice@corp"},"ssh":{"channel":{"id":"<uuid>"}},"asciicast":"<v2 chunk>","asciicast_sequence_num":1,"asciicast_final":false}
```

A Kubernetes exec or attach recording segment carries an `http` object (`id`, `method`, `proto`,
`path`, `query`) instead of `ssh`. Its `http.id` is the request's id, and it is how the recording is
linked to its kubectl command (0.9.0 and later; 0.8.0 reads no request id from these lines).

#### HTTP audit events (newest Gateway builds)

*Gatorcast 0.9.0, not yet released. No Gateway release writes these events yet.*

One HTTP request (Kubernetes or web app) produces up to three audit events, each with an `http`
object that has `id`, `method`, `proto`, `path` and `query`. `http.id` is the same on every line of
the request, recording lines included.

| `event` | Written | Adds |
| --- | --- | --- |
| `http.request` | When the request arrives | `http.headers`: the request headers |
| `http.response` | When the response ends, or at the `101` response of an upgrade such as `kubectl exec` | `http.duration_ms`; `http.status_code` and `http.headers` (the response headers) when a response was sent; a top-level `error` (`internal_error` or `aborted`) on a failure |
| `http.disconnect` | When the Gateway's handler fails after an upgrade | A top-level `error` of `internal_error` |

```json
{"ts":"…Z","category":"audit","event":"http.request","version":"1","conn_id":"<id>","user":{"username":"alice@corp"},"resource":{"type":"KUBERNETES","address":"k8s.example.com:6443"},"http":{"id":"<uuid>","method":"GET","proto":"HTTP/1.1","path":"/api/v1/namespaces/default/pods","query":"limit=5","headers":{"Authorization":["REDACTED"],"Kubectl-Command":["kubectl get"],"User-Agent":["kubectl/1.31"]}}}
{"ts":"…Z","category":"audit","event":"http.response","version":"1","conn_id":"<id>","user":{"username":"alice@corp"},"resource":{"type":"KUBERNETES","address":"k8s.example.com:6443"},"http":{"id":"<uuid>","method":"GET","proto":"HTTP/1.1","path":"/api/v1/namespaces/default/pods","query":"limit=5","duration_ms":40,"status_code":200,"headers":{"Content-Type":["application/json"]}}}
```

How Gatorcast treats them:

- **One request, joined on `http.id`.** The response is stored as the same request row an API audit
  line produced. The request headers exist only on `http.request`, so Gatorcast holds the three
  headers it keeps (`User-Agent`, `Kubectl-Command`, `Kubectl-Session`) in memory and copies them
  onto the row when the response arrives. It reads no other header, from either line, and never
  reads response headers. The held entries are bounded to 16,384 requests, 16 MiB and 24 hours; the
  oldest goes first.
- **Either line can arrive first, twice, or alone.** A response with no held request is stored
  without headers. A request that arrives after its response fills the headers in. A request with
  no response is never stored and ages out of memory. A repeated line changes nothing. A request
  that was in flight when Gatorcast restarted is stored without its user agent and kubectl details.
- **The URL.** It is built from `http.path`, percent-encoded so a decoded `?` or `#` in the path
  cannot read as a query, then `?` and `http.query`. After that the normal rules apply: the same
  allowlist, masking and normalizing as for a 2.0.0 request.
- **Time and outcome.** The request time is the response's `ts` minus `http.duration_ms`. The
  outcome is `failed` when `error` is `internal_error`, otherwise `completed`; an `aborted`
  response is `completed`, as on 2.0.0. A failed request stores no status.
- **After an upgrade.** The `http.response` of an upgraded request (`kubectl exec`) arrives at
  the `101`, before its first recording line. An `http.disconnect` afterwards marks that stored
  request failed and keeps its `101` status. It never stores a second request, and with no stored
  request it is counted (`disconnect_unmatched`) and ignored.
- **Counts.** A request is counted twice: `HttpRequestHead` for the request and `ApiRequest` for the
  response (`HttpDisconnect` for a disconnect). Each of the three needs a valid `conn_id` and
  `http.id`. A request or response also needs a valid timestamp and a string method and `path`. A method
  that is not a plain token is stored as `INVALID`, and a path without a leading `/` gets one. A line
  that fails a check is counted `rejected`.
- **Counters.** The idle sweep logs `assembler.http_counters` when any is non-zero: `evicted`,
  `expired`, `oversize` (held requests), `unjoined` and `disconnect_unmatched`. Counts only; no
  header value is ever logged.
- **Type and system from the line.** On these lines the `resource` object names the request's type
  and system. A web app and a Kubernetes API are told apart by it, not by the connection's start
  line, so a reused `conn_id` cannot change how a request is stored. Configured TLS is still taken
  from the connection, only when its type and address match the line's. A request line from an
  older Gateway has no `resource`, so its type still comes from the connection.
- **No user needed on the start line.** These Gateways' `Authenticated connection` line names no
  user. Gatorcast takes the connection's user from the first recording, request or `pg.*` line that
  carries one, once, and never replaces it.

How Gatorcast treats them:

- **The format is decided per line, from its keys.** A line with a `logger` key is always
  logger-keyed, even if it also has a `category`. A line with no `logger` and a `category` is
  category-keyed. A line with neither is handled as before.
- **Same events, same storage.** A category-keyed recording chunk becomes the same event as its
  logger-keyed twin, with the same field mapping: identity is `user.username` and the recording
  stream is `ssh.channel.id`. From 0.9.0 a recording or request line that has a `resource` object
  also supplies its type and system (a recording only when its connection has none); on older
  Gatorcast versions and older Gateways the type comes from the connection's start line.
- **End of recording.** `asciicast_final` set to JSON `true` is the final segment and seals the
  recording at once. If it is missing or not a JSON boolean, the segment is stored but is not
  final and the recording seals on the idle backstop. `message` is never read on a category-keyed
  line, so a `message` of `session finished` there means nothing, and `asciicast_final` is never
  read on a logger-keyed line.
- **Schema version.** A category-keyed recording or request line must have `version` equal to
  `"1"`. Any other value is counted as `rejected`, so a future schema change shows up in the
  intake counts instead of being parsed on the assumption that fields kept their meaning.
- **Redacted headers.** These Gateways write `REDACTED` for the values of `Authorization`,
  `Proxy-Authorization`, `Cookie` and `Set-Cookie` on request audits. Gatorcast never read or
  stored those headers, so the placeholder changes nothing. Other headers, such as `X-Api-Key`,
  are still logged as sent.
- **Noise.** Category-keyed audit lines for SSH connection events and errors, a `pg.*` event
  not in the list above, and any other event are dropped as `noise` (`noise_by_category.audit`).
  From 0.9.0 that includes the category-keyed `API request completed` and `API request failed`
  lines, which only unreleased Gateway builds wrote; the logger-keyed lines of those names are
  unchanged.
  Logger-keyed `pg_*` lines are noise too.
  A `session_recording` line with no string `asciicast` is dropped as noise
  (`noise_by_category.session_recording`). Any other `category` value, or a non-string one,
  is dropped as noise and counted as `noise_by_category.other`; the value is never echoed.
- **PostgreSQL storage and handling.** The ten
  `pg.*` events above are stored. SQL text, bind parameters, function arguments, statement and
  portal names, the database role and the database name are stored raw (unmasked) in the
  plaintext SQLite database, by design. They are never written to application logs, and the
  `aiosqlite` logger is held at INFO or above even when `LOG_LEVEL=debug`. See
  [Security Model](Security-Model). Retention purges these rows by insert time (see
  [Retention](Retention)). They are shown as database sessions and statements in the UI, the
  `db` search kind and four CSV columns; see [PostgreSQL](PostgreSQL). The `pg.*` events come
  from Gateway builds from #725 onward, which no release contains yet; the shapes Gatorcast
  reads are from the Gateway's source, not a live capture.
- **PostgreSQL connections.** A connection whose `resource_type` is `POSTGRESQL` and that
  delivers at least one `pg.*` line is in connection state `db` and is not expired. One that
  delivers none (no `pg.*` line, chunk or request) still expires to a hidden `empty` connection
  after `SESSION_MAX_IDLE_SECONDS` and never appears as a failed connection.
- **Separate outputs.** A Gateway can be configured to write its audit or session logger to a
  file or stdout instead of stderr. Your shipper only delivers those lines if it reads that
  output too.

If audit and recording lines stop arriving after a Gateway upgrade, see
[Every connection shows as failed after a Gateway upgrade](Troubleshooting#every-connection-shows-as-failed-after-a-gateway-upgrade).

### 1.2 The two front doors

| Door | Default | Auth | Body | Use when |
| --- | --- | --- | --- | --- |
| **HTTP** `POST /ingest` | `:8080` (`HTTP_PORT`), the same port as the UI | `Authorization: Bearer $INGEST_TOKEN` (missing or wrong token: `401`) | NDJSON, single JSON object, JSON array, or newline-delimited text | Default. Works over any routed network; auth lets you expose it more safely. |
| **Syslog TCP** | `:6514` (`SYSLOG_TCP_PORT`; `0` disables the listener) | **None** (rely on network position) | Syslog frames (octet-counted **or** newline-delimited); the `<PRI>` header is skipped automatically | Your shipper already speaks syslog (rsyslog `omfwd`, Docker syslog driver). Bind it to an internal interface only. |

Key behaviors that make the recipes simple:

- **The HTTP door is tolerant.** One malformed line never fails the batch. A request with a
  valid token returns `200` with a JSON body of counts, even if some or all lines were dropped
  (see [The `/ingest` response](Ingestion-Gateway-Logs#the-ingest-response)). **A shipper must accept any `2xx`**; an
  older Gatorcast returned `204 No Content`. The body is split by
  `Content-Type`: `application/json` is parsed as **one** JSON document (an object or an
  array of objects); any other type (`application/x-ndjson`, `text/plain`, none) is read
  line by line. Do not send multi-line NDJSON as `application/json` — it is not one valid
  JSON document, so the whole body is dropped. The recipes use
  `application/x-ndjson`.
- **Collector envelopes are unwrapped automatically.** If a shipper wraps each
  line as `{"log":"<original>","stream":"stdout"}` (Docker's and many log
  collectors' default), Gatorcast recovers the inner Gateway line for you, on both the
  line-by-line and the `application/json` paths. Only a top-level string field named
  `log` on an object with neither a `logger` nor a `category` key is unwrapped; other wrapper
  shapes (for example `{"message":"…"}`) are dropped, and a wrapper that carries its own
  `category` is left as is and counted as `noise_by_category.other`. This is what makes the Docker and Kubernetes recipes
  nearly config-free.
- **Syslog TCP is TCP-only and unauthenticated.** Never publish `6514` on a
  public interface. UDP is never accepted (it would truncate multi-KB chunks). The
  framing is detected per message: RFC 6587 octet-counting (`<len> <msg>`) or a
  newline-delimited line (LF or CRLF). Gatorcast reads the JSON from the first `{`
  in each message, so the `<PRI>` header of both RFC 5424 and BSD syslog is skipped. Gatorcast
  closes a connection that declares a frame over 16 MiB or a length prefix of more than 10
  digits, refuses connections beyond 128 concurrent, and reaps one that is silent for
  300 s. The shipped `docker-compose.yml` publishes the port as `127.0.0.1:6514`; change
  `127.0.0.1` to your internal interface address before pointing a remote shipper at it.
- **Lines are split on `\n` only.** On the line-by-line path, a body is split on the line feed
  alone (one trailing `\r` is dropped). Unicode line separators (U+0085, U+2028, U+2029) inside a
  JSON string, such as a header value or terminal output, do not split a line, so a user
  cannot tear their own audit line into unparseable fragments.
- **Non-JSON lines in a batch are dropped without failing it.** A line such as Go's
  `http: proxy error: tls: failed to verify certificate: …` (emitted just before the audit line
  for the 502 it caused) is dropped with a `normalize.drop` warning. The batch still returns
  `200` and its other lines are kept; the dropped line shows up as `not_json` in the counts.
- **An unparseable line is logged, not stored.** Gatorcast logs `normalize.drop` with the
  line length (never the content) and drops the line. A length at or near `49152` is the
  tell for journald splitting (see the warning in [§2.1](Ingestion-systemd-VM#21-journald--http-shipper-recommended-self-contained)).

#### The `/ingest` response

A request with a valid token returns `200` and `application/json`. The body holds counts only,
never line content:

```json
{
  "accepted": 3,
  "dropped": 2,
  "accepted_by_kind": {"ApiRequest": 1, "RecordingChunk": 2},
  "dropped_by_reason": {"noise": 1, "not_json": 1},
  "noise_by_logger": {"other": 1},
  "noise_by_category": {}
}
```

- `accepted`: lines classified into an event and queued. `accepted_by_kind` splits it by event
  type: `RecordingChunk`, `SessionStart`, `SessionEnd`, `ApiRequest`, `DbEvent`.
- `dropped`: non-blank lines that produced no event. `dropped_by_reason` splits it:
  - `not_json`: not a JSON object (a Go `http: proxy error`, a klog line, a collector wrapper
    with no JSON inside).
  - `noise`: valid JSON that is not a kind of line Gatorcast keeps (service lines, SSH audit
    events). A line whose `logger` or `message` is not a string is also `noise`.
  - `rejected`: a recognised recording, audit or start line that was malformed (a missing
    `conn_id` or a bad sequence number, or a category-keyed line whose `version` is not `"1"`). A
    likely lost recording or request.
  - `classify_error`: an internal error classifying that one line. The batch is unaffected.
  - `normalize_error`: an internal error reading that one line. The batch is unaffected.
- `noise_by_logger` splits `noise` (only) by the line's `logger`: `gateway`, `gateway.audit`,
  `system`, `audit`, `session_recording`, `missing` (no string `logger`) or `other`. An unknown
  logger name is never echoed back. `rejected` lines are not split here.
- `noise_by_category` splits the category-keyed share of `noise` by the line's `category`:
  `audit`, `session_recording` or `other`. The value of an unknown category is never echoed.
  Such a line has no `logger`, so it is also counted under `missing` in `noise_by_logger`;
  every noise line is counted once there. The map is always present and is `{}` when empty.
- The maps list only non-zero entries. Blank lines are not counted. A bad or missing
  token still returns `401`.

The same counts are logged as one `ingest.http` line per batch. A large batch is processed
without stalling the UI or the syslog listener. The syslog listener has no response, so it
logs an `ingest.syslog` line with the same counts every 1000 messages or 60 seconds (whichever
comes first, checked as a message arrives) and again when the connection closes. A shipper
that holds one connection open for days is therefore visible in the logs while it runs.

**Reading the counts.** Some noise is normal: an unfiltered Gateway stream includes service
lines under `gateway` or `system`, 2.0.0 SSH audit events under `audit`, and SSH audit events
and unrecognised audit events from newer Gateways under `noise_by_category.audit`. Three signals
are not normal:

- `rejected` above `0`: the Gateway sent a line Gatorcast recognised but could not parse, so
  a recording chunk, request or connection start was probably lost. The specific reason is
  logged at debug level only (`classify.drop`).
- High `noise` under a logger you did not expect (`other` or `missing`, or
  `session_recording` when recordings should be arriving): a Gateway log-format change.
- `accepted_by_kind` holding only `SessionStart` from a newer Gateway, with no `RecordingChunk`
  or `ApiRequest` and an empty `noise_by_category`: the shipper is dropping category-keyed lines.
  `noise_by_category.audit` rising on Gatorcast 0.8.0 or older, with no `ApiRequest`: the Gateway
  writes `http.*` events, which only 0.9.0 reads.
  `noise_by_category.session_recording` above `0` means recording lines arrived with no string
  `asciicast`.

A batch where `accepted` is `0` and `dropped` is not has delivered nothing.

### 1.3 Reachability — a caveat that bites everyone

The Gateway is a **server-side component, not a Twingate Client**, so it has **no
overlay connectivity**. Reaching Gatorcast is ordinary network egress from the
Gateway host. If your Gatorcast is only reachable *through* Twingate (e.g.
self-hosted at home behind a connector), the Gateway cannot reach it on the
overlay. Options, covered in [§9](Ingestion-Private-Gatorcast#9-reaching-a-self-hosted-or-private-gatorcast).

Throughout the ingestion pages the placeholders are:

- `GATORCAST_HTTP` → e.g. `https://gatorcast.internal.example.com:8080`
- `GATORCAST_HOST` / `6514` → the syslog TCP listener
- `INGEST_TOKEN` → the value from Gatorcast's `.env`

> **TLS.** Gatorcast itself serves plain HTTP (it has no TLS settings). The `https://`
> URLs in the ingestion pages assume a TLS-terminating reverse proxy in front of it, and `:8080` in
> the examples stands for whatever port that proxy listens on. Without a proxy, use
> `http://` and Gatorcast's own port, and keep it on a trusted network, because the bearer
> token and the recordings then cross the wire in the clear. The Fluent Bit recipe in [§7.3](Ingestion-Kubernetes#73-output-to-gatorcast)
> sets `tls On` for the same reason; turn it off if you point it at Gatorcast directly.

### 1.4 gwops filtering and the `gwops` object

**gwops** is a wrapper that runs the Twingate Gateway as a child process, spools the stderr
lines it keeps, and batch-POSTs them to Gatorcast's `POST /ingest` as `application/x-ndjson`
(up to 500 lines or 16 MiB per POST, at least once, so lines can be redelivered byte-identical).
Gatorcast tolerates that redelivery: request lines are deduplicated by `request_id`, and a
repeated start line never rewrites what its first processing stored. The rest of this section
describes gwops as of its backlog item B-20 and live Gateway web-app behaviour notes. Check what your
gwops build does before relying on any of it.

**What gwops ships (the B-20 allowlist).** gwops decides on the parsed line, before it spools,
so `/ingest` receives only audit and session data. A line is shipped only if it is at most
16 MiB, starts with `{`, is valid UTF-8, parses as one JSON object, and matches one of:

| Kept line | Rule | Covers |
| --- | --- | --- |
| Session recording | `logger == "gateway.audit"` and `asciicast` is a string | SSH and Kubernetes `session recording` / `session finished` |
| HTTP audit | `logger == "gateway.audit"`, no `asciicast`, `message` is `API request completed` or `API request failed` | Kubernetes requests and web-app requests |
| Connection start | `logger == "gateway"` and `message == "Authenticated connection"` | Every resource type. Gatorcast's only source of `resource_type` and `resource_address`. |

The logger names in this table are the preview Gateway's. Gateway 2.0.0 uses `session_recording`,
`audit` and `system` for the same three lines (see [§1.1](Ingestion-Gateway-Logs#11-what-the-gateway-emits)).
gwops commit `b33cf59` moves gwops to `twingate/gateway:2.0.0`. Before you deploy a gwops build
that targets 2.0.0, **upgrade Gatorcast to 0.6.0 first**: an older Gatorcast drops every 2.0.0
line while still answering `2xx`, which gwops counts as delivered. Check that your gwops build's
allowlist covers the logger names your Gateway version emits.

Everything else is dropped and counted by gwops without logging its content: non-JSON lines
(Go `http: proxy error`, klog, panics), token and listener errors, every other `gateway`
service line, the operational error lines the SSH backend logs under the `gateway.audit` name,
and SSH audit events (which log `env` values and full `exec` commands). A line over 16 MiB is
dropped whole, and that recording is lost. gwops reports the counts in its `/status` under
`shipper.dropped_lines`. Gatorcast still drops the same lines itself, as defence in depth and
for shippers that do not filter, so an unfiltered stream is safe to send. If a gwops build does
not filter yet, expect those extra lines in `/ingest` batches, as `noise` and `not_json` in the
response counts (see [The `/ingest` response](Ingestion-Gateway-Logs#the-ingest-response)), and `normalize.drop`
warnings in Gatorcast's log.

**gwops and category-keyed lines: the wire format.** The allowlist above is what a gwops that
matches lines by their `logger` key keeps. A newer gwops has a seed-only setting,
`recording.wire_format`, that decides what it sends when the Gateway writes category-keyed lines
(read once at startup; a change applies to new lines only):

| `recording.wire_format` | What gwops sends | Gatorcast needed |
| --- | --- | --- |
| `legacy` (default) | Logger-keyed lines. A category-keyed recording line gains `logger` and `message` (and, on Kubernetes, the request members). The three `http.*` events of a request become one `API request completed` or `API request failed` line. A connection start with a nested `resource` gains `resource_type` and `resource_address`. PostgreSQL audit lines are never sent. | Any version. No change. |
| `gateway` | Every kept line exactly as the Gateway wrote it: category-keyed lines, and each request as its `http.*` events. | 0.9.0 for these Gateway builds. |

Add `recording.ship_postgres: true` (also seed-only) to ship PostgreSQL `pg.*` audit lines. It
needs `wire_format: gateway`, and gwops refuses it with a receiver URL that is not `https://`.
With both set, PostgreSQL audit **and** HTTP audit from these Gateway builds need Gatorcast
0.9.0. Gatorcast 0.8.0 in that setup stores only the PostgreSQL lines: it drops the `http.*`
lines as noise and links no Kubernetes exec recording to its command. If you cannot upgrade
Gatorcast, use `legacy` mode for HTTP audit.

In `legacy` mode a start line that has a nested `resource` and no `user` still reaches Gatorcast
without a user. 0.9.0 takes the user from the connection's first recording or request line (see
[HTTP audit events](Ingestion-Gateway-Logs#http-audit-events-newest-gateway-builds)); earlier
versions leave it empty, so a search by user id misses that user's recordings.

An older gwops, whose filter has not been changed, drops every category-keyed line as
`not_allowlisted` and forwards only the logger-keyed `Authenticated connection` lines. Against a
newer Gateway, Gatorcast then stores no recordings or requests, and every SSH and Kubernetes
connection expires to a failed-connection row. Watch `accepted` and `noise_by_category` as
described under [The `/ingest` response](Ingestion-Gateway-Logs#the-ingest-response), and check
gwops `/status` `shipper.dropped_lines.not_allowlisted`. Check your gwops build's own reference for
the setting names it supports.

**What a kept line contains.** Kept lines are forwarded byte for byte; gwops redacts nothing. A
web-app request line therefore holds the client's `Authorization`, `Cookie` and `X-Api-Key`
values, the response's `Set-Cookie` values and the full URL including any query string. (Newer
Gateway builds replace the values of `Authorization`, `Proxy-Authorization`, `Cookie` and
`Set-Cookie` with `REDACTED` themselves; `X-Api-Key` and every other header are still logged as
sent.) gwops keeps these at rest in its spool and sends them to Gatorcast. Gatorcast reads only `User-Agent`
from web requests (and `Kubectl-*` from Kubernetes ones) and stores none of the rest, but the
values still cross the wire. **Use TLS between gwops and Gatorcast**: point gwops at an
`https://` URL on a TLS-terminating reverse proxy in front of Gatorcast (see the TLS note in
[§1.3](Ingestion-Gateway-Logs#13-reachability--a-caveat-that-bites-everyone)). The gwops demo compose network uses plain HTTP, which is not appropriate beyond a lab.

**The `gwops` object on `WEB_APP` start lines.** When Gatorcast delivery is configured on gwops
(`recording.enabled` with a `gatorcast_url`), gwops adds one `gwops` object to the Gateway's own
`Authenticated connection` line for every `WEB_APP` connection. It is spliced in before the
line's closing brace, so every Gateway byte is unchanged. No other line type is changed, and
there is no separate record.

```json
{"logger":"gateway","message":"Authenticated connection","conn_id":"<uuid>","resource_type":"WEB_APP","resource_address":"wiki.example.test","user":{"id":"u-1","username":"you@corp"},
 "gwops":{"schema":1,"gateway_id":"R2F0ZXdheToxMjk0","match":"exact","app":"wiki","managed":true,
          "downstream_tls":"tls13","downstream_port":443,"upstream_tls":"verify_full","upstream_port":443}}
```

| Field | Notes |
| --- | --- |
| `schema` | Must be `1`. A newer schema reads as TLS unknown until Gatorcast is upgraded. |
| `gateway_id` | Opaque Twingate gateway id, or `null` before gwops has created or adopted the Gateway. |
| `match` | `exact`, `none` (no web app at that address on this gateway, or gwops had not yet read the tenant) or `ambiguous` (more than one). The fields below are present for `exact` only. |
| `app`, `managed` | gwops' name for the app (the tenant resource name for an app gwops does not declare), and whether gwops declares it. |
| `downstream_tls` | `tls13` or `none`: the client-facing leg. |
| `upstream_tls` | `verify_full`, `verify_ca`, `insecure` or `none`: the app-facing leg. |
| `downstream_port`, `upstream_port` | Integers from 1 to 65535. |

Gatorcast reads the object only on `WEB_APP` start lines, only these keys, and ignores every
other key. An invalid object (wrong type, unknown value, bad port, wrong schema) is ignored
and logged as one `classify.gwops_rejected` warning with a reason code and the `conn_id`, and
the connection is stored with TLS unknown; the connection itself is never dropped. A line with
no object is normal and logs nothing. The values are written once, when the start line is first
processed, and are the configuration gwops read at that moment, not proof of the negotiated TLS
mode. Other shippers (rsyslog, Vector, the Docker syslog driver) never add the object, so their
web connections show TLS unknown.
