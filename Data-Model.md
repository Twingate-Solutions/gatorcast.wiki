SQLite holds metadata only. Recording payloads live on the volume and are never stored in the database. The connection runs in WAL mode with `synchronous=NORMAL` and `foreign_keys=ON`. All SQL is raw and parameterized (`aiosqlite`, no ORM).

## On the volume (`DATA_DIR`, default `/data`)

| Path | Contents |
| --- | --- |
| `gatorcast.db` (plus `-wal` and `-shm`) | The SQLite database |
| `casts/<conn_id>.cast` | The recording. Plaintext while in progress, encrypted at seal when encryption is on. |
| `casts/<conn_id>.txt.enc` | The ANSI-stripped plaintext sidecar and offset index for content search, written at seal |

Files are written atomically (temp file, then replace), as raw bytes so a Windows host never rewrites newlines.

## Tables

| Table | Key | Holds |
| --- | --- | --- |
| `sessions` | `conn_id` | One row per recording, visible in the UI: `username` (envelope identity), `resource_address` (the system), `shell_user`, `started_at`, `ended_at`, `duration_seconds`, `width`, `height`, `chunk_count`, `size_bytes`, `cast_path`, `status` (`provisional`, `complete`, `error`), `finding_count` and `max_severity` (denormalized from `findings`), `request_id` (k8s exec/attach only), `resource_type` (copied from the connection when the session is created), `sealed_terminal` (seal mode, see [Sealed sessions and late chunks](Architecture#sealed-sessions-and-late-chunks)), `created_at`, `updated_at` |
| `findings` | `id` | Recording findings: `conn_id`, `rule_id`, `category`, `severity`, `label`, `offset_seconds`, `created_at`. No matched text. Deleted explicitly with the session; there is no foreign key. |
| `connections` | `conn_id` | Hidden per-connection state: `user_id`, `username` (from the start line when it names one, otherwise filled once from the first recording, `http.*`, API or `pg.*` line that carries a user, and never replaced), `resource_address`, `started_at`, `state` (`pending`, `recording`, `api`, `db`, `error`, `empty`), `has_api`, `created_at`, `last_seen_at`, `resource_type` (`KUBERNETES`, `SSH`, `WEB_APP`, and so on, normalized; first write wins). For `WEB_APP` connections, the `gwops` snapshot, written once: `gwops_match` (`exact`, `none` or `ambiguous`), `gwops_gateway_id`, `gwops_app`, `gwops_managed`, `downstream_tls` (`tls13` or `none`), `downstream_port`, `upstream_tls` (`verify_full`, `verify_ca`, `insecure` or `none`) and `upstream_port`. NULL means no object, a rejected one, `none` or `ambiguous`: TLS unknown. For `POSTGRESQL` connections, `db_dropped_lines` counts the `pg.*` lines dropped because they contradicted the connection (default 0). |
| `api_requests` | `request_id` | Allowlisted request metadata for kubectl and web requests, deduplicated by `request_id`: `conn_id`, `resource_address` (joined from the connection), `user_key` (user id, else username), `user_id`, `username`, `requested_at`, `method`, `url` (sanitized: the Kubernetes form for kubectl rows, the web form for web rows), `status_code`, `outcome` (`completed` or `failed`; an `http.disconnect` can change a stored row to `failed` later, keeping its status), `kubectl_command` and `kubectl_session` (NULL on web rows), `user_agent` (with `kubectl_command` and `kubectl_session`, filled in afterwards when a request's `http.request` line arrives after its response; never overwritten), `created_at`, `api_kind` (`kubectl` or `web`; defaults to `kubectl`), and, for web rows, the connection's `downstream_tls` and `upstream_tls` copied at insert so filters need no join |
| `api_findings` | `id` | API rule findings: `request_id` (foreign key, `ON DELETE CASCADE`), `rule_id`, `category` (`kube-api`), `severity`, `label`, `created_at` |
| `db_sessions` | `conn_id` | One row per PostgreSQL connection that delivered a `pg.*` line, plaintext. See [Database sessions and statements](Data-Model#database-sessions-and-statements) |
| `db_statements` | `id` | One row per executed unit or prepared statement, with SQL and parameters raw and plaintext. See below |

Indexes cover the lookups the UI and retention use (31 in total, 20 of them on the earlier tables): `sessions` on `resource_address`, `started_at`, `status`, `request_id`, and the recording start expression (`idx_sessions_at`); `findings` on `conn_id`, `category` and `severity`; `connections` on `(state, last_seen_at)` and `created_at`; `api_requests` on the request kind with time, user and system (all five lead with `api_kind`, or a system address then `api_kind`), plus `conn_id`, `kubectl_session` and the command key; `api_findings` on `request_id` and `severity`; and the eleven database indexes described below. The indexes that serve search are:

| Index | On | Serves |
| --- | --- | --- |
| `idx_api_req_cmd` | the command key expression, `requested_at`, `request_id` | Grouping requests into a command: start-row probes, aggregates and the expanded request list |
| `idx_api_req_kind_time` | `api_kind`, `requested_at`, `request_id` | Newest-first scans and dashboard counts, per kind |
| `idx_api_req_kind_user_time` | `api_kind`, `username`, `requested_at`, `request_id` | The `username` arm of the `user` filter, in time order |
| `idx_api_req_kind_userid_time` | `api_kind`, `user_id`, `requested_at`, `request_id` | The `user_id` arm of the `user` filter, in time order |
| `idx_api_req_sys_kind_time` | `resource_address`, `api_kind`, `requested_at`, `request_id` | The systems list, and scans that name a `system` |
| `idx_api_req_sys_kind_user_time` | `resource_address`, `api_kind`, `user_key`, `requested_at`, `request_id` | Activity and visit reads |
| `idx_sessions_at` | the recording start expression, `conn_id` | Newest-first keyset paging over `sessions` |

The two expression indexes reproduce the SQL fragments in `db.py` exactly (`CMD_KEY_SQL`, `SESSION_AT_SQL`), which the query engine imports, so SQLite can match them. The command key is `s:<Kubectl-Session>` when the header is non-empty, else `c:<conn_id>`. The recording start is `strftime('%Y-%m-%dT%H:%M:%fZ', COALESCE(started_at, created_at))`. The five `api_kind`-led indexes replace the earlier time, user-time, user-id-time, system-time and system-user-time indexes on `api_requests`; the old ones are dropped on every boot (`RETIRED_INDEXES`, `DROP INDEX IF EXISTS`), which is idempotent, and they add nothing to the count (20 before the database tables, 31 with them). Kind leads each index because a browser issues many requests per page, so web rows outnumber kubectl rows and an unprefixed scan would spend its budget walking the other kind's rows. `idx_api_req_session` is probably redundant now; it is kept. `idx_api_req_conn` is used by the web conversion, the cluster backfill and retention.

Timestamps use three stored formats. `created_at`, `updated_at` and `last_seen_at` are SQLite UTC (`YYYY-MM-DD HH:MM:SS`). `sessions.started_at` is the Gateway's start timestamp or the asciicast header time, in ISO 8601. `api_requests.requested_at` is always `YYYY-MM-DDTHH:MM:SS.mmmZ`, and every bound compared against it is normalized to that format first. Search compares recordings and commands in one format by rendering the recording start through `SESSION_AT_SQL` into the `requested_at` shape.

A SQL function, `gc_is_discovery(method, url)`, is registered on every connection opened through `db.connect()`. It calls `pipeline.activity.is_discovery`, so SQL filters and the Python grouping share one discovery test. It is used in queries only, never in the schema, so the database stays readable by any SQLite client.

## Database sessions and statements

These tables hold PostgreSQL audit data (see [PostgreSQL](PostgreSQL)). **They are plaintext and never encrypted**, and SQL text, parameters, names, database and role are stored raw.

`db_sessions` (key `conn_id`, client-supplied):

| Column | Holds |
| --- | --- |
| `session_kind` | `session` (a connection) or `cancel` (a `pg.cancel` request, stored on its own connection and joined to its target at view time) |
| `user_id`, `username`, `user_key` | Identity from the line's `user` (user id, else username, in `user_key`). The database role is never identity |
| `resource_id`, `resource_address` | The resource id (cancel join key and a pinned value) and the system address |
| `db_role`, `database` | Display only: `postgresql.user` and `postgresql.database` |
| `process_id` | The backend process id (the target on a cancel row) |
| `started_at`, `connect_at`, `connect_error`, `disconnect_at`, `disconnect_error`, `cancel_error`, `last_activity_at` | Times in `YYYY-MM-DDTHH:MM:SS.mmmZ`, and the fixed-vocabulary error reasons |
| `orphan_result_count`, `server_error_code` | Results that matched no statement, and a session-level SQLSTATE |
| `created_at`, `updated_at` | Server insert and update times. `created_at` is the retention clock |

Session columns are first write wins, so redelivery and line order do not matter. The status (Open, Ended, and so on) is computed when a page is served and never stored.

`db_statements` (key `id`, autoincrement):

| Column | Holds |
| --- | --- |
| `conn_id`, `line_key` | The session, and a unique redelivery key (a hash of the line's identifying fields) |
| `unit` | `simple`, `prepare`, `execute` or `function` |
| `requested_at`, `completed_at` | Times in the `requested_at` format |
| `sql`, `truncated` | The SQL as received (simple and prepare rows), and the Gateway's cut flag |
| `statement_name`, `portal_name`, `prepare_id` | Names as received, and for an execute the prepare row that holds its SQL |
| `params`, `params_from`, `params_truncated`, `params_recorded` | The parameter or argument JSON array as received (stored once per bind; a later execute of the same bind points at the first through `params_from`), the cut flag, and whether the values were recorded |
| `max_rows`, `function_oid` | As numbers |
| `outcome`, `result_count`, `commands`, `row_count`, `error_code` | The result matched by order: `pending`, `ok`, `error`, `empty`, `suspended`, `skipped` or `no_result`, command tags, rows, SQLSTATE |
| `created_at` | Server insert time (retention clock) |

Indexes: on `db_sessions`, `started_at` with `conn_id`, the system with `started_at`, the username and the user id each with `started_at`, `(resource_id, process_id)` for cancel joins, and `created_at` for retention (six). On `db_statements`, `(conn_id, id)`, `(conn_id, unit, statement_name, id)` for the prepare lookup, `(created_at, id)` for retention, and `(conn_id, unit, outcome)` for the per-session counts (four). On `connections`, a partial index on `resource_address` where `db_dropped_lines > 0`, created after the column guard (one). `db_statements.line_key` is `UNIQUE`, so a redelivered line is dropped by `INSERT OR IGNORE`. Statement counts are capped at 100,000 per session and read `N+`.

## Schema evolution

The schema is created with `CREATE TABLE IF NOT EXISTS` on every boot. Columns added after a table's first release (on `sessions`: `finding_count`, `max_severity`, `request_id`, `sealed_terminal`, `resource_type`; on `connections`: `resource_type`, the eight `gwops`/TLS columns and `db_dropped_lines`; on `api_requests`: `api_kind`, `downstream_tls`, `upstream_tls`) are added with a guarded `ALTER`, from one per-table column list. The `sessions` indexes are created afterward, and only for columns that exist (`idx_sessions_at` needs `started_at`). The search indexes are plain `CREATE INDEX IF NOT EXISTS` and need no data migration, so `PRAGMA user_version` stays at 1; the first boot after an upgrade builds them in one pass per table. `api_kind` is `NOT NULL DEFAULT 'kubectl'`, so every row stored before 0.5.0 becomes a kubectl row without a data migration, and web traffic stored by an older release stays kubectl (see the [upgrade note](Upgrading#upgrading-to-050-web-apps)). Gatorcast 0.9.0 (not yet released) changes no table, column or index. The `http.request` headers it waits for are held in memory only (see [Architecture](Architecture#data-flow)), never in SQLite. `PRAGMA user_version` gates one-time data migrations. Version 1 moves start-only `sessions` rows (no chunks, no `.cast` path, no size, status `provisional` or `error`) into `connections` as `error`, in one transaction. It skips any row whose `.cast` or `.txt.enc` is on disk, so a crash between a file write and its metadata update never orphans a recording.
