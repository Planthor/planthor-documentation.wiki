# Epic01 - Authentication
## UC01: Log-in by Facebook Account
UI : https://www.figma.com/design/yqTi4zKDeLGvZXZiepxFAB/Planthor?node-id=0-1&t=EbUI3T9PcDe4hQva-1

> [!CAUTION]
> Trung note: We still need to pull the user's name and avatar from social account for login authentication, to fast-onboarding user without the need to manually setup avatar, name. For goal-link authentication purpose (Strava, Github) we just need to have the username to know which account of Facebook is link to which account of strava

> [!CAUTION]
> Trung note: This is important info, but we need to move this to different Page, so we have a clear Use Case information.

| Section | Details |
| :--- | :--- |
| **UC01** | **Log-in by Facebook Account** |
| **Dependencies** | • *Epic01* Authentication <br> • *Objective* Frictionless Onboarding & Trust |
| **Description** | Single Sign-On (SSO) flow allowing an athlete to securely authenticate and generate a Planthor user profile via Facebook. |
| **Precondition** | • The user has installed the Planthor mobile application. <br> • The user is currently unauthenticated. <br> • The user possesses a valid, active Facebook account. |
| **Actors** | **Primary:** End User (Athlete)<br>**Secondary:** Planthor System<br>**Tertiary:** Third-Party OAuth Provider (Facebook) |
| **Ordinary Sequence** | **1. User** - Navigates to Planthor Login/Sign-Up screen.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.1 System** - Displays "Continue with Facebook" button.<br>**2. User** - Taps "Continue with Facebook".<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.1 System** - Redirects to Facebook OAuth consent screen.<br>**3. User** - Selects Facebook account & authorizes Planthor.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.1 External provider - Facebook** - Returns an authorization token.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.2 System** - Validates the token and checks if email is registered.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.3 System** - Provisions Profile, issues a JWT, and logs user in.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.4 System** - Redirects user to the "Connect to Strava" onboarding screen. |
| **Postcondition** | The system maps the account to the social identity, generates a session token, and redirects the user to the next appropriate screen. |
| **Exceptions** | **Step 3 (EF1):** User Denies Authorization on Facebook screen -> cancel login.<br>**General (EF2):** No Internet Connection -> show warning toast.<br>**General (EF3):** External provider API Timeout -> show error banner. |
| **Alternate Flows** | **Step 3.2 (AF1):** Returning User Log-In - System recognizes the email/Provider ID. It skips step 3.3 (profile generation), issues a new JWT, and logs the user in directly to the User's Dashboard. |
| **Business Rules** | • System explicitly pulls Name and Profile Picture for instant personalization. |
| **Target KPI** | • >85% Sign-Up Conversion Rate.<br>• >70% Adoption Rate. |


---

## UC02 - Log Out

| Section | Details |
| :--- | :--- |
| **UC02** | **Log Out** |
| **Dependencies** | • *Epic01* Authentication <br> • *Objective* Security & Resource Management |
| **Description** | Allows an authenticated athlete to securely terminate their session, clearing all local cached data and invalidating the backend token. |
| **Precondition** | • The user is currently authenticated with an active session.<br>• The user is actively using the application (e.g., viewing Dashboard/Settings). |
| **Actors** | **Primary:** End User (Athlete)<br>**Secondary:** Planthor System |
| **Ordinary Sequence** | **1. User** - Navigates to the "Profile / Settings" interface and taps the "Log Out" CTA.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.1 System** - Presents a confirmation modal: "Are you sure you want to log out?".<br>**2. User** - Confirms by tapping "Yes, Log Out".<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.1 System** - Sends a `POST /logout` request to the backend to invalidate the active JWT.<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.2 System** - Backend successfully invalidates the token, blacklists it, and responds with 200 OK.<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.3 System** - Mobile app irreversibly purges all local disk storage (tokens, cached runs, profile) for privacy.<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.4 System** - Redirects the user to the unauthenticated Login/Sign-Up splash screen. |
| **Postcondition** | The user's local session token is cleared, local data is purged, backend invalidates the session, and user returns to Login screen. |
| **Exceptions** | **Step 1.1 (EF1):** User Cancels Log Out -> Modal closes gracefully, user remains fully authenticated on the Settings screen.<br>**Step 2.1 (EF2):** Backend Timeout During Log Out -> System defaults to Offline Log Out fail-safe (AF1). |
| **Alternate Flows** | **Step 2.1 (AF1):** Offline Log Out (Forced Local Clear) - Mobile app identifies offline state, explicitly purges local storage, logs user out locally, and queues a background task to invalidate backend JWT upon returning online. |
| **Business Rules** | • System must irreversibly purge all local disk storage to ensure total privacy upon logout. |
| **Target KPI** | • 100% of initiated logouts result in successfully cleared local storage and revoked JWTs.<br>• Near-zero support inquiries reporting unauthorized access on previously used devices. |
| **Comments** | • Privacy & Compliance: Ensure that the "Log Out" action instantly and irretrievably scrubs local PII (Personally Identifiable Information) from the device cache, fully complying with standard data protection protocols (GDPR/CCPA frameworks). |

