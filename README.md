<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/mg-lab-dark.svg">
  <img width="360" alt="mg-lab" src="assets/mg-lab-light.svg">
</picture>

# mg-lab

A self-hosted, multi-cloud infrastructure built with Docker, Tailscale and centralized observability.

**6 Nodes / 4 Placement Contexts**

Placement denotes four contexts: a home node in city 1, a second household of two hosts in city 2, a public VPS, and cloud nodes.

Production applications run on the public VPS. Management and the independent synthetic witness occupy separate cloud nodes; the observability console runs at home, with collection agents on every node. The second household, in city 2, holds the offsite copy and a second resolver. A batch workstation in that household is powered up only when there is compute to do, and is not a service node.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="diagrams/rendered/infrastructure-overview-dark.svg">
  <img width="900" src="diagrams/rendered/infrastructure-overview.svg" alt="Public application ingress goes directly to the production VPS. A separate Tailscale administration overlay links production, home, and the two cloud management and monitoring VMs.">
</picture>

| Technology | Role | Engineering rationale |
| --- | --- | --- |
| Docker / Compose | Application and control-service deployment | Keeps a small estate straightforward to operate and troubleshoot |
| Tailscale | Private administration network | Connects hosts across home and cloud placement without an application gateway |
| Portainer | Central Docker management | Provides one management view for the six documented hosts |
| Beszel | Central host telemetry | Separates resource visibility from application deployment |
| Uptime Kuma | HTTP and ping availability checks | Keeps the availability signal on a separate monitoring VM |
| Grafana, Loki, Prometheus | Observability console | Keeps metrics, log search and alert rules in one self-hosted stack on the node with spare capacity |
| Backrest | Backup capture mechanism | Separates data collection and snapshot capture from recovery validation |

Portainer centrally manages the six documented hosts over a private Tailscale network. The owner's management dashboard showed the environments documented at the time Up; recovery testing, and the registration of the two most recent hosts, remain future work.

## Decisions and their costs

**Compose before K3s.** Compose keeps deployment and troubleshooting understandable at this scale. Losing the production VPS loses its workloads: single-host production is not HA. A scheduler adds cluster operations without automatically solving data recovery or failover. K3s remains a planned experiment whose benefits must justify its cost. [ADR 004](docs/adr/004-compose-before-k3s.md)

**Separate production, management, and monitoring.** Control services do not consume the production host's resources. Monitoring runs apart from management so a management failure need not erase the signal. Each role still has a single host, and the two cloud VMs share a provider and location. Tailscale supplies the administration overlay; it does not by itself guarantee Internet isolation. [ADR 001](docs/adr/001-multi-cloud-split.md) · [ADR 002](docs/adr/002-administration-overlay.md) · [ADR 003](docs/adr/003-monitoring-isolation.md)

**Keep the micro VMs bounded.** Small AMD micro VMs suit a narrow control-service footprint. CPU and memory headroom constrain expansion. Resource trends should guide additional services; ARM cloud capacity remains planned. [ADR 005](docs/adr/005-micro-vm-tradeoff.md)

**Design backups around recovery.** The design collects node data and selected database dumps into a production staging tree for Backrest capture. Collection, capture, and restoration are separate stages: a backup mechanism is not tested recovery. Coverage review and an isolated restore exercise are the next milestones. [Backup flow](diagrams/rendered/backup-dataflow.svg) · [ADR 006](docs/adr/006-backup-evidence.md)

**One console, an outside witness.** Metrics, searchable logs, and alert rules share a self-hosted console on the home node. An independent synthetic witness stays on a separate host. Proxy-dependent access by name, delayed console-failure detection, and manual log searches remain accepted limits. [ADR 008](docs/adr/008-single-observability-console.md) **Observed, 2026-10-19:** Alert thresholds now use a measured baseline. **Unverified, 2026-10-19:** Its representativeness beyond the measured window remains unverified. [ADR 010](docs/adr/010-thresholds-from-a-measured-baseline.md)

**Block through the proxy without root.** Detection feeds central events; enforcement writes an inspectable block list and reloads only after a successful configuration test. Allowlist the CDN network before any blocking. This limits application and log load, not bandwidth saturation. [ADR 009](docs/adr/009-proxy-edge-blocking.md)

## Explore and improve

- [Ten architecture decisions](docs/adr/README.md) and [lessons learned](docs/lessons-learned.md)
- [Roadmap](docs/roadmap.md): telemetry and observability validation, alert delivery tests, recovery exercises, capacity measurement, and planned K3s / ARM experiments
- [Network](diagrams/rendered/network-topology.svg), [management](diagrams/rendered/management-architecture.svg), [monitoring](diagrams/rendered/monitoring-alerting.svg), and [workload](diagrams/rendered/services-workloads.svg) views
- [Seven D2 sources and reproducible builds](docs/diagrams.md), [public redaction policy](docs/redaction-policy.md), and [future publishing proposal](docs/publishing-proposal.md)

See [scope and provenance](docs/scope.md) for evidence details and [LICENSE](LICENSE) for reuse.

Contributors must review changed content and its exact hashes in `docs/public-review.json` before each commit; commit the reviewed files and manifest together. Run `make security` before committing and `make check-history` afterward; see the [review workflow](docs/redaction-policy.md). A ZIP can pass the current-file gate but cannot attest Git history.
