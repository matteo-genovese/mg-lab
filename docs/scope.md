# Architecture scope and provenance

This portfolio documents six hosts: mg-home-01 (home mini PC in city 1), mg-prod-01 (production VPS), mg-mgmt-01 / mg-mon-01 (management and monitoring micro VMs), mg-home-02 (a reused laptop at a second household in city 2), and mg-home-03 (an on-demand batch workstation in the second household, alongside mg-home-02). A single home node in city 1, a second household with two hosts in city 2, the public VPS and the cloud nodes are four placement contexts.

**Added, 2026-11-15:** mg-home-02 is the first host placed for a second physical site rather than for compute. It carries the offsite copy of the home node's configuration and service data, and a second resolver for the private administration plane, on consumer hardware with no battery, no out-of-band console and no spare disks. The decision is documented as a placement and accepted-limits statement, not as a recovery guarantee.

**Added, 2026-11-19:** mg-home-03 is the estate's only host built for capacity rather than for a role. It renders, transcodes and transcribes on demand, it is switched off when there is no work, and nothing in the estate depends on it being up. The accepted limit is deliberate: it holds no data of record, no backup chain covers it, and a project kept only on that disk is lost with the disk. The same 983-frame 1080p render took 2 min 30 s on the four-vCPU home node and 34.8 s on this workstation, which is the reason a machine without a role earns a place: the cost is electricity while it runs, not operations while it idles.

Documentation is current to **2026-11-19** for host scope and placement. Container counts are not published here: a dated figure would be stale within days and carries no architectural information. Containers are not Portainer endpoints.

The supplied source observations were taken on **2026-10-11 at 21:16/21:17 UTC**, or **23:16/23:17 CEST** that same day. They establish software placement and configuration, including Portainer Server and Beszel Hub on management, Uptime Kuma on monitoring, Pi-hole at home, and Backrest on production. Compose, Tailscale, separate Caddy ingress, personal services, and the backup staging/dump design also use owner-supplied architectural context; they are not fresh health measurements.

The owner provided a Portainer dashboard screenshot showing every environment documented at the time — four of the six current hosts — **Up**. Its date was not independently verified, and the authenticated dashboard was not independently accessed live. This supports the observed dashboard status; it does not validate every network path, a measured SLA, or recovery. Beszel is shown as a logical telemetry relationship rather than a fully validated integration.

## Decisions supplied on 2026-10-18

The owner reports one self-hosted observability console for metrics, logs, and alert rules on the home node, lightweight collection agents on every node, and an independent synthetic witness on a separate host. The owner also reports edge detection feeding central events and proxy-based blocking without host root privileges. The [console decision](adr/008-single-observability-console.md) and [blocking decision](adr/009-proxy-edge-blocking.md) record alternatives, constraints, and accepted limits. These statements extend the earlier observations; no private configuration or live host was consulted. Collection completeness, capacity, failure behavior, delivery, source attribution, and blocking remain independently unverified.

**Observed, 2026-10-19:** The owner reports that alert thresholds in the self-hosted observability console built on Grafana, Loki and Prometheus no longer use default values: they were chosen by measuring normal network noise. A second rule targets a single persistent source rather than traffic spread across sources. The [baseline decision](adr/010-thresholds-from-a-measured-baseline.md) records the method; operational measurements remain in the private repository. The owner also reports one successful notification delivery test. These are supplied observations, not independently exercised results. **Unverified, 2026-10-19:** The measurement covers only one 24-hour window.

## Reading the architecture

Diagram edges express labeled architectural relationships. Provider grouping describes placement, not enforced isolation. Production has one host and no HA claim. An administration overlay alone does not guarantee Internet isolation. Kuma notification configuration is not evidence of delivery. Backrest and data collection are mechanisms, not proof of tested recovery.

The [roadmap](roadmap.md) sets improvement goals for telemetry, access boundaries, alert delivery, backup coverage, and recovery exercises. ARM cloud capacity and K3s remain planned. Centralized logging is now reported as implemented in the home observability console; validation remains planned.

This local editorial review uses only supplied public facts and existing portfolio sources. Private operational details and raw source material are excluded under the [redaction policy](redaction-policy.md).
