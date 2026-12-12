**Dashboard** — session volume, flagged sessions, findings by severity and category, the most active users and systems, and a recent-activity feed. Every tile, severity chip and top user links into [search](Search) with the selected time window:

![Dashboard with session totals, severity breakdown, findings by category, and top users/systems](https://github.com/Twingate-Solutions/gatorcast/raw/main/images/dashboard.png)

**Systems → sessions** — recordings are grouped by target system (`resource_address`), with per-system findings badges; drill into a system to see every session with its user, duration, status, and risk:

![Systems list with session counts, findings badges, and last-seen timestamps](https://github.com/Twingate-Solutions/gatorcast/raw/main/images/systems_list.png)

![Sessions for one system showing user, shell user, duration, status, and risk badges](https://github.com/Twingate-Solutions/gatorcast/raw/main/images/sessions_list_one_system.png)

**kubectl activity** — the systems list also includes clusters that only have kubectl API activity, with type badges and separate "Last session" and "Last API request" columns. A system page adds a per-user kubectl activity table, and each row opens a page of that activity session's commands, with findings and links to any exec recordings. The dashboard has a kubectl API requests card. See [kubectl Activity](kubectl-Activity).

**Web apps** — the systems list badges web apps `Web` with their configured TLS. A system page adds a **Configured web app TLS (from gwops)** block and a **Web activity** table of per-user visits, and each visit opens a page of its requests. The dashboard has a **Web requests** tile. See [Web Apps](Web-Apps).

**PostgreSQL** — a system with database sessions is badged `PostgreSQL` in the systems list, and its system page adds a **Database activity** table. Each row opens a page of that user's database sessions, and each session opens a page of its statements (SQL, parameters and the matched result), with a page for one statement in full. The dashboard has a **Database sessions** tile. SQL is shown to every authenticated user, with control and bidi characters shown as `<U+XXXX>` markers. See [PostgreSQL](PostgreSQL).

**Search** — one timeline over SSH recordings, kubectl exec recordings, failed connections, kubectl commands, web connections and database sessions. Filter by type, user, system, time, duration, status, finding severity/category or specific detection rules, plus full-content keyword/regex search over recordings. Recording results link straight to each finding's timestamp in the replay, kubectl commands expand to their requests, and any result set exports to CSV. See [Unified Search](Search):

![Search with metadata filters, detection-rule filters, content search, and findings with jump links](https://github.com/Twingate-Solutions/gatorcast/raw/main/images/search_results.png)

**Detection** — built-in dangerous-command and secret-exposure rules run live on every session; each finding jumps the player to the exact moment it happened:

![Replay of a session where an inline secret was detected, with the finding's jump-to-timestamp link](https://github.com/Twingate-Solutions/gatorcast/raw/main/images/findings.png)

## Web UI

Every page and the `.cast` stream require HTTP Basic auth (`UI_AUTH_USERNAME` / `UI_AUTH_PASSWORD`). Only `/healthz` and `/static/*` are open.

| Route | What it shows |
| --- | --- |
| `/` | Redirects to `/dashboard`. |
| `/dashboard` | Totals, severity and category breakdowns, top users and systems, the kubectl API requests card, the Web requests tile, the Database sessions tile, and a recent-activity feed. `?window=7`, `30` (default), `90` or `all` sets the time window; an invalid value falls back to 30. See [Dashboard](Dashboard-and-Systems#dashboard). |
| `/systems` | One row per target system, with SSH / Kubernetes / Web / PostgreSQL type badges (and the configured TLS of a web app), session count and last session, an **Activity** column with one link per kind (kubectl, web, database) and last request, and a findings badge. Sessions with no target system appear as `(unknown)`. |
| `/systems/{slug}` | The system's recordings (newest first), its kubectl activity table, and for a web app the configured-TLS block and Web activity table, with links into search for the system. `{slug}` is the URL-encoded `resource_address` (which may contain `/`), or `_unknown`. |
| `/systems/{slug}/activity` | One kubectl activity session. Takes `user`, `from` and `to`, plus optional `discovery=1`; the links on the system page fill these in. |
| `/systems/{slug}/db` | One database activity: one user's database sessions on one system between `from` and `to`, with status, database, role, statement and error counts, a one-line SQL preview and the cancel requests that matched no session. Takes `user`, `from` and `to`; the links in the Database activity table fill these in. |
| `/systems/{slug}/web` | One web visit: the requests of one user on one web app between `from` and `to`, with per-request configured TLS. Takes `user`, `from` and `to`; the links in the Web activity table fill these in. |
| `/db-sessions/{conn_id}` | One database session: user, system, database, role, process id, times, status and counts, cancel requests aimed at it, and its statements (the first 1,000). Shows SQL and parameters. `404` for an unknown id. |
| `/db-sessions/{conn_id}/statements/{id}` | One statement in full: SQL, every parameter, names, flags and outcome. `404` when the id is not that session's. |
| `/sessions/{conn_id}` | Session metadata, the asciinema player, and the findings list. `?t=<seconds>` opens the player at that offset. The user links to their activity in search; an exec recording links to its kubectl command. |
| `/sessions/{conn_id}/cast` | The `.cast` bytes, consumed only by the player. Decrypted in memory for sealed recordings when encryption is on. |
| `/search`, `/search/export.csv` | One search over every event kind; CSV export of the current result set. See [Unified Search](Search). |
| `/healthz` | Liveness probe. Returns `{"status": "ok"}` with no auth. |

Session status shows as **in progress** (still recording, playable now), **complete**, or **error** (the recording had no valid asciicast header when it sealed, or the connection never delivered a recording chunk or API audit before the backstop).

Recording content is never rendered as HTML. It is only ever loaded by the vendored asciinema player.
