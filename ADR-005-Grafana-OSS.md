# ADR 005 — Grafana OSS dashboards from local development through UAT

> **Status:** Active  
> **Owner:** Planthor architecture  
> **Decision date:** 2026-09-10  
> **Last verified:** 2026-09-10  
> **Canonical source:** GitHub Wiki (`master`)  
> **Verified against:** `planthor-backend` infrastructure Compose

## Context and decision drivers

Developers and UAT reviewers need the same view of backend health and performance.
Reusable dashboards should make metrics understandable without requiring each
contributor to assemble queries or depend on a hosted observability subscription.

## Decision

Use self-hosted **Grafana OSS** to visualize telemetry stored in **Prometheus**
from local development through UAT. Grafana provides the dashboard and query UI;
Prometheus remains the metrics store. Grafana supports Prometheus as a data source.
[Grafana Prometheus data source](https://grafana.com/docs/grafana/latest/datasources/prometheus/)

Keep dashboard definitions and data-source provisioning in backend infrastructure
version control, with environment-specific addresses and credentials supplied at
deployment. Separate local and UAT data sources and make the selected environment
visible. Initial dashboards should show API traffic, errors, latency, runtime
resources, and activity synchronization outcomes as instrumentation becomes available.

Restrict UAT dashboards to the team, protect credentials, and keep telemetry
endpoints off the public Strava tunnel. Production hosting, availability targets,
and retention are outside this local-to-UAT decision.

Trace visualization requires the separate trace storage decision in
[ADR 004](ADR-004-OpenTelemetry-Prometheus). Connecting Grafana to Prometheus does
not make complete traces available.

## Acceptance criteria

> As a developer or UAT reviewer, I want consistent dashboards so that I can
> compare backend behavior across environments and test runs.

- Given local and UAT deployments, when the same dashboard definitions are
  provisioned, then each deployment queries its intended Prometheus data source
  and clearly identifies the environment.
- Given a verification or performance run, when its time range is selected, then
  the dashboard shows traffic, errors, and latency for that run.
- Given a fresh Grafana deployment, when provisioning completes, then the shared
  dashboards are available without manual recreation.

## Consequences

- Shared dashboards make local investigations and UAT reviews repeatable.
- Self-hosting requires upgrades, access management, provisioning maintenance,
  and storage planning for the underlying metrics.
- Dashboard coverage depends on the metrics implemented by the backend.

## Implementation status and related decisions

Accepted; implementation pending. The backend currently has no Grafana Compose
service, provisioned data sources, or dashboards. See
[ADR 004 — OpenTelemetry and Prometheus](ADR-004-OpenTelemetry-Prometheus),
[ADR 006 — k6 performance testing](ADR-006-k6-Performance-Testing), and [DevOps](DevOps).
