## When detection runs

Detection runs **live** — on **every append** as chunks arrive, and once more at
seal — so findings and a session's risk appear while it is still in progress (see
the file-first session lifecycle in
[Session lifecycle: provisional → complete (file-first)](Architecture#session-lifecycle-provisional--complete-file-first)).
Each pass re-scans the recording-so-far and replaces that session's findings
(idempotent), so there are never duplicates. Granularity is per Gateway flush, not
per keystroke; a command split across a not-yet-received chunk is flagged as soon
as the chunk carrying the rest of it arrives.

Detection is gated by `DETECTION_ENABLED` (default `true`) and any scan failure is
swallowed — the `.cast` is already on disk, so a failed pass only forfeits findings
for that pass, never a playable recording (only the exception type is logged). The
**content-search sidecar** (`<conn_id>.txt.enc`) is written only at seal, so
keyword/regex content search covers sealed sessions; findings and risk badges are
available live. The sidecar is written by the same scan, so with
`DETECTION_ENABLED=false` no sidecar is written for new sessions and content
search finds nothing in them. A session reopened by a late chunk keeps the sidecar
from its earlier seal until it seals again.

Each rule is evaluated against the ANSI-stripped plaintext rendering of the
recording: only output (`"o"`) events, with escape sequences, carriage returns and
other control characters removed. A rule that matches produces exactly one
finding, carrying the replay offset of its **earliest** match, so seek-to-finding
lands on the first occurrence. Rules run in declaration order, and findings are
stored in that order.

## Built-in detection rules

The rule set is built in for v1. Recordings are scanned against two categories —
**dangerous-command** (what the operator did) and **secret-exposure** (what appeared
on screen). Kubectl API requests have their own rules, listed [below](Detection-Rules#kubectl-api-rules).
Severity ranks `critical > high > medium > low`; a session's headline severity is
the highest among its findings. No built-in rule currently uses `low`.

Command rules are matched case-insensitively. Secret-token rules are
case-sensitive so token fidelity (`AKIA…`, `ghp_…`, `eyJ…`, `hvs.…`) is preserved
(the exception is `generic-secret-assign`, which is case-insensitive). There are 21
built-in recording rules: 14 in `dangerous-command` and 7 in `secret-exposure`. The
**Label** is what the UI, the rule multiselect and the CSV export show; the **Rule**
id is what `rule_ids` filters and the `findings` table store.

### Dangerous commands

Category `dangerous-command`.

| Rule | Severity | Label | Flags |
| --- | --- | --- | --- |
| `recursive-delete` | high | Recursive delete (rm -rf) | `rm` with `r` and `f` in one short-flag group (`-rf`, `-fr`, `-Rf`, `-rfv`) |
| `pipe-to-shell` | critical | Pipe download to shell | `curl`/`wget … \| sh`, `bash`, or `sudo sh`/`sudo bash` (download piped to a shell) |
| `chmod-777` | medium | World-writable chmod 777 | `chmod 777` (world-writable) |
| `raw-disk-write` | high | Raw disk write (dd) | `dd … of=/dev/…` (raw write to a block device) |
| `mkfs` | high | Filesystem format (mkfs) | `mkfs`/`mkfs.<fs>` (formatting a filesystem) |
| `fork-bomb` | critical | Fork bomb | the classic `:(){ :\|:& };:` fork bomb |
| `reverse-shell` | critical | Reverse shell | `nc … -e …` or any `/dev/tcp/…` redirection |
| `base64-pipe-shell` | critical | base64 decode to shell | `base64 -d … \| sh` (decode-and-run) |
| `kubectl-delete` | high | kubectl delete | `kubectl … delete …` |
| `kubectl-drain` | high | kubectl drain/cordon | `kubectl … drain`/`cordon` |
| `kubectl-secret` | high | kubectl access secret | `kubectl … secret…` (reading/handling secrets) |
| `iptables-flush` | medium | Firewall flush (iptables -F) | `iptables … -F` (flushing firewall rules) |
| `history-clear` | medium | Shell history cleared | `history -c` or redirecting over `~/.bash_history` |
| `privilege-change` | high | Account/privilege change | `useradd`/`usermod`/`passwd`/`visudo`/`sudo su` |

### On-screen secrets

Category `secret-exposure`.

| Rule | Severity | Label | Flags |
| --- | --- | --- | --- |
| `aws-key` | critical | AWS access key on screen | AWS access key id (`AKIA` + 16 chars) |
| `private-key` | critical | Private key block | a PEM private-key header (`-----BEGIN … PRIVATE KEY-----`, optionally `RSA`/`EC`/`OPENSSH`/`DSA`/`PGP`) |
| `github-token` | critical | GitHub token | GitHub PAT (`ghp_` + 36 chars) |
| `slack-token` | high | Slack token | Slack token (`xox[baprs]-…`) |
| `jwt` | medium | JWT on screen | a JWT (`eyJ…` three dot-separated base64url segments) |
| `vault-token` | critical | Vault token | HashiCorp Vault token (`hvs.…`) or `VAULT_TOKEN=…` |
| `generic-secret-assign` | medium | Secret assigned inline | an inline assignment like `password=`/`passwd=`/`secret=`/`api_key=`/`token=` followed by at least 6 non-space characters |

**Matching notes.** These follow from the patterns in
[`detect.py`](https://github.com/Twingate-Solutions/gatorcast/blob/main/src/gatorcast/pipeline/detect.py); the cases below were checked
against the compiled patterns.

- `recursive-delete` does not match separate flags (`rm -r -f`) or long options
  (`rm --recursive --force`).
- `pipe-to-shell` matches `sh` and `bash` only, not other shells such as `zsh`.
- `chmod-777` does not match `0777`.
- `privilege-change` matches the word `passwd` anywhere, so `cat /etc/passwd` is
  flagged.
- `generic-secret-assign` requires `=` with no space before it, so `token: abc123456`
  does not match.
- Rules that pair a command with a later argument or pipe (`pipe-to-shell`,
  `raw-disk-write`, the `nc -e` form of `reverse-shell`, `base64-pipe-shell`,
  `iptables-flush` and the `kubectl-*` rules) match within a single line and do not
  span a line break.

> **Findings never carry the matched text.** A finding records only the rule id,
> category, severity, and replay offset. To see the actual content, an authorized
> operator scrubs to that offset in the player. This keeps the findings index
> (and any CSV export) free of the very secrets it points at.

### kubectl API rules

Each stored kubectl API request is checked on its method and URL path when it is
ingested (gated by `DETECTION_ENABLED`). The path is normalized (fragment dropped,
unquoted once, repeated `/` collapsed, trailing `/` stripped) and lower-cased before
matching, so encoded or oddly shaped variants such as `%73ecrets` or `exec/` still
match. The query string is never matched. The method is compared case-insensitively.
Findings use the category `kube-api`, carry no replay offset, and, like recording
findings, never carry the URL. Each matching rule yields one finding per request.

| Rule | Severity | Label | Flags |
| --- | --- | --- | --- |
| `kube-delete` | high | Kubernetes resource delete | any `DELETE` request |
| `kube-secrets` | high | Kubernetes secret access | any request, of any method including `GET`, to a `…/secrets` or `…/secrets/<name>` path |
| `kube-evict` | high | Pod eviction (drain) | `POST …/pods/<name>/eviction` (drain) |
| `kube-cordon` | medium | Node patched (cordon/uncordon) | `PATCH /api/v1/nodes/<name>` (cordon/uncordon; any patch to the node object, not only cordon) |
| `kube-exec` | medium | Pod exec/attach | `…/pods/<name>/exec` or `…/attach` |
| `kube-node-proxy-exec` | high | Node proxy exec/run/attach | `…/nodes/<name>/proxy/exec`, `run` or `attach` |

The node-proxy rule works on stored URLs because `classify` keeps
`/nodes/<name>/proxy/<exec|run|attach>` as the stored path prefix and drops the
rest of a proxy path and its query.

API findings are stored in `api_findings` and appear on the system's kubectl
activity page, in the dashboard card, and on kubectl command rows in search and the
CSV export. A command's findings are those of all its requests; its severity is the
highest among them. Search filters `severity`, `max_severity`, `has_findings`,
`category=kube-api` and `rule_ids` (the `kube-*` ids) evaluate them.

### Detection scope

Detection applies to **recordings and Kubernetes requests only**. Web requests and PostgreSQL database sessions are not evaluated: database sessions have no findings, finding filters match no database row, and the page says "Database sessions are not evaluated by detection rules."

- **The six `kube-api` rules run on Kubernetes requests only.** Each API rule carries the resource types it applies to (`ApiRule.resource_types`, default `KUBERNETES`). The assembler runs the rules on a request stored under the Kubernetes policy: a connection whose type is `KUBERNETES`, a connection whose start line was processed without a type, or a request that arrived before its start line. A `DELETE` or a `…/secrets` path on a web app produces no finding.
- **Web requests produce no findings.** No built-in rule evaluates them, so web rows carry no findings, no severity and no finding count, and nothing from them reaches `api_findings`. A request that arrived before its start line is checked as a Kubernetes request; if its start line then says `WEB_APP`, the request becomes a web request and its `kube-api` findings are deleted.
- **Kubectl discovery applies to kubectl rows only.** The rule that hides `GET /api`, `/apis/…`, `/openapi/…` and `/version` by default is part of the kubectl source. A web app's `GET /api` is an ordinary request, and the `discovery` parameter is ignored for web connections.
- **Findings filters return no web rows.** `has_findings=true`, `severity`, `max_severity`, `category` and `rule_ids` cannot be satisfied by a web connection, so under `type=any` or `type=web` the web kind returns nothing and the page shows the notice "Web connections are not evaluated by detection rules." `has_findings=false` matches every web connection.
- **`DETECTION_ENABLED=false`** changes nothing for web, since it never had findings.

Candidate web rules (not built): suspicious admin paths (`/admin`, `/wp-admin`, `/actuator`, `/.env`, `/.git`), bursts of 401/403 from one user on one app, mass `DELETE`s in a visit, any request to an app with a plaintext or unverified upstream, and non-standard methods such as `TRACE`. They are tracked in the technical plan's backlog.

### Testing the rules

The repo includes [`scripts/seed_demo.py`](https://github.com/Twingate-Solutions/gatorcast/blob/main/scripts/seed_demo.py), which posts a
set of synthetic sessions that, between them, trip **every** one of the 21 built-in
recording rules, plus a clean session and a negative-control session of
look-alike-but-safe commands (e.g. `rm` without `-rf`, `chmod 755`, `kubectl get`)
that must produce zero findings. It is the quickest way to populate the dashboard
and confirm both detection and the absence of false positives. Because the detector
scans on-screen output, simply `echo`-ing a dangerous string is enough to trip a
rule — nothing destructive ever runs.

The script posts to `http://127.0.0.1:8080/ingest` with the bearer token
`test-ingest-token`, so run the service with `INGEST_TOKEN=test-ingest-token` (or
edit `BASE` and `TOKEN` at the top of the script). Each session ends with a close
event, so it seals immediately and is also searchable by content. The script
posts web-app request lines (seven demo `WEB_APP` apps) but no Kubernetes API-request audit lines, so it does not exercise the
[kubectl API rules](Detection-Rules#kubectl-api-rules), and web traffic is not evaluated by any rule. Those are covered by
[`tests/test_detect.py`](https://github.com/Twingate-Solutions/gatorcast/blob/main/tests/test_detect.py), which has a positive and a
negative case for each of the six API rules (including encoded, fragment and
query-string variants) and for a subset of the recording rules:

```bash
pytest tests/test_detect.py
```

For a full walkthrough — running the test suite, seeding demo data, and the exact
paste-ready text to trip each rule by hand — see [Testing](Testing).

## Findings model

Findings are rows, not stored text. Two tables hold them:

| Table | For | Columns |
| --- | --- | --- |
| `findings` | Recordings | `id`, `conn_id`, `rule_id`, `category`, `severity`, `label`, `offset_seconds`, `created_at` |
| `api_findings` | kubectl API requests (never web requests) | `id`, `request_id` (foreign key, `ON DELETE CASCADE`), `rule_id`, `category` (always `kube-api`), `severity`, `label`, `created_at` |

- **Categories:** `dangerous-command`, `secret-exposure` (recordings) and `kube-api` (API requests).
- **Severity:** `critical`, `high`, `medium`, `low`, ranked 4 to 1.
- **Offset:** a recording finding's `offset_seconds` is the replay time of the rule's earliest match. It is `NULL` for API findings, and for a recording with no output events.
- **Replace, not append.** Each scan deletes the session's rows and inserts the current set, so re-running a scan, a live pass and the seal pass never produce duplicates. A purge deletes a session's findings with it.
- **Session summary.** After each scan the session row is updated with `finding_count` and `max_severity` (the highest severity, or `NULL` with no findings). Lists, the dashboard, the search filters and the risk sort read these columns instead of joining.
- **Read order.** A session's findings are listed by offset ascending, `NULL` offsets last.
- **API findings** are written in the same transaction as their request, so a redelivered audit line can never leave a request without the findings it should have had. They have no per-request summary column; the activity page and the dashboard aggregate them on read.
- **No matched text, ever.** A finding stores the rule id, label, category, severity and offset. Nothing from the recording or the URL is copied into it.

## Detecting on pre-existing recordings

With `BACKFILL_ON_STARTUP=true` (default) **and** `DETECTION_ENABLED=true`, a
throttled background pass on startup builds sidecars + findings for sealed
recordings (`complete` or `error`) that have no sidecar, such as recordings that
predate this feature, or that were stored while `DETECTION_ENABLED` was off, so
search and flags work across your whole history. If `DETECTION_ENABLED=false`, the
backfill does not run, whatever `BACKFILL_ON_STARTUP` says.

For each such session the pass reads the `.cast` (decrypting if needed), writes the
sidecar, runs the recording rules, and stores the findings and the session's
`finding_count` and `max_severity`. Details:

- **Idempotent.** A session that already has a sidecar is skipped, so a second run processes nothing.
- **Resilient.** A missing `.cast` is skipped. Any other failure on one recording is logged by exception type and the pass continues.
- **Throttled.** It yields to the event loop after every session and logs progress every 50 sessions, so it does not contend with live ingestion.
- **Not for API requests.** kubectl API findings are written when each request is ingested, so the backfill does not touch them.
- **After enabling encryption.** A backfill read of a plaintext recording fails the encryption format check and is logged and skipped (see the fresh-start note in [Encryption at Rest](Encryption-at-Rest)).

The pass runs once per startup, in the background, and is cancelled on shutdown.
