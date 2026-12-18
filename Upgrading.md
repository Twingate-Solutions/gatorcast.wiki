Gatorcast uses a floating `latest` tag in docker-compose. To update:

```bash
docker compose pull
docker compose up -d
```

The `gatorcast-data` named volume (SQLite database + `.cast` files) persists across container replacements. Schema changes are applied automatically on start; there is no manual migration step.

To pin to a specific version, change the image tag in `docker-compose.yml`:

```yaml
image: ghcr.io/twingate-solutions/gatorcast:v0.8.0
```

## Upgrading to the kubectl activity release

**Back up the `/data` volume before upgrading** (see [Where is my data?](Troubleshooting#where-is-my-data)). On first start the service runs a one-time database migration (`PRAGMA user_version` 0 to 1). Once applied, it never runs again. There is no down-migration: to roll back, restore your backup.

The migration removes historical *start-only* session rows from the sessions list. These are rows that never received a recording chunk: `provisional` or `error` status, zero chunks, no `.cast` path, and zero bytes. Before this release, every `Authenticated connection` line created a visible session, so API-only kubectl connections and SSH transport failures showed up as empty `provisional` or `error` sessions. Those rows are moved into the hidden `connections` table. Old SSH transport-failure rows cannot be told apart from API-only rows, so they are moved too. **This is expected.** Session counts on the dashboard and systems list can drop after the upgrade.

A row is **kept** if a `<conn_id>.cast` file or `<conn_id>.txt.enc` sidecar exists for it on disk, even when its metadata looks empty. Such a row stays in the sessions list, is re-adopted at startup, and is purged by retention as normal.

The migration only covers sessions. Past API requests were not stored before this release, so kubectl activity starts from the upgrade.

## Upgrading to 0.4.0 (unified search)

There is no manual step and no `PRAGMA user_version` change. On first start the service:

- builds four new indexes (three on `api_requests`, one on `sessions`). On a large `api_requests` table the first boot takes longer while they build.
- adds a `sessions.sealed_terminal` column. Sessions sealed before the upgrade have no value there and are treated as terminally sealed, so a late chunk never overwrites them.

Back up the `/data` volume first, as for any upgrade. Old `/search` links keep working; see [Old `/search` links](Search) for the exceptions.

## Upgrading to 0.5.0 (web apps)

There is no manual step and no `PRAGMA user_version` change. On first start the service adds the new columns in place and replaces five `api_requests` indexes with ones that lead with the request kind, so the first boot takes longer on a large `api_requests` table while they build. Back up the `/data` volume first, as for any upgrade.

What to expect afterwards:

- **Existing `api_requests` rows stay `kubectl`.** That includes any web traffic Gatorcast stored before the upgrade. Those rows keep their old URLs (the Kubernetes query allowlist, the `proxy` cut) and any `kube-api` findings, and they show as kubectl activity until retention removes them. New web traffic is stored as web.
- **No TLS badges until gwops sends the `gwops` object.** Web connections read `TLS unknown` until a gwops that adds the object, with Gatorcast delivery configured, authenticates them. Earlier connections stay unknown.
- **The CSV has 22 columns.** The first 15 are unchanged; a script that reads the export by position keeps working, and one that reads by header sees seven new columns on the right.
- **The systems list columns changed.** "API requests" and "Last API request" are now **Requests** and **Last request**.
- **Use TLS between gwops and Gatorcast** before you start shipping web traffic. See [Securing the gwops hop](Web-Apps#securing-the-gwops-hop).

## Upgrading to 0.6.0 (Gateway 2.0.0)

There is no manual step and no new setting. Two columns are added to `sessions` automatically on first start (see below). Back up the `/data` volume first, as for any upgrade.

**Order matters.** Upgrade Gatorcast to 0.6.0 **before** you move any Gateway, or gwops, to `twingate/gateway:2.0.0` (gwops commit `b33cf59` is the one that moves gwops to 2.0.0):

1. Pull and start Gatorcast 0.6.0 (`docker compose pull && docker compose up -d`).
2. Check that it accepts lines. Send the test in [Ingestion §8](Ingestion-Manual-Test#8-quick-manual-test-curl) and confirm the response is `200` with `accepted` above `0`.
3. Then upgrade gwops and the Gateways. Gateways still on a preview build keep working.

Gatorcast 0.5.0 and earlier drop every 2.0.0 line and still return success, and gwops treats any `2xx` as delivered. Lines shipped to an old Gatorcast are lost, and nothing reports an error.

What to expect afterwards:

- **`/ingest` returns `200` with a JSON body, not `204`.** Update any shipper health check, script or monitor that requires exactly `204` to accept any `2xx`. See [The `/ingest` response](Ingestion-Overview#the-ingest-response).
- **Both logger-name sets are accepted.** See [Supported Gateway versions](Ingestion-Overview#supported-gateway-versions).
- **Each SSH shell channel is its own recording.** Two shell channels on one SSH connection are stored as two recordings instead of one overwriting the other. The Gateway identifies a channel by a UUID string (`ssh.channel.id`). The first channel to record on a connection, and every Kubernetes and pre-2.0.0 SSH recording, keeps the Gateway connection id as the recording id (the `/sessions/<id>` URL and the `<id>.cast` file name). Each later channel gets a stable recording id derived from the connection id and the channel id. The session page shows **Connection id** (the real Gateway connection id), **SSH channel** (the Gateway's channel id string), and **Recording id** when it differs from the connection id.
- **CSV users:** column 1 `conn_id` holds the recording id. For every SSH channel after the first on a connection, that is the derived id, not the Gateway connection id.
- **Redeliveries and conflicts.** A repeated chunk with identical content is ignored as a redelivery, also after a restart and also after the idle backstop has sealed the recording. A redelivery of a sealed recording leaves it sealed: the file is not rewritten, so with encryption on it is not left as plaintext. A repeated sequence number with different content keeps the first chunk and logs `assembler.seq_conflict` (recording id, sequence number and lengths only, never content). A conflicting final chunk does not seal the recording, and never seals another channel's recording.
- **Two new `sessions` columns, `parent_conn_id` and `stream`, are added automatically on first start.** There is no manual step. Existing rows keep both empty.

## Upgrading to 0.7.0 (category-keyed lines)

There is no manual step, no schema change and no new setting. Back up the `/data` volume first, as for any upgrade.

Newer Gateway builds write their audit and session-recording lines with a `category` key instead of `logger` (see [Line formats](Ingestion-Overview#line-formats-logger-keyed-and-category-keyed)). 0.7.0 accepts both formats, decided per line. A line with a `logger` key is handled exactly as in 0.6.0, so preview and 2.0.0 Gateways keep working without any change.

**Order.** Gatorcast 0.7.0 still accepts every line 0.6.0 accepted, so upgrade it first:

1. Pull and start Gatorcast 0.7.0 (`docker compose pull && docker compose up -d`).
2. Then move the Gateways. If you ship through gwops, it must send category-keyed lines before a newer Gateway sits behind it: a gwops with the seed-only `recording.wire_format` setting does (see below). Older gwops builds filter by `logger` and drop them.

**gwops dependency.** An older gwops filter keeps lines by their `logger` key. A category-keyed line has no `logger`, so such a gwops drops every category-keyed recording and request audit and forwards only `Authenticated connection` lines. Gatorcast then shows every SSH and Kubernetes connection as a failed connection. This is a gwops matter, not a Gatorcast one. A current gwops decides it with `recording.wire_format`: `legacy` (the default) rewrites category-keyed lines into logger-keyed ones, and `gateway` sends them as written. Details are in [Ingestion §1.4](Ingestion-Gateway-Logs#14-gwops-filtering-and-the-gwops-object). Shippers that forward the whole Gateway stream (the recipes in this wiki) need no change.

What to expect afterwards:

- **`/ingest` and `ingest.syslog` report `noise_by_category`.** The `/ingest` response, the `ingest.http` log line and the `ingest.syslog` log line gain a fourth map. It splits the category-keyed share of `noise` by `category` (`audit`, `session_recording`, `other`), is always present and is `{}` when empty. A script that reads the response by key is unaffected; one that compares the whole body must allow the new key. See [The `/ingest` response](Ingestion-Overview#the-ingest-response).
- **A category-keyed recording ends on `asciicast_final`.** A segment with `asciicast_final` of `true` seals the recording at once, as `session finished` does on logger-keyed lines. If the field is missing or not a JSON boolean, the recording seals on the idle backstop instead.
- **A schema `version` other than `"1"` is `rejected`.** A category-keyed recording or request line with any other `version` is dropped and counted as `rejected`.
- **PostgreSQL connections expire hidden (0.7.0).** A connection whose `resource_type` is `POSTGRESQL` that delivers no chunk or request within `SESSION_MAX_IDLE_SECONDS` becomes a hidden `empty` connection, like `WEB_APP`, instead of a visible failed-connection row. Failed-connection rows already created for PostgreSQL connections are not changed by the upgrade. PostgreSQL `pg.*` audit lines were dropped as noise in 0.7.0; later builds store them (see below).
- **Collector unwrap is narrower.** A `{"log": "..."}` wrapper is unwrapped only when the outer object has neither a `logger` nor a `category` key. A wrapper with its own `category` is not unwrapped and is counted as `noise_by_category.other`.
- **The Gateway's `REDACTED` header values change nothing.** Newer Gateways write `REDACTED` for the values of `Authorization`, `Proxy-Authorization`, `Cookie` and `Set-Cookie`. Gatorcast never read or stored those headers.

If every connection shows as failed after a Gateway upgrade, see [Every connection shows as failed after a Gateway upgrade](Troubleshooting#every-connection-shows-as-failed-after-a-gateway-upgrade).
## Upgrading to 0.8.0 (PostgreSQL audit support)

There is no manual step and no new setting. **Back up the `/data` volume first**, as for any upgrade. On first start the schema migrates automatically: the `db_sessions` and `db_statements` tables, the `connections.db_dropped_lines` column and the new indexes (31 in total) are created. There is no down-migration: to roll back, restore your backup.

Gatorcast 0.8.0 ingests the ten category-keyed `pg.*` audit events (`pg.connect`, `pg.disconnect`, `pg.cancel`, `pg.query`, `pg.parse`, `pg.bind`, `pg.execute`, `pg.function_call`, `pg.result`, `pg.ready`) and shows them as database sessions. See [PostgreSQL](PostgreSQL). Those events come from Gateway builds from #725 onward, which no release contains yet, so a 0.8.0 upgrade changes nothing visible until such a Gateway sends them.

What to expect afterwards:

- **Database text is stored raw and shown in the UI.** SQL, bind parameters, function arguments, statement and portal names, role and database are stored unmasked in the plaintext SQLite database and shown to every authenticated UI user. They can contain passwords and personal data. Encryption at rest does not cover them. Before you send PostgreSQL audit lines to Gatorcast, check who can reach the UI and the `/data` volume, and set `RETENTION_DAYS`. See [Security Model](Security-Model).
- **A shipper must forward the lines.** A shipper or gwops filter that selects lines by `logger`, or only the recording and request audit shapes, does not forward `pg.*` lines, so nothing is stored for them. gwops forwards them only with `recording.wire_format: gateway` and `recording.ship_postgres: true` (see [Ingestion §1.4](Ingestion-Gateway-Logs#14-gwops-filtering-and-the-gwops-object)). In that setup the same Gateway's HTTP audit arrives as `http.*` events, which 0.8.0 does not read: upgrade to 0.9.0, or use `legacy` mode for HTTP audit. Shippers that forward the whole Gateway stream need no change.
- **A new search kind, pages and badges.** `type=db` ("Database sessions") is part of `type=any`; systems with database sessions show a **PostgreSQL** badge and an `N db ›` link; the dashboard has a **Database sessions** tile. See [UI Tour](UI-Tour), [Search](Search#database-sessions-in-search) and [Dashboard and Systems](Dashboard-and-Systems).
- **The CSV has 26 columns.** The first 22 are unchanged. A script that reads the export by position keeps working; one that reads by header sees four new columns on the right (`db_database`, `db_role`, `db_connect_error`, `db_error_count`), empty for every kind but `db`. No SQL or parameter is ever written to the CSV.
- **A 0.7.0 search cursor returns `400`.** A `cursor` from a `type=any` search made before the upgrade does not know the `db` kind. Re-run the search.
- **The systems list column "Requests" is now "Activity".** It holds one link per kind present (kubectl, web, database).
- **The HTTP access log is off.** The uvicorn access log carries the request line, which includes search terms, so Gatorcast no longer writes it. If you relied on it, use the reverse proxy's log. Gatorcast's own structured logs are unchanged.
- **`aiosqlite` is held at INFO or above,** even with `LOG_LEVEL=debug`, so debug logging cannot print bound SQL parameters.
- **`pg.*` lines count as `DbEvent` in `accepted_by_kind`.** A malformed one (bad resource, missing `postgresql` object, SQL over 65,536 characters) counts `rejected`. An unknown `pg.*` event is still `noise_by_category.audit`. A `POSTGRESQL` connection that delivers no `pg.*` line still expires hidden (`empty`).
- **Retention purges the new rows** on the same `RETENTION_DAYS` cutoff, by the time Gatorcast stored them, and logs `retention.db_rows_kept_forever` at startup when `RETENTION_DAYS` is `0` and database rows exist. See [Retention](Retention).

## Upgrading to 0.9.0 (HTTP audit events, not yet released)

> **Not yet released.** 0.9.0 is built and tested, and held until it is checked against the next Gateway release. No Gateway release writes the `http.*` lines yet, and their shapes come from the Gateway's source, not from captured output. Until the release exists, this section describes what it will do.

There is no manual step, no schema change and no new setting. **Back up the `/data` volume first**, as for any upgrade. There is no down-migration: to roll back, restore your backup.

Gatorcast 0.9.0 reads the newest Gateway builds' `http.request`, `http.response` and `http.disconnect` events and the nested `resource` object on `Authenticated connection`. See [HTTP audit events](Ingestion-Gateway-Logs#http-audit-events-newest-gateway-builds). Gateway 2.0.0 and 2.1.0 are unaffected.

**Which gwops setting needs which Gatorcast.** Upgrade Gatorcast first.

| gwops `recording.wire_format` | Gatorcast needed |
| --- | --- |
| `legacy` (default) | Any version. gwops joins each request's `http.*` events into one logger-keyed line, so nothing changes. |
| `gateway`, with a Gateway that writes `http.*` events | 0.9.0 |
| `gateway` with `recording.ship_postgres: true` | 0.8.0 stores the PostgreSQL lines only. PostgreSQL **and** HTTP audit from the same Gateway need 0.9.0. |

What to expect afterwards:

- **One request counts as two accepted lines.** The `/ingest` counts gain `HttpRequestHead` and `HttpDisconnect` in `accepted_by_kind`; an `http.response` counts as `ApiRequest`. A dashboard or alert that assumes one accepted line per request needs updating. See [The `/ingest` response](Ingestion-Overview#the-ingest-response).
- **A new log line, `assembler.http_counters`,** appears with the idle sweep when any count is non-zero: `evicted`, `expired`, `oversize`, `unjoined`, `disconnect_unmatched`. Counts only.
- **Request headers wait in memory for the response.** Up to 16,384 requests, 16 MiB and 24 hours; the oldest goes first. A request in flight across a Gatorcast restart is stored without its user agent and kubectl command and session.
- **A request that fails after an upgrade is marked failed.** `kubectl exec` whose Gateway handler fails after the `101` response is stored as failed and keeps its `101` status.
- **A connection takes its user from the first line that names one.** The newest Gateways' `Authenticated connection` line names no user, so searching by user id used to miss that user's recordings. This also helps gwops `legacy` mode.
- **Security fix on these Gateways.** A request or recording is filed by the resource its own line names, so reusing a `conn_id` can no longer make Kubernetes requests skip detection. Older Gateways' request lines name no resource, so this does not apply to them. See [Security Model](Security-Model).
- **Removed: category-keyed `API request completed` and `API request failed`.** Only unreleased Gateway builds wrote them. They are now `noise_by_category.audit`. The logger-keyed lines of those names are unchanged.
- **Unusual connection ids, methods and paths are stored, on every Gateway version.** A client `X-Connection-Id` with characters outside letters, digits, `_`, `.` and `-`, or longer than 128, used to have every line of its connection counted `rejected` and nothing stored or scanned. From 0.9.0 the connection is stored under a derived id, `unsafe-` plus 32 hex characters (a hash of the raw value), shared by all its lines. The raw value is never stored or logged. Expect `unsafe-` ids in the UI and in CSV column 1, and expect `dropped_by_reason.rejected` to fall: this also changes 2.0.0 and 2.1.0 deployments, where those lines were rejected before. An unusual HTTP method is stored as `INVALID`, and a path without a leading `/` gets one. A missing or non-string `conn_id`, method or path is still `rejected`. Connections that send the same unusual value (an empty one included) share one derived id. See [Troubleshooting](Troubleshooting#connection-ids-beginning-with-unsafe).
