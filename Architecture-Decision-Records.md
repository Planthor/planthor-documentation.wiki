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
