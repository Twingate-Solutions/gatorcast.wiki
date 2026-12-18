## Container exits at startup

Check `docker compose logs gatorcast`. Two configurations stop the service on purpose:

- `ENCRYPTION_ENABLED=true` with `GATORCAST_MASTER_KEY` missing or not a base64 32-byte value. It refuses to boot rather than store recordings in the clear. Generate a key with `openssl rand -base64 32`.
- `KUBECTL_ACTIVITY_GAP_SECONDS` and `KUBECTL_ACTIVITY_MAX_SECONDS` not satisfying `0 < gap <= max`. The error names both values.

## Sessions stuck in "provisional" (in-progress) status

A recording is provisional (shown as "in progress") while it is still recording; its `.cast` is on disk and playable throughout. It seals to complete when the Gateway sends its final flush (`message == "session finished"` on a logger-keyed line, `asciicast_final` of `true` on a category-keyed one), or — as a backstop — after `SESSION_MAX_IDLE_SECONDS` of silence. If sessions remain provisional indefinitely:

- Verify your shipper is forwarding log lines during active sessions (check rsyslog/Docker syslog driver stats). A recording that is provisional but *playable* just hasn't received its "session finished" flush yet.
- Confirm the Gateway actually ends the session (its recorder emits "session finished", or a final segment with `asciicast_final` of `true` on a newer Gateway, on `Stop()`). If the shipper drops that line, or a category-keyed segment arrives with `asciicast_final` missing or not a JSON boolean, the recording seals via the backstop after `SESSION_MAX_IDLE_SECONDS`; lower that value to seal sooner, or raise it if you hold sessions idle for very long.
- **Connected but no recording?** A connection that authenticated but never delivered a recording chunk or an API audit (e.g. its chunks were all dropped — see the big/chatty-session note below) is a hidden pending connection, not an "in progress" session. At the `SESSION_MAX_IDLE_SECONDS` backstop it becomes a visible `error` session. A connection that only makes API requests never becomes a session; its requests appear under kubectl activity. Watch for `event=normalize.drop reason=unparseable length=…` in the logs — a `length` at/near 49152 means the transport is splitting your chunks (journald `LineMax`). If a real recording does arrive late, the errored row automatically recovers.
- On restart, Gatorcast re-adopts provisional rows that have an on-disk `.cast` as in-progress (continuation chunks keep appending); a provisional row with no `.cast` older than `IDLE_TIMEOUT_SECONDS` is an abandoned start and is removed.

## Big or "chatty" sessions not recording (`btop`, `top`, `watch`, verbose output)

