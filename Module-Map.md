All code is under `src/gatorcast/`.

| Module | Role |
| --- | --- |
| `main.py` | FastAPI app, lifespan (startup and shutdown order), queue consumer, scheduler wiring, `/healthz`; runs uvicorn with the access log off |
| `config.py` | `pydantic-settings` `Settings` (all environment variables and their defaults) |
| `logging.py` | structlog setup (JSON to stdout); holds the `aiosqlite` logger at INFO or above |
| `db.py` | SQLite connection (WAL), schema, column additions, `user_version` migrations, the shared SQL fragments (`CMD_KEY_SQL`, `SESSION_AT_SQL`, `FAILED_SQL`) and the `gc_is_discovery` SQL function |
| `models.py` | Pydantic models: `Session` and the events `RecordingChunk`, `SessionStart`, `SessionEnd`, `ApiRequest`, `DbEvent` (secret-grade fields excluded from `repr`), `HttpRequestHead` (header values excluded from `repr`) and `HttpDisconnect` |
| `crypto.py` | `Cryptor`: AES-256-GCM with HKDF-derived keys (cast and sidecar contexts) |
| `ingest/http.py` | `POST /ingest` (bearer auth, JSON or line-delimited bodies) |
| `ingest/syslog_tcp.py` | Syslog TCP listener: octet-counted and newline framing, connection and frame limits |
| `ingest/normalize.py` | Raw line to JSON object: syslog header strip, collector unwrap (only when the object has neither `logger` nor `category`) |
| `ingest/counts.py` | Front-door classification and intake counts: accepted by kind, dropped by reason, `noise_by_logger` and `noise_by_category` (fixed key sets) |
| `pipeline/classify.py` | Line to event for both line formats (logger-keyed and category-keyed, decided per line); `conn_id` validation; allowlisted headers; both stored-URL forms; `resource_type` normalization; validation of the `gwops` object; strict validation of the ten `pg.*` events into `DbEvent`; the three `http.*` events into `ApiRequest` (response), `HttpRequestHead` and `HttpDisconnect`, including the percent-encoded URL and the line's own `resource` |
| `pipeline/urlnorm.py` | Shared URL normalization used by `classify` and `detect`; replaces lone surrogates |
| `pipeline/webmask.py` | Web URL storage form (unmasked path, masked query), the `mask_value` function, and the provisional form for requests that beat their start line |
| `pipeline/assembler.py` | Per-`conn_id` buffers, connection lifecycle, reassembly, sealing, idle sweep, startup sweep; `_on_db` (database sessions, the connection type and pinned-value checks, statement correlation); the `http.*` join (`_on_http_request`, `_on_http_disconnect`, the request storage choice by the line's own resource, the connection user fill, the `assembler.http_counters` log line) |
| `pipeline/httpjoin.py` | Pure, bounded in-memory buffer of held `http.request` headers, keyed by `http.id` (16,384 entries, 16 MiB, 24 hours; module constants), with eviction and expiry counters. No I/O |
| `pipeline/dbstate.py` | Pure, bounded in-memory PostgreSQL correlation state: statement and portal maps and the queue that matches results to statements by order |
| `pipeline/extract.py` | ANSI-stripped plaintext and character-to-time offset index |
| `pipeline/detect.py` | Built-in cast rules and kubectl API rules (`ApiRule.resource_types` scopes the API rules to `KUBERNETES`) |
| `pipeline/activity.py` | Pure grouping: discovery, activity sessions, commands, (with discovery off) web visits, and database activity |
| `pipeline/backfill.py` | Startup pass that builds sidecars and findings for older sessions |
| `pipeline/retention.py` | Age and size purge, including API rows, database rows and connections; the `retention.db_rows_kept_forever` startup warning |
| `store/sessions.py` | `sessions` repository (including the persisted seal mode), systems index query, retention queries |
| `store/casts.py` | `.cast` and `.txt.enc` read, write, reopen, delete; encryption at the file layer |
| `store/search.py` | `findings` store, dashboard stats. `SearchStore.search` and `SearchFilters` are deprecated and unused by the routes. |
| `store/timeline.py` | The unified search engine: `UnifiedQuery`, `Cursor`, the sessions source and the API-command source (kubectl and web instances), the database-session source, `run_timeline`, keyset paging |
| `store/activity.py` | `connections` (including the `gwops` snapshot and `db_dropped_lines`, and the once-only user fill), `api_requests` (including header fill after the fact and marking a request failed), `api_findings` |
| `store/database.py` | `DbStore`: `db_sessions` and `db_statements` (first-write-wins sessions, `line_key` dedup, result updates, keyset reads, cancel joins, the retention purge) |
| `web/routes.py` | Dashboard, search, CSV export, systems, sessions, kubectl activity, web visits, database activity, database session and statement pages, cast stream; the display-text escaping for stored database text |
| `web/params.py` | Strict search parameter parsing (canonical and legacy names), cursor encoding, `search_url` |
| `web/kinds.py` | Event-kind registry, type groups, filter and sort applicability (`resolve_kinds`) |
| `web/auth.py` | HTTP Basic auth dependency for the UI routes |
| `web/templates/`, `web/static/` | Jinja2 templates (shared `_macros.html` and `_rows.html` for search and dashboard rows, `_search_error.html` for HTMX `400`s, `web_activity.html` for the visit view, `db_activity.html`, `db_session.html` and `db_statement.html` for database pages); vendored asciinema player, HTMX, Alpine.js and CSS |

`scripts/seed_demo.py` is a throwaway helper that posts synthetic recordings, web-app traffic and PostgreSQL sessions for UI and detection testing. It is not part of the app.
