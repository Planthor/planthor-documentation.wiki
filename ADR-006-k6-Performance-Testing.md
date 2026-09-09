# ADR 006 — Grafana k6 OSS for performance, load, and stress testing

> **Status:** Active  
> **Owner:** Planthor architecture  
> **Decision date:** 2026-09-10  
> **Last verified:** 2026-09-10  
> **Canonical source:** GitHub Wiki (`master`)  
> **Verified against:** `planthor-backend` test layout and infrastructure

## Context and decision drivers

API tests verify functional behavior but do not establish response times,
sustainable throughput, or behavior above expected demand. Planthor needs
repeatable performance evidence before UAT changes are accepted.

## Decision

Use **Grafana k6 OSS** for backend performance, load, and stress tests. Maintain
versioned scripts in `planthor-backend/tests/PerformanceTests/`, separately from
the .NET API tests. k6 supports scripted workloads and performance thresholds.
[k6 overview](https://grafana.com/docs/k6/latest/),
[k6 thresholds](https://grafana.com/docs/k6/latest/using-k6/thresholds/)

| Test | Purpose |
| --- | --- |
| Performance baseline | Measure representative API workflows under a small, repeatable workload. |
| Load | Verify latency, errors, and throughput at the expected sustained workload. |
| Stress | Increase demand above expectations to identify saturation and verify recovery. |

Run against a local or designated UAT backend using controlled test members,
`PersonalPlan` data, and repeatable setup and cleanup. Define the workload,
duration, target environment, latency percentiles, and error thresholds before
each run; numerical acceptance limits remain to be agreed after a baseline.

Use controlled substitutes for Strava and other provider traffic during capacity
tests. Real Strava callbacks through Cloudflare Tunnel belong to functional
verification. Schedule UAT stress runs so they do not disrupt concurrent acceptance
testing, and use the intended backend test ingress rather than a Quick Tunnel.

Keep the k6 summary and threshold outcome with the backend revision, environment,
workload, and run time. Use Prometheus/Grafana to examine backend behavior during
the same interval. Exporting k6's own metrics to Prometheus is optional future
configuration, not an implied part of the dashboard connection.

## Acceptance criteria

> As a backend contributor, I want repeatable performance tests so that I can
> detect regressions and understand capacity before UAT acceptance.

- Given a versioned workload and seeded data, when the test is repeated against
  the same build and environment, then its configuration and results are comparable.
- Given agreed thresholds, when a run breaches them, then k6 returns a failing
  exit status and the result identifies the breached threshold.
- Given a stress run, when demand returns to normal, then recovery and outstanding
  background work are observed and included in the report.

## Consequences

- Test scripts become reviewable performance evidence alongside functional tests.
- Workload design, test data, execution resources, and environment isolation need
  maintenance. Local results cannot establish UAT or production capacity alone.
- CI scheduling and release gates remain follow-up work after baselines are agreed.

## Implementation status and related decisions

Accepted; executable scripts and automation are pending. The
[performance README](https://github.com/Planthor/planthor-backend/blob/main/tests/PerformanceTests/README.md)
records implementation expectations. See [ADR 003](ADR-003-Cloudflare-Tunnel-Strava-Webhooks),
[ADR 004](ADR-004-OpenTelemetry-Prometheus), and [ADR 005](ADR-005-Grafana-OSS).
