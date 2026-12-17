When the Twingate Gateway acts as a Layer 7 reverse proxy for a web app (resource type `WEB_APP`, HTTP or HTTPS), it writes the same `gateway.audit` / `"API request completed"` line per HTTP request that it writes for Kubernetes. Those request lines carry no resource fields, so Gatorcast joins each one to its connection's `Authenticated connection` line by `conn_id` to tell web requests from kubectl requests. (The newest Gateway builds write each request as `http.request` and `http.response` events instead, and every `http.*` line names its own `resource`. Gatorcast 0.9.0, not yet released, reads them; see [HTTP audit events](Ingestion-Gateway-Logs#http-audit-events-newest-gateway-builds).) Web requests are stored and shown separately from kubectl activity. They use the same ingest paths (`POST /ingest`, syslog TCP) as everything else.

There is no recording and no request or response body: the Gateway logs neither. Gatorcast never sees the end user's IP address, because the Gateway's `remote_addr` is the connector side. What a user did inside the app is visible only as method, path, query and status per request.

## Requirements

- The `Authenticated connection` line must reach Gatorcast. On Gateways before the newest builds it is the only line that names the resource type and address. On the newest builds its resource is a nested `resource` object, and (Gatorcast 0.9.0) each `http.response` names its own. A shipper that filters lines must keep it (see [Ingestion §1.4](Ingestion-Gateway-Logs#14-gwops-filtering-and-the-gwops-object)).
- **Configured-TLS badges need gwops.** The Gateway puts no scheme, port or TLS mode on any log line. The badges come from an optional `gwops` object that gwops adds to the `WEB_APP` `Authenticated connection` line. That requires a gwops release that adds the object (backlog item B-20) with Gatorcast delivery configured on it. From any other shipper, or from a gwops without Gatorcast delivery, web traffic is stored and shown normally and every connection reads **TLS unknown**. Whether a given gwops build adds the object is for you to confirm: Gatorcast has been checked against fixtures and demo data only.

## How web traffic is grouped

- **Connections.** Each `conn_id` is one search row. One connection can carry many keep-alive requests, and a browser can open several connections for one page load.
- **Visits.** The system page and the visit view group one user's requests to one web app into visits, split when the gap since the previous request exceeds `KUBECTL_ACTIVITY_GAP_SECONDS` or when a visit's span reaches `KUBECTL_ACTIVITY_MAX_SECONDS`. Grouping is computed when a page is viewed. Nothing is cached. Discovery hiding is a kubectl feature and does not apply to web.
- **A visit is a browsing session, not a page load.** Visits are time-based only: one user, one web app (the system, which is `resource_address`), split by the gap and max settings above. Connections, paths and page structure play no part, so several page loads within the gap form one visit. Gatorcast does not group requests by page load. The Gateway's request lines carry no field that links a page's sub-resources to the page, and Gatorcast stores only `User-Agent` from request headers (no `Referer`), so a page load cannot be reconstructed.
- **The 7-day window.** The system page reads 7 days at a time. Use the "Older" link to page back. A visit that straddles the edge of the window is shown split at that edge.
- **Empty connections.** A `WEB_APP` connection starts hidden. If it delivers no request within `SESSION_MAX_IDLE_SECONDS` (a browser pre-connect, a refused `CONNECT` tunnel, a client that gave up), it expires hidden and never becomes a visible `error` session. A later request on it still records normally.
- **Requests before their start line.** gwops ships the start line first, but other shippers can deliver out of order. (On the newest Gateway builds, with Gatorcast 0.9.0, a request's own `resource` decides its type, so order does not matter for it.) A request that arrives before its connection's start line is stored fail-closed: its URL gets the stricter of the web and Kubernetes policies (Kubernetes path cut at `proxy`, allowlisted query keys only, values masked). If the start line then says `WEB_APP`, the request becomes a web request but keeps that stricter URL. If it says `KUBERNETES`, it stays a kubectl request.
- **Start line never arrives.** If a connection's `Authenticated connection` line never reaches Gatorcast, its requests stay provisional kubectl requests permanently. They show as `kubectl command` with system `(unknown)` and the URL in the stricter form. Nothing retypes them later. Retention purges them like any other row. The common cause is upgrading or restarting Gatorcast while gwops keeps running. A browser keeps its existing Gateway connections open, and their start lines went to the previous Gatorcast instance (or were sent before shipping was configured), so later requests on those connections arrive with no start line. To avoid it, restart gwops (which restarts the Gateway and drops those connections) after every Gatorcast upgrade. Do this in particular after a pre-0.6.0 to 0.6.0+ upgrade: a Gatorcast older than 0.6.0 does not recognise Gateway 2.0.0 logger names and accepts those lines without storing them.
- **First write wins.** A connection's resource type and its TLS snapshot are fixed when its start line is first processed. A repeated, redelivered or forged start line cannot change or fill them.
- **WebSocket.** The Gateway logs one status 101 line when an upgrade completes and never logs frames. It shows as `101 WebSocket`.
- **Not logged by the Gateway:** a refused `CONNECT` tunnel to another host, a downstream TLS handshake failure and a rejected token. None of them produce a request line, so they are not visible here.

## Where web apps appear in the UI

| Page | What it shows |
| --- | --- |
| `/systems` | A `Web` badge, plus the configured-TLS badge and upstream marker of the app's newest web request. The **Requests** column links each kind present (`N kubectl ›`, `N web ›`) to its own search. A web-only system never gets the Kubernetes badge. |
| `/systems/{slug}` | The **Configured web app TLS (from gwops)** block and a **Web activity** table of per-user visits (start, end, duration, connections, requests, and a `4xx/5xx` count of statuses 400 to 599), over the same 7-day window as the kubectl table. The Web activity table appears only when the system has web requests. |
| `/systems/{slug}/web` | One visit's requests (at most 2,000, with a notice beyond that): time, method, stored URL, status, configured TLS, and connection. The configuration block above the table covers that visit's connections. |
| `/dashboard` | A **Web requests** tile (requests in the window) linking to `type=web`. The recent-activity feed includes web connections. |
| `/search` | The `web` kind and the `scheme` and `upstream` filters. See [Unified Search](Search). |

## Configured TLS

Each web connection gets a client-facing badge and, when the upstream leg is not fully verified, a marker. Every badge and marker carries a tooltip saying the value is configured, not proof.

| Badge or marker | Means (as configured) |
| --- | --- |
| `HTTPS` | The client-facing leg uses TLS 1.3. |
| `HTTP` | The client-facing leg is plaintext. This is neutral, not a warning: that hop runs inside the Twingate tunnel. |
| `TLS unknown` | No TLS data for the connection (see below). |
| `Plaintext upstream` | The Gateway-to-app leg is plain HTTP. |
| `Unverified upstream` | The Gateway-to-app leg uses TLS with no certificate checks. |
| `CA-only upstream` | The certificate chain is checked, the hostname is not. |
| no marker | The upstream certificate chain and hostname are verified, or the connection is `TLS unknown`. |

The system page's **Configured web app TLS (from gwops)** block lists each distinct configuration seen in the window, newest first (at most 10), with connection counts and first and last request times. A line reads, for example, `HTTPS :443 → upstream verify_full :443`, with the app name, `managed` or `unmanaged`, and the gateway id (or "gateway id not yet assigned" when gwops has not created or adopted the Gateway yet). Several lines appear when the configuration changed inside the window. Other lines say gwops matched no web app at that address (or had not yet read the tenant's web apps), found more than one, or sent no data.

**The values are configured, not proof.** They are what gwops read as configured when it shipped the start line, not an observation of the handshake. TLS modes travel in each connection's token, so after a mode change a connection authenticated with an older token (up to about 55 minutes) can run the old mode while labelled with the new one. Do not treat `HTTPS` or `Verified` as evidence that a given connection was encrypted or verified.

**A connection shows `TLS unknown` when:**

- its start line had no `gwops` object (another shipper, gwops without Gatorcast delivery, a gwops that does not add the object yet, or a line gwops shipped without it after an enrichment failure);
- the `gwops` object was invalid. Gatorcast ignores it, logs one `classify.gwops_rejected` warning with a reason code and the `conn_id` (never a value), and the UI shows it exactly as an absent object ("No gwops data");
- gwops matched no web app at that address on its gateway, or had not yet read the tenant's web apps (`match: none`);
- gwops found more than one web app at that address (`match: ambiguous`).

The `scheme=unknown` and `upstream=unknown` filters match all four cases. The system page's block tells them apart, except that a rejected object reads as "No gwops data". There is no retroactive fill: connections that arrived without TLS data stay unknown, and a later start line cannot fill them.

The app name, managed marker and gateway id are display and export detail only. The system stays the `resource_address`, which is always the resource's address and never an alias a client used.

## What is stored, and what is never stored (web)

Stored per web request: `request_id`, `conn_id`, the system (`resource_address`, joined from the connection, or, on the newest Gateway builds with Gatorcast 0.9.0, the `resource.address` of the request's own `http.response` line), user id and username, `requested_at`, method, the stored URL, status code, outcome (`completed` or `failed`), and `User-Agent` (stored, never displayed; on the newest Gateway builds it comes from the request's `http.request` line, held in memory until the response arrives, and a request in flight across a Gatorcast restart has none). Per connection: the resource type and, when present and valid, the `gwops` snapshot (match, gateway id, app name, managed flag, both TLS modes and ports).

**Never stored, and never logged:** `Authorization`, `Cookie`, `Set-Cookie`, `X-Api-Key`, every other request header, all response headers, `remote_addr`, request and response bodies, and client-sent identity headers such as `X-Twingate-User`. Identity is the envelope `user.username`. `Kubectl-Command` and `Kubectl-Session` headers are discarded on web requests, so a web client cannot steer grouping. Raw audit lines are never logged, and no URL, masked or not, is logged.

**The stored URL:**

- The URL is normalized as for kubectl: fragment dropped, path percent-decoded once, repeated `/` collapsed, trailing `/` removed, and an encoded `?` or `#` cuts the path and drops the query.
- **The path is stored as is.** There is no `proxy` truncation, no query allowlist and no path masking.
- Query keys are kept in plaintext when they are at most 64 characters of letters, digits, `_`, `.`, `[`, `]` and `-`; other keys are masked.
- **Every query value is masked.** At most a quarter of the characters (never more than four) are kept from the start and end, followed by the length: `token=ab…6(12)`. A value of 1 to 3 characters reveals only its length. A query item with no `=` (`/callback?<token>`) is masked whole, and so is a padded base64 token such as `?dGVzdA==`. Revealed characters outside letters, digits, `.`, `_`, `~` and `-` show as `*`.
- The stored URL is capped at 4,096 characters, after masking.

| Request URL | Stored |
| --- | --- |
| `/report?month=09` | `/report?month=…(2)` |
| `/login?token=abc123def456` | `/login?token=ab…6(12)` |
| `/search?q=quarterly+report&page=2` | `/search?q=qu…rt(16)&page=…(1)` |
| `/items/42` | `/items/42` |
| `/reset/<token>` | `/reset/<token>` (path not masked) |

The HTTP method is recorded for any token that starts with a letter, continues with letters, digits, `_` or `-`, and is at most 24 characters, with its case preserved, so WebDAV and lowercase methods produce rows.

## Accepted risks and limits

- **Paths are not masked.** A token embedded in a path is stored in full in the plaintext database and shown to every UI user in search results, the visit view and CSV exports, and `q` search matches it. This includes password-reset and invite links (`/reset/<token>`), share and download capability URLs, magic-login JWTs, `;jsessionid=` values and UUID capability ids. The database stays plaintext even when `ENCRYPTION_ENABLED` is on, so anyone who can read the volume reads them. If that is not acceptable, keep tokens out of paths in the app, or shorten `RETENTION_DAYS`.
- **Masking is not encryption.** Masked values reveal up to a quarter of each value plus its length. A single-padded base64 token (`?dGVzdDE=`) looks like a key with an empty value and is not masked, and a token that fits the key pattern in key position (`?<token>=x`) is kept as a key.
- **Web traffic is not evaluated by detection rules.** No finding is ever produced for a web request. Searches that filter on findings return no web rows and say so.
- **Web requests stored before 0.5.0 stay kubectl.** They keep their old URLs and any `kube-api` findings until retention removes them.

## Securing the gwops hop

- **Use TLS between gwops and Gatorcast.** gwops forwards the Gateway's request lines byte for byte and redacts nothing. Those lines hold the client's `Authorization`, `Cookie` and `X-Api-Key` values, the response's `Set-Cookie` values and the full URL including any query string (an OAuth `?code=`, for example), and gwops keeps them at rest in its spool. Gatorcast reads and stores none of them, but they cross the wire on the way to `/ingest`. The gwops demo compose network uses plain HTTP; do not copy that. Point gwops at an `https://` URL on your reverse proxy (see [Deployment Behind a Reverse Proxy](Reverse-Proxy-Deployment)).
- **Forged lines.** Anyone holding `INGEST_TOKEN`, or with network access to the syslog port, can forge a start line carrying a `gwops` object and mislabel a connection as `HTTPS` or `Verified`. Separately, the Gateway logs upstream TLS errors without escaping them, so an upstream certificate whose DNS name contains `\n{...}` produces a standalone line that gwops cannot tell from a Gateway line and ships if it matches. Anyone who controls an upstream app's certificate can therefore forge ingest lines. First-write-wins protects an existing connection from being retyped or relabelled; forged request or recording lines on other connection ids cannot be told apart from real ones. Fixing this needs a change in the Gateway or gwops.
- **Keep `LOG_LEVEL` at `info` in production.** At `debug`, the SQLite driver's own log lines include bound parameters, which can include stored URLs and usernames.
