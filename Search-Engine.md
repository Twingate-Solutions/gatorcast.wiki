`/search`, the CSV export and the dashboard's recent-activity feed all run through one engine. It answers "what happened, across every kind of event" with a single keyset-paged timeline. For the user-facing parameters, see the [Search](Search); for rules and content-search internals, see [Search and Detection](Search-and-Detection).

## Layering

| Module | Role |
| --- | --- |
| `store/timeline.py` | The engine. Holds `UnifiedQuery` (validated parameters), `Cursor`, the kind, source and sort constants, `session_kind(row)`, the two sources, `build_sources`, `run_timeline` and `TimelinePage`. It reads no request. |
| `web/params.py` | `parse_unified_query(request)` returns a `ParsedSearch` (the `UnifiedQuery`, its resolved kinds and exclusions, the decoded cursor and the page size). It also holds the legacy-name aliases, `encode_cursor` / `decode_cursor`, and `search_url(**params)`, the only way the UI builds a `/search` link. |
| `web/kinds.py` | The event-kind registry: `EventKind`, `KINDS` (`ssh`, `exec`, `failed`, `kubectl`, `web`, `db`), the eight `TYPE_GROUPS` (`any`, `recordings`, `ssh`, `exec`, `failed`, `kubectl`, `web`, `db`), `TYPE_LABELS`, and `resolve_kinds(query)`. |

The dependency runs one way: `web/params.py` and `web/kinds.py` import from `store/timeline.py`. The store never imports `gatorcast.web`, and a test enforces it. The route calls `resolve_kinds`, then passes the kinds and exclusions into `run_timeline`.

## Kinds

A kind is data: a key, a label, a badge class, the source that serves it, the row template macro, and the filters and sorts it can evaluate. Adding an event family means one new kind, one new source and one row macro; the merge, the URL scheme and the cursor format do not change.

A `sessions` row's kind is derived when it is queried, never stored, and the SQL predicate (`FAILED_SQL` in `db.py`) and `session_kind()` use the same definition, evaluated in this order:

| Kind | Predicate |
| --- | --- |
| `failed` | `status = 'error'` and `chunk_count` is zero or NULL and `cast_path` is NULL (the pending-backstop row for a connection that delivered neither chunks nor audits) |
| `exec` | `request_id` is set, and not `failed` |
| `ssh` | `request_id` is NULL, and not `failed` |

`kubectl` and `web` come from the API-commands source, not from `sessions`. `db` comes from its own source over `db_sessions` (rows with `session_kind = 'session'`; cancel rows are not search rows).

`resolve_kinds` turns a `UnifiedQuery` into the kinds to query plus an exclusion map. A kind that cannot evaluate an active filter (or the chosen sort) is excluded, and the page shows a notice naming the filter. If every selected kind is excluded the result is empty and the response is still `200`.

## Sources and merge

Each source implements `page(query, kinds, after, limit)` and returns up to `limit + 1` items in its own order, whether it is exhausted, and a frontier when its work budget ran out.

- **Sessions source** serves `ssh`, `exec` and `failed`. Without content search it is one indexed query. With `q` it reads the page's candidates in batches of 100, reads and matches their sidecars off the event loop, and stops at `SEARCH_REGEX_MAX_CANDIDATES` sidecars per page.
- **API commands source** serves `kubectl` and `web`. It is one class instantiated twice, once per `api_kind` (`api_commands` for kubectl with discovery logic on, `web_conns` for web with discovery off), and every query it runs is restricted to its own `api_kind`. A kubectl command is the set of `api_requests` rows that share a resource address, a user key and the command key, and its id is the `request_id` of its earliest row (its *start row*). A web row is the same grouping keyed by `c:<conn_id>`, because web rows never carry a `Kubectl-Session`, so it is one row per connection. Two modes find start rows. *Scan mode* walks `api_requests` newest first by keyset, examining at most 20,000 rows per page, and keeps the rows that are their command's start row and pass the command-level filters. *Flagged mode* starts from `api_findings` (small, since only rule hits are stored), so cost scales with the number of flagged commands rather than traffic, capped at 5,000 commands. `sort=risk` without a finding filter runs flagged commands first, then scan mode for unflagged ones; the cursor records the phase. A command or web connection belongs to the window that contains its first request, so it is never split across a page or a window edge. The web instance skips flagged mode (no rule can attach a finding to a web request), so a findings filter returns no web rows and the page says so. Its primary request is the first `POST`, `PUT`, `PATCH` or `DELETE`, else the first request. The `scheme` and `upstream` filters test the connection's copied TLS modes on its start row. Web text search is a case-insensitive substring over the stored URL, folding ASCII case only. `cmd` focus runs against both instances, so it finds whichever kind holds the request.

`run_timeline` merges the sources:

