How Gateway log lines reach Gatorcast: the two front doors, the `/ingest` response, and which recipe page fits your deployment. The recipe pages collect worked examples for the deployment shapes seen in the field: bare systemd VMs, Terraform-provisioned cloud instances (AWS / GCP / Azure), Docker, and Kubernetes.

> **Scope note.** Gatorcast is push-based and transport-agnostic. It never
> reaches back into the Gateway. Every recipe is some variation on the same
> job: **capture the Gateway's stdout/stderr JSON and ship each line to one of
> Gatorcast's two front doors.** What changes between recipes is only *how the
> logs are captured* on that particular platform.

Gatorcast is push-only: it exposes two front doors and waits. Both feed the same pipeline, and the Gateway's log lines are the same on either.

| Door | Where | Auth |
| --- | --- | --- |
| HTTP | `POST /ingest` on `HTTP_PORT` | `Authorization: Bearer <INGEST_TOKEN>` |
| Syslog TCP | `SYSLOG_TCP_PORT` (`6514`) | None. Bind it to an internal interface only. |

**HTTP.** An `application/json` body is parsed as one document, either a single object or an array of objects. Any other content type (`application/x-ndjson`, `text/plain`) is read as newline-delimited, one JSON object per line. Lines are split on `\n` only (one trailing `\r` is dropped), so a Unicode line separator such as U+2028 inside a header value or terminal output cannot tear a line apart. A line that cannot be parsed, including a non-JSON line such as a Go `http: proxy error` message, is dropped without failing the batch or its other lines. The response is `200` with a JSON body of counts, even when some or all lines were dropped, and `401` when the token is missing or wrong. Shippers that check for `204` must accept any `2xx`. See [The `/ingest` response](Ingestion-Overview#the-ingest-response). The app sets no body-size limit; set one at your proxy (see [Deployment Behind a Reverse Proxy](Reverse-Proxy-Deployment)).

**Syslog TCP.** TCP only; UDP is never accepted, because asciicast lines are multi-KB and must not be truncated. Octet-counted (RFC 6587) and newline-delimited framing are both accepted and detected per message. A frame over 16 MiB closes the connection, at most 128 connections are served at once, and a connection idle for 5 minutes is closed.

**Both doors** strip a syslog `<PRI>` header and unwrap a Docker `{"log": "...", "stream": "..."}` envelope before parsing. The envelope is unwrapped only when the outer object has neither a `logger` nor a `category` key, so a wrapper that carries its own `category` is not unwrapped (it is counted as `noise_by_category.other`). After that, only four kinds of line are kept: recording chunks, `Authenticated connection` lines, request audits (Kubernetes and web-app requests alike, including the newest Gateway builds' `http.*` events), and PostgreSQL audit events. Everything else is dropped by design, and counted (see below).

## Supported Gateway versions

Gateway 2.0.0 renamed the loggers. Gatorcast accepts both sets of names, so a fleet that mixes Gateway versions works.

| Line | Preview Gateway (before 2.0.0) | Gateway 2.0.0 |
| --- | --- | --- |
| Recording chunk | `gateway.audit` | `session_recording` |
| HTTP request audit (Kubernetes and web app) | `gateway.audit` | `audit` |
| Connection start (`Authenticated connection`) | `gateway` | `system` |

2.0.0 SSH recordings arrive in segments (a chunk about every 256 KB or 5 minutes, then a final `session finished` chunk) and are reassembled the same way as Kubernetes recordings. 2.0.0 SSH audit events and the Gateway's service and proxy-error lines are dropped.

**Upgrade Gatorcast before you upgrade the Gateway or gwops to 2.0.0.** A Gatorcast older than 0.6.0 drops every 2.0.0 line and still answers `2xx`, and gwops treats any `2xx` as delivered, so those lines are lost with no error. See [Upgrading to 0.6.0](Upgrading#upgrading-to-060-gateway-200).

## Line formats: logger-keyed and category-keyed

Gatorcast 0.7.0 and later accepts two line formats and decides which one a line is from its own keys, so one Gateway can send both and a mixed fleet needs no configuration.

| | Logger-keyed | Category-keyed |
| --- | --- | --- |
| Emitted by | Every released Gateway (preview and 2.0.0), and the system lines of newer builds | Newer Gateway builds, for audit and session-recording lines |
| Name key | `logger` | `category` (`audit` or `session_recording`) |
| Event key | `message` | `event` (audit lines only) |
| Schema `version` | not checked | must be `"1"` |
| End of recording | `message` is `session finished` | `asciicast_final` is `true` |

- **A line with a `logger` key is always logger-keyed**, whatever else it carries. Behaviour for these lines is unchanged from 0.6.0.
- **A line with no `logger` key and a `category` key is category-keyed.** On it `message` is never read, and `asciicast_final` is never read on a logger-keyed line. A category-keyed line with a `version` other than `"1"` is counted `rejected`.
- **`Authenticated connection` is still a logger-keyed `system` line** on the newer Gateway builds, so a single Gateway emits both formats.
- **Everything downstream is format-agnostic.** A category-keyed recording chunk or HTTP audit becomes the same event as its logger-keyed twin, so recordings, kubectl activity and web activity are stored the same way.
- **HTTP audit events are stored (Gatorcast 0.9.0, not yet released).** The newest Gateway builds, which no tagged release contains yet, write each HTTP request as `http.request` and `http.response` events, and sometimes `http.disconnect`, instead of one `API request completed` line, and put a nested `resource` object on `Authenticated connection`. Gatorcast 0.9.0 joins the events into the one stored request it kept before; 0.8.0 reads none of them. There is nothing to configure. Gateway 2.0.0 and 2.1.0 are unaffected. See [HTTP audit events](Ingestion-Gateway-Logs#http-audit-events-newest-gateway-builds).
- **PostgreSQL audit lines are stored.** A category-keyed `audit` line whose `event` is `pg.connect`, `pg.disconnect`, `pg.cancel`, `pg.query`, `pg.parse`, `pg.bind`, `pg.execute`, `pg.function_call`, `pg.result` or `pg.ready` becomes a `DbEvent` and is stored in the `db_sessions` and `db_statements` tables and shown as database sessions in the UI (see [PostgreSQL](PostgreSQL)). SQL text and parameters are stored raw (see [Security Model](Security-Model)). A malformed `pg.*` line is counted `rejected`. The `pg.*` events come from Gateway builds from #725 onward, which no release contains yet, so a shipper in front of such a Gateway must forward category-keyed lines (with gwops: `recording.wire_format: gateway` and `recording.ship_postgres: true`).
- **Other category-keyed lines are dropped as noise**: SSH audit events and operational errors, `pg.*` events Gatorcast does not recognise, and any category other than `audit` or `session_recording`.

The line shapes are in [What the Gateway emits](Ingestion-Gateway-Logs#category-keyed-lines-newer-gateway-builds).

**Your shipper has to forward category-keyed lines too.** The recipes on the pages below forward the Gateway's whole stream and need no change. A shipper that filters by logger name does: a gwops whose filter keeps lines by their `logger` key drops them, so every recording and request from a newer Gateway is lost before it reaches Gatorcast. A current gwops decides this with its seed-only `recording.wire_format` setting. `legacy` (the default) sends logger-keyed lines and works with every Gatorcast version. `gateway` sends the Gateway's lines as written and, with these Gateway builds, needs Gatorcast 0.9.0. PostgreSQL audit needs `wire_format: gateway` and `recording.ship_postgres: true`. See [§1.4](Ingestion-Gateway-Logs#14-gwops-filtering-and-the-gwops-object) and [Every connection shows as failed after a Gateway upgrade](Troubleshooting#every-connection-shows-as-failed-after-a-gateway-upgrade).

## The `/ingest` response

A request with a valid token returns `200` and a JSON body of counts. The body never contains line content.

```json
{
  "accepted": 3,
  "dropped": 2,
  "accepted_by_kind": {"ApiRequest": 1, "RecordingChunk": 2},
  "dropped_by_reason": {"noise": 1, "not_json": 1},
  "noise_by_logger": {"other": 1},
  "noise_by_category": {}
}
```

| Field | Meaning |
| --- | --- |
| `accepted` | Lines classified into an event and queued. |
| `dropped` | Non-blank lines that produced no event. |
| `accepted_by_kind` | `accepted`, by event type: `RecordingChunk`, `SessionStart`, `SessionEnd`, `ApiRequest`, `DbEvent` (all ten PostgreSQL events), and from 0.9.0 `HttpRequestHead` and `HttpDisconnect`. An `http.response` counts as `ApiRequest`, so one request from a newer Gateway counts as two accepted lines. |
| `dropped_by_reason` | `dropped`, by reason: `not_json` (not a JSON object), `noise` (valid JSON that is not a kind of line Gatorcast keeps), `rejected` (a recognised recording, audit or start line that was malformed, such as a bad `conn_id` or sequence number, or a category-keyed line with a `version` other than `"1"`; likely a lost recording or request), `classify_error` (an internal error classifying that line), `normalize_error` (an internal error reading that line). |
| `noise_by_logger` | `noise` only, by the line's `logger`: `gateway`, `gateway.audit`, `system`, `audit`, `session_recording`, `missing` (no string `logger`) or `other`. An unknown logger name is never echoed. `rejected` lines are not broken down here. |
| `noise_by_category` | The category-keyed share of `noise`, by the line's `category`: `audit`, `session_recording` or `other` (an unknown or non-string value). A category value is never echoed. Always present, `{}` when empty. These lines have no `logger`, so each is also counted under `missing` in `noise_by_logger`. |

The maps list only non-zero entries, except that `noise_by_category` is always present. Blank lines are not counted. A batch with `accepted` of `0` and `dropped` above `0` delivered nothing. A line whose `logger` or `message` is not a string is counted as `noise` (`missing` when it is the `logger`). One bad line never fails a batch, and a large batch does not stall the web UI or the syslog listener while it is processed. The same counts are logged as one `ingest.http` line per batch. The syslog listener has no response, so it logs an `ingest.syslog` line with the same counts every 1000 messages or 60 seconds, whichever comes first (checked as a message arrives), and again when the connection closes. A long-lived shipper connection is therefore visible while it is open.

Some noise is normal. An unfiltered Gateway stream carries service lines under `gateway` or `system`, 2.0.0 SSH audit events under `audit`, and, from a newer Gateway, SSH audit events under `noise_by_category.audit`. Three signals are not normal:

- **`rejected` above `0`.** The Gateway sent a recognised line that Gatorcast could not parse, so a recording chunk, request or connection start was probably lost. One cause on every version: a client that sends an `X-Connection-Id` with characters outside letters, digits, `_`, `.` and `-`, or longer than 128, has every line of that connection rejected (see [Troubleshooting](Troubleshooting#nothing-is-stored-for-one-connection-and-rejected-counts-it)).
- **High `noise` under a logger you did not expect.** A batch with high `noise` under `other` or `missing`, or noise that suddenly appears under `session_recording` or `gateway.audit` when it did not before, can mean the Gateway changed its log format.
- **`noise_by_category.session_recording` above `0`, or `accepted` flat while `noise_by_category.audit` rises.** A category-keyed recording line that is noise has no string `asciicast`. Rising `audit` noise with nothing accepted usually means the batch holds only SSH events or unrecognised `pg.*` events. If `accepted_by_kind` holds only `SessionStart` (never `RecordingChunk` or `ApiRequest`) and `noise_by_category` stays empty, the shipper is dropping the category-keyed lines before they reach Gatorcast.

See [Recordings missing after a Gateway upgrade](Troubleshooting#recordings-missing-after-a-gateway-upgrade).

For a copy-paste test and shipper recipes (journald, rsyslog, Vector, Docker, Kubernetes), see the recipe pages listed under [Picking a recipe](#10-picking-a-recipe); the curl test is in [§8](Ingestion-Manual-Test#8-quick-manual-test-curl).

## 10. Picking a recipe

| Your Gateway runs as… | Start with |
| --- | --- |
| systemd on a VM (however installed) | [§2.1](Ingestion-systemd-VM#21-journald--http-shipper-recommended-self-contained) journald → HTTP shipper |
| systemd, org standardizes on rsyslog | [§2.2](Ingestion-systemd-VM#22-rsyslog-imjournal--omhttp-http-where-rsyslog-can-read-the-journal) (HTTP) or [§2.3](Ingestion-systemd-VM#23-rsyslog-imjournal--omfwd-syslog-tcp-door) (syslog TCP) |
| systemd on LXC / privilege-drop host | [§2.4](Ingestion-systemd-VM#24-lxc--privilege-drop-fallback--redirect-stderr-to-a-file-tail-with-imfile) stderr-to-file → `imfile` |
| systemd, also shipping logs elsewhere | [§2.5](Ingestion-systemd-VM#25-vector-durable-buffering-multi-destination) Vector |
| Terraform-provisioned cloud VM | [§3](Ingestion-Terraform#3-terraform--aws-ec2) / [§4](Ingestion-Terraform#4-terraform--gcp-compute-engine) / [§5](Ingestion-Terraform#5-terraform--azure-linux-vm) (bakes [§2.1](Ingestion-systemd-VM#21-journald--http-shipper-recommended-self-contained) into boot) |
| a Docker container | [§6](Ingestion-Docker#6-docker--docker-compose-gateway) syslog driver (or Fluent Bit for HTTP) |
| a Kubernetes pod | [§7](Ingestion-Kubernetes#7-kubernetes-eks--aks--gke) Fluent Bit DaemonSet → HTTP |
| wrapped by gwops (web apps, recordings) | [§1.4](Ingestion-Gateway-Logs#14-gwops-filtering-and-the-gwops-object) (gwops ships to `/ingest` itself; give it an `https://` URL) |
| anything — just testing | [§8](Ingestion-Manual-Test#8-quick-manual-test-curl) curl |

Whatever the platform, the contract is identical: **forward the Gateway's
stdout/stderr JSON, line-intact, to `/ingest` or the syslog TCP listener.**
Gatorcast does the rest.
