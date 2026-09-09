# ADR 004 — OpenTelemetry instrumentation and Prometheus metrics

> **Status:** Active  
> **Owner:** Planthor architecture  
> **Decision date:** 2026-09-10  
> **Last verified:** 2026-09-10  
> **Canonical source:** GitHub Wiki (`master`)  
> **Verified against:** `planthor-backend` API startup, package references, and infrastructure Compose

## Context and decision drivers

Planthor needs to diagnose API latency, failures, and asynchronous activity
synchronization, and to explain behavior during performance tests. Structured
logs alone do not provide a consistent view of request timing and system health.

## Decision

Enable **OpenTelemetry** for backend metrics and distributed trace instrumentation,
and use **Prometheus** to collect, store, and query metrics. Apply this baseline
from local development through user acceptance testing (UAT).

OpenTelemetry generates and exports signals; it is not their storage backend.
Prometheus stores time-series metrics, not complete distributed traces.
[OpenTelemetry overview](https://opentelemetry.io/docs/what-is-opentelemetry/),
[Prometheus overview](https://prometheus.io/docs/introduction/overview/)

Trace export and storage require an additional decision. The trace backend,
exporter configuration, sampling, retention, and whether an OpenTelemetry Collector
is needed remain open. A metrics dashboard does not satisfy trace acceptance.
Serilog remains the existing logging facility; centralized log storage is outside
this decision.

Instrument incoming API requests, outgoing provider HTTP calls, and the handoff to
Quartz background work. Identify the backend service, version, and environment
consistently. Use bounded metric dimensions such as route templates and outcomes;
keep member IDs, activity IDs, tokens, and payloads out of metric labels. Review
telemetry fields for sensitive data before enabling export.

## Acceptance criteria

> As a maintainer, I want correlated backend telemetry so that I can explain
> failures and latency during local verification and UAT.

- Given an instrumented backend, when representative requests run, then Prometheus
  exposes queryable request rate, error rate, duration, and runtime metrics for
  the correct environment.
- Given an activity synchronization workflow, when background work executes, then
  trace context or span links connect the request, scheduling, and job execution.
- Given a selected and configured trace backend, when a sampled workflow runs,
  then its spans can be retrieved there. Until that dependency is resolved,
  end-to-end trace acceptance remains incomplete.

## Consequences

- Standard instrumentation supports a consistent investigation workflow and future
  backend changes without coupling domain behavior to a telemetry vendor.
- Instrumentation and storage add runtime overhead and operational work. Sampling,
  cardinality, retention, and private access need explicit configuration.
- Metrics can be delivered before trace storage, but both signals need independent
  verification before observability is considered complete.

## Implementation status and related decisions

Accepted; implementation pending. API startup currently configures Serilog but no
OpenTelemetry providers or exporters. The checked-in Compose stack has no Prometheus
service. See [ADR 005 — Grafana OSS](ADR-005-Grafana-OSS),
[ADR 006 — k6 performance testing](ADR-006-k6-Performance-Testing), and [DevOps](DevOps).
