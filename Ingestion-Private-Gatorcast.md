## 9. Reaching a self-hosted or private Gatorcast

Because the Gateway has **no Twingate overlay connectivity**, a Gatorcast that
only lives behind Twingate (e.g. self-hosted at home) is not directly reachable.
Pick one:

| Option | How | Notes |
| --- | --- | --- |
| **Public ingress + TLS** | Front Gatorcast's `:8080` with a reverse proxy (e.g. NPMplus / Caddy / nginx) on a public hostname with a cert | The `INGEST_TOKEN` bearer auth is what makes the HTTP door safe to expose. The same port also serves the UI (HTTP Basic auth), so if you only want intake public, have the proxy forward just `/ingest`. Don't expose syslog `6514` this way. |
| **Site-to-site / VPN route** | Give the Gateway host a network route to Gatorcast's network (WireGuard, IPsec, cloud peering) | Keeps everything private; use the syslog TCP door over the tunnel. |
| **Reverse SSH tunnel** | From the Gatorcast host, `ssh -R 8080:localhost:8080 gateway-host` (or autossh) | Quick for labs/testing; fragile for production. |
| **Connector beside the sink** | Run a Twingate connector on Gatorcast's network and a *separate* forwarding hop that is overlay-connected | Heavier; only if policy forbids any direct route. The Gateway itself still can't use the overlay. |

For internal/cloud deployments where the Gateway and Gatorcast share a VPC/VNet,
none of this applies — just allow the egress rule (see the Terraform sections)
and point the shipper at the private address.