---

# Epic02 - Dashboard
## UC01: Dashboard Landing & Strava Connection pop-up

| Section | Details |
| :--- | :--- |
| **UC01** | **Dashboard Landing & Strava Connection pop-up** |
| **Dependencies** | • *Epic02* Dashboard <br> • *Objective* Seamless Onboarding & Engagement |
| **Description** | Initial dashboard load prompting the user to connect their Strava account to visualize their running progression natively. |
| **Precondition** | • The user has logged in successfully via Facebook. |
| **Actors** | **Primary:** End User (Athlete)<br>**Secondary:** Planthor System<br>**Tertiary:** External Provider (Strava) |
| **Ordinary Sequence** | **1. User** - Lands on the dashboard for the very first time.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.1 System** - Displays Dashboard UI in background, immediately overlaying a Modal Popup: "Connect to Strava to track your progress automatically."<br>**2. User** - Taps "Connect to Strava".<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.1 System** - Initiates Strava OAuth flow.<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.2 External provider - Strava** - Authenticates the user and returns info.<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.3 System** - Returns user to dashboard, the modal is fully gone.<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.4 System** - Top of dashboard now securely displays an "Activity Summary" section.<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.5 System** - Below summary, system renders the user's running plans (empty state if none exist). |
| **Postcondition** | User connects to Strava or dismisses the prompt, landing on a fully rendered dashboard showing their active/past plans. |
| **Exceptions** | **Step 2.1 (EF1):** Strava Auth Failure -> User is returned to dashboard. Error toast appears: "Failed to connect to Strava. Please try again." The persistent widget remains. |
| **Alternate Flows** | **Step 2 (AF1):** User Dismisses Modal - Taps "Ask me later" or closes modal. System closes the modal. A persistent "Connect to Strava" widget remains visible at the top. User can view/create plans normally without being blocked. |
| **Business Rules** | • Encourage users to connect Strava immediately without hard-blocking access to the core tracking tool. |
| **Target KPI** | • >75% of new users explicitly connect to Strava within their first session. |


---

## UC02: Strava Connection Prompt

