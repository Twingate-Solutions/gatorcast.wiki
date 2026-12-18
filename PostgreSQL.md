Gatorcast 0.8.0 stores the Twingate Gateway's PostgreSQL audit lines as **database sessions** and their **statements**, and shows them next to recordings, kubectl activity and web activity.

> **The SQL is secret-grade and stored raw.** SQL text, bind parameters, function arguments and statement and portal names are stored exactly as the Gateway sends them, in the plaintext SQLite database, and shown to every authenticated UI user. They can hold role passwords, application secrets and personal data. `ENCRYPTION_ENABLED` does not cover them. Protect the `/data` volume and set `RETENTION_DAYS`. See [Storage and secrecy](PostgreSQL#storage-and-secrecy).

## What is captured

The Gateway proxies PostgreSQL connections for a resource of type `POSTGRESQL` and writes one audit line per protocol event. Gatorcast keeps ten of them:

| Event | What it records |
| --- | --- |
| `pg.connect` | The client connected (or failed to log in, with a fixed-vocabulary reason). |
| `pg.disconnect` | The client disconnected, or the relay failed. |
| `pg.cancel` | A cancel request aimed at a backend process. It arrives on its own connection. |
| `pg.query` | A simple-protocol query. |
| `pg.parse` | A prepared statement was defined (extended protocol). |
| `pg.bind` | Parameters were bound to a prepared statement and a portal. |
| `pg.execute` | A portal was executed. |
| `pg.function_call` | A function call. |
| `pg.result` | The result of a statement: command tag, row count or error. |
| `pg.ready` | The server is ready for the next query. Closes a request cycle. |

Gatorcast stores, for each session: the user (`user.username`, and the user id), the system (`resource.address`), the database and the database role (display only, never identity), the backend process id, and the connect, disconnect and last-activity times. For each statement it stores the SQL, the statement and portal names, the parameters and the outcome (command tags, row count, SQLSTATE). It never stores `user.groups` or `device.id`.

## Line requirements

A line is a PostgreSQL audit line when all of these hold:

- It is **category-keyed**: no `logger` key, `category` is `audit`, `version` is `"1"`, and there is no `asciicast`.
- `event` is one of the ten above.
- `conn_id` is a string. It is client-supplied. One that is not a safe token (letters, digits, `_`, `.`, `-`, at most 128 characters) is stored under a derived `unsafe-` id instead of being rejected.
- `resource` has `type` `POSTGRESQL`, an `id` and a non-empty `address`.
- `postgresql` is an object with a `process_id` (a uint32). A failed `pg.connect` has no `postgresql` object.
- SQL, names, parameters and arguments are within the Gateway's caps (65,536 characters each; 65,536 characters of parameter values combined).

A line that matches the format but breaks one of these is counted `rejected`; the reason is logged at debug level only (`classify.drop`). An unknown `pg.*` event and every logger-keyed `pg_*` line is noise. The connection's `Authenticated connection` start line is still logger-keyed and types the connection `POSTGRESQL`. It takes the type from `resource_type`, or, on the newest Gateway builds (Gatorcast 0.9.0, not yet released), from a nested `resource` object. That start line names no user on those builds, so from 0.9.0 the connection's user is taken from the first line that carries one, including a `pg.*` line.

The `pg.*` events come from Gateway builds from #725 onward. No Gateway release contains them yet, so the line shapes Gatorcast reads come from the Gateway's source, not from a live capture.

**The shipper must forward the lines.** A shipper or gwops filter that keeps lines by `logger`, or only the recording and request audit shapes, drops them, and Gatorcast stores nothing. With gwops, PostgreSQL audit needs `recording.wire_format: gateway` and `recording.ship_postgres: true` (both seed-only; the receiver URL must be `https://`). `legacy` mode never sends it. See [Ingestion §1.4](Ingestion-Gateway-Logs#14-gwops-filtering-and-the-gwops-object).

**HTTP audit from the same Gateway needs Gatorcast 0.9.0.** In `gateway` mode gwops sends each request as `http.request` and `http.response` events. Gatorcast 0.8.0 stores the PostgreSQL lines but drops those as noise, so Kubernetes and web-app requests from the same Gateway are not stored. 0.9.0, not yet released, reads both (see [Upgrading to 0.9.0](Upgrading#upgrading-to-090-http-audit-events-not-yet-released)). A `POSTGRESQL` connection that delivers no `pg.*` line, chunk or request within `SESSION_MAX_IDLE_SECONDS` expires hidden (`empty`) and never shows as a failed connection.

## Storage and secrecy

Rows live in two tables, `db_sessions` and `db_statements` (see [Data Model](Data-Model#database-sessions-and-statements)). A connection that delivers a `pg.*` line moves to the connection state `db` and is not expired.

- **Stored raw.** SQL keeps its literals, comments and line breaks. Parameters and arguments are stored as the JSON array the line carried, `NULL` kept, binary values as the unmarked base64 the Gateway sends. A statement or parameter list the Gateway cut is flagged as cut.
- **Plaintext, by design.** This is an accepted risk. Encryption at rest covers `.cast` files and search sidecars only ([Encryption at Rest](Encryption-at-Rest)). Treat the data volume and any SQLite backup as secret-grade.
- **Never logged, never in machine output.** The values do not reach application logs at any level, the `/ingest` response, a count key, a URL, a search cursor or the CSV. The `aiosqlite` logger is held at INFO or above, so `LOG_LEVEL=debug` cannot print bound parameters.
- **Where they are shown.** Only on the authenticated database session page, the statement page, and as a one-line SQL preview (see below). The search `text` filter also matches them.
- **Parameters are stored once per bind.** Later executes of the same bound portal point at the first execute's parameters.
- **Results are matched to statements by order.** The Gateway's result lines carry no statement reference. Gatorcast pairs each result with the oldest statement waiting for one, per the protocol. A lost result line can misattribute later outcomes in the same session. The session page says so.
- **Correlation state is in memory.** A restart loses a bind that was not yet executed; its `execute` row then reads "parameters not recorded".
- **`conn_id` is client-supplied.** The first `resource.id`, `process_id`, user id and session kind seen for a `conn_id` are pinned. A later `pg.*` line that contradicts one of them, or that arrives on a connection typed other than `POSTGRESQL`, is dropped and counted in `connections.db_dropped_lines`. The session page and the system page show "N PostgreSQL lines dropped … (conn_id reused?)". A reused `conn_id` can hide later lines; the count makes that visible. The log warning carries the `conn_id` and a field name only.
- **Statement counts are capped.** A session counts at most 100,000 statements; a capped count reads `N+`. Statement counts include executed units (simple queries, executes, function calls), not `prepare` rows.

## UI pages

All pages need the UI login. Every stored value is autoescaped, bidi-isolated and forced left-to-right. Control, format, bidi, invisible and non-ASCII space characters are shown as a visible `<U+XXXX>` marker (for example `<U+202E>`), so a value cannot disguise itself. A NULL parameter shows as a fixed `NULL` label, apart from the text `NULL`. No stored SQL, parameter or name is placed in an attribute or a link.

| Route | What it shows |
| --- | --- |
| `/systems` | A system with database sessions gets a **PostgreSQL** badge and an `N db ›` link to `/search?type=db&system=…`. The column that held "Requests" is headed "Activity". A system with only database activity is listed; its recency is its newest database session's last activity. |
| `/systems/{slug}` | A **Database activity** table of per-user activities (7-day window, same pattern as web activity): start, end, duration, sessions, statements, errors, login failures, up to three databases, and an **Activity ›** link. The kubectl table is shown only when the system has kubectl activity, or has neither web nor database activity. A notice shows the dropped-lines count for the system. |
| `/systems/{slug}/db` | One database activity: one user's database sessions on one system between `from` and `to` (parameters `user`, `from`, `to`, validated like `/web`). Lists up to 500 sessions with status, database, role, statements, errors, duration and a one-line SQL preview, and the cancel requests in the window that match no session. |
| `/db-sessions/{conn_id}` | One session: user, system, database, role, process id, started, connected, disconnected, last activity, status, duration, statement and error counts, login failure reason, orphan results. Cancel requests aimed at the session (with an "other user" or "requester unknown" marker). The statements table (the first 1,000 by id). `404` for an unknown id or a cancel row. |
| `/db-sessions/{conn_id}/statements/{id}` | One statement in full: SQL, every parameter, names, flags, outcome, and for an `execute` the prepared statement's SQL. `404` when the id does not exist or belongs to another connection. |

**Session status** is computed when the page is served and is never stored:

| Status | When |
| --- | --- |
| Login failed | `pg.connect` carried an error. |
| Ended | A disconnect was recorded. |
| Ended (relay error) | A disconnect was recorded with `relay_failed`. |
| Open | No disconnect, and the last activity is within `SESSION_MAX_IDLE_SECONDS` of now. |
| No disconnect recorded | No disconnect, and the last activity is older. The Gateway died, the line was lost, or the shipper dropped it. |

**Display bounds.** On the session page the SQL is cut at 2,048 characters, and at most 16 parameters of 256 characters each are shown. Anything cut is marked "shortened for display" and links to the statement page, which shows the full value. Counting is on stored characters, before markers are applied. An `execute` whose `prepare` row was purged by retention reads "statement text no longer stored (retention)".

**SQL previews.** Search rows, the dashboard feed and the activity view show the first executed statement's SQL as a one-line preview of about 120 characters, whitespace runs collapsed, with a marker when cut. A preview never contains a parameter value.

## Search

`type=db` ("Database sessions") lists one row per database session, failed logins included. Cancel rows are not listed. `type=any` (the default) includes the kind. See [Search](Search#database-sessions-in-search) for the filter table. In short, only `system`, `user`, the time window and `text` apply; `status`, durations, `regex`, `scheme`, `upstream` and `cmd` exclude the kind with a notice, and finding filters match no database row because no rule evaluates them.

`text` matches the stored SQL and the parameter text, case-insensitively (ASCII folding). It is bounded: the first 1,000 statements of each session and the first 4,096 characters of each field, 20,000 statement rows and 2,000 sessions per page. The page shows a notice saying so. Text beyond those bounds is not searched.

## CSV

Rows of kind `db` fill the existing columns (`kind` is `db`, `resource_type` is `POSTGRESQL`, `request_count` is the statement count, `status` is `ended`, `ended_relay_error`, `open`, `no_disconnect` or `login_failed`, `ended_at` is the recorded disconnect) and four columns added for every kind, empty on the others: `db_database`, `db_role`, `db_connect_error` and `db_error_count`. The export has 26 columns. **No SQL, parameter, argument or statement or portal name is ever written to the CSV.** Capped counts read `N+`. Every cell passes the formula guard.

## Retention

The age-based purge deletes `db_statements`, then `db_sessions`, then the connections, on the `RETENTION_DAYS` cutoff and by the time Gatorcast stored each row, not the Gateway's timestamp. A connection is kept while any database row refers to it. The purge does not run `VACUUM`, so deleted text can stay in SQLite free pages until they are reused. When `RETENTION_DAYS` is `0` and database rows exist, Gatorcast logs `retention.db_rows_kept_forever` at startup. See [Retention](Retention).

## Limitations

- No detection rules read database sessions. Finding filters, severity and `has_findings=true` match nothing.
- Results are matched to statements by order (above). A lost result line can misattribute later outcomes.
- Text search is bounded and does not see past the first 4,096 characters of a field or the first 1,000 statements of a session. A value that contains `"`, `\` or a control character matches only in its JSON-escaped form in the parameter text.
- Correlation state is lost at restart (above).
- A pipelined extended-protocol batch with an error can mark the next cycle's `execute` as skipped, and its real result then counts as an orphan result.
- Two genuinely identical statements on one connection within the same millisecond are stored as one row.
- A session that never delivers its disconnect line shows "No disconnect recorded", not an end time.
- The line shapes come from the Gateway's source; no live PostgreSQL rig has been run against Gatorcast.
- Anyone who can reach the ingest channel can forge `pg.*` lines for any `conn_id`, user and system, including SQL written to mislead a reader. The first-write-wins columns and the pinned values stop a forged line from rewriting an existing session, but not from creating one.
