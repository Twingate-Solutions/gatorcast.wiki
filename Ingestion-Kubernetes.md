## 7. Kubernetes (EKS / AKS / GKE)

**Setup.** The Gateway runs as a pod (e.g. via the Twingate Helm chart) and logs
to stdout, which the kubelet writes to the node's container log files. A node-
level log agent (Fluent Bit as a DaemonSet here) tails those files, keeps only
the Gateway pod's lines, and POSTs them to Gatorcast's HTTP door.

### 7.1 Why this is low-friction

Kubernetes/CRI log records arrive wrapped (`{"log":"<line>","stream":"stdout",…}`).
For CRI-format container logs, the `log` value can also start with a CRI prefix
(`<timestamp> stdout F`, then the line). **Gatorcast unwraps the `{"log":…}` collector envelope
automatically**, and parses the inner line from its first `{`, so you do not need a JSON
parser/decoder filter just to expose the inner Gateway line — forward the record and
Gatorcast recovers it. The unwrap applies only to a top-level `log` string, so do not
rename or nest that field in a Fluent Bit filter.

### 7.2 Scope the agent to the Gateway pod

Match only the Gateway's logs (adjust namespace/labels to your install):

```ini
[INPUT]
    Name              tail
    Tag               gateway.*
    Path              /var/log/containers/*twingate-gateway*_*.log
    Refresh_Interval  5
    Skip_Long_Lines   Off          # asciicast chunks are large — do NOT skip them
    Buffer_Max_Size   2MB
    Mem_Buf_Limit     16MB
```

> `Skip_Long_Lines Off` (and a generous `Buffer_Max_Size`) matters: recording
> chunks are multi-KB and the default would silently drop them.

### 7.3 Output to Gatorcast

```ini
[OUTPUT]
    Name    http
    Match   gateway.*
    Host    gatorcast.internal.example.com
    Port    8080
    URI     /ingest
    Format  json_lines
    Header  Authorization Bearer ${INGEST_TOKEN}
    tls     On
    Retry_Limit  False              # retry forever rather than drop on a blip
```

Wire `INGEST_TOKEN` in as a Kubernetes Secret mounted as an env var on the
DaemonSet. The DaemonSet's pods need network egress to Gatorcast (a
NetworkPolicy/egress rule), and — as always — the cluster nodes must have a real
route to Gatorcast since the Gateway pod is not on the Twingate overlay.

**Alternative — Vector aggregator.** For a single chokepoint with disk buffering,
run a Vector `kubernetes_logs` source filtered to the Gateway pod and the same
`http` sink shape as [§2.5](Ingestion-systemd-VM#25-vector-durable-buffering-multi-destination).