| Section | Details |
| :--- | :--- |
| **UC02** | **Strava Connection Prompt** |
| **Dependencies** | • *Epic02* Dashboard <br> • *Objective* Conversion & Data Enrichment |
| **Description** | Persistent Strava connection indicator and explicit OAuth integration flow for users who skipped the initial onboarding modal. |
| **Precondition** | • The user is logged into Planthor via Facebook.<br>• The user has *not* connected their Strava account.<br>• The user is viewing the Dashboard. |
| **Actors** | **Primary:** End User (Athlete)<br>**Secondary:** Planthor System<br>**Tertiary:** External Provider (Strava) |
| **Ordinary Sequence** | **1. User** - Views Dashboard UI.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.1 System** - Detects no active Strava OAuth token.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.2 System** - Displays a persistent "Connect Strava" indicator banner/button at the top of the dashboard.<br>**2. User** - Taps the "Connect Strava" indicator.<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.1 System** - Halts any background polling, initiates Strava OAuth flow, and redirects the user to the Strava authorization screen.<br>**3. User** - Explicitly grants Planthor permission to access their Strava data.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.1 External provider - Strava** - Redirects user back to Planthor with authorization code.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.2 System** - Exhanges code for access/refresh token and seamlessly links it to the profile.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.3 System** - Returns user to the native Dashboard UI.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.4 System** - Removes "Connect Strava" indicator. Unlocks Activity Summary section, populating it with recent Strava performance data. |
| **Postcondition** | User's Strava account is connected. The indicator is removed from the dashboard, and Strava activity summaries are fetched and displayed. |
| **Exceptions** | **Step 3.2 (EF1):** Token Exchange Failure / API Timeout -> User is returned to Dashboard. Warning toast appears: "Failed to connect to Strava. Please try again later." Indicator remains visible for future retry. |
| **Alternate Flows** | **Step 3 (AF1):** User Cancels Authorization - Taps "Cancel" on Strava auth screen. User receives System redirect back to Planthor Dashboard. Toast notification: "Strava connection cancelled." Indicator remains visible. |
| **Business Rules** | • System must enable automatic syncing of completed runs to directly power dashboard analytics and visualizations. |
| **Target KPI** | • Tracks the % of users who skipped the initial modal but seamlessly connect via this indicator within 7 days.<br>• Tap-Through Rate (TTR): Number of indicator taps vs. total dashboard views by unconnected users. |


---

## UC03: Create a Plan

| Section | Details |
| :--- | :--- |
| **UC03** | **Create a Plan** |
| **Dependencies** | • *Epic02* Dashboard <br> • *Objective* Activation & Granular Tracking |
| **Description** | Single-page form enabling an athlete to strictly declare a new 1-level fiat fitness project mapped by Sport Type to establish app stickiness. |
| **Precondition** | • The user is logged into the Planthor system.<br>• The user is viewing the Dashboard. |
| **Actors** | **Primary:** End User (Athlete)<br>**Secondary:** Planthor System |
| **Ordinary Sequence** | **1. User** - Taps the "Create New Plan" button on the Dashboard.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.1 System** - Opens the 'Create Plan' single-page view.<br>**2. User** - Fills out the overarching Plan Goal section: entering Plan Name, selecting Sport Type, setting Start Date and End Date, and defining the Goal metric.<br>**3. User** - Taps "Save Plan" at the bottom of the form.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.1 System** - Saves the Plan to the database.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.2 System** - Returns user to Dashboard and distinctly displays a success toast/banner: "Plan created successfully!". The dynamic new plan is visible immediately. |
| **Postcondition** | A new 1-level Plan is saved to the database. The new plan appears immediately in the User's Plans List on the Dashboard. |
| **Exceptions** | **General (EF1):** User leaves mandatory fields blank -> System prevents save and highlights required inline fields natively within the UI. |
| **Alternate Flows** | **Step 2 (AF1):** User Abandons Creation - User taps physical/UI "Back" or "Cancel" before saving. System reliably prompts dirty-state warning: "You have unsaved changes. Discard plan?" If user explicit confirms, system discards data and returns user to the Dashboard. |
| **Business Rules** | • **BR1 (Flat Structure):** A plan is a single-level entity defined strictly by Start/End Date, Sport Type, and Goal. It does not contain hierarchical nested child steps.<br>• **BR2 (Concurrent Overlapping):** A user may have multiple active plans for the exact same Sport Type with overlapping date ranges.<br>• **BR3 (Ghost Aggregate Pattern):** System must NOT store a hardcoded progress value inside the `Plan` record. Progress is explicitly calculated dynamically on-read by summing raw activities matching the criteria. |
| **Target KPI** | • Plan Creation Completion Rate: % of users who start creating a plan and successfully explicitly save it.<br>• Average Plans per User: Number of plans users natively create (indicator of engagement depth). |

