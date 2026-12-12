# Gatorcast

> **⚠️ Example project — provided as-is, with no support or warranty.** Gatorcast is published as a reference example to build from, not a supported product. It was developed with help from an LLM-based coding assistant. **Review the code and test it yourself before using it in any critical or production environment.** Your use is governed by the [Apache License 2.0](https://github.com/Twingate-Solutions/gatorcast/blob/main/LICENSE).

Gatorcast is a self-hosted, single-container service for **Twingate Identity Firewall Gateway session recordings**. The Gateway records interactive privileged sessions (`kubectl exec`, SSH shells) as asciicast v2 fragments in its JSON logs. Gatorcast receives those log lines by push (HTTP POST or syslog TCP), reassembles each session, stores it, and serves a web UI to browse **systems → sessions → replay** in a locally vendored asciinema player. All recordings stay on your infrastructure.

It also stores the Gateway's per-request Kubernetes API audit lines as allowlisted **kubectl activity**, web-app requests as **web activity** with the app's configured TLS posture, and PostgreSQL audit lines as **database sessions** with their statements. Built-in rules flag dangerous commands and on-screen secrets live in recordings, and one search covers every event kind.

The [README](https://github.com/Twingate-Solutions/gatorcast#readme) has the quick start. This wiki holds everything else.

## Getting started

- [Installation](Installation): Docker Compose quick start and the offline note
- [Configuration](Configuration): every environment variable
- [Deployment Behind a Reverse Proxy](Reverse-Proxy-Deployment)
- [Upgrading](Upgrading): updating, pinning a version, and per-release upgrade notes

## Ingestion

- [Overview](Ingestion-Overview): the two front doors, supported Gateway versions, the logger-keyed and category-keyed line formats, the `/ingest` response, and picking a recipe
- [What the Gateway emits](Ingestion-Gateway-Logs): log line shapes, front-door details, reachability, gwops
- Recipes: [systemd VM](Ingestion-systemd-VM) · [Terraform (AWS, GCP, Azure)](Ingestion-Terraform) · [Docker](Ingestion-Docker) · [Kubernetes](Ingestion-Kubernetes)
- [Manual test with curl](Ingestion-Manual-Test)
- [Reaching a private Gatorcast](Ingestion-Private-Gatorcast)

## Using Gatorcast

- [UI Tour](UI-Tour): screenshots and the route reference
- [Search and Detection](Search-and-Detection): features at a glance and settings
- [Dashboard and Systems](Dashboard-and-Systems)
- [Search](Search): filters, paging, CSV export, content search
- [Detection Rules](Detection-Rules): the built-in rule set and findings model
- [kubectl Activity](kubectl-Activity)
- [Web Apps](Web-Apps)
- [PostgreSQL](PostgreSQL): database sessions and statements, what is stored raw, the UI pages, search and CSV, and the limits

## Operations and security

- [Security Model](Security-Model)
- [Encryption at Rest](Encryption-at-Rest)
- [Retention](Retention)
- [Troubleshooting](Troubleshooting)

## Internals

- [Architecture](Architecture): data flow, session lifecycle, web-app flow, background jobs
- [Data Model](Data-Model)
- [Search Engine](Search-Engine)
- [Module Map](Module-Map)

## Development

- [Testing](Testing): test suite, demo data, and triggering each detection rule
- [Out of Scope](Out-of-Scope)
- [Changelog](https://github.com/Twingate-Solutions/gatorcast/blob/main/CHANGELOG.md)
