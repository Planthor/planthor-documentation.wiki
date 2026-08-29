# Architecture Decision Records (ADRs)

This document tracks important architectural decisions made for the Planthor platform.

---

## ADR 001: Backend-For-Frontend (BFF) Pattern for Third-Party OAuth

**Date:** 2026-08-02

### Context
The Planthor iOS Application needs to allow users to connect their Strava accounts (and eventually other third-party services). We needed to decide whether the client apps (iOS, Web) should handle the OAuth flow directly (e.g., via Client-driven PKCE) or if the backend should orchestrate it.

### Decision
We chose the **Backend-For-Frontend (BFF)** pattern. The backend adapter (e.g., `StravaController.cs`) generates the Authorization URL, handles the OAuth callback, exchanges the code for tokens, and manages the secure state. 

### Consequences (Why we did this)
* **Positive (Security):** Client secrets are never exposed to the mobile app or web frontend.
* **Positive (Security):** State parameters prevent CSRF attacks when linking accounts to existing Keycloak sessions.
* **Positive (Capabilities):** The backend instantly acquires and securely stores the Refresh Token needed for offline webhook processing and background activity syncing.
* **Positive (Reusability):** If we build an Android or Web app, the OAuth logic is fully reusable across all platforms.
* **Negative (Complexity):** Slightly more complex deep-link routing is required on the mobile client to handle the final redirect from the backend.

---

## ADR 002: Identity Architecture Decoupling

**Date:** 2026-08-17

### Context
Planthor's authentication leverages Keycloak for identity brokering and JWT issuance. However, to align with Clean Architecture and Domain-Driven Design (DDD), we needed to decide how to represent the Keycloak user identity within the core domain without coupling the domain to Keycloak's specific Subject ID (UUID).

### Decision
Instead of using the Keycloak UUID (Subject ID) as the primary user identifier (`IdentifyName`), Keycloak is treated as an **External Provider** (similar to Strava or GitHub).
When a user signs in for the first time, a JIT provisioning process links the Keycloak Subject ID via the `ExternalConnections` table. The new member is given a user-friendly `IdentifyName` (based on Keycloak's `preferred_username` or auto-generated).

### Consequences
* **Positive (User Experience):** The domain's `IdentifyName` is not a UUID, allowing it to be used for features like `@mentions`.
* **Positive (Portability):** The platform can migrate away from Keycloak to a different IDP without changing domain identities.
* **Positive (Flexibility):** Multiple login methods (e.g. Apple, Google) can be supported by linking multiple `IDENTITY` connections.
