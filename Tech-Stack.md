# Introduction

> **Status:** Active  
> **Owner:** Planthor architecture  
> **Last verified:** 2026-09-10  
> **Canonical source:** GitHub Wiki (`master`)


This page describes the technology choices powering Planthor across all layers of the system — from the device in a user's hand to the pipelines that ship the product. Each decision is made to optimize for developer velocity, cross-platform reach, and long-term maintainability.

## Front-end

### Framework — Flutter (latest stable)

Planthor targets iOS first, followed by Android, then Web — all from a single Flutter codebase.

### Why Flutter

- A single Dart codebase eliminates divergent feature timelines across platforms.

### Platform Notes

**iOS** — primary target; all new features are built and QA'd here first. TestFlight is used for internal and external beta distribution.

## Back-end

### Resource Api

#### Runtime — .NET 10

All server-side workloads run on **ASP.NET Core 10**, targeting the latest LTS-aligned release.

| Property    | Detail                                 |
| ----------- | -------------------------------------- |
| Runtime     | .NET 10                                |
| API style   | RESTful HTTP + OpenAPI 3.1 (Scalar UI) |
| Web API     | Planthor Resource API                  |

## Webhook verification, observability, and performance testing

These choices were accepted on 2026-09-10. Implementation status was checked
against `planthor-backend` API startup, package references, tests, and infrastructure.

| Concern | Accepted technology and scope | Implementation status |
| --- | --- | --- |
| Strava webhook verification | [Cloudflare Tunnel](ADR-003-Cloudflare-Tunnel-Strava-Webhooks) exposes the local backend for real callbacks. | Webhook handlers exist; tunnel setup and live verification are environment tasks. |
| Metrics and distributed trace instrumentation | [OpenTelemetry with Prometheus](ADR-004-OpenTelemetry-Prometheus); Prometheus stores metrics. | Instrumentation and export are pending; trace storage needs a separate decision. |
| Telemetry visualization | [Grafana OSS](ADR-005-Grafana-OSS) queries Prometheus from local development through UAT. | Services, data-source provisioning, and dashboards are pending. |
| Performance, load, and stress testing | [Grafana k6 OSS](ADR-006-k6-Performance-Testing) exercises representative backend workloads. | Scripts, baselines, and automation are pending. |
