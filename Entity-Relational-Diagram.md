# Diagram

> **Status:** Draft  
> **Owner:** Planthor architecture  
> **Last verified:** 2026-09-01  
> **Canonical source:** GitHub Wiki (`master`)


```mermaid
erDiagram
  MEMBER ||--|{ SIGNINIDENTITY : "can login by"
  MEMBER ||--o{ LIKE : "can like plans"
  LIKE }o--|| PLAN : "can be liked by members"
  MEMBER ||--o{ PERSONALPLAN : has
  PERSONALPLAN ||--|| PLAN : "is a"
  PLAN ||--o{ ACTIVITYLOG : "has multiple"
  PLAN ||--o| SPORTPLAN : "could be a"
  ACTIVITYLOG ||--|| STRAVA_ACTIVITY_LOG: link

  MEMBER {
    string identifyName
    string firstName
    string middleName
    string lastName
    string description
    string pathAvatar
    string preferredTimezone "tzdata"
    complex stravaAuthen
    complex audit
  }

  PERSONALPLAN {
    id memberId
    boolean displayOnProfile "Default True"
    int prioritize "0-99 is the highest priority"
    bool linkUserAdapter "Default True"
  }

  LIKE {
    id planId
    id fromMemberId
    complex audit
  }

  PLAN {
    string name
    string unit
    number target
    boolean completed "Plan auto completed when current aggregate meet the target"
    boolean enableActivityLog "default True"
    string status "An identify string for i18n, storing status of a Plan (ex: PLANNED - not start yet, ACTIVE - Plan start tracking, EXCEED - reached deadline but still active, CLOSED - no longer Active)"
    int likeCount
    complex audit
  }

  SPORTPLAN {
    string unit "Default kilometer"
    list sportType "Only 'ALL' allowed for default, otherwise specific Planthor sport types like RUN, WALK, HIKE, RIDE, SWIM"
  }

  ACTIVITYLOG {
    int value
    id activityLogId PK
    id STRAVA_ACTIVITY_LOG
    datetime completedDate "in UTC, default is Created Date"
    complex audit
  }
```
