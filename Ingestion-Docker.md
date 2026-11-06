## 6. Docker / docker-compose Gateway

**Setup.** The Gateway runs as a container (not systemd). Its logs are the
container's stdout. The cleanest path is Docker's built-in **syslog log driver**
pointed straight at Gatorcast's syslog TCP door — no extra shipper process.

`docker-compose.yml` (Gateway side):

```yaml
services:
  twingate-gateway:
    image: twingate/gateway:latest
    # ...gateway config, volumes, etc...
    logging:
      driver: syslog
      options:
        syslog-address: "tcp://gatorcast.internal.example.com:6514"
        syslog-format: "rfc5424"
        tag: "gateway"
```

Or as a plain `docker run` (same options):

```bash
docker run \
  --log-driver=syslog \
  --log-opt syslog-address=tcp://gatorcast.internal.example.com:6514 \
  --log-opt syslog-format=rfc5424 \
  --log-opt tag=gateway \
  twingate/gateway:latest
```

Each stdout line is wrapped in a syslog frame and sent over TCP; Gatorcast skips
the `<PRI>` header and parses the Gateway JSON. Gatorcast accepts both octet-counted and
newline-delimited TCP framing, so it does not matter which one the driver uses. **TCP
only** — never `udp://` (asciicast chunks would be truncated). Point `syslog-address` at
the syslog port you publish (the shipped `docker-compose.yml` binds it to `127.0.0.1`; see
[§1.2](Ingestion-Gateway-Logs#12-the-two-front-doors)).

**Alternative — HTTP via Fluent Bit/Vector sidecar.** If you'd rather use the
authenticated HTTP door, run a Fluent Bit container with a `forward`/`docker`
input and the `http` output from [§7.3](Ingestion-Kubernetes#73-output-to-gatorcast). Note Gatorcast auto-unwraps the Docker
`{"log":"…","stream":"stdout"}` envelope, so a collector that forwards the raw
Docker log record still works without a parser step.
