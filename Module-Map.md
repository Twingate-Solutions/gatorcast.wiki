All code is under `src/gatorcast/`.

| Module | Role |
| --- | --- |
| `main.py` | FastAPI app, lifespan (startup and shutdown order), queue consumer, scheduler wiring, `/healthz` |
| `config.py` | `pydantic-settings` `Settings` (all environment variables and their defaults) |
| `logging.py` | structlog setup (JSON to stdout) |
| `db.py` | SQLite connection (WAL), schema, column additions, `user_version` migrations, the shared SQL fragments (`CMD_KEY_SQL`, `SESSION_AT_SQL`, `FAILED_SQL`) and the `gc_is_discovery` SQL function |
| `models.py` | Pydantic models: `Session` and the events `RecordingChunk`, `SessionStart`, `SessionEnd`, `ApiRequest` |
| `crypto.py` | `Cryptor`: AES-256-GCM with HKDF-derived keys (cast and sidecar contexts) |
| `ingest/http.py` | `POST /ingest` (bearer auth, JSON or line-delimited bodies) |
| `ingest/syslog_tcp.py` | Syslog TCP listener: octet-counted and newline framing, connection and frame limits |
| `ingest/normalize.py` | Raw line to JSON object: syslog header strip, collector unwrap (only when the object has neither `logger` nor `category`) |
| `ingest/counts.py` | Front-door classification and intake counts: accepted by kind, dropped by reason, `noise_by_logger` and `noise_by_category` (fixed key sets) |
| `pipeline/classify.py` | Line to event for both line formats (logger-keyed and category-keyed, decided per line); `conn_id` validation; allowlisted headers; both stored-URL forms; `resource_type` normalization; validation of the `gwops` object |
| `pipeline/urlnorm.py` | Shared URL normalization used by `classify` and `detect`; replaces lone surrogates |
| `pipeline/webmask.py` | Web URL storage form (unmasked path, masked query), the `mask_value` function, and the provisional form for requests that beat their start line |
| `pipeline/assembler.py` | Per-`conn_id` buffers, connection lifecycle, reassembly, sealing, idle sweep, startup sweep |
| `pipeline/extract.py` | ANSI-stripped plaintext and character-to-time offset index |
| `pipeline/detect.py` | Built-in cast rules and kubectl API rules (`ApiRule.resource_types` scopes the API rules to `KUBERNETES`) |
| `pipeline/activity.py` | Pure grouping: discovery, activity sessions, commands, and (with discovery off) web visits |
| `pipeline/backfill.py` | Startup pass that builds sidecars and findings for older sessions |
| `pipeline/retention.py` | Age and size purge, including API rows and connections |
| `store/sessions.py` | `sessions` repository (including the persisted seal mode), systems index query, retention queries |
| `store/casts.py` | `.cast` and `.txt.enc` read, write, reopen, delete; encryption at the file layer |
| `store/search.py` | `findings` store, dashboard stats. `SearchStore.search` and `SearchFilters` are deprecated and unused by the routes. |
| `store/timeline.py` | The unified search engine: `UnifiedQuery`, `Cursor`, the sessions source and the API-command source (kubectl and web instances), `run_timeline`, keyset paging |
| `store/activity.py` | `connections` (including the `gwops` snapshot), `api_requests`, `api_findings` |
| `web/routes.py` | Dashboard, search, CSV export, systems, sessions, kubectl activity, web visits, cast stream |
| `web/params.py` | Strict search parameter parsing (canonical and legacy names), cursor encoding, `search_url` |
| `web/kinds.py` | Event-kind registry, type groups, filter and sort applicability (`resolve_kinds`) |
| `web/auth.py` | HTTP Basic auth dependency for the UI routes |
| `web/templates/`, `web/static/` | Jinja2 templates (shared `_macros.html` and `_rows.html` for search and dashboard rows, `_search_error.html` for HTMX `400`s, `web_activity.html` for the visit view); vendored asciinema player, HTMX, Alpine.js and CSS |

`scripts/seed_demo.py` is a throwaway helper that posts synthetic recordings and web-app traffic for UI and detection testing. It is not part of the app.
