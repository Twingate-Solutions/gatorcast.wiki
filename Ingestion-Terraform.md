## 3. Terraform — AWS EC2

**Setup.** A small EC2 instance (t3.micro/small) in the same VPC as your SSH
targets runs the Gateway under systemd. We provision it with Terraform and use
**`user_data` (cloud-init)** to install the Gateway under systemd and lay down
the journald → HTTP shipper from [§2.1](Ingestion-systemd-VM#21-journald--http-shipper-recommended-self-contained). Forwarding to Gatorcast is then automatic
on every boot.

`forwarder.tftpl` (a reusable cloud-init fragment — the forwarding half). It
templates the `.env` (which carries the endpoint + token) and enables the
service; the static `journald-http-shipper.sh` and `.service` from [§2.1](Ingestion-systemd-VM#21-journald--http-shipper-recommended-self-contained) are
expected to already be on the instance — bake them into your golden image, or
deliver them via cloud-init `write_files`:

```bash
#!/usr/bin/env bash
set -euo pipefail

# --- journald -> HTTP shipper config (script + unit come from §2.1) ---
install -m 600 /dev/stdin /etc/journald-http-shipper.env <<EOF
LOG_ENDPOINT=${gatorcast_url}/ingest
AUTH_TOKEN=${ingest_token}
JOURNAL_ID=gateway
CONTENT_TYPE=application/x-ndjson
EOF

systemctl daemon-reload
systemctl enable --now journald-http-shipper
```

`main.tf`:

```hcl
locals {
  forwarder = templatefile("${path.module}/forwarder.tftpl", {
    gatorcast_url = "https://gatorcast.internal.example.com:8080"
    ingest_token  = var.ingest_token            # pass via TF_VAR / secrets, never hardcode
  })
}

resource "aws_instance" "gateway" {
  ami                    = var.gateway_ami       # current Ubuntu/Debian/RHEL LTS
  instance_type          = "t3.small"
  subnet_id              = var.private_subnet_id
  vpc_security_group_ids = [aws_security_group.gateway.id]

  # Real deployments concatenate the Gateway install + this forwarder via
  # cloud-init's multipart user_data or a templated bootstrap script.
  user_data = local.forwarder
}

resource "aws_security_group" "gateway" {
  name_prefix = "twingate-gateway-"
  vpc_id      = var.vpc_id

  # Egress to Gatorcast (HTTP door) + Twingate control plane (443).
  egress {
    description = "Gatorcast ingest"
    from_port   = 8080
    to_port     = 8080
    protocol    = "tcp"
    cidr_blocks = [var.gatorcast_cidr]
  }
  egress {
    description = "Twingate / outbound HTTPS"
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

variable "ingest_token" {
  type      = string
  sensitive = true
}
```

> **Secrets.** Pull `ingest_token` from AWS Secrets Manager / SSM Parameter Store
> (`data "aws_secretsmanager_secret_version"`) rather than a plaintext variable.
> If you front Gatorcast with TLS and a public hostname, the security group can
> egress `443` to it instead of `8080`.

**Alternative — CloudWatch path.** If your org standardizes on the CloudWatch
agent, you can run a tiny Lambda/subscription that re-POSTs the Gateway log
group's events to `/ingest`. The direct shipper above is simpler and avoids the
round-trip; prefer it unless you already centralize on CloudWatch.

## 4. Terraform — GCP Compute Engine

**Setup.** An `e2-micro`/`e2-small` Compute Engine instance in the same VPC runs
the Gateway under systemd. GCP's equivalent of `user_data` is the
**`startup-script` metadata key**. The same `forwarder.tftpl` from [§3](Ingestion-Terraform#3-terraform--aws-ec2) is reused
verbatim.

```hcl
locals {
  forwarder = templatefile("${path.module}/forwarder.tftpl", {
    gatorcast_url = "https://gatorcast.internal.example.com:8080"
    ingest_token  = var.ingest_token
  })
}

resource "google_compute_instance" "gateway" {
  name         = "twingate-gateway"
  machine_type = "e2-small"
  zone         = var.zone

  boot_disk {
    initialize_params { image = "ubuntu-os-cloud/ubuntu-2404-lts" }
  }

  network_interface {
    subnetwork = var.subnet         # private; no public IP needed if egress via Cloud NAT
  }

  metadata = {
    startup-script = local.forwarder
  }
}

# Egress firewall: allow the Gateway out to Gatorcast's HTTP door.
resource "google_compute_firewall" "gateway_egress" {
  name      = "twingate-gateway-egress"
  network   = var.network
  direction = "EGRESS"
  allow {
    protocol = "tcp"
    ports    = ["8080", "443"]
  }
  destination_ranges = [var.gatorcast_cidr, "0.0.0.0/0"]
  target_tags        = ["twingate-gateway"]
}
```

> Outbound from a private instance needs **Cloud NAT** (or a route) to reach an
> off-VPC Gatorcast and the Twingate control plane. Source `ingest_token` from
> Secret Manager (`google_secret_manager_secret_version`).

## 5. Terraform — Azure Linux VM

**Setup.** A `Standard_B1s` Linux VM in the same VNet runs the Gateway under
systemd. Azure's `user_data` mechanism is **`custom_data`** (base64-encoded
cloud-init). Same `forwarder.tftpl` from [§3](Ingestion-Terraform#3-terraform--aws-ec2).

```hcl
locals {
  forwarder = templatefile("${path.module}/forwarder.tftpl", {
    gatorcast_url = "https://gatorcast.internal.example.com:8080"
    ingest_token  = var.ingest_token
  })
}

resource "azurerm_linux_virtual_machine" "gateway" {
  name                = "twingate-gateway"
  resource_group_name = var.resource_group
  location            = var.location
  size                = "Standard_B1s"
  admin_username      = "azureuser"
  network_interface_ids = [azurerm_network_interface.gateway.id]

  custom_data = base64encode(local.forwarder)

  admin_ssh_key {
    username   = "azureuser"
    public_key = var.ssh_public_key
  }

  source_image_reference {
    publisher = "Canonical"
    offer     = "ubuntu-24_04-lts"
    sku       = "server"
    version   = "latest"
  }

  os_disk {
    caching              = "ReadWrite"
    storage_account_type = "Standard_LRS"
  }
}

# NSG egress rule: allow the Gateway out to Gatorcast.
resource "azurerm_network_security_rule" "gateway_to_gatorcast" {
  name                        = "egress-gatorcast"
  resource_group_name         = var.resource_group
  network_security_group_name = azurerm_network_security_group.gateway.name
  priority                    = 200
  direction                   = "Outbound"
  access                      = "Allow"
  protocol                    = "Tcp"
  source_port_range           = "*"
  destination_port_ranges     = ["8080", "443"]
  source_address_prefix       = "*"
  destination_address_prefix  = var.gatorcast_cidr
}

variable "ingest_token" {
  type      = string
  sensitive = true
}
```

> Source `ingest_token` from Azure Key Vault (`azurerm_key_vault_secret`). If the
> VM has no public IP, ensure outbound via NAT Gateway or a default route.
