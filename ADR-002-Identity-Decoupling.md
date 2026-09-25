# ADR 002 — Identity provider decoupling

> **Status:** Superseded by [ADR 007](ADR-007-Keycloak-Member-Username)\
> **Owner:** Planthor architecture  
> **Decision date:** 2026-08-17  
> **Last verified:** 2026-09-01  
> **Canonical source:** GitHub Wiki (`master`)

## Context

Keycloak brokers sign-in and issues JWTs, but the Planthor domain must not use a
Keycloak subject identifier as the member's business identity.

## Decision

The domain owns `Member.IdentifyName`. Keycloak is represented as an external
identity connection. Just-in-time provisioning links the provider subject to a
Planthor member while assigning a user-facing identify name independently.

## Consequences

- Member identity remains portable across identity providers.
- Planthor can link multiple sign-in methods to one member.
- User-facing identifiers can support profile URLs and mentions.
- Provisioning and connection uniqueness require explicit validation.
- Authentication claims must be resolved to the corresponding member at the API boundary.
