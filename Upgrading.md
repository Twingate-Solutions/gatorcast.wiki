Gatorcast uses a floating `latest` tag in docker-compose. To update:

```bash
docker compose pull
docker compose up -d
```

The `gatorcast-data` named volume (SQLite database + `.cast` files) persists across container replacements. Schema changes are applied automatically on start; there is no manual migration step.

To pin to a specific version, change the image tag in `docker-compose.yml`:

```yaml
image: ghcr.io/twingate-solutions/gatorcast:v0.7.0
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
2. Then move the Gateways. If you ship through gwops, the gwops filter must also be changed to keep category-keyed lines before a newer Gateway sits behind it (see below).

**gwops dependency.** gwops's filter keeps lines by their `logger` key. A category-keyed line has no `logger`, so an unchanged gwops drops every category-keyed recording and request audit and forwards only `Authenticated connection` lines. Gatorcast then shows every SSH and Kubernetes connection as a failed connection. This is a gwops change, not a Gatorcast one; details are in [Ingestion §1.4](Ingestion-Gateway-Logs#14-gwops-filtering-and-the-gwops-object). Shippers that forward the whole Gateway stream (the recipes in this wiki) need no change.

What to expect afterwards:

- **`/ingest` and `ingest.syslog` report `noise_by_category`.** The `/ingest` response, the `ingest.http` log line and the `ingest.syslog` log line gain a fourth map. It splits the category-keyed share of `noise` by `category` (`audit`, `session_recording`, `other`), is always present and is `{}` when empty. A script that reads the response by key is unaffected; one that compares the whole body must allow the new key. See [The `/ingest` response](Ingestion-Overview#the-ingest-response).
- **A category-keyed recording ends on `asciicast_final`.** A segment with `asciicast_final` of `true` seals the recording at once, as `session finished` does on logger-keyed lines. If the field is missing or not a JSON boolean, the recording seals on the idle backstop instead.
- **A schema `version` other than `"1"` is `rejected`.** A category-keyed recording or request line with any other `version` is dropped and counted as `rejected`.
- **PostgreSQL connections expire hidden (0.7.0).** A connection whose `resource_type` is `POSTGRESQL` that delivers no chunk or request within `SESSION_MAX_IDLE_SECONDS` becomes a hidden `empty` connection, like `WEB_APP`, instead of a visible failed-connection row. Failed-connection rows already created for PostgreSQL connections are not changed by the upgrade. PostgreSQL `pg.*` audit lines were dropped as noise in 0.7.0; later builds store them (see below).
- **Collector unwrap is narrower.** A `{"log": "..."}` wrapper is unwrapped only when the outer object has neither a `logger` nor a `category` key. A wrapper with its own `category` is not unwrapped and is counted as `noise_by_category.other`.
- **The Gateway's `REDACTED` header values change nothing.** Newer Gateways write `REDACTED` for the values of `Authorization`, `Proxy-Authorization`, `Cookie` and `Set-Cookie`. Gatorcast never read or stored those headers.

If every connection shows as failed after a Gateway upgrade, see [Every connection shows as failed after a Gateway upgrade](Troubleshooting#every-connection-shows-as-failed-after-a-gateway-upgrade).

## After 0.7.0: PostgreSQL audit storage (unreleased)

Gatorcast builds after 0.7.0 ingest the ten category-keyed `pg.*` audit events (`pg.connect`, `pg.disconnect`, `pg.cancel`, `pg.query`, `pg.parse`, `pg.bind`, `pg.execute`, `pg.function_call`, `pg.result`, `pg.ready`) instead of dropping them. There is no UI, search kind or CSV for them yet.

- **Two new tables, `db_sessions` and `db_statements`, are created automatically on first start.** There is no manual step.
- **Database text is stored raw.** SQL, bind parameters, function arguments, statement and portal names, role and database are stored unmasked in the plaintext SQLite database and never logged. See [Security Model](Security-Model).
- **A `POSTGRESQL` connection with `pg.*` lines is in connection state `db`.** One with none still expires hidden (`empty`).
- **`pg.*` lines count as `DbEvent` in `accepted_by_kind`.** A malformed one (bad resource, missing `postgresql` object, SQL over 65,536 characters) counts `rejected`. An unknown `pg.*` event is still `noise_by_category.audit`.
- **Retention purges the new rows** on the same `RETENTION_DAYS` cutoff, by the time Gatorcast stored them. See [Retention](Retention).
- **Shipper filters.** A shipper that selects lines by `logger`, or a gwops filter limited to the two kept audit shapes, does not forward these lines, so nothing is stored for them. See [Ingestion §1.4](Ingestion-Gateway-Logs#14-gwops-filtering-and-the-gwops-object).