1. Call each selected source for one page.
2. Set a bound per source that is not exhausted: the merge key of its last returned item, or its frontier if its budget ran out.
3. Merge by sort key, descending, and emit only items at or above every bound. Take the first `page_size`.
4. Set each source's next position. If everything it returned was emitted and it is exhausted, the position is `done`. If everything was emitted but its budget ran out, the position is its frontier, so the scanned stretch is not scanned again. Otherwise the position is its last emitted item, or unchanged when none of its items were reached.
5. Hydrate the page: findings for the page's recordings in one query, and for each command its aggregates, findings, linked recordings and first 200 requests. Aggregates cover all of a command's rows, so the count, end time and severity are right even when only 200 requests are listed.

No item is emitted while another source could still produce one that sorts before it, and none is skipped or repeated across pages. When a source hits its budget the page can be short or empty, and the next link reads **Continue scanning ›**. Ties break by a fixed source rank (`sessions` 0, `api_commands` 1, `web_conns` 2, `db_sessions` 3), then by id.

## Cursor

The cursor is base64url JSON, at most 2,048 characters, and carries a version, the sort, the sorted kinds queried, and one position per source (or `done`). It must match the request's sort and kinds, or the request is a `400`. It is unsigned on purpose: it selects which rows an already authenticated user sees next, and every value in it reaches SQL only as a bound parameter. Decoding rejects unknown fields, malformed timestamps, ids that fail the same patterns as ingest, out-of-range ranks and durations, and a position for a source the search does not use.

## Budgets

All are module constants except the sidecar count, which is a setting.

| Limit | Value | Bounds |
| --- | --- | --- |
| Page size | 50 default (`SEARCH_PAGE_SIZE`), 200 maximum | Items per page |
| `_API_SCAN_BUDGET` | 20,000 | API request rows examined per page in scan mode, per source (kubectl and web each get the budget) |
| `SEARCH_REGEX_MAX_CANDIDATES` | 2,000 | Sidecars read per page of a content search, and per CSV export |
| `_FLAGGED_CMD_CAP` | 5,000 | Flagged commands considered per query, and per dashboard figure |
| `_CMD_MAX_REQUESTS` | 200 | Requests listed per expanded command |
| `_DB_SCAN_BUDGET` | 2,000 | Database sessions examined per page of a `text` search |
| `_DB_TEXT_ROW_BUDGET` | 20,000 | Statement rows read per page of a `text` search over database sessions |
| `_DB_TEXT_PROBE`, `_DB_TEXT_PREFIX` | 1,000 statements, 4,096 characters | Statements per session, and characters per field, that `text` compares |
| Dashboard feed | 15 | Items in the recent-activity feed |
| CSV export | 10,000 | Rows per export |

The index choice for each hot query is steered in SQL, and `tests/test_query_plans.py` pins it by asserting the index names that appear in `EXPLAIN QUERY PLAN`, not the plan text, so a different SQLite version cannot break the test over wording.

## Dashboard and systems list

`SearchStore.dashboard_stats` windows session figures on the recording start (the same expression search uses) and counts flagged kubectl commands, not requests: `api_flagged_commands`, `api_commands_by_severity` and `api_flagged_truncated`. `api_requests_total` counts kubectl requests only and `web_requests_total` counts web requests, each windowed on `requested_at`; the flagged-command figures cover kubectl only, because web has no findings. Both totals count requests while their linked lists show commands and connections, so they are the figures that are not the length of their lists. Over the 5,000-command cap the flagged figures are lower bounds.

`SessionRepository.list_systems` returns a `SystemSummary` per `resource_address` with `session_count`, `ssh_count`, `exec_count`, `kubectl_request_count`, `web_request_count`, `last_session_at` and `last_api_at` (both in the `requested_at` format), the TLS modes of the system's newest web request, and the findings summary. `last_seen` is the newer of the two timestamps and drives the sort. The SSH badge needs `ssh_count > 0`, the Kubernetes badge needs `exec_count > 0` or kubectl requests, and the Web badge needs web requests, so a start-only `error` row earns none and a web-only system never gets the Kubernetes badge.

## Database sessions source

`DbSessionSource` serves the `db` kind. Without `text` it is one keyset query over `db_sessions` in `(started_at, conn_id)` order, using the `idx_db_sessions_*` indexes. Its position is `("T", started_at, conn_id)`; there is no flagged mode, because no database session has findings, so `sort=risk` degrades to `newest` and a 0.7.0 cursor that does not name `db` returns `400`. With `text` it probes the first statements of each candidate session for a case-insensitive substring of the first characters of `sql` and `params`, inside the budgets above, and returns a frontier when a budget runs out so **Continue scanning ›** resumes without repeating or skipping. The page's rows are hydrated with statement counts and a raw first-executed-SQL preview, which the route cuts to about 120 characters and escapes. See [PostgreSQL](PostgreSQL#search).
