# Roadmap

> **Status:** Active  
> **Owner:** Planthor product owner  
> **Last verified:** 2026-09-01  
> **Canonical source:** GitHub Wiki (`master`)

Planthor prioritizes the smallest useful athlete experience before adding social
network effects. Detailed behavior and acceptance criteria live in [Use cases](Use-Case).

## Prioritization

| Priority | Capability |
| --- | --- |
| Must have | Authentication, Strava connection, personal-plan CRUD, progress, and manual activity synchronization |
| Should have | Friend discovery, following, and profile views |
| Could have | Aggregated activity feed, kudos, and automatic progress sharing |

## Phase 1 — Core utility and retention

**Outcome:** An athlete can securely sign in, connect Strava, create and manage a
fitness plan, and understand progress from matching activities.

### User story

As an athlete, I want to manage a measurable training plan and synchronize my
activities so that I can understand progress without maintaining a spreadsheet.

### Acceptance criteria

- Given an authenticated athlete, when they create a valid personal plan, then it
  appears in their active-plan list.
- Given a connected Strava account, when matching activities are synchronized, then
  the plan progress is recalculated from activities within its date and sport bounds.
- Given an active plan, when the athlete edits or deletes it, then the result is
  reflected consistently in the API and mobile application.
- Given an athlete who deletes their account or disconnects Strava, then Planthor
  follows the accepted privacy and token-revocation rules.

## Phase 2 — Social discovery

**Outcome:** Athletes can find and follow people and view profiles without exposing
third-party activity data beyond the permissions accepted by those providers.

## Phase 3 — Feed and engagement

**Outcome:** Athletes can view an aggregated feed and interact with eligible Planthor
content. Raw Strava data must not be exposed to another athlete unless current Strava
terms and explicit user authorization permit it.
