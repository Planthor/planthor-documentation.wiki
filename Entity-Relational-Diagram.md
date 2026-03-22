# Diagram

```mermaid
erDiagram
  MEMBER ||--|{ SIGNINIDENTITY : "can login by"
  MEMBER ||--o{ LIKE : "can like goals"
  LIKE }o--|| GOAL : "can be liked by members"
  MEMBER ||--o{ PERSONALGOAL : has
  PERSONALGOAL ||--|| GOAL : "is a"
  GOAL ||--o{ ACTIVITYLOG : "has multiple"
  GOAL }o--|| PERIOD : has
  PERIOD }o--|| PERIODTYPE : has
  GOAL ||--o| SPORTGOAL : "could be a"
  ACTIVITYLOG ||--|| StraveActivityLog: link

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

  PERSONALGOAL {
    id memberId
    boolean displayOnProfile "Default True"
    int prioritize "0-99 is the highest priority"
    bool linkUserAdapter "Default True"
  }

  LIKE {
    id goalId
    id fromMemberId
    complex audit
  }

  GOAL {
    string name
    string unit
    number target
    id periodId
    boolean completed "Goal auto completed when current aggregate meet the target"
    boolean enableActivityLog "default True"
    string status "An identify string for i18n, storing status of a goal (ex: PLANNED - not start yet, ACTIVE - Goal start tracking, EXCEED - reached deadline but still active, CLOSED - no longer Active)"
    int likeCount
    complex audit
  }

  SPORTGOAL {
    string unit "Default kilometer"
    list sportType "Default ALL, Use Strava Sport Types semi-colon separator"
  }

  ACTIVITYLOG {
    int value
    id activityLogId PK
    id StraveActivityLog
    datetime completedDate "in UTC, default is Created Date"
    complex audit
  }

  PERIOD {
    datetime from "UTC time start period"
    datetime to "UTC time end period"
    datetime startDateLocal
    datetime endDateLocal
    string timezone "Snapshotted at creation time"
    string name PK "Defined by [type]-[period][Ex: Y-Y2024, Q-Q3Y2024, M-M05Y2024, W-W25Y2024, CD-F20240624T20241125]"
    string periodtypeId
    complex audit
  }

  PERIODTYPE {
    string id PK "Short hand of the TYPE like Y-Year, Q-Quarter, M-Month, W-WEEK"
    string name "YEAR/QUARTER/MONTH/WEEK/CUSTOMDATE"
    string description "Explain each Period TYPE explicitly"
    complex audit
  }
```
