# Features

> **Status:** Active  
> **Owner:** Planthor product owner  
> **Last verified:** 2026-09-01  
> **Canonical source:** GitHub Wiki (`master`)


```mermaid
mindmap
((Planthor))

  EP01: Authentication
    UC01: Log-in by Facebook 
    UC02: Logout
    UC03: Strava Connection Prompt

  EP02: Plan's Dashboard
    UC01: View Active Plans
    UC02: Create a Plan
    UC03: View Plan Details
    UC04: View all plans
    UC05: Edit plan
    UC06: Delete plan
    UC07: Update activity to plan
  EP03: Home - Social Feed
    UC01: View activities on Feed
    UC02: Search friend by name
    UC03:Follow friends
    UC04:View friends profile/wall
    UC05:Like - Kudos

  EP04- Setting
    UC01: Link to Strava
    UC02: Measurement system
    UC03: Delete account

```

## Roadmap

See the canonical [Planthor roadmap](Roadmap) for priorities, phases, user stories, and acceptance criteria.

## Legal consideration

To avoid unnecesary legal actions, try to avoid these hot topics:

- (Strava) *No Community Leaderboards*: The preamble strictly forbids applications that "compete with or replicate Strava functionality." Strava aggressively enforces this against third-party community leaderboards, virtual races, or social activity feeds. Planthor's achievements must remain focused on personal milestones rather than comparing users against one another.
- (Strava) *The "Siloed Data" Rule*: The agreement explicitly states: "Strava Data provided by a specific user can only be displayed or disclosed in your Developer Application to that user.". If Planthor eventually includes any social sharing or group features, you cannot display raw Strava stats (like a specific run's distance, pace, or map) to anyone other than the athlete who recorded it.
- (Strava) *Data Deletion Requirements (Section 4.4)*: The agreement mandates that if a user revokes Planthor's access, or if you terminate the project, your backend must promptly and permanently delete all their Strava Data from your system.

References:

- [Strava API Agreement](https://www.strava.com/legal/api)
