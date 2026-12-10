## 8. Quick manual test (curl)

Before wiring any shipper, confirm the door works end-to-end. This is also how
you smoke-test connectivity from the Gateway host itself.

```bash
# A minimal valid session: start event, one recording chunk, close event.
curl -sS -X POST "https://gatorcast.internal.example.com:8080/ingest" \
  -H "Authorization: Bearer <your INGEST_TOKEN>" \
  -H "Content-Type: application/x-ndjson" \
  --data-binary $'{"logger":"gateway","message":"Authenticated connection","conn_id":"test-001","resource_address":"demo-host","user":{"username":"you@corp"}}\n{"logger":"gateway.audit","conn_id":"test-001","asciicast_sequence_num":0,"asciicast":"{\\"version\\":2,\\"width\\":80,\\"height\\":24,\\"timestamp\\":1718700000}\\n[0.5,\\"o\\",\\"hello from gatorcast\\\\r\\\\n\\"]\\n","user":{"username":"you@corp"}}\n{"logger":"gateway","message":"Connection closed","conn_id":"test-001"}'
```

A `200` with a JSON body means the request was authenticated and read; it does not mean
every line was kept. Read the body. For the request above it should look like this, with all
three lines accepted:

```json
{"accepted":3,"dropped":0,"accepted_by_kind":{"RecordingChunk":1,"SessionEnd":1,"SessionStart":1},"dropped_by_reason":{},"noise_by_logger":{},"noise_by_category":{}}
```

A non-zero `dropped` says why (`dropped_by_reason`) and, for `noise`, under which logger
(`noise_by_logger`) and, for a category-keyed line, which category (`noise_by_category`). A `401` means the bearer token is missing or wrong. If the session does
not appear, check the counts first, then Gatorcast's logs for `normalize.drop` (a line that
is not a JSON object) and the `ingest.http` line for the batch.

The same test with Gateway 2.0.0 logger names (`system` for the start line,
`session_recording` for the chunk) is accepted the same way. Use it to confirm a Gatorcast
upgrade before you move a Gateway to 2.0.0:

```bash
curl -sS -X POST "https://gatorcast.internal.example.com:8080/ingest" \
  -H "Authorization: Bearer <your INGEST_TOKEN>" \
  -H "Content-Type: application/x-ndjson" \
  --data-binary $'{"logger":"system","message":"Authenticated connection","conn_id":"test-002","resource_address":"demo-host-2","user":{"username":"you@corp"}}\n{"logger":"session_recording","conn_id":"test-002","asciicast_sequence_num":0,"asciicast":"{\\"version\\":2,\\"width\\":80,\\"height\\":24,\\"timestamp\\":1718700000}\\n[0.5,\\"o\\",\\"hello from gateway 2.0.0\\\\r\\\\n\\"]\\n","user":{"username":"you@corp"}}'
```

Expect `"accepted":2` and `"RecordingChunk":1,"SessionStart":1`. On a Gatorcast older than
0.6.0 the same request returns success with nothing stored.

The same test with a **category-keyed** recording line (Gatorcast 0.7.0 and later) has no `logger`,
carries `category`, `version` and `asciicast_final`, and ends the recording with `"asciicast_final":true`
instead of a `Connection closed` line. The start line stays logger-keyed. The third line is a
category-keyed SSH audit event, which Gatorcast drops as noise on purpose. A heredoc keeps the JSON
readable:

```bash
curl -sS -X POST "https://gatorcast.internal.example.com:8080/ingest" \
  -H "Authorization: Bearer <your INGEST_TOKEN>" \
  -H "Content-Type: application/x-ndjson" \
  --data-binary @- <<'EOF'
{"logger":"system","message":"Authenticated connection","conn_id":"test-003","resource_type":"SSH","resource_address":"demo-host-3","user":{"username":"you@corp"}}
{"category":"session_recording","version":"1","conn_id":"test-003","user":{"username":"you@corp"},"asciicast":"{\"version\":2,\"width\":80,\"height\":24,\"timestamp\":1718700000}\n[0.5,\"o\",\"hello from a category-keyed line\\r\\n\"]","asciicast_sequence_num":1,"asciicast_final":true}
{"category":"audit","event":"SSH connection closed","version":"1","conn_id":"test-003"}
EOF
```

