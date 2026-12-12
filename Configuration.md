All settings are environment variables. Secrets (`INGEST_TOKEN`, `UI_AUTH_*`, `GATORCAST_MASTER_KEY`) should live in `.env` (which is in `.gitignore`).

The shipped `docker-compose.yml` already sets nine variables in its `environment:` block: `HTTP_PORT`, `SYSLOG_TCP_PORT`, `DATA_DIR`, `IDLE_TIMEOUT_SECONDS`, `SESSION_MAX_IDLE_SECONDS`, `RETENTION_DAYS`, `RETENTION_MAX_GB`, `LOG_LEVEL` and `ENCRYPTION_ENABLED`. Docker Compose gives `environment:` precedence over `env_file`, so change those nine in `docker-compose.yml`; the same names in `.env` are ignored. Every other variable can go in `.env`.

| Variable | Default | Meaning |
| --- | --- | --- |
| `HTTP_PORT` | `8080` | FastAPI HTTP port (UI + `POST /ingest`). The shipped compose file publishes `8080:8080`, so change that mapping too if you change this. |
| `SYSLOG_TCP_PORT` | `6514` | Syslog TCP listener port. `0` disables the listener. |
| `DATA_DIR` | `/data` | Volume root for the SQLite database (`gatorcast.db`), `.cast` files and search sidecars |
| `IDLE_TIMEOUT_SECONDS` | `120` | Sets how often the idle-backstop sweep runs (this value clamped to 5–30 seconds) and, on restart, the age past which a provisional row with no `.cast` is swept as an abandoned start. **Not** a finalize trigger (recordings seal on the Gateway's "session finished" flush). |
| `SESSION_MAX_IDLE_SECONDS` | `3600` | Idle backstop after this much silence: a recording **with data** is sealed (reopenable — a later chunk resumes it); a session that started but **never recorded** a valid chunk is marked `error`. **Must exceed the Gateway's flush interval** (a quiet-but-active session is chunkless until its first flush). Under encryption, also bounds how long a recording stays plaintext at rest. |
| `RETENTION_DAYS` | `90` | Purge sessions older than this many days. Also purges kubectl API requests (with their findings), PostgreSQL database rows (SQL text and parameters) and connections on the same cutoff. `0` keeps everything forever, and logs a startup warning when database rows exist. See [Retention](Retention). |
| `RETENTION_MAX_GB` | `0` | Optional total recording (`.cast`) size cap in GB. When over the cap, the oldest completed sessions are deleted. `0` disables size-based purge. Counts recording bytes only; API rows and connections are never touched by it. |
| `LOG_LEVEL` | `info` | structlog level (`debug`, `info`, `warning`, `error`). The `aiosqlite` logger is held at INFO or above whatever this is set to, so `debug` cannot print bound SQL parameters. The uvicorn HTTP access log is always off (it would log search terms); use the reverse proxy's log. |
| `INGEST_TOKEN` | `change-me-long-random` | Bearer token the shipper presents to `POST /ingest`. The default is a placeholder; set your own. |
| `UI_AUTH_USERNAME` | `admin` | Username for web UI HTTP Basic auth |
| `UI_AUTH_PASSWORD` | `change-me` | Password for web UI HTTP Basic auth. The default is a placeholder; set your own. |
| `ENCRYPTION_ENABLED` | `false` | Encrypt `.cast` recordings at rest (AES-256-GCM). Opt-in. Set it in `docker-compose.yml`, not `.env` (see above). See [Encryption at Rest](Encryption-at-Rest). |
| `GATORCAST_MASTER_KEY` | *(unset)* | Base64 32-byte key (`openssl rand -base64 32`). **Required** when encryption is enabled; startup fails without a valid key. Also keys the search sidecars. |
| `DETECTION_ENABLED` | `true` | Master switch for detection: scans each recording live on every append and again at seal, and applies the kubectl API rules to each stored request. `false` produces no findings and skips the startup backfill. See [Search and Detection](Search-and-Detection). |
| `BACKFILL_ON_STARTUP` | `true` | On startup, index and scan completed recordings that lack a search sidecar. Has no effect when `DETECTION_ENABLED=false`. |
| `SEARCH_PAGE_SIZE` | `50` | Default number of search results per page. A `page_size` query parameter (1 to 200) overrides it. |
| `SEARCH_REGEX_MAX_CANDIDATES` | `2000` | Max sidecars read per page of a keyword/regex content search, and per CSV export (cost / ReDoS bound). When a page hits it, search offers **Continue scanning**. |
| `KUBECTL_ACTIVITY_GAP_SECONDS` | `900` | Inactivity gap that splits one user's kubectl activity on a cluster, or one user's web visits to a web app, into separate activity sessions or visits. Must be greater than `0`. |
| `KUBECTL_ACTIVITY_MAX_SECONDS` | `14400` | Hard cap on the span of one activity session or web visit. Bounds long-lived clients (`k9s`, `kubectl get -w`, CI polling, a page that polls) that never leave a gap. Must be greater than or equal to `KUBECTL_ACTIVITY_GAP_SECONDS`. |

There are no web-specific or PostgreSQL-specific settings. PostgreSQL ingest needs no configuration: category-keyed `pg.*` lines are accepted as sent. `KUBECTL_ACTIVITY_GAP_SECONDS` and `KUBECTL_ACTIVITY_MAX_SECONDS` also govern web visits, and the name is historical. They must satisfy `0 < gap <= max`. If they do not, the service refuses to start and the error names both values. Both are listed in `.env.example`.
