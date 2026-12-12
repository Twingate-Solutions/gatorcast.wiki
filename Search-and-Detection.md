Beyond browsing **systems → sessions → replay**, Gatorcast scans every recording
**live as it is received** and indexes it for content search at seal, so auditors
can find sessions fast and have dangerous activity flagged while a session is still
in progress. This page summarises the features and their settings. The detail is on
[Dashboard and Systems](Dashboard-and-Systems), [Search](Search) and [Detection Rules](Detection-Rules).

For the overall design and how recordings are stored/encrypted, see
[Architecture](Architecture).

## Features at a glance

- **Dashboard** (`/dashboard`; the site root `/` redirects to it) — total and flagged session counts, severity/category breakdowns, and top users/systems, a **kubectl API requests** card (total requests, flagged commands, severity breakdown of those commands), a **Web requests** tile, a **Database sessions** tile, and a **recent activity** feed, all server-rendered (offline, no external JS). It is **time-windowed** with a 7 / 30 / 90 / All-time toggle (default 30 days). Every tile, chip and top user is a **drill-down link** into search with an explicit `type` and the active window, so each figure lines up with its list. See [Dashboard and systems index](Dashboard-and-Systems).
- **Search** (`/search`) — one timeline over SSH recordings, kubectl exec recordings, failed connections, kubectl commands, web connections and database sessions. Filter by type, user, system, date range, duration, status, severity, finding category, has-findings, a dangerous-command rule multiselect, a free-text **keyword** and a custom **regex** (recordings only), and sort by newest, longest or highest risk. Filters live in the URL (shareable), paging is forward-only with a keyset cursor, and `/search?user=<name>` is the per-user view. **CSV export** (`/search/export.csv`) follows the page and writes recordings, kubectl commands, web connections and database sessions (26 columns) with a finding summary. No SQL or parameter is ever written to the CSV. See [Search in detail](Search).
- **Systems index** (`/systems`) — SSH / Kubernetes / Web / PostgreSQL type badges (with the configured TLS of a web app), separate **Last session** and **Last request** columns, and a **Findings column** that flags each system with its highest-severity badge and total finding count (or `—` if clean). The column counts recording findings only; clusters with only kubectl activity are listed too.
- **Findings** — a built-in rule set scans each reassembled recording for **dangerous commands** and **on-screen secrets** (full list in [Detection Rules](Detection-Rules)). Findings expose only the **rule label, category, severity, and replay offset** — never the matched text. A separate small rule set flags risky **kubectl API requests** (see [kubectl API rules](Detection-Rules#kubectl-api-rules)). **Web-app traffic and database sessions are not evaluated by any rule** (see [Detection scope](Detection-Rules#detection-scope)).
- **Seek-to-finding** — clicking a finding on the session page jumps the asciinema player to that moment. The jump also works as a **deep link** (`/sessions/{id}?t=<seconds>`): opening or refreshing that URL loads the player already positioned at the timestamp (and autoplaying), so a "jump" from the search results lands in the right place.

## Configuration

These settings (all defaulted; see the [Configuration](Configuration)) control search and detection:

| Variable | Default | Meaning |
| --- | --- | --- |
| `DETECTION_ENABLED` | `true` | Run dangerous-command + secret-exposure detection live (every append) and at seal, and the kubectl API rules as each request is ingested. Also gates writing the content-search sidecar and the startup backfill. |
| `BACKFILL_ON_STARTUP` | `true` | On startup, index + detect existing sealed recordings that lack a sidecar. Runs only when `DETECTION_ENABLED` is also `true`. |
| `SEARCH_PAGE_SIZE` | `50` | Default number of search results per page. A `page_size` query parameter (1 to 200) overrides it. |
| `SEARCH_REGEX_MAX_CANDIDATES` | `2000` | Max sidecars read per page of a keyword/regex content search, and per CSV export (cost / ReDoS bound). |

Related settings from the rest of the service affect when findings and sidecars appear:

| Variable | Default | Effect here |
| --- | --- | --- |
| `SESSION_MAX_IDLE_SECONDS` | `3600` | Idle time before a recording with no end signal is sealed. The sidecar and the final scan happen at that seal, so this is how long an abandoned session waits to become content-searchable. |
| `IDLE_TIMEOUT_SECONDS` | `120` | Sets how often the idle sweep runs (bounded to 5–30 s). Not a seal trigger. |
| `ENCRYPTION_ENABLED` | `false` | When `true`, sidecars are encrypted under their own HKDF-derived key (see [Encryption at Rest](Encryption-at-Rest)). With it off, sidecars are plaintext under the same `.txt.enc` name. |
| `GATORCAST_MASTER_KEY` | unset | Base64 32-byte master key. Required when encryption is enabled. Losing it makes sidecars unrecoverable. |
| `RETENTION_DAYS` | `90` | A purged session's sidecar and findings are deleted with it; API requests and their findings are purged on the same cutoff. |

`ENCRYPTION_ENABLED`, `SESSION_MAX_IDLE_SECONDS`, `IDLE_TIMEOUT_SECONDS` and
`RETENTION_DAYS` are set under `environment:` in `docker-compose.yml`, which takes
precedence over `.env`; edit them there. The four search and detection settings
above are not in the compose file, so set them in `.env`.

The dashboard windows (7 / 30 / 90 days, all time), the CSV export cap (10,000 rows),
the top-N size (10), the dashboard feed size (15), the scan budget (20,000
rows per page, per kind), the flagged-command cap (5,000), the per-command request list
(200), the visit view's request cap (2,000) and the system page's cap of 10 configured-TLS lines
are fixed in code, not configurable. `KUBECTL_ACTIVITY_GAP_SECONDS` and
`KUBECTL_ACTIVITY_MAX_SECONDS` also set the split of web visits.
