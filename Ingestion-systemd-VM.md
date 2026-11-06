## 2. systemd on a VM

**Setup.** The Gateway runs as a native **systemd** service on a Linux VM —
however you installed it (commonly as a unit named `twingate-gateway`). Its
stdout/stderr is captured by **journald** under the identifier `gateway`. Nothing
forwards it off-box yet — that's this section.

> The single gotcha: to forward you must **read journald**. Pointing rsyslog at
> the journal with `imjournal` fails on some hosts (notably LXC containers) where
> rsyslog drops privileges and can no longer read the journal — it silently ships
> nothing. The robust options below either read the journal **as root** or avoid
> the journal entirely.

### 2.1 journald → HTTP shipper (recommended; self-contained)

A small, dependency-free shipper that follows the Gateway's journald output and
POSTs each line to Gatorcast. This is the simplest reliable path. It reads the
journal **as root** (via the unit below), which is what makes it work even on
hosts where rsyslog's privilege-drop cannot read the journal (notably LXC).

The three files below are all you need — copy them onto the VM.

**`/usr/local/bin/journald-http-shipper.sh`** (`chmod 755`):

```bash
#!/usr/bin/env bash
# Follow the Twingate gateway's journald output and POST each line to Gatorcast.
# Config comes from the EnvironmentFile in the unit below.
set -euo pipefail

: "${LOG_ENDPOINT:?set LOG_ENDPOINT (e.g. https://gatorcast.internal:8080/ingest)}"
JOURNAL_ID="${JOURNAL_ID:-gateway}"
CONTENT_TYPE="${CONTENT_TYPE:-application/x-ndjson}"
AUTH_TOKEN="${AUTH_TOKEN:-}"

post_line() {
    local line="$1"
    if [[ -n "$AUTH_TOKEN" ]]; then
        curl -sS -m 10 -X POST "$LOG_ENDPOINT" \
            -H "Authorization: Bearer ${AUTH_TOKEN}" \
            -H "Content-Type: ${CONTENT_TYPE}" \
            --data-binary "$line" >/dev/null
    else
        curl -sS -m 10 -X POST "$LOG_ENDPOINT" \
            -H "Content-Type: ${CONTENT_TYPE}" \
            --data-binary "$line" >/dev/null
    fi
}

# -o cat = emit only the raw MESSAGE (the gateway's JSON); -f = follow;
# --since now = forward only new lines. For gap-free delivery across restarts,
# replace "--since now" with "--cursor-file=/var/lib/journald-http-shipper/cursor"
# (create that directory first).
journalctl -t "$JOURNAL_ID" -o cat -f --since now | while IFS= read -r line; do
    [[ -z "$line" ]] && continue
    if ! post_line "$line"; then
        printf '%s: POST to %s failed, dropped one line\n' "${0##*/}" "$LOG_ENDPOINT" >&2
    fi
done
```

**`/etc/journald-http-shipper.env`** (`chmod 600` — it holds the token):

```ini
LOG_ENDPOINT=https://gatorcast.internal.example.com:8080/ingest
AUTH_TOKEN=<your INGEST_TOKEN>
JOURNAL_ID=gateway
CONTENT_TYPE=application/x-ndjson
```

**`/etc/systemd/system/journald-http-shipper.service`**:

```ini
[Unit]
Description=Ship Twingate gateway journald logs to Gatorcast
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=root
EnvironmentFile=/etc/journald-http-shipper.env
ExecStart=/usr/local/bin/journald-http-shipper.sh
Restart=always
RestartSec=5
NoNewPrivileges=yes

[Install]
WantedBy=multi-user.target
```

Enable it:

```bash
sudo systemctl daemon-reload && sudo systemctl enable --now journald-http-shipper
```

Start the shipper **before** driving a test session — it forwards only new lines
(`--since now`). Verify:

```bash
systemctl status journald-http-shipper --no-pager
journalctl -u journald-http-shipper -f   # quiet unless a POST fails
```

