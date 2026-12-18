`/search` is one query over every event kind. Six kinds exist, derived when queried and never stored:

| Kind | `type` value | What it is |
| --- | --- | --- |
| SSH session | `ssh` | A `sessions` row with no `request_id` that is not a failed connection |
| kubectl exec | `exec` | A `sessions` row with a `request_id` (an exec/attach recording) |
| Failed connection | `failed` | A `sessions` row with status `error`, no chunks and no `.cast`: a connection that delivered neither chunks nor API audits before the backstop |
| kubectl command | `kubectl` | A group of API requests sharing a cluster, a user and a command key (`Kubectl-Session`, else the connection) |
| Web connection | `web` | The web requests of one `WEB_APP` connection (`conn_id`), placed by its first request |
| Database session | `db` | One PostgreSQL connection (`conn_id`) with its statements, placed by its first line. Failed logins are listed; cancel requests are not |

`type=recordings` ("All sessions") selects the first three, which is every `sessions` row. `type=any` (the default, also for a link that carries only legacy parameters) selects all six. The form labels `type=web` "Web requests" and `type=db` "Database sessions".

Every filter is an optional query parameter. A blank value is ignored. Filters combine with AND, and a repeated parameter is a `400` (except `rule_ids`). Canonical names:

| Parameter | Recordings and failed connections | kubectl commands |
| --- | --- | --- |
| `type` | Chooses the kinds (above). | |
| `system` | Exact `resource_address`; `_unknown` is the no-system bucket. | Same. |
| `user` | `username` equals the value, or the connection's `user_id` does. (The connection's user is the one on its start line. The newest Gateway builds' start line names none, so from 0.9.0, not yet released, it is the first user the connection's recording, request or `pg.*` lines name; before that, a user id search misses those recordings.) | `username` or `user_id` equals the value. |
| `window` | `7`, `30`, `90` or `all`: days back from now. Do not combine with `from` or `to`. | Same. |
| `from`, `to` | Inclusive ISO 8601 bounds on the recording start (`started_at`, else first-seen time). A naive time is UTC. `from` later than `to` is a `400`. | Inclusive bounds on the command's **first** request. A command that starts inside the window shows all its requests, even those after `to`. |
| `status` | `complete`, `provisional` or `error`. | **Excludes the kind** (web connections too). |
| `min_duration`, `max_duration` | Duration in seconds, inclusive; finite number at least 0. | **Excludes the kind** (web connections too). |
| `severity` | At-or-above: at least one finding at that severity or higher. | The command has a finding at or above it. |
| `max_severity` | Exact: the highest severity equals the value. The dashboard's chips use it. | The command's highest finding severity equals the value. |
| `category` | A finding in that category. The form offers `dangerous-command` and `secret-exposure`. | A finding in that category (`kube-api` is the only one). |
| `rule_ids` | Repeatable (at most 50). A finding from any selected rule. The form lists the dangerous-command rules only. | A finding from any selected `kube-*` rule. |
| `has_findings` | `true` for `finding_count > 0`, `false` for none (failed connections have none, so they match `false`). | `true` for any API finding, `false` for none. |
| `q`, `mode` | `mode=text` (default): case-insensitive substring over the sidecar. `mode=regex`: `re.search` over the sidecar. See [How content search works](Search#how-content-search-works-no-full-text-index). | `mode=text`: case-insensitive substring over any request's URL path (query string excluded) or `Kubectl-Command`. `mode=regex` **excludes the kind** (web connections too). |
| `sort` | `newest` (default), `duration` (longest first, unknown last), `risk` (highest `max_severity`, then newest). | `newest`, `risk`. `sort=duration` **excludes the kind** (web connections too). |
| `discovery` | Ignored. | `0` (default) hides discovery-only commands and discovery requests; `1` shows them. Ignored for web connections. |
| `cmd` | **Excludes the kind.** | Focus on the one command or web connection this request id belongs to. |
| `scheme`, `upstream` | **Excludes the kind** (web connections only). | **Excludes the kind** (web connections only). |
| `page_size`, `cursor` | Page size 1 to 200 (default `SEARCH_PAGE_SIZE`, 50) and the paging cursor. | Same. |

A kind that cannot evaluate an active filter is **excluded**, not shown unfiltered, and the page names the filter ("kubectl commands not searched: the Status filter applies to recordings only."). A kind that can evaluate a filter and finds no match just returns no rows, with no notice. If every selected kind is excluded the page is empty and still `200`. `status=error` therefore never lists kubectl commands.

For recordings, `category`, `severity` and `rule_ids` each test for a matching finding separately, so one session can satisfy them with different findings. For kubectl commands, every finding filter must hold on one finding.

**Legacy names** are still accepted and never emitted: `username` (`user`), `resource_address` (`system`), `started_after` (`from`), `started_before` (`to`), `keyword` (`q` with `mode=text`), `regex`, and `page`. Combining a legacy name with its canonical name, or `keyword` or `regex` with `q`, is a `400`. `keyword` together with `regex` keeps the old AND behavior. **Old links can show more results, never fewer**, with three exceptions: a value that used to be silently ignored (an unknown `sort`, a non-numeric duration, an uncompilable `regex`) now returns `400`; `page=N` lands on the first page; and a hand-typed `started_after` or `started_before` with a fractional second can differ at that one boundary second.

**Validation.** Every failure is a `400` whose detail names the parameter only (for example `'sort' is not a valid value`), and the submitted value is never echoed or logged. Unknown parameters are ignored. For an HTMX request the `400` is rendered into the results area.

**Per-user view and focus.** `/search?user=<name>` lists that user's SSH, exec, kubectl and web activity on every system. `/search?cmd=<request_id>` resolves any request of a kubectl command or a web connection to the whole command or connection, shows it expanded, and ignores every other filter except `discovery`. An unknown id shows "Command or web connection not found. It may have been removed by retention." and the clear link returns to the unfiltered search.

**Web connections** are described in [Web connections in search](Search#web-connections-in-search) below.

**Database sessions** are described in [Database sessions in search](Search#database-sessions-in-search) below.

**Result rows.** Recording rows show the status, duration, shell user, risk and finding badges with jump links, and **Replay**. A failed connection shows **Details ›** (its session page) instead. A kubectl row shows the command label, the primary request, the request count (with the hidden discovery count), the risk badge with finding labels, and any linked recordings. It expands to a request table of its first 200 requests, with a link to the activity view. Under `type=any` a kubectl exec recording appears both as its own row and as the **Replay** link inside its command row.

**Paging.** Paging is keyset-based and forward-only. Each source (recordings; kubectl commands) keeps its own position, and `run_timeline` merges them (see [Search Engine](Search-Engine)). There is no result total and no page number, because a total would need every command grouped. The page shows **Next ›** with an opaque `cursor`, and **First page**. The cursor must match the request's sort and kinds, or the request is a `400`. The page swaps only the results region (HTMX) and pushes the new URL, so every page is shareable. A content hit returns the session and its findings, not the match position.

**Budgets.** Each page does bounded work:

| Limit | Value | When it is hit |
| --- | --- | --- |
| kubectl and web rows examined | 20,000 per page, per kind | A selective filter (text, `has_findings=false`, `scheme`, `upstream`) on a busy cluster or web app. The page says "Scanned 20,000 kubectl requests without filling the page.", or "web requests", or both. |
| Recording sidecars read | `SEARCH_REGEX_MAX_CANDIDATES` (2,000) per page | A content search that matches rarely. The page says "Scanned 2,000 recordings without filling the page." |
| Flagged commands considered | 5,000 per query | The page says "More than 5,000 flagged kubectl commands match. Narrow by system, user, or time." Commands beyond the cap are not listed. |
| Requests listed per command or web connection | 200 | The expanded row says it is showing the first 200; counts and severity still cover every request. |
| Database sessions examined by a text search | 2,000 per page, and 20,000 statement rows | A `text` search over database sessions that matches rarely. The page says "Scanned 2,000 database sessions without filling the page." (or, with other kinds, names them in a combined notice). |

When a budget stops a page, the page can be short or empty and **Continue scanning ›** replaces **Next ›**. Continuing resumes after the stretch already examined, without skipping or repeating results. A text search that matches rarely can need several clicks; that is the cost of having no full-text index.

**CSV export.** `/search/export.csv` follows the page: the same filters and kinds, one row per recording, kubectl command, web connection or database session, mixed in page order. It ignores `cursor` and `page_size`, returns up to 10,000 rows in one file named `gatorcast-search.csv`, and stops at the first page a budget cut short. Sidecar reads for the whole export are capped at `SEARCH_REGEX_MAX_CANDIDATES`. When the export stops early (the row cap, a scan budget, the sidecar limit, or more flagged commands than the cap), the response carries `X-Gatorcast-Truncated: true`; the log line `search.export_truncated` carries counters only.

There are 26 columns. The first 15 keep their names, order and values from 0.4.0. The first ten:

| # | Column | Recording | kubectl command |
| --- | --- | --- | --- |
| 1 | `conn_id` | the recording id (the session's `conn_id`; for every SSH channel after the first on a connection, a derived id, not the Gateway connection id; a client id with unusual characters shows as `unsafe-` plus 32 hex characters) | the start row's `conn_id` |
| 2 | `username` | `username` | `username` |
| 3 | `resource_address` | `resource_address` | `resource_address` |
| 4 | `status` | `status` | empty |
| 5 | `started_at` | `started_at` as stored | first request time |
| 6 | `ended_at` | `ended_at` | last request time |
| 7 | `duration_seconds` | `duration_seconds` | last minus first, in seconds |
| 8 | `finding_count` | `finding_count` | API findings over the whole command |
| 9 | `max_severity` | `max_severity` | the command's highest severity |
| 10 | `findings` | `<label>@<offset>s` entries joined by a semicolon and a space, `?` when a finding has no offset | the distinct finding labels joined by a semicolon and a space (API findings have no offset) |
| 11 | `kind` | `ssh`, `exec` or `failed` | `kubectl` |
| 12 | `command` | empty | the command label (`Kubectl-Command`, else the `User-Agent` product token, else `(unknown client)`) |
| 13 | `method` | empty | the primary request's method |
| 14 | `path` | empty | the primary request's path, query string removed |
| 15 | `request_count` | empty | requests in the command, discovery included |

Column 11 (`kind`) is `web` for a web connection. Its `command` is empty, `method` is the primary request's method, `path` is the primary request's stored path with no query, `request_count` is the number of requests, `status`, `findings` and `max_severity` are empty, and `finding_count` is `0`. Columns 16 to 22 were added in 0.5.0:

| # | Column | Recording or failed connection | kubectl command | Web connection |
| --- | --- | --- | --- | --- |
| 16 | `resource_type` | the session's stored type, or empty | `KUBERNETES` | `WEB_APP` |
| 17 | `configured_scheme` | empty | empty | `https` (configured client-facing TLS 1.3), `http` (configured plaintext), or `unknown` |
| 18 | `configured_upstream_tls` | empty | empty | `verified`, `ca_only`, `unverified`, `plaintext` or `unknown` (the configured app-facing leg) |
| 19 | `query` | empty | empty | the stored query of the primary request, values masked, without the `?` |
| 20 | `gwops_gateway_id` | empty | empty | the gateway id gwops reported, for any `match` that carried one; empty when it was `null`, absent or the object was rejected |
| 21 | `gwops_app` | empty | empty | gwops' app name, for an `exact` match; otherwise empty |
| 22 | `gwops_managed` | empty | empty | `true` or `false`, for an `exact` match; otherwise empty |

Columns 17 and 18 carry the `configured_` prefix because a CSV has no tooltips: they are configured state reported by gwops, not proof of the negotiated mode, and they use the same vocabulary as the `scheme` and `upstream` filters. `unknown` covers a connection with no `gwops` object, a rejected object, `match: none` and `match: ambiguous`; a rejected object exports exactly like an absent one. Columns 20 to 22 are display detail, empty for non-web rows.

Columns 23 to 26 were added in 0.8.0 and are empty for every kind except `db`: `db_database` (the database name), `db_role` (the database role), `db_connect_error` (the login failure reason, from a fixed vocabulary) and `db_error_count` (statements that ended in an error; a capped count reads `N+`). A `db` row has `kind` `db`, `resource_type` `POSTGRESQL`, `request_count` equal to the statement count, and `status` one of `ended`, `ended_relay_error`, `open`, `no_disconnect` or `login_failed`. `ended_at` is the recorded disconnect, and is empty when there is none. `command`, `method`, `path` and `query` are empty and `finding_count` is `0`. **No SQL text, parameter, argument or statement or portal name appears in any column.** See [PostgreSQL](PostgreSQL#csv).

The export never contains recorded text or database SQL, a header value outside the allowlist, or a query value in the clear. **It does contain the primary request's path unmasked for web rows**, so a token embedded in a web path appears in the CSV (an accepted risk; see [Web Apps](Web-Apps#accepted-risks-and-limits)). **Formula guard:** any text cell that starts with `=`, `+`, `-`, `@`, a tab or a carriage return is written with a leading `'`, in every column, so a masked value that starts with `-`, a free-text `gwops_app`, and a `gwops_gateway_id` that starts with `+` or `-` cannot become a spreadsheet formula.

## Web connections in search

`type=web` lists one row per web connection, newest first, with the same keyset paging as every other kind. A web row shows the configured scheme badge and upstream marker, the user and system, the gwops app name with a `managed` or `unmanaged` marker (when gwops matched the app exactly; the gateway id is in a tooltip), the primary request (the first `POST`, `PUT`, `PATCH` or `DELETE`, else the first request), the request count and span, **Visit ›** and **Focus ›**. It expands to its requests (the first 200). The stored URL is the unmasked path and the masked query.

How each filter treats web connections:

| Parameter | Web connections |
| --- | --- |
| `type` | `web`, or `any` (which includes it). |
| `system`, `user`, `window`, `from`, `to` | As for kubectl commands: exact system, username or user id, and bounds on the connection's **first** request. |
| `scheme` | `https` matches a configured client-facing TLS 1.3 connection, `http` a configured plaintext one, `unknown` a connection with no TLS data. |
| `upstream` | `verified` matches `verify_full`, `ca_only` matches `verify_ca`, `unverified` matches `insecure`, `plaintext` matches `none`, and `unknown` a connection with no TLS data. |
| `q`, `mode=text` | Case-insensitive substring over the stored URL of any request on the connection (the unmasked path and the masked query). Folding is ASCII only, so a non-ASCII needle with capital letters does not match its lower-case variants. The query is searched in its masked form, so a masked value cannot be searched for. |
| `mode=regex`, `status`, `min_duration`, `max_duration`, `sort=duration` | **Exclude the kind**, with a notice. |
| `sort` | `newest` (default) or `risk`. Web connections have no findings, so under `risk` they sort with the other unflagged items, newest first. |
| `severity`, `max_severity`, `category`, `rule_ids`, `has_findings=true` | Match nothing, with the notice "Web connections are not evaluated by detection rules." |
| `has_findings=false` | Matches every web connection. |
| `discovery` | Ignored. |
| `cmd` | Focuses the connection that holds the request, expanded. |

`scheme` and `upstream` filter on **configured** TLS (what gwops reported when the connection authenticated), and `unknown` does not say why the data is missing. Both exclude every other kind, so a search with either set lists web connections only.

**Visits.** A row's **Visit ›** link opens `/systems/{slug}/web`, bounded by that connection's first and last request for the same user and system, so the parallel connections a browser opens for one page load appear together. The system page's **Web activity** table lists whole visits: one user's requests to one app, split when the gap exceeds `KUBECTL_ACTIVITY_GAP_SECONDS` or a visit's span reaches `KUBECTL_ACTIVITY_MAX_SECONDS`. Visits are computed when the page is viewed and nothing is cached.

## How content search works (no full-text index)

At seal (when a session completes), Gatorcast writes an ANSI-stripped plaintext
rendering of the recording to a per-session **sidecar** file (`<conn_id>.txt.enc`),
along with a character-offset → replay-time index so a keyword hit can be mapped back to a
moment in the recording. When `ENCRYPTION_ENABLED=true`, the sidecar is encrypted
with a key derived independently from `GATORCAST_MASTER_KEY` (distinct HKDF
context) — losing the key makes sidecars unrecoverable too.

Keyword/regex search is **scan-on-demand**: metadata filters and precomputed
findings narrow the candidate set first, then only those sidecars are decrypted
and scanned in a worker thread, in batches of 100, until the page is full or
`SEARCH_REGEX_MAX_CANDIDATES` (default 2000) sidecars have been read for that
page (a cost / ReDoS guard). Content search applies to recordings only; kubectl
commands have no recorded content, and `mode=regex` excludes them. There is **no FTS5 and no SQLCipher**; the metadata
database stays plaintext. This trades the storage and write-amplification cost of
a full-text index for a bounded on-demand scan — a good fit for an
interactive-session corpus where queries are infrequent and ad hoc.

Matching rules:

- **Text (`q` with `mode=text`, or the legacy `keyword`):** a case-insensitive substring match against the sidecar text.
- **Regex (`q` with `mode=regex`, or the legacy `regex`):** Python `re.search` against the sidecar text, with default flags, so it is case-sensitive. Use `(?i)` for case-insensitive matching. The pattern is capped at 256 characters.
- **Both together:** only the legacy `keyword` and `regex` parameters can be combined, and a session must satisfy both.
- **Invalid regex:** a `400` that names the parameter. It used to return an empty result with no message. The pattern is compiled once per request.
- **Text searched:** the ANSI-stripped output of the recording. Escape sequences, carriage returns and other control characters are gone, so match what a user would read on screen.

Limits:

- **Per-page budget.** The candidates are the sessions that pass the metadata and finding filters, in the chosen sort order, read from the position the cursor names. At most `SEARCH_REGEX_MAX_CANDIDATES` sidecars are read **per page** (it used to cap the whole candidate set). If the budget runs out before the page is full, the page shows "Scanned N recordings without filling the page." with **Continue scanning ›**, which resumes after the last candidate examined. The log records `timeline.content_budget_hit` with `scanned` and `matched` counters (never text). Kubectl commands are not emitted past an unscanned stretch of recordings, so a short page is possible.
- **Missing sidecars.** A candidate with no sidecar is skipped without a message, but it still counts toward the budget. Sessions still recording, sessions never sealed, and sessions recorded with `DETECTION_ENABLED=false` have none.
- **No per-pattern timeout.** The cap bounds how many sidecars are scanned, not how long one pattern takes. The scan runs off the event loop, so the UI stays responsive, but a pathological regex can still run long.

> **The `.txt.enc` sidecars are secret-grade.** They hold on-screen plaintext,
> which can include typed secrets. They live on the same auth-gated volume as the
> `.cast` files, are encrypted under the same master key when encryption is on,
> and are deleted by retention alongside the recording — treat them at the same
> trust level as the recordings.

## Database sessions in search

`type=db` lists one row per database session (one PostgreSQL `conn_id`), newest first, with the same keyset paging as every other kind. A row shows the **PostgreSQL** kind pill, a status (**Open**, **Ended**, **Ended (relay error)**, **No disconnect recorded** or **Login failed**), the time, system and user, the database and role, the statement and error counts, the approximate duration, a one-line SQL preview (about 120 characters, whitespace collapsed, cut with a marker) and **Open ›** to `/db-sessions/{conn_id}`. A preview never contains a parameter value. Statement counts count executed units, not prepared statements, and read `N+` when capped at 100,000. See [PostgreSQL](PostgreSQL) for what the pages show and how stored text is rendered.

How each filter treats database sessions:

| Parameter | Database sessions |
| --- | --- |
| `type` | `db`, or `any` (which includes it). |
| `system`, `user`, `window`, `from`, `to` | Exact system, username or user id, and bounds on the session's first line. |
| `text` (`q` with `mode=text`) | Case-insensitive substring (ASCII folding) over the stored SQL and the parameter text of the session's statements. Bounded: the first 1,000 statements of each session and the first 4,096 characters of each field; at most 20,000 statement rows and 2,000 sessions per page. The page shows a notice that says so. A value that contains `"`, `\` or a control character matches only in its JSON-escaped form in the parameter text. |
| `mode=regex`, `status`, `min_duration`, `max_duration`, `sort=duration`, `scheme`, `upstream`, `cmd` | **Exclude the kind**, with a notice. |
| `sort` | `newest` (default) or `risk`. No database session has findings, so `risk` behaves as `newest`. |
| `severity`, `max_severity`, `category`, `rule_ids`, `has_findings=true` | Match nothing, with the notice "Database sessions are not evaluated by detection rules." |
| `has_findings=false` | Matches every database session. |
| `discovery` | Ignored. |

The search form notes that only system, user, time and text apply to database sessions.
