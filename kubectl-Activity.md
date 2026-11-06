Besides recordings, the stock Gateway emits one audit line per Kubernetes API request (`"API request completed"` or `"API request failed"`; logger `gateway.audit` on preview Gateways, `audit` on 2.0.0). Gatorcast stores these as allowlisted metadata and shows them per user and cluster. It uses the same ingest paths (`POST /ingest`, syslog TCP) as recordings, so no extra shipper configuration is needed.

## How activity is grouped

- **API-only connections are not sessions.** An `Authenticated connection` line creates a hidden *pending connection*. A connection that only makes API requests never appears as a recording session. A connection that delivers neither recording chunks nor API audits within `SESSION_MAX_IDLE_SECONDS` becomes a visible `error` session.
- **Activity sessions.** Requests are grouped by user and cluster, then split when the gap since the previous request exceeds `KUBECTL_ACTIVITY_GAP_SECONDS`, or when one session's span reaches `KUBECTL_ACTIVITY_MAX_SECONDS`. Grouping is computed when a page is viewed. Nothing is cached.
- **Commands.** Within an activity session, requests are grouped into commands by the `Kubectl-Session` header (one UUID per `kubectl` run). A request with no `Kubectl-Session` is grouped by its connection instead. API-discovery `GET`s (`/api`, `/apis/…`, `/openapi/…`, `/version`) count toward timing but are hidden by default; the activity page has a toggle to show them.
- **Exec recordings.** An exec/attach recording links to its command by `request_id`, never by connection, because one `kubectl exec` can use two connections. The activity page links each command to its recording; recordings still replay on the normal session page.

## Where it appears in the UI

| Page | What it shows |
| --- | --- |
| `/systems` | Systems with recordings **and** clusters that only have kubectl activity. A **Type** column badges each system SSH and/or Kubernetes (a start-only `error` row earns neither). **Last session** and **Last API request** are separate columns, and rows sort by the newer of the two. The session and API request counts link into search. The Findings column counts recording findings only. |
| `/systems/{slug}` | The system's recordings, plus a **kubectl activity** table of per-user activity sessions. It shows 7 days at a time; use the "Older" and "Latest" links to page. At most 20,000 requests are read per page, and a notice appears if the cap is hit. "Search this system" and "kubectl commands in search" link into search, and each username has a trailing ⌕ link to that user's activity. |
| `/systems/{slug}/activity` | One activity session: its commands, each command's requests and findings, and links to exec recordings. No player is used. The user in the header links to search. |
| `/dashboard` | A **kubectl API requests** card: total requests, flagged commands, and a severity breakdown of those commands, within the selected time window. Each figure links to search. |
| `/search` | kubectl commands, one row per command, expandable to their requests, mixed with recordings. See [Unified Search](Search). |

kubectl commands are searchable and included in the CSV export. Individual requests are not search rows: they appear only inside their command.

## API findings

Each stored request is checked against built-in rules on its method and normalized path. A finding stores the rule, category (`kube-api`), severity and label only, never the URL. Findings show on the activity page and in search, and feed the dashboard card. They are not produced when `DETECTION_ENABLED=false`.

| Rule | Severity | Matches |
| --- | --- | --- |
| `kube-delete` | high | Any `DELETE` request |
| `kube-secrets` | high | Any request to a `…/secrets` path |
| `kube-evict` | high | `POST …/pods/<name>/eviction` (drain) |
| `kube-cordon` | medium | `PATCH /api/v1/nodes/<name>` (cordon/uncordon) |
| `kube-exec` | medium | `…/pods/<name>/exec` or `…/attach` |
| `kube-node-proxy-exec` | high | `…/nodes/<name>/proxy/exec`, `run` or `attach` (kubelet exec through the API server) |

Rules match on the normalized path, so encoded or oddly shaped variants (`%73ecrets`, a trailing `/`, doubled `//`) still match. Query strings are never matched.

## What is stored, and what is never stored

Stored per request: `request_id`, `conn_id`, cluster (`resource_address`), user id and username, `requested_at`, method, a sanitized URL, status code, outcome (`completed` or `failed`), and these three request headers only:

- `User-Agent`
- `Kubectl-Command`
- `Kubectl-Session`

Header names are matched case-insensitively. Only the first value is kept, capped at 256 characters.

**Never stored, and never logged:** `Authorization` (present on every request), cookies, every other request header, all response headers, `remote_addr`, and panic content. Raw audit lines are never logged.

**URLs are normalized before storage:**

- The fragment is dropped. The path is percent-decoded once, repeated `/` are collapsed, and a trailing `/` is removed.
- If the decoded path contains an encoded `?` or `#` (`%3F`, `%23`), the path is cut at that character and the whole query is dropped. If the path is still percent-encoded after one decode, the query is dropped as ambiguous.
- Only allowlisted query keys are kept, and a key with a rejected value is dropped. Every other key is dropped outright, not kept blank. The allowlist is `labelSelector`, `fieldSelector`, `limit`, `continue`, `watch`, `timeout`, `timeoutSeconds`, `resourceVersion`, `resourceVersionMatch`, `allowWatchBookmarks`, `propagationPolicy`, `gracePeriodSeconds`, `dryRun`, `fieldManager`, `fieldValidation`, `force`, `follow`, `tailLines`, `sinceSeconds`, `previous`, `timestamps`, `pretty` and `orphanDependents`. Values must be at most 256 characters with no `;` and no control characters.
- **Exec/attach** URLs (`…/pods/<name>/exec` and `…/attach`) additionally keep only `container`, `stdin`, `stdout`, `stderr` and `tty`. Flags must be `true`, `false`, `1` or `0`, and `container` must be a valid DNS-label-style name. `command=` and every other parameter is always dropped, because it can hold secrets.
- Anything after a `/proxy` segment is dropped, along with the whole query, because the rest of the URL is forwarded to a backend. The one exception is `/nodes/<name>/proxy/exec`, `run` or `attach`, where that single segment is kept so `kube-node-proxy-exec` can still fire.

A request and its findings are written in one transaction, so a redelivered line never produces duplicate or partial rows. API rows are deduplicated by `request_id`.

Activity data is purged on the same cutoff as sessions. See [Retention](Retention).
