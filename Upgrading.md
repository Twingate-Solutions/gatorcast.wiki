Gatorcast uses a floating `latest` tag in docker-compose. To update:

```bash
docker compose pull
docker compose up -d
```

The `gatorcast-data` named volume (SQLite database + `.cast` files) persists across container replacements. Schema changes are applied automatically on start; there is no manual migration step.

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

To pin to a specific version, change the image tag in `docker-compose.yml`:

```yaml
image: ghcr.io/twingate-solutions/gatorcast:v0.6.0
```