> **⚠️ journald has two limits that silently break large recordings.** This path routes recordings through journald, and asciicast chunks can be big — a busy shell, and especially a full-screen TUI (`btop`, `top`, `htop`, `watch`, `vim`), emits large, rapid frames. Two journald defaults bite:
>
> 1. **`LineMax` (default 48 KB)** — journald splits any single log line longer than this into multiple entries. Each fragment is only a piece of a JSON object, so it fails to parse: Gatorcast drops it (`event=normalize.drop reason=unparseable`) and the recording never assembles. The recording never appears: the connection stays a hidden pending connection and, after `SESSION_MAX_IDLE_SECONDS` with no valid chunks (and no API audit lines), becomes a visible **`error`** session with no recording.
> 2. **Rate limiting (`RateLimitIntervalSec` / `RateLimitBurst`)** — under a firehose (a repainting TUI), journald *drops* entries entirely once the burst is exceeded. You'll see `Suppressed N messages` in the journal and gaps in `asciicast_sequence_num`.
>
> **Quick check on the Gateway host** (as root) — reproduce a heavy session, then look for lines pinned at exactly the 48 KB cap:
>
> ```bash
> sudo journalctl -t gateway -o cat --since -3min \
>   | python3 -c 'import sys; [print("len", len(l)) for l in sys.stdin.buffer.read().split(b"\n") if l.strip()]' \
>   | sort | uniq -c | sort -rn | head
> ```
>
> Any cluster at **49152** = journald truncating. Also grep for drops: `sudo journalctl --since -20min | grep -iE "suppressed|rate.?limit"`.
>
> **Fix — raise both in `/etc/systemd/journald.conf`:**
>
> ```ini
> LineMax=4M              # comfortably exceed the Gateway's largest flush
> RateLimitBurst=0        # disable rate limiting (or set a high value)
> ```
>
> then `sudo systemctl restart systemd-journald && sudo systemctl restart journald-http-shipper` (restarting journald drops the shipper's `-f` follow, so bounce the shipper too).
>
> **Better for high-volume / TUI recording:** don't route recordings through journald at all — use **[§2.4](Ingestion-systemd-VM#24-lxc--privilege-drop-fallback--redirect-stderr-to-a-file-tail-with-imfile)** (stderr → file → `imfile`), which has neither a line cap nor a rate limit. If you expect people to run `btop`-class tools over recorded sessions, prefer [§2.4](Ingestion-systemd-VM#24-lxc--privilege-drop-fallback--redirect-stderr-to-a-file-tail-with-imfile) regardless of host type.

### 2.2 rsyslog `imjournal` → `omhttp` (HTTP, where rsyslog *can* read the journal)

Use this if you already standardize on rsyslog and the host is **not** an LXC
container with privilege-drop. Drop into `/etc/rsyslog.d/50-gatorcast.conf`:

```rsyslog
module(load="imjournal" StateFile="imjournal.state")
module(load="omhttp")

# Forward only the Gateway's own lines; ship the raw MESSAGE (the JSON) verbatim.
template(name="gw_raw" type="string" string="%msg%\n")

if ($programname == "gateway") then {
    action(
        type="omhttp"
        server="gatorcast.internal.example.com"
        serverport="8080"
        restpath="ingest"
        template="gw_raw"
        httpheaderkey="Authorization"
        httpheadervalue="Bearer <your INGEST_TOKEN>"
        httpcontenttype="application/x-ndjson"
        action.resumeRetryCount="-1"
        queue.type="LinkedList"
        queue.saveOnShutdown="on"
        batch="on"
        batch.maxsize="100"
        batch.timeout="5000"
    )
    stop
}
```

```bash
sudo systemctl restart rsyslog
```

The `queue.*` settings give you durable buffering and retry — a real advantage of
the rsyslog path over the simple shipper. The `batch.*` settings post up to 100
lines (or every 5 s) in one NDJSON request rather than one request per line;
Gatorcast's `/ingest` accepts the batch and processes it line-by-line. Exact
`omhttp` parameter names vary by rsyslog version; verify with `rsyslogd -v` and
the `omhttp` docs if it doesn't start.

### 2.3 rsyslog `imjournal` → `omfwd` (Syslog TCP door)

If you'd rather use Gatorcast's syslog TCP listener (no token to manage; gate by
network position):

```rsyslog
module(load="imjournal" StateFile="imjournal.state")

if ($programname == "gateway") then {
    action(
        type="omfwd"
        target="gatorcast.internal.example.com"
        port="6514"
        protocol="tcp"
        template="RSYSLOG_SyslogProtocol23Format"
        TCP_Framing="octet-counted"
        action.resumeRetryCount="-1"
        queue.type="LinkedList"
        queue.saveOnShutdown="on"
    )
    stop
}
```

`octet-counted` framing is preferred — it cannot be confused by any byte in the
payload. Gatorcast also accepts newline-delimited frames (`TCP_Framing="traditional"`),
detecting the framing per message. It skips the `<PRI>…` syslog header automatically by
parsing the JSON from the first `{`. Set `port` to the published syslog port, and note that the
shipped `docker-compose.yml` binds it to `127.0.0.1` only (see [§1.2](Ingestion-Gateway-Logs#12-the-two-front-doors)).

### 2.4 LXC / privilege-drop fallback — redirect stderr to a file, tail with `imfile`

Use this when the host is an LXC container and rsyslog can't read the journal —
**or whenever you expect large / high-rate recordings** (full-screen TUIs like
`btop`, verbose build output). Tailing a file sidesteps both journald limits
called out in [§2.1](Ingestion-systemd-VM#21-journald--http-shipper-recommended-self-contained) (the 48 KB `LineMax` line cap and rate-limit drops), so it is
the sturdiest transport for chunky sessions. Add a drop-in to the Gateway unit so
its output also lands in a plain file:

```bash
sudo systemctl edit twingate-gateway
```

```ini
[Service]
StandardError=append:/var/log/twingate-gateway.log
StandardOutput=append:/var/log/twingate-gateway.log
```

Then tail that file with rsyslog `imfile` and forward via `omhttp` ([§2.2](Ingestion-systemd-VM#22-rsyslog-imjournal--omhttp-http-where-rsyslog-can-read-the-journal)) or
`omfwd` ([§2.3](Ingestion-systemd-VM#23-rsyslog-imjournal--omfwd-syslog-tcp-door)):

```rsyslog
module(load="imfile")
input(type="imfile"
      File="/var/log/twingate-gateway.log"
      Tag="gateway"
      Severity="info"
      Facility="local0")
```

Trade-off: you lose clean `journalctl -u twingate-gateway` for the unit's stdout.

### 2.5 Vector (durable buffering, multi-destination)

Use Vector (or Fluent Bit) when you also ship these logs elsewhere or need
on-disk buffering with retry. Vector reads journald natively and runs as root.

`/etc/vector/vector.yaml`:

```yaml
sources:
  gateway_journal:
    type: journald
    include_units: ["twingate-gateway.service"]

transforms:
  gateway_only:
    type: filter
    inputs: ["gateway_journal"]
    condition: '.SYSLOG_IDENTIFIER == "gateway"'

sinks:
  gatorcast:
    type: http
    inputs: ["gateway_only"]
    uri: "https://gatorcast.internal.example.com:8080/ingest"
    method: post
    encoding:
      codec: text          # forward the raw Gateway JSON line as-is
    framing:
      method: newline_delimited
    request:
      headers:
        Authorization: "Bearer <your INGEST_TOKEN>"
        Content-Type: "application/x-ndjson"
    buffer:
      type: disk
      max_size: 268435488
```

> Vector's journald `message` field is the Gateway's JSON line. The `text` codec
> forwards it verbatim, which is what Gatorcast wants. Do not switch to the `json`
> codec: Vector then wraps the line as `{"message":"<line>",…}`, and Gatorcast only
> unwraps a `{"log":"<line>"}` envelope, so every line would be dropped as noise.
