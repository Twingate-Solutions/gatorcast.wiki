## Dashboard

- **Window.** `?window=7|30|90|all`; any other value falls back to 30 days (the dashboard is lenient where `/search` returns `400`). Session figures count sessions whose recording start is at or after the cutoff. The recording start is the Gateway start time (`started_at`), else the time Gatorcast first saw the session (`created_at`), rendered in one fixed format. This is the same rule `/search` uses, so a figure equals the length of its linked list. A session with no `started_at` now falls inside the windows by its first-seen time; it used to appear only under **All time**.
- **Total sessions** counts every status, in-progress and `error` included, and failed connections. **Flagged sessions** counts sessions with at least one finding.
- **Sessions by highest severity** counts each session once, under its highest severity.
- **Findings by category** counts finding rows, so a session with two findings in a category counts twice. Its link lists sessions, so the count and the list length can differ.
- **Top users** and **Top systems** list the ten with the most sessions. A top user links to every kind of activity for that user, including kubectl commands, so the list can be longer than the session count.
- **kubectl API requests card.** The total counts stored **requests** (discovery included), windowed on `requested_at`. The flagged figure and the severity chips count **commands**, each flagged command once at its highest finding severity, windowed on the command's first request. Because the total counts requests, it is the one figure that is not the length of its linked list. Over 5,000 flagged commands the flagged figures are lower bounds, shown as `5000+`.
- **Web requests tile.** Counts stored web **requests**, windowed on `requested_at`. It links to `type=web`, which lists **connections**, so like the kubectl total it is not the length of its list. The kubectl card counts kubectl requests only; web requests are not in it.
- **Database sessions tile.** Counts database sessions (failed logins included, cancel requests not), windowed on the session's first line. It links to `type=db`, which lists the same sessions, so the count equals the length of its list.
- **Recent activity.** The newest 15 items across every kind, web connections and database sessions included, discovery-only commands hidden, not windowed. A database row links to its session page and shows a one-line SQL preview. A recording row links to its replay, a failed connection to its session page, and a command to `/search?cmd=<request id>`.
- **Drill-down links** carry an explicit `type` and the active window (`window=<7|30|90|all>`, emitted as given):

  | Element | Link |
  | --- | --- |
  | Total sessions | `/search?type=recordings` |
  | Flagged sessions | `/search?type=recordings&has_findings=true` |
  | Session severity badge | `/search?type=recordings&max_severity=<severity>` |
  | Category | `/search?type=recordings&category=<category>` |
  | kubectl API requests | `/search?type=kubectl` |
  | Web requests | `/search?type=web` |
  | Database sessions | `/search?type=db` |
  | Flagged commands | `/search?type=kubectl&has_findings=true` |
  | API severity badge | `/search?type=kubectl&max_severity=<severity>` |
  | Top user | `/search?user=<user>` |
  | Top system | `/systems/<address>` (no window) |
  | View all (recent activity) | `/search` |

## Systems index

`/systems` lists one row per distinct `resource_address`, including clusters that have only kubectl API activity, web apps and databases. Sessions with no known system are grouped as `(unknown)`. Columns:

| Column | Meaning |
| --- | --- |
| System | The address, linked to the system page |
| Type | `PostgreSQL` when the system has database sessions (a system with only cancel requests is not listed). `SSH` when the system has an SSH recording that holds recording data, `Kubernetes` when it has an exec recording or any kubectl request, `Web` when it has web requests. A web app also shows the configured scheme badge (`HTTPS`, `HTTP` or `TLS unknown`) and, when its upstream leg is not fully verified, a marker (`Plaintext upstream`, `Unverified upstream` or `CA-only upstream`) of its newest web request. These are **configured** values, not proof, and each carries a tooltip saying so. A web-only system never gets the Kubernetes badge. A system with only start-only `error` rows gets no badge. |
| Sessions | Number of sessions, in-progress, `error` and failed connections included, linked to `/search?type=recordings&system=<address>` |
| Last session | The newest recording start (`started_at`, else `created_at`) |
| Activity | One link per kind present: the number of stored kubectl requests (`N kubectl ›`, to `/search?type=kubectl&system=<address>`), of web requests (`N web ›`, to `/search?type=web&system=<address>`) and of database sessions (`N db ›`, to `/search?type=db&system=<address>`), or `—`. This column was headed "Requests" before 0.8.0. |
| Last request | The newest `requested_at` across the kinds (for a database system, its newest database session's last activity), or `—` |
| Findings | Highest severity across the system's sessions and the total of their `finding_count`, or `—` when clean. Recording findings only. |

Both timestamps use the `requested_at` format (`YYYY-MM-DDTHH:MM:SS.mmmZ`), so they compare directly. Rows are ordered by the newer of the two, newest first, then by address. The system page adds "Search this system" and "kubectl commands in search" links and a trailing ⌕ link beside each username. For a web app it also shows the **Configured web app TLS (from gwops)** block and a **Web activity** table (see [Web connections in search](Search#web-connections-in-search) and [Web Apps](Web-Apps)). `/systems/{slug}/web` opens one visit. For a database system it shows a **Database activity** table (per-user activities over the same window, with start, end, duration, sessions, statements, errors, login failures, up to three databases and an **Activity ›** link to `/systems/{slug}/db`) and, when lines were dropped because they contradicted their connection, a notice with the count (see [PostgreSQL](PostgreSQL#storage-and-secrecy)). The kubectl table is shown only when the system has kubectl activity, or has neither web nor database activity.
