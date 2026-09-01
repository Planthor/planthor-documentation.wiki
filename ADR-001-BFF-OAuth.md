# ADR 001 — Backend-for-Frontend OAuth

> **Status:** Active  
> **Owner:** Planthor architecture  
> **Decision date:** 2026-08-02  
> **Last verified:** 2026-09-01  
> **Canonical source:** GitHub Wiki (`master`)

## Context

Planthor clients need to connect Strava and future third-party providers. Client-side
OAuth would duplicate security-sensitive token exchange and refresh behavior across
mobile and web clients and could expose confidential client credentials.

## Decision

Planthor uses a Backend-for-Frontend flow for third-party connections. The backend
creates the authorization URL and state, receives the provider callback, exchanges
the authorization code, stores tokens, and redirects the client through its approved
callback URI. Clients never receive or store a provider client secret.

## Consequences

- Provider secrets and refresh tokens remain on the backend.
- State validation and token lifecycle behavior are shared across clients.
- Adding another client does not duplicate the provider integration.
- Mobile clients must support the final deep-link redirect.
- The backend owns additional OAuth endpoints and operational responsibility.

This decision supersedes descriptions of client-managed PKCE for Planthor's Strava
connection. PKCE can still be used internally where a provider flow requires it; it
does not transfer ownership of the token exchange to the client.
