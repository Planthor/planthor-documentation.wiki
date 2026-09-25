# Architecture Decision Records (ADRs)

> **Status:** Active  
> **Owner:** Planthor architecture  
> **Last verified:** 2026-09-13\
> **Canonical source:** GitHub Wiki (`master`)

Accepted decisions are stored as immutable individual pages. When a decision changes,
create a new ADR and mark the earlier decision Superseded.

| ADR | Status | Decision |
| --- | --- | --- |
| [ADR 001](ADR-001-BFF-OAuth) | Active | Backend-for-Frontend OAuth for third-party connections |
| [ADR 002](ADR-002-Identity-Decoupling) | Superseded by ADR 007 | Keep member identity independent of Keycloak |
| [ADR 003](ADR-003-Cloudflare-Tunnel-Strava-Webhooks) | Active | Cloudflare Tunnel for Strava webhook verification |
| [ADR 004](ADR-004-OpenTelemetry-Prometheus) | Active | OpenTelemetry instrumentation and Prometheus metrics |
| [ADR 005](ADR-005-Grafana-OSS) | Active | Grafana OSS dashboards from local development through UAT |
| [ADR 006](ADR-006-k6-Performance-Testing) | Active | Grafana k6 OSS for performance, load, and stress testing |
| [ADR 007](ADR-007-Keycloak-Member-Username) | Active | Capture the exact Keycloak preferred username as a read-only member name |

Active records describe accepted decisions, not completed implementations. ADRs
003–006 record the decisions accepted on 2026-09-10 and identify remaining work,
including the trace storage decision required by ADR 004.
