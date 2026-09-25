# ADR 007 — Use the Keycloak preferred username for members

> **Status:** Active\
> **Owner:** Planthor architecture\
> **Decision date:** 2026-09-13\
> **Last verified:** 2026-09-13\
> **Canonical source:** GitHub Wiki (`master`)

## Context

Verified against `planthor-backend`. Provisioning previously shortened email-shaped
usernames and appended random characters. It also generated fallback names and
allowed independent profile renaming. These behaviors duplicated username ownership
and made the stored member name differ from the authenticated username.

## Decision

New members use the exact `preferred_username` from the validated Keycloak bearer
token as `Member.IdentifyName`. Casing, punctuation, and email domains are preserved.
Authenticated member sessions require nonblank subject and preferred-username claims.

The member UUID remains Planthor's aggregate identity. The Keycloak subject remains
an external identity connection and resolves returning members; it is also used for
Keycloak Admin API calls. Existing members retain their stored names.

`IdentifyName` is read-only through the profile API. Requests to rename it through
the PATCH field mask are rejected before any requested profile changes are saved.

This decision assumes fresh data and fixed usernames after provisioning. It does
not introduce data migration or synchronization of username changes. Keycloak realm
configuration is unchanged; changing a provisioned user's username is unsupported.

## Acceptance criteria

As an athlete, I want Planthor to use my authenticated username consistently so that
my account does not receive an independently generated handle.

- Given a new authenticated member, when provisioning runs, the stored name equals
  the token's preferred username, including a complete email address if supplied.
- Given an existing subject connection, subsequent requests resolve the same member
  and do not replace its stored name or duplicate its identity connection.
- Given a missing or blank required identity claim, a member request returns 401
  without creating a member or scheduling provisioning work.
- Given an IdentifyName PATCH mask, the API returns 400 with validation code
  `error_identify_name_read_only` and saves none of the requested profile changes.

## Consequences

- Username generation and independent handle editing are removed from the backend.
- Provider-subject resolution and support for linked external identities remain.
- Strava token storage continues using the captured member name; supporting renames
  would require coordinated changes to dependent data and is outside this decision.
- Existing generated names are not repaired by deployment of this change.

## Related decisions

This decision supersedes [ADR 002](ADR-002-Identity-Decoupling), specifically its
independent assignment of user-facing names. Its separation of the member UUID from
the external provider subject remains in place.
