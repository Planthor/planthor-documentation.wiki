# Features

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
    UC02: Messuare system
    UC03: Delete account

```

## Roadmap

Product Roadmap: Planthor

**Prepared by:** Product Manager
**Team Capacity:** 1 Frontend Engineer (FE), 1 Backend Engineer (BE), 1 DevOps Engineer, 1 Product Owner (PO).

---

**1. Prioritization Framework (MoSCoW)**
To maximize our lean team setup and reduce time-to-market, we apply the MoSCoW framework. Our primary goal is to validate the core user value (personal training utility) before investing in network effects (social features).

- **Must-Have (MVP):** EP01-Authentication, EP04-Setting (Strava Link), and EP02-Dashboard (Core Plan CRUD and Manual Sync).
- **Should-Have (V1.1):** EP03-Social Feed foundations (Follow graph, Feed viewing).
- **Could-Have (V1.2):** Viral Engagement loops (Kudos, Auto-sharing activity).

---

**2. Phased Execution Roadmap**

 **Phase 1: MVP - Core Utility & Retention Engine**

**Objective:** Deliver the foundational single-player experience. Users must be able to securely authenticate, connect their tracking source (Strava), and visually manage their running plans.

**Key Features:**

- **Authentication (EP01):** Log-in by Facebook, Logout.
- **Settings & Data Integration (EP04):** Link to Strava (OAuth), Delete account (Compliance).
- **User's Dashboard (EP02):**
  - Create / Edit running plan.
  - Delete plan.
  - View user's plans list.
  - View Plan (Plan info / progress).
  - View complete a Sport activity.
  - Manual sync Sport activity (Lean initial approach to data ingestion).

 **Phase 2: Social Discovery & Networking Foundations**

**Objective:** Transition from a single-player utility to a multiplayer community. Users can connect with others and view individual activity by directly visiting a friend's personal wall.

**Key Features:**

- **Social Network Core (EP03):**
  - Search friend by name.
  - Follow friends.
  - View friends wall.

 **Phase 3: The Social Feed, Deep Engagement & Viral Loops**

**Objective:** Stimulate DAU through an aggregated Social Feed, frictionless social validation (Kudos), and automated sharing mechanics.

**Key Features:**

- **Social Feed & Engagement (EP03):**
  - View friends' activities on Feed (Aggregated timeline).
  - Like - Kudos.
  - Auto Share plan progress to feed when sport session complete.

## Legal consideration

To avoid unnecesary legal actions, try to avoid these hot topics:

- (Strava) *No Community Leaderboards*: The preamble strictly forbids applications that "compete with or replicate Strava functionality." Strava aggressively enforces this against third-party community leaderboards, virtual races, or social activity feeds. Planthor's achievements must remain focused on personal milestones rather than comparing users against one another.
- (Strava) *The "Siloed Data" Rule*: The agreement explicitly states: "Strava Data provided by a specific user can only be displayed or disclosed in your Developer Application to that user.". If Planthor eventually includes any social sharing or group features, you cannot display raw Strava stats (like a specific run's distance, pace, or map) to anyone other than the athlete who recorded it.
- (Strava) *Data Deletion Requirements (Section 4.4)*: The agreement mandates that if a user revokes Planthor's access, or if you terminate the project, your backend must promptly and permanently delete all their Strava Data from your system.

References:

- [Strava API Agreement](https://www.strava.com/legal/api)