Expect this body, with the `SSH connection closed` line counted under `noise_by_category`:

```json
{"accepted":2,"dropped":1,"accepted_by_kind":{"RecordingChunk":1,"SessionStart":1},"dropped_by_reason":{"noise":1},"noise_by_logger":{"missing":1},"noise_by_category":{"audit":1}}
```

The recording `test-003` is complete as soon as it is processed, because `asciicast_final` seals it.
On a Gatorcast older than 0.7.0 the same request stores only the pending connection, which
expires to a failed-connection row.

The start line creates a hidden pending connection, and the chunk promotes it to a
session. The recording is written to disk and playable as soon as its chunk is
processed. The trailing close event seals it to *complete* immediately. The stock
Gateway does not log a close event; its real end signal is a recording chunk whose
`message` is `"session finished"` (emitted by the recorder on session stop) or, on a
category-keyed line, `"asciicast_final": true`, which also seals the recording. With neither, the recording still seals via the idle
backstop after `SESSION_MAX_IDLE_SECONDS` (default 1 h), and a later chunk reopens it.

To smoke-test web-app ingestion, send a `WEB_APP` start line (with a `gwops` object) and one
request on the same `conn_id`. The system `wiki.example.test` then appears in `/systems` with a
`Web` badge and a configured `HTTPS` badge, and `/search?type=web` lists the connection:

```bash
curl -sS -X POST "https://gatorcast.internal.example.com:8080/ingest" \
  -H "Authorization: Bearer <your INGEST_TOKEN>" \
  -H "Content-Type: application/x-ndjson" \
  --data-binary $'{"logger":"gateway","message":"Authenticated connection","conn_id":"web-test-001","ts":"2026-10-08T12:00:00.000Z","resource_type":"WEB_APP","resource_address":"wiki.example.test","user":{"id":"u-1","username":"you@corp"},"gwops":{"schema":1,"gateway_id":"R2F0ZXdheToxMjk0","match":"exact","app":"wiki","managed":true,"downstream_tls":"tls13","downstream_port":443,"upstream_tls":"verify_full","upstream_port":443}}\n{"logger":"gateway.audit","message":"API request completed","conn_id":"web-test-001","request_id":"3f2b8c1e-9d4a-4c7b-8e2f-6a1b0c9d8e7f","ts":"2026-10-08T12:00:00.250Z","requested_at":"2026-10-08T12:00:00.200Z","method":"GET","url":"/report?month=09","user":{"id":"u-1","username":"you@corp"},"request":{"headers":{"User-Agent":["curl/8.0"]}},"response":{"status_code":200}}'
```

The stored URL is `/report?month=…(2)`: the query value is masked and the path is not.
Use a current `ts` (or `?window=all` on the dashboard) so the connection falls inside the
default 30-day window. For a fuller data set, `scripts/seed_demo.py` posts seven demo web apps
(see [2. Seeding demo data](Testing#2-seeding-demo-data)).

To replay actual Gateway journald output through the door for a realistic test:

```bash
journalctl -t gateway -o cat --since "10 min ago" \
  | curl -sS -X POST "https://gatorcast.internal.example.com:8080/ingest" \
      -H "Authorization: Bearer <your INGEST_TOKEN>" \
      -H "Content-Type: application/x-ndjson" \
      --data-binary @-
```

Or stream a growing file line-by-line (one POST per line — testing only, no
batching or retry):

```bash
tail -F gateway.log | while IFS= read -r line; do
  curl -sS -X POST "https://gatorcast.internal.example.com:8080/ingest" \
    -H "Authorization: Bearer <your INGEST_TOKEN>" \
    -H "Content-Type: text/plain" \
    --data-binary "$line"
done
```

For anything beyond a smoke test, use one of the [shipper recipes](Ingestion-Overview#10-picking-a-recipe) — they
give you batching, buffering, and retry that a bare `curl` loop does not.
