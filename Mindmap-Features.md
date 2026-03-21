```mermaid
mindmap
((Planthor))
  User's Dashboard
    Create / Edit running plan
      Plan name
      Description
      Sport type
      (start → end date)
      Scheduled runs by date
      Distance / time goals
    Delete plan
    View user's plans list
    Share to social
    View Plan
      Plan info
      Plan progress
      View complete Sport session
        Title, distance, moving time...
        Sport type
  Social Feed
    (Search friend by name)
    Follow friends
    View friends wall
    View friends’ activities on Feed
    (Like - Kudos)
    Auto Share plan progress to feed when sport session complete
  Authentication
    Log-in by Facebook / Google Authentication
    Connect to Strava
    Logout
  Profile
    (sync from Strava)
    Privacy settings
      Public
      Private
```
# Roadmap
 Product Roadmap: Planthor

**Prepared by:** Product Owner (using PM Frameworks)
**Team Capacity:** 1 Frontend Engineer (FE), 1 Backend Engineer (BE), 1 DevOps Engineer, 1 Product Owner (PO).

---

 1. Prioritization Framework (MoSCoW)
To maximize our lean team setup, we must focus solely on the "Must-Haves" to validate our core value proposition (creating plans and syncing Strava data) before moving to the "Should-Haves" (social network elements).

- **Must-Have (MVP):** User Authentication, Strava Sync, Dashboard (View & CRUD Running Plans).
- **Should-Have (V1.1):** Social Feed foundation (Follow friends, View their activities, Detailed Session View).
- **Could-Have (V1.2):** Deep Engagement (Kudos, Share externally), Privacy Settings.

---

 2. Phased Execution Roadmap

 Phase 1: MVP - Core Utility
**Objective:** Deliver the core utility. A user must be able to log in securely, connect their Strava, and view their personalized running track & plan progress.

**Key Features:**
- **Authentication:** FB/Google Login, Connect to Strava APIs, Logout.
- **Profile:** Base syncing from Strava.
- **Dashboard Core:** 
  - Create / Edit running plan (Name, description, sport type, dates, scheduled runs, distance/time goals).
  - Delete plan.
  - View user's plans list.
  - View Plan (Plan info & progress).

**Resource Allocation:**
- **DevOps:** Setup CI/CD pipeline, provision AWS/GCP resources (database, servers), configure SSL and domain, manage Strava API rate limits.
- **Backend:** Auth service, Strava Webhooks & Data ingestion engine, Plan CRUD logic, Database Schema.
- **Frontend:** Landing / Auth flow, Dashboard UI (React/Vue/etc.), Forms with validation (Error states).

---

 Phase 2: Social Foundations 
**Objective:** Introduce retention loops through the social feed, allowing users to see their friends' active sessions inside the app.

**Key Features:**
- **Dashboard Ext:** View complete sport session (Title, distance, moving time, sport type).
- **Social Feed:** 
  - Search/Find by name.
  - Follow friends.
  - View friends wall.
  - View friends’ activities on Feed.

**Resource Allocation:**
- **DevOps:** Scale Database to support relational feed queries, implement caching (e.g., Redis).
- **Backend:** Feed generation algorithm, Follow/Unfollow graph logic, Strava event mapping to social feed.
- **Frontend:** Feed UI scrolling, Friend discovery UI, Activity cards.

---

 Phase 3: Deep Engagement & Controls 
**Objective:** Stimulate viral growth through external sharing and user interactions, while keeping user data safe with robust privacy controls.

**Key Features:**
- **Social Feed:** Kudos (likes on activities).
- **Dashboard/Feed:** Share plan progress when sport session completes (to social media).
- **Profile:** Privacy settings (Public vs. Private profiles/activities).

**Resource Allocation:**
- **DevOps:** Security hardening, optimization of media sharing.
- **Backend:** Kudos transactional logic, authorization middleware for Privacy guards.
- **Frontend:** Kudos micro-animations, Share intents (OS level sharing), Settings UI menus.

---