If ordinary sessions record fine but a session that ran a **full-screen TUI or produced a firehose of output** stays "in progress" with no recording, the culprit is almost always your **log transport**, not Gatorcast — most commonly **systemd-journald limits** when shipping via journald ([Ingestion §2.1](Ingestion-systemd-VM#21-journald--http-shipper-recommended-self-contained)):

- **`LineMax` (default 48 KB):** journald splits any log line longer than this, so a large asciicast chunk arrives as unparseable fragments and is dropped (`event=normalize.drop reason=unparseable`). The recording never assembles.
- **Rate limiting:** a rapidly repainting TUI can exceed journald's `RateLimitBurst`, so entries are dropped outright (`Suppressed N messages`), leaving gaps.

Quick fixes: raise `LineMax` (e.g. `LineMax=4M`) and relax rate limiting (`RateLimitBurst=0`) in `/etc/systemd/journald.conf`, then restart `systemd-journald` **and** your shipper. For recording TUIs routinely, prefer the **file-tail transport ([§2.4](Ingestion-systemd-VM#24-lxc--privilege-drop-fallback--redirect-stderr-to-a-file-tail-with-imfile))** — it has neither limit. Full detail and a diagnosis command are in [Ingestion §2.1](Ingestion-systemd-VM#21-journald--http-shipper-recommended-self-contained). (UDP syslog has the same truncation problem — always ship over TCP or HTTP.)

## Nothing showing up in the UI

1. **Check `INGEST_TOKEN`:** Send a test `curl` request (see [Ingestion §8](Ingestion-Manual-Test#8-quick-manual-test-curl)). A 401 response means the token does not match.
2. **Two-stage recording filter:** A line is a recording chunk only when `logger` is `gateway.audit` (preview Gateways) or `session_recording` (Gateway 2.0.0) AND the `asciicast` field is non-null, or, on a newer Gateway, when the line has no `logger`, `category` is `session_recording`, `version` is `"1"` and `asciicast` is a string. `gateway.audit` (preview) or `audit` (2.0.0) lines without an `asciicast` field and with the message `API request completed` or `API request failed` (or, from Gatorcast 0.9.0 on the newest Gateway builds, an `http.response` event, joined with its `http.request`) are stored as kubectl activity metadata, not recordings. They appear under the system's kubectl activity table and as kubectl commands in search (`type=kubectl`), or, for a web-app connection, in the Web activity table and as web connections in search (`type=web`). They never appear in the session list. Other `gateway.audit` messages are dropped by design, and so are category-keyed audit events other than the three `http.*` events and the PostgreSQL `pg.*` events (SSH events, unrecognised `pg.*` events, and the category-keyed `API request completed` and `API request failed` that only unreleased Gateway builds wrote). The `pg.*` events are stored in the database tables and are not recordings, kubectl activity or web activity.
3. **Check the shipper connection:** For syslog TCP, confirm the shipper's IP/port settings match the binding. For HTTP, check that the shipper sends a valid `Authorization: Bearer` header and a body of one JSON object per line (any content type other than `application/json` is read that way), or a JSON object/array with `Content-Type: application/json`.
4. **Session-start event:** The UI groups sessions by target system (`resource_address`). If the Gateway does not emit an `"Authenticated connection"` line for a session, the session will appear in an "unknown" bucket.
5. **kubectl or web activity missing for a cluster or app:** API audit lines carry no `resource_address`. The system is joined from the `"Authenticated connection"` line by `conn_id`, so that line must reach Gatorcast too. Requests whose connection start was never seen appear under the "unknown" system. (The newest Gateway builds' `http.response` lines name their own resource, so with Gatorcast 0.9.0 such a request is stored under its real system even without the start line.)
6. **A web app shows no requests:** a `WEB_APP` connection with no requests expires hidden (it is a browser pre-connect or a refused tunnel), and the Gateway writes no line for a downstream TLS handshake failure or a rejected token. Check that real requests reach the Gateway and that its request lines reach Gatorcast.
7. **A web app shows `TLS unknown`:** this is the normal state unless gwops adds its `gwops` object to the start line with Gatorcast delivery configured. Check the logs for `classify.gwops_rejected` (the object was malformed; the warning carries a reason code), and on gwops check `/status` `shipper.enrich_failed` and `shipper.enrichment`. See [Configured TLS](Web-Apps#configured-tls).
8. **Web requests under the Kubernetes badge, or kubectl rows that look like web traffic:** requests stored before the 0.5.0 upgrade stay `kubectl` until retention removes them. See [Upgrading to 0.5.0](Upgrading#upgrading-to-050-web-apps).
9. **Web app requests show as `kubectl command` with system `(unknown)`:** the connection's start line never reached Gatorcast, so the requests stayed provisional. Confirm in the `connections` row for that `conn_id`: `start_seen = 0` and `resource_type` is `NULL`. After an upgrade or restart of Gatorcast, the cause is that the browser's existing Gateway connections predate it. Their start lines went to the previous instance, or were lost on a Gatorcast older than 0.6.0 with Gateway 2.0.0. Restart gwops to drop those connections. New connections then send fresh start lines. The old rows stay provisional until retention removes them. If it keeps happening with no upgrade involved, the shipper is dropping `Authenticated connection` lines. See [Ingestion §1.4](Ingestion-Gateway-Logs#14-gwops-filtering-and-the-gwops-object), and on gwops check `/status` `shipper.dropped_lines.not_allowlisted`. See [How web traffic is grouped](Web-Apps#how-web-traffic-is-grouped).

## Every connection shows as failed after a Gateway upgrade

If, after a Gateway upgrade, SSH and Kubernetes connections all show as failed connections (`error`) and no recordings or kubectl requests arrive, the Gateway has probably started writing audit and session-recording lines in the **category-keyed** format (a `category` key instead of `logger`) and something between the Gateway and Gatorcast is dropping them. Only the `Authenticated connection` line still arrives, because it keeps its `logger` key. With no chunk or request to follow it, each connection expires to a failed-connection row after `SESSION_MAX_IDLE_SECONDS`.

1. **Check the Gatorcast version.** Gatorcast 0.6.0 and earlier read category-keyed lines as noise. Upgrade to 0.7.0 or later (see [Upgrading to 0.7.0](Upgrading#upgrading-to-070-category-keyed-lines)).
2. **Read the intake counts** (the `/ingest` response, or the `ingest.http` and `ingest.syslog` log lines):
   - `noise_by_category.audit` or `.session_recording` above `0` with `accepted` flat: lines are arriving but Gatorcast is older than 0.7.0, or they are not a kind it keeps (SSH audit events are expected noise; PostgreSQL `pg.*` lines are stored, and only an unrecognised `pg.*` event is noise).
   - `rejected` above `0` from a newer Gateway: most likely a schema `version` other than `"1"`. The reason (`unsupported_schema`) is logged at debug level only (`classify.drop`), so set `LOG_LEVEL=debug` and resend a sample.
   - `accepted_by_kind` holds `SessionStart` but never `RecordingChunk` or `ApiRequest`, and `noise_by_category` stays empty: the shipper is dropping the category-keyed lines before they reach Gatorcast. Only the start lines get through.
3. **Check the shipper's filter.** A gwops that keeps lines by their `logger` key drops every category-keyed recording and audit line as `not_allowlisted`; check `shipper.dropped_lines.not_allowlisted` in its `/status`. A current gwops handles this with `recording.wire_format` (`legacy`, the default, or `gateway`; see [Ingestion §1.4](Ingestion-Gateway-Logs#14-gwops-filtering-and-the-gwops-object)). PostgreSQL audit also needs `recording.ship_postgres: true`. A collector, Vector or rsyslog rule that selects lines by `logger` has the same problem.
4. **Check for a collector wrapper that carries its own `category` key.** Gatorcast unwraps a `{"log": "..."}` wrapper only when the outer object has neither a `logger` nor a `category` key. A wrapper with its own `category` is not unwrapped and is counted as `noise_by_category.other`. Make the collector forward the inner line, or drop its own `category` field.
5. **Check where the Gateway writes the lines.** A Gateway can be configured to write its audit or session logger to a file or stdout instead of stderr. A shipper that reads only one output misses the other.

PostgreSQL connections (`resource_type` `POSTGRESQL`) are different. Their `pg.*` lines are stored (counted `DbEvent` in `accepted_by_kind`), and a connection that delivers at least one is in state `db`. A connection that delivers none expires to a hidden `empty` connection and never appears as a failed connection. A `pg.*` line that matches but is malformed (bad `resource`, missing `postgresql` object, SQL over 65,536 characters) counts `rejected`; the reason is logged at debug level only (`classify.drop`). The stored sessions are shown in the UI; see [PostgreSQL](PostgreSQL). If a database session page says lines were dropped because they contradicted the connection (`conn_id` reused?), a client reused a `conn_id` and Gatorcast kept the first session's values; see [PostgreSQL](PostgreSQL#storage-and-secrecy).

## Requests from a newer Gateway are missing, or have no user agent

*Applies to the newest Gateway builds, which write `http.request` and `http.response` events. No Gateway release does yet, and Gatorcast 0.9.0, which reads them, is not released.*

1. **Check the Gatorcast version.** 0.8.0 and earlier read `http.*` events as noise: `noise_by_category.audit` rises, `ApiRequest` never appears, and no request is stored. Upgrade to 0.9.0 (see [Upgrading to 0.9.0](Upgrading#upgrading-to-090-http-audit-events-not-yet-released)). If you cannot, set gwops `recording.wire_format: legacy`, which sends one `API request completed` line per request.
2. **Check gwops.** With `recording.wire_format: gateway`, gwops sends the `http.*` events as written and needs Gatorcast 0.9.0. With `legacy` (the default) it sends one joined line per request and works with every version. See [Ingestion §1.4](Ingestion-Gateway-Logs#14-gwops-filtering-and-the-gwops-object).
3. **Read the counts.** A request counts as two accepted lines: `HttpRequestHead` and `ApiRequest`. `HttpRequestHead` with no matching `ApiRequest` means responses are not arriving (a long watch is normal; a request is never stored until its response arrives).
4. **Rows with no user agent, kubectl command or kubectl session.** The request headers arrive on `http.request` and are held in memory until the response. A row has none when the request was in flight during a Gatorcast restart, when the held entry was evicted or expired (16,384 requests, 16 MiB, 24 hours), or when the response arrived with no request line. Look for `assembler.http_counters` in the logs (`evicted`, `expired`, `oversize`, `unjoined`, `disconnect_unmatched`). A kubectl request with no session id is grouped by connection instead.
5. **A request shows as failed with status 101.** Expected for `kubectl exec` when the Gateway's handler fails after the upgrade. The request keeps its `101` status and is marked failed.

## Connection ids beginning with unsafe

Since 0.9.0, a client that sends an `X-Connection-Id` with a character outside letters, digits, `_`, `.` and `-`, or longer than 128 characters, is stored under a derived id: `unsafe-` followed by 32 hex characters (a hash of the raw value). The Gateway takes the id from the client as sent. Every line of that connection carries the same derived id, so its start line, requests, recordings and PostgreSQL lines land together and are stored, scanned and subject to detection as usual. You see the `unsafe-` id in the UI, in search results and in CSV column 1. The raw value is never stored or logged, so it cannot be recovered from Gatorcast. Find the client from its user and system, or ask who sets the header.

- Connections that send the same unusual value, an empty `X-Connection-Id` included, share one derived id and appear as one connection, as any reused connection id does.
- An HTTP method that is not a plain token is stored as `INVALID`. A request path without a leading `/` gets one and is filtered and masked as usual.
- A missing or non-string `conn_id`, method or path is still counted `rejected`. The Gateway never writes those.

Before 0.9.0 (every version, every Gateway), such a connection had every line rejected and nothing was stored or scanned. If you upgraded from an earlier version, `dropped_by_reason.rejected` may fall.

## Recordings missing after a Gateway upgrade

If SSH or Kubernetes recordings, or requests, stopped appearing after you upgraded a Gateway (or gwops) to 2.0.0:

1. **Check the Gatorcast version.** Anything older than 0.6.0 drops every 2.0.0 line and still returns success. Upgrade Gatorcast first (see [Upgrading to 0.6.0](Upgrading#upgrading-to-060-gateway-200)). Lines sent in the meantime were not kept. Resend them from the shipper's own buffer if it still holds them.
2. **Read the intake counts.** Look at `noise_by_logger` and `noise_by_category` in the `/ingest` response (the curl test in [Ingestion §8](Ingestion-Manual-Test#8-quick-manual-test-curl) shows it), or in the `ingest.http` log lines (`docker compose logs gatorcast | grep ingest.http`). For syslog, read the `ingest.syslog` lines.
   - `rejected` above `0`: the Gateway sent a recognised recording, audit or start line that Gatorcast could not parse (a missing `conn_id` or a bad sequence number, for example). Those recordings or requests are likely lost. The reason is logged only at debug level (`classify.drop`), so set `LOG_LEVEL=debug` and resend a sample to see it.
   - `accepted` is `0` and `noise` is high under `session_recording`, `audit` or `system`: Gatorcast sees the lines but they are not a kind it keeps. Confirm the lines carry the fields in [Supported Gateway versions](Ingestion-Overview#supported-gateway-versions).
   - High `noise` under `other` or `missing`: the Gateway is using a logger name Gatorcast does not know, which usually means another log-format change. The count tells you the lines are arriving. It does not name the logger.
   - `not_json` is high: the shipper is splitting or wrapping lines. See [Big or "chatty" sessions](Troubleshooting#big-or-chatty-sessions-not-recording-btop-top-watch-verbose-output).
3. **Check the shipper.** gwops reports what it dropped in its `/status` under `shipper.dropped_lines`. A current gwops sends category-keyed lines only with `recording.wire_format: gateway`; in `legacy` mode it rewrites them into logger-keyed lines. Make sure its allowlist covers the logger names your Gateway version emits and, for a newer Gateway, its category-keyed lines (see [Every connection shows as failed after a Gateway upgrade](Troubleshooting#every-connection-shows-as-failed-after-a-gateway-upgrade)).

## Syslog framing issues

Gatorcast supports both RFC 6587 octet-counting (`<length> <msg>`) and newline-delimited framing, auto-detected per message. If you see log lines arriving garbled:

- Ensure your shipper is configured for TCP (not UDP). UDP will truncate multi-KB asciicast lines.
- The Docker syslog driver uses octet-counting by default with TCP; no extra configuration is needed.
- rsyslog `omfwd` over TCP can be configured with `TCP_Framing="octet-counted"` in the output action.

## Where is my data?

All data lives in the `gatorcast-data` named Docker volume, mounted at `/data` inside the container:

- SQLite database: `/data/gatorcast.db` (sessions, connections, findings, and kubectl and web request metadata)
- Recording files: `/data/casts/<recording id>.cast`
- Search sidecars: `/data/casts/<recording id>.txt.enc`

The recording id is the connection id (`conn_id`, which the client supplies in its `X-Connection-Id` header and the Gateway passes through), except for every SSH channel after the first on a connection, which gets a derived id (see [Upgrading to 0.6.0](Upgrading#upgrading-to-060-gateway-200)).

Back up the whole volume, not just one file: the database and the `.cast` files belong together, and the database runs in WAL mode. Stop the container first (`docker compose stop`) for a consistent copy. Back up before every upgrade.

To inspect or back up:

```bash
# List volume location on the host. The prefix is your compose project name
# (normally the directory name); `docker volume ls` shows the exact name.
docker volume inspect gatorcast_gatorcast-data

# Open a shell to browse
docker run --rm -it -v gatorcast_gatorcast-data:/data alpine sh
```
