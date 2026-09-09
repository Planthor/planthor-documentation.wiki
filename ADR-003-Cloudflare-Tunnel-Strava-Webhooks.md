# ADR 003 — Cloudflare Tunnel for Strava webhook verification

> **Status:** Active  
> **Owner:** Planthor architecture  
> **Decision date:** 2026-09-10  
> **Last verified:** 2026-09-10  
> **Canonical source:** GitHub Wiki (`master`)  
> **Verified against:** `planthor-backend` adapter, API launch profile, and API tests

## Context and decision drivers

Developers need to verify real Strava callbacks against a running local backend.
Localhost is unreachable from Strava. A public HTTPS callback lets the team check
subscription validation, event delivery, and the resulting background work before UAT.

## Decision

Use **Cloudflare Tunnel** for Strava webhook interaction with `planthor-backend`.
Use a Quick Tunnel for temporary local verification and a named tunnel with a
configured public hostname when repeatable verification needs a stable address.
The public hostname forwards to the local API; tunnel setup belongs to the
[backend adapter guide](https://github.com/Planthor/planthor-backend/blob/main/src/Adapters/README.md).
Quick Tunnels assign temporary `trycloudflare.com` URLs; a named tunnel uses a
hostname on a configured domain. [Cloudflare setup](https://developers.cloudflare.com/tunnel/setup/)

This decision covers webhook verification. Production ingress is a separate
decision. Keep the callback reachable by Strava without an interactive sign-in
challenge, and limit public routing to the callback where possible. Store the
verification token and application credentials outside version control.

## Acceptance criteria

> As a backend contributor, I want to verify Strava callbacks against my local
> backend so that I can confirm activity synchronization before UAT.

- Given a running backend and tunnel, when Strava validates the subscription,
  then the callback checks the verification token and returns the JSON challenge
  with HTTP 200 within two seconds.
- Given a connected test member, when Strava sends a supported activity event,
  then the callback acknowledges within two seconds and the test checks the
  scheduled work and resulting `ActivityLog` separately.
- Given a changed temporary hostname, when verification resumes, then the test
  application's subscription points to the new callback. Strava permits one
  subscription per application, so shared registrations need coordination.

The callback timing and subscription contract come from
[Strava's webhook documentation](https://developers.strava.com/docs/webhooks/).

## Consequences

- Real provider interaction can be checked without deploying each backend change.
- Verification depends on the local process, tunnel availability, and subscription
  lifecycle; an HTTP acknowledgement alone does not prove synchronization succeeded.
- A tunnel exposes an ingress path to the internet, so developers must restrict
  its scope and close temporary tunnels when finished.
- Performance tests target the backend through the intended test ingress;
  a Quick Tunnel is unsuitable for measuring backend capacity.

## Implementation status and related decisions

Webhook verification and event handling already exist. Tunnel provisioning and
live verification remain environment setup tasks; this ADR records no completed
live Strava test. See [Strava integration](Strava-Integration-Design),
[ADR 001 — BFF OAuth](ADR-001-BFF-OAuth), and
[ADR 006 — k6 performance testing](ADR-006-k6-Performance-Testing).
