# Epic01 - Authentication
## UC01: Log-in by Facebook Account
UI : https://www.figma.com/design/yqTi4zKDeLGvZXZiepxFAB/Planthor?node-id=0-1&t=EbUI3T9PcDe4hQva-1


| Section | Details |
| :--- | :--- |
| **UC01** | **Log-in by Facebook Account** |
| **Dependencies** | • *Epic01* Authentication <br> • *Objective* Frictionless Onboarding & Trust |
| **Description** | Single Sign-On (SSO) flow allowing an athlete to securely authenticate and generate a Planthor user profile via Facebook. |
| **Precondition** | • The user has installed the Planthor mobile application. <br> • The user is currently unauthenticated. <br> • The user possesses a valid, active Facebook account. |
| **Actors** | **Primary:** End User (Athlete)<br>**Secondary:** Planthor System<br>**Tertiary:** Third-Party OAuth Provider (Facebook) |
| **Ordinary Sequence** | **1. User** - Navigates to Planthor Login/Sign-Up screen.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.1 System** - Displays "Continue with Facebook" button.<br>**2. User** - Taps "Continue with Facebook".<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.1 System** - Redirects to Facebook OAuth consent screen.<br>**3. User** - Selects Facebook account & authorizes Planthor.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.1 External provider - Facebook** - Returns an authorization token.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.2 System** - Validates the token and checks if email is registered.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.3 System** - Provisions Profile, issues a JWT, and logs user in.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.4 System** - Redirects user to the Home page. |
| **Postcondition** | The system maps the account to the social identity, generates a session token, and redirects the user to the next appropriate screen. |
| **Exceptions** | **Step 3 (EF1):** User Denies Authorization on Facebook screen -> cancel login.<br>**General (EF2):** No Internet Connection -> show warning toast: "No connection".<br>**General (EF3):** External provider API Timeout -> show error toast: "Authentication timed out. Please try again later." |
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

## UC03: Strava Connection Prompt

| Section | Details |
| :--- | :--- |
| **UC03** | **Strava Connection Prompt** |
| **Dependencies** | • *Epic01* Authentication <br> • *Objective* Conversion & Data Enrichment |
| **Description** | Persistent Strava connection indicator and explicit OAuth integration flow for users who skipped the initial onboarding modal. |
| **Precondition** | • The user is logged into Planthor via Facebook.<br>• The user has *not* connected their Strava account.<br>• The user is viewing the Plan dashboard. |
| **Actors** | **Primary:** End User (Athlete)<br>**Secondary:** Planthor System<br>**Tertiary:** External Provider (Strava) |
| **Ordinary Sequence** | **1. User** - Views Plan dashboard UI.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.1 System** - Detects no active Strava OAuth token.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.2 System** - Displays a persistent "Not connected" indicator banner/button at the top of the Plan dashboard.<br>**2. User** - Taps the "Not connected" indicator.<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.1 System** - Halts any background polling, initiates Strava OAuth flow, and redirects the user to the Strava authorization screen.<br>**3. User** - Explicitly grants Planthor permission to access their Strava data.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.1 External provider - Strava** - Redirects user back to Planthor with authorization code.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.2 System** - Exhanges code for access/refresh token and seamlessly links it to the profile.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.3 System** - Returns user to the native Plan dashboard UI.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.4 System** - Removes "Not connected" indicator. |
| **Postcondition** | User's Strava account is connected and the "Not connected" indicator is removed from the Plan dashboard. |
| **Exceptions** | **Step 3.2 (EF1):** Token Exchange Failure / API Timeout -> User is returned to Plan dashboard. Warning toast appears: "Failed to connect to Strava. Please try again later." Indicator remains visible for future retry. |
| **Alternate Flows** | **Step 3 (AF1):** User Cancels Authorization - Taps "Cancel" on Strava auth screen. User receives System redirect back to Planthor Plan dashboard. Toast notification: "Strava connection cancelled." Indicator remains visible. |
| **Business Rules** | • System must enable automatic syncing of completed runs to directly power dashboard analytics and visualizations. |
| **Target KPI** | • Tracks the % of users who skipped the initial modal but seamlessly connect via this indicator within 7 days.<br>• Tap-Through Rate (TTR): Number of indicator taps vs. total dashboard views by unconnected users. |

---

# Epic02 - Plan dashboard

## UC01: View Active Plans

| Section | Details |
| :--- | :--- |
| **UC01** | **View Active Plans** |
| **Dependencies** | • *Epic02* Plan dashboard <br> • *Objective* Primary User Engagement |
| **Description** | The central Plan dashboard view serving as the user's primary interface. It displays the comprehensive list of active fitness plans and their dynamically calculated current progress based on the Ghost Aggregate architectural pattern. |
| **Precondition** | • The user is successfully authenticated.<br>• The user has at least one active plan (to view the populated state). |
| **Actors** | **Primary:** End User (Athlete)<br>**Secondary:** Planthor System |
| **Ordinary Sequence** | **1. User** - Opens the app and click on the primary Plans tab.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.1 System** - Fetches the user's active Plan records from the backend.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.2 System** - Computes on-the-fly Ghost Aggregate progress (activities belonging to the plan's timeframe and sport type).<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.3 System** - Renders the Active Plans list with visual progress indicators. |
| **Postcondition** | The user receives a real-time snapshot of their ongoing progress across all active fiat goals. |
| **Exceptions** | **General (EF1):** Network failure during fetch -> System displays a toast: "Failed to update data - Please try again". Plan dashboard continues to show cached data with an offline indicator. |
| **Alternate Flows** | **Alternate (AF1):** Empty State -> If the user has zero active plans, the system displays an empty state with the title "No Active Plans Yet" and subtext "You don't have any active performance plans. Start your journey today!". The Create Plan FAB (+) remains accessible. |
| **Business Rules** | • **BR1 (Ghost Aggregate Enforcement):** Plan progress is NEVER stored as a static column. The system dynamically sums matching activities occurring within the Plan's `StartDate` and `EndDate`.<br>• **BR2 (Over-Achievement Logic):** Progress calculation natively allows >100% completion (e.g., 120% / 12 out of 10 walks) without breaking UI limits or capping the aggregate sum.<br>• **BR3 (Progress Ring Color Code):** The ring and icon are Blue while in-progress (<100%) and instantly transition to Green upon reaching/surpassing the 100% threshold.<br>• **BR4 (Timezone Enforcement):** All date boundary calculations (e.g., determining if `EndDate >= Today`) MUST be evaluated based on the User's Local Timezone, not UTC, to prevent premature locking of plans. |
| **UI Components & Rules** | • **Not connected Badge**: Pill indicator. *Rule:* Displays "Not connected" ONLY if the user hasn't successfully linked an external sync source (like Strava); tapping triggers the interaction sequence defined in **EP01 - UC03**.<br>• **Refresh Icon**: Action icon. *Rule:* Displays ONLY if the user HAS successfully connected a sync source (like Strava); tapping triggers a manual background sync of activities. **UI State:** While syncing, the icon spins and a subtle "Syncing..." toast appears. Once complete, the spin stops.<br>• **Plan Card**: Container for a single plan. *Rule:* Scrollable vertically. Ordered first by In-progress plans (closest End Date), then followed by Completed plans (closest End Date).<br>• **Sport Progress Ring**: Circular indicator around the sport icon on Active Plans and All Plans pages. *Rule:* The stroke arc dynamically fills based on the % progress of that specific plan. It becomes a full Green ring if >= 100%.<br>• **Metric Display (Value / Target)**: "40 / 100 km" format. *Rule:* The numerator is the exact Ghost Aggregate calculation; unit label dynamically maps to the target.<br>• **Percentage Achieved Text**: Text string displaying the percentage. *Rule:* Displays Blue text for <100%, Green text for >= 100%.<br>• **Completion State Icons**: Contextual visual flair. *Rule:* Displays a green 'checkmark' upon hitting exactly 100%, and a green 'celebration/party popper' icon if the user over-achieves (>100%).<br>• **Details Button**: Secondary CTA on each card. *Rule:* Navigates to a detailed analytical breakdown of that specific plan's underlying activities (UC03).<br>• **View All Plans Link**: Inline text link at the list bottom. *Rule:* Navigates the user to their historical / paginated plans archive view.<br>• **Create Plan FAB (+)**: Persistent Floating Action Button. *Rule:* Primary core CTA mapped directly to trigger UC02 (Create a Plan). |
| **Target KPI** | • >80% DAU/MAU engage heavily with this specific screen.<br>• High CTR (Click-Through Rate) on the interior 'Details' CTA. |


---

## UC02: Create a Plan
UI:https://www.figma.com/design/yqTi4zKDeLGvZXZiepxFAB/Planthor?node-id=49-1260&t=n2q6LCLz7mVUijaU-0
| Section | Details |
| :--- | :--- |
| **UC02** | **Create a Plan** |
| **Dependencies** | • *Epic02* Plan dashboard <br> • *Objective* Activation & Granular Tracking |
| **Description** | Single-page form enabling an athlete to strictly declare a new 1-level fiat fitness project mapped by Sport Type to establish app stickiness. |
| **Precondition** | • The user is logged into the Planthor system.<br>• The user is viewing the Plan dashboard. |
| **Actors** | **Primary:** End User (Athlete)<br>**Secondary:** Planthor System |
| **Ordinary Sequence** | **1. User** - Taps the "Create New Plan" button on the Plan dashboard.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.1 System** - Opens the 'Create Plan' single-page view.<br>**2. User** - Fills out the overarching Plan Goal section: entering Plan Name, selecting Sport Type, setting Start Date and End Date, and defining the Goal metric.<br>**3. User** - Taps "Save Plan" at the bottom of the form.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.1 System** - Saves the Plan to the database.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.2 System** - Returns user to Plan dashboard and distinctly displays a success toast: "Plan created successfully!". The dynamic new plan is visible immediately. |
| **Postcondition** | A new 1-level Plan is saved to the database. The new plan appears immediately in the User's Plans List on the Plan dashboard. |
| **Exceptions** | **General (EF1):** User leaves mandatory fields blank -> System prevents save and highlights required inline fields natively within the UI. |
| **Alternate Flows** | **Step 2 (AF1):** User Abandons Creation - User taps physical/UI "Back" or "Cancel" before saving. System discards any unsaved data and immediately returns the user to the Plan dashboard without a confirmation prompt. |
| **Business Rules** | • **BR1 (Flat Structure):** A plan is a single-level entity defined strictly by Start/End Date, Sport Type, and Goal. It does not contain hierarchical nested child steps.<br>• **BR2 (Concurrent Overlapping):** A user may have multiple active plans for the exact same Sport Type with overlapping date ranges.<br>• **BR3 (Ghost Aggregate Pattern):** System must NOT store a hardcoded progress value inside the `Plan` record. Progress is explicitly calculated dynamically on-read by summing raw activities matching the criteria. |
| **UI Components & Rules** | • **Plan Name Input**: Text field for the plan's custom name. *Rule:* Mandatory string, max 50 characters.<br>• **Sport Type Dropdown**: Selectable list for the Sport Type. *Rule:* Mandatory selection, options: Run, Walk, Hike, Ride; default is "Run".<br>• **Target Distance Input**: Numeric input with unit label (km or mi). *Rule:* Mandatory numeric, must be > 0 and **maximum 99,999**. This 5-digit max limit prevents UI layout overflow whether the user selects km or miles, while still allowing for extreme 1-year goals.<br>• **Start Date Picker**: Calendar input for start date. *Rule:* Mandatory date, defaults to Today.<br>• **End Date Picker**: Calendar input for finish date. *Rule:* Mandatory date, must be $\ge$ Start Date.<br>• **Save Plan Button**: Primary CTA to submit. *Rule:* **Disabled by default.** Re-evaluates validity only when a field loses focus (**On-blur**). Becomes Enabled when ALL fields are valid. A final validation sweep is performed upon tapping to prevent race conditions. |
| **Error States** | **Network Timeout/Offline (ES1):** System fails to reach backend upon saving. -> *Action:* Cache plan input locally, display an actionable toast ("Unable to save at the moment. Please try again."), preventing data loss and user frustration.<br>**Server Error (5xx) (ES2):** Backend failure during plan creation. -> *Action:* Retain user's form input (do not clear fields), log the failure for monitoring, and show a user-friendly toast ("Unable to save at the moment. Please try again.").<br>**Logical Validation Error (ES3):** End Date precedes Start Date. -> *Action:* Triggered on-blur. Show explicit inline feedback ("End date must be after start date") and keep Save Plan CTA disabled.<br>**Input Validation Error (ES4):** Plan Name exceeds 50 characters. -> *Action:* Allow typing beyond 50 characters. Triggered on-blur: show an error ("Plan name cannot exceed 50 characters") and keep the Save Plan CTA disabled. This informs the user of the limit only when violated, avoiding the need for permanent UI helper text.<br>**Input Validation Error (ES5):** Target Distance is empty, zero, or exceeds 99,999. -> *Action:* Triggered on-blur. Show inline red-text feedback ("Distance must be between 1 and 99,999") and keep Save Plan CTA disabled. |
| **Target KPI** | • Plan Creation Completion Rate: % of users who start creating a plan and successfully explicitly save it.<br>• Average Plans per User: Number of plans users natively create (indicator of engagement depth). |


---

## UC03: View Plan Details

| Section | Details |
| :--- | :--- |
| **UC03** | **View Plan Details** |
| **Dependencies** | • *Epic02* Plan dashboard <br> • *Objective* Growth & Performance Analysis |
| **Description** | A drill-down view for a specific plan providing a chronological breakdown of every individual activity contributing to the total progress. It enables athletes to audit their performance logs and manage the plan's metadata. |
| **Precondition** | • The user is authenticated.<br>• The user has at least one active plan.<br>• The user has tapped the "Details" CTA on a plan card (UC01). |
| **Actors** | **Primary:** End User (Athlete)<br>**Secondary:** Planthor System |
| **Ordinary Sequence** | **1. User** - Taps "Details" on an active plan card in the Plan dashboard (UC01).<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.1 System** - Transitions to the 'Plan Details' view for the selected ID.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.2 System** - Fetches all activities from the user's linked providers (e.g., Strava).<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.3 System** - Filters raw activities by the Plan's `SportType` and `Timeframe` (Start/End Date).<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.4 System** - Renders the top-level progress summary and the chronological Activity Ledger containing expandable activity cards. |
| **Postcondition** | The user audits the specific activities feeding into their plan and can optionally initiate modification or deletion. |
| **Exceptions** | |
| **Alternate Flows** | **Alternate (AF1):** Empty Ledger -> If no activities currently match the plan criteria, the ledger displays: "No matching activities found for this period. Keep moving!" |
| **Business Rules** | • **BR1 (Strict Filtering):** Only activities whose timestamp falls within [StartDate, EndDate] (inclusive) and match the Plan's `SportType` are listed.<br>• **BR2 (Read-Only Activities):** Individual activities in the ledger are read-only; they cannot be edited or deleted within Planthor to maintain data integrity with the external source.<br>• **BR3 (Dynamic Recalculation):** Any change to the Plan's metadata (e.g., extending the End Date) must trigger an immediate recalculation of the Ghost Aggregate and refresh the ledger. |
| **UI Components & Rules** | • **Plan Summary Header**: Top-level visual container. *Rule:* Displays top-bar title "Plan Details" along with global navigation/utility icons.<br>• **Edit Plan Button (Pencil Icon)**: Soft-blue circular action icon located on the Plan Summary Card below the Progress Ring. *Rule:* Tapping this button navigates the user to the 'Edit Plan' view (UC05). **ONLY visible if the plan is Active (Progress < 100% AND EndDate $\ge$ Today). If achieved or expired, this button is hidden.**<br>• **Activity Ledger**: Chronological list of activities (Newest first). *Rule:* Scrollable vertically. Each entry functions as an expandable accordion.<br>• **Performance Card (Collapsed)**: *Rule:* Displays top-level info including Title, Timestamp (e.g. March 25, 2026 at 7:26 AM), and primary core metric (Distance).<br>• **Performance Card (Expanded)**: *Rule:* Reveals a grid of detailed metrics mapped into 2 distinct groups based on Sport Type:<br>&nbsp;&nbsp;&nbsp;&nbsp;- **Group 1 (Run/Walk/Hike - Pace & Steps)**: Distance, Avg Pace, Moving Time, Elevation Gain, Max Elevation, Total Steps (or Calories).<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*(Contains: Run, Walk, Hike)*<br>&nbsp;&nbsp;&nbsp;&nbsp;- **Group 2 (Ride - Speed-based)**: Distance, Avg Speed, Moving Time, Elevation Gain, Max Elevation, Intensity/Power (or Calories).<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*(Contains: Ride)*<br>• **Back Navigation**: Header left icon. *Rule:* Returns the user directly to the Plan dashboard (UC01). |
| **Target KPI** | • Audit Frequency: Average number of detail-view visits per active plan.<br>• Plan Retention: Tracks if viewing details correlates with higher plan completion rates. |

---

## UC04: View All Plans

| Section | Details |
| :--- | :--- |
| **UC04** | **View All Plans** |
| **Dependencies** | • *Epic02* Plan dashboard <br> • *Objective* Primary User Engagement & Historical Tracking |
| **Description** | A comprehensive archive view displaying all of the user's fitness plans across their entire lifecycle (In-progress, Completed, Failed). Supports infinite scroll pagination. |
| **Precondition** | • The user is authenticated.<br>• The user tapped the "View All Plans" link from the Dashboard (UC01) or navigated via the bottom bar. |
| **Actors** | **Primary:** End User (Athlete)<br>**Secondary:** Planthor System |
| **Ordinary Sequence** | **1. User** - Taps the "View All Plans" link on the Plan dashboard.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.1 System** - Opens the "All Plans" page and requests the first page of plans (limit: 10 plans).<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.2 System** - Fetches and calculates progress for the requested plans (either dynamically or via snapshotted data, based on implementation).<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.3 System** - Renders the list, prioritizing In-progress plans, followed by past plans sorted by End Date descending.<br>**2. User** - Scrolls to the bottom of the list.<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.1 System** - Automatically fetches the next batch of 10 plans and appends them to the list (Infinite Scroll).<br>**3. User** - Taps "Details" on any plan card.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.1 System** - Navigates to the Plan Details view (UC03) for that specific plan. |
| **Postcondition** | The user successfully views their historical and current plans. |
| **Exceptions** | **Step 1.2/2.1 (EF1):** Network failure during fetch -> System displays an error toast: "Failed to load plans. Please try again." If it's the initial load, show a retry button or cached data. |
| **Alternate Flows** | **Alternate (AF1):** Empty State -> If the user has zero plans created, the system displays an empty state with the title "No Plans Yet" and subtext "You don't have any performance plans. Start your journey today!". |
| **Business Rules** | • **BR1 (Sorting Rule):** Plans currently in-progress are pinned to the top. Historical plans (past their End Date) are listed below them, sorted by End Date (newest to oldest).<br>• **BR2 (Pagination):** System retrieves plans in batches of 10 to optimize load times.<br>• **BR3 (Three-State UI Logic):**<br>&nbsp;&nbsp;&nbsp;&nbsp;**1. In-progress (Blue):** Plan `EndDate` $\ge$ Today AND Progress $<$ 100%.<br>&nbsp;&nbsp;&nbsp;&nbsp;**2. Achieved (Green):** Progress $\ge$ 100%. Displays a Green Ring, Green Text, and contextual completion icon (Checkmark for exactly 100%, Party Popper for $>100%$).<br>&nbsp;&nbsp;&nbsp;&nbsp;**3. Failed/Missed (Red):** Plan `EndDate` $<$ Today AND Progress $<$ 100%. Displays a Red Ring, Red Text, and a Red Cross icon.<br>• **BR4 (Ghost Aggregate Implementation):** The exact method of retrieving past plan progress (live calculation vs. database snapshotting) is deferred to the technical implementation layer. |
| **UI Components & Rules** | • **Not connected Badge**: Header pill indicator. *Rule:* Same as UC01; displays if Strava is not linked. Tapping triggers UC03 (Epic01).<br>• **Plan Card**: Same container UI as UC01.<br>• **Sport Progress Ring**: *Rule:* Adheres strictly to the Three-State UI Logic (Blue, Green, Red).<br>• **Details Button**: Secondary CTA on each card. *Rule:* Navigates to UC03 Plan Details. |
| **Target KPI** | • Archive Access Rate: % of active users who visit this screen.<br>• Retention Rate: Measures if users engaging with their past history show higher long-term retention. |

---

## UC05: Edit Active Plan

| Section | Details |
| :--- | :--- |
| **UC05** | **Edit Active Plan** |
| **Dependencies** | • *Epic02* Plan dashboard <br> • *Objective* Flexibility & Goal Calibration |
| **Description** | Allows an athlete to modify the parameters of an actively running fitness plan to adjust for changing circumstances, provided the plan has not yet been achieved or expired. Also provides direct access to initiate plan deletion. |
| **Precondition** | • The user is authenticated.<br>• The user is viewing the 'Plan Details' view (UC03) for an **Active** plan (Progress < 100% and EndDate $\ge$ Today). |
| **Actors** | **Primary:** End User (Athlete)<br>**Secondary:** Planthor System |
| **Ordinary Sequence** | **1. User** - Taps the Edit Plan (Pencil) icon button on the Plan Summary Card in the Plan Details view (UC03).<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.1 System** - Opens the 'Edit Plan' view, pre-filled with the plan's current data and displaying the form along with the primary "SAVE PLAN" CTA and secondary outlined "Delete Plan" CTA.<br>**2. User** - Modifies one or more fields (e.g., Plan Name, Target Distance, End Date).<br>**3. User** - Taps "SAVE PLAN".<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.1 System** - Validates the new inputs.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.2 System** - Overwrites the existing plan record in the database.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.3 System** - Immediately recalculates the Ghost Aggregate based on the new parameters.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.4 System** - Returns user to the Plan Details view with a success toast: "Plan updated successfully." |
| **Postcondition** | The Plan record is updated, and the Ghost Aggregate recalculates to reflect the new parameters. |
| **Exceptions** | **Step 3.1 (EF1):** User modifies End Date to a date in the past -> Triggered on-blur. System shows inline error ("End date cannot be in the past") and disables the 'SAVE PLAN' button.<br>**General (EF2):** Validation errors strictly inherit from UC02 (e.g., Target Distance > 99,999, empty fields). |
| **Alternate Flows** | **Step 2 (AF1):** User Abandons Edit - Taps "Cancel" or "Back". System discards any unsaved changes and immediately returns the user to the Plan Details screen without a confirmation prompt.<br>**Step 2 (AF2):** User Chooses to Delete Plan - Taps the outlined red "Delete Plan" button. System triggers the Delete confirmation flow (UC06). |
| **Business Rules** | • **BR1 (Strict Edit Access):** ONLY Active plans can be edited. Plans that reach 100% completion or pass their End Date are permanently locked and cannot be modified.<br>• **BR2 (Dynamic Recalculation):** Any saved change triggers a fresh calculation of the Ghost Aggregate. If the user decreases the Target Distance such that the current progress reaches $\ge$ 100%, the plan will immediately transition to the 'Achieved' locked state upon saving.<br>• **BR3 (No Audit Log):** Modifications overwrite the existing data directly; the system does not maintain a historical version log of the plan's previous parameters. |
| **UI Components & Rules** | • Shares identical form input components and validation rules with UC02 (Create a Plan), pre-filled with current data.<br>• **SAVE PLAN Button**: Primary Solid Blue CTA (`#0066FF`, `52px` height, `26px` border-radius). Submits form changes.<br>• **Delete Plan Button**: Secondary Outlined Red CTA (`1.5px` solid `#DC2626`, `26px` border-radius, `#DC2626` text). Tapping this button initiates the plan deletion flow (UC06). |
| **Target KPI** | • Modification Rate: % of active plans that undergo parameter adjustments. |

---

## UC06: Delete Plan

| Section | Details |
| :--- | :--- |
| **UC06** | **Delete Plan** |
| **Dependencies** | • *Epic02* Dashboard <br> • *Objective* Data Management & User Control |
| **Description** | Allows an athlete to permanently remove an **active** fitness plan from their profile via the 'Edit Plan' view (UC05). Includes a confirmation step. Achieved or expired plans cannot be deleted. |
| **Precondition** | • The user is authenticated.<br>• The user is navigating the 'Edit Plan' view (UC05) for an **Active** plan (Progress < 100% and EndDate $\ge$ Today). |
| **Actors** | **Primary:** End User (Athlete)<br>**Secondary:** Planthor System |
| **Ordinary Sequence** | **1. User** - Taps the outlined red "Delete Plan" button at the bottom of the 'Edit Plan' form (UC05).<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.1 System** - Overlays a Confirmation Pop-up displaying the Plan's summary (Name, Sport Type, Dates, Progress) and the warning: "Are you sure you want to delete this plan? This action cannot be undone."<br>**2. User** - Taps the primary red "Delete Plan" button in the modal.<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.1 System** - Permanently deletes the plan record from the backend database.<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.2 System** - Dismisses the pop-up and redirects the user back to the Dashboard (UC01) with a success toast: "Plan deleted successfully." |
| **Postcondition** | The specific Plan record is removed from the database. The user is returned to the Dashboard, and the deleted plan no longer appears in any list. |
| **Exceptions** | **Step 1.1 (EF1):** User Taps "Cancel" -> Pop-up closes, user remains on the Edit Plan screen (UC05). |
| **Alternate Flows** | **Step 2.1 (AF1):** Network Error during deletion -> System displays an error toast: "Failed to delete plan. Please check your connection and try again." The plan remains in the system. |
| **Business Rules** | • **BR1 (Strict Delete Access):** ONLY Active plans can be edited/deleted. Plans that reach 100% completion or pass their End Date are permanently locked and cannot be deleted.<br>• **BR2 (Permanence):** Plan deletion is irreversible. Once confirmed, the metadata is purged from the Planthor database.<br>• **BR3 (External Data Integrity):** Deleting a plan does NOT delete or modify individual activity records imported from Strava or other providers.<br>• **BR4 (UI Preview):** The delete confirmation pop-up must explicitly show the plan's current progress to ensure the user is aware of exactly what they are removing. |
| **UI Components & Rules** | • **Confirmation Pop-up**: Modal overlay with a dim background.<br>• **Delete Icon**: Red trash can icon within a circular background at the top of the modal.<br>• **Plan Preview Card**: Small card inside the modal showing Plan Name, Sport Type, Date Range, Metric (e.g., 40/100 KM), and Percentage.<br>• **Delete Plan Button**: High-emphasis Red CTA at the bottom of the modal.<br>• **Cancel Button**: Subtle outline or ghost button for dismissal. |
| **Target KPI** | • Accidental Deletion Rate: % of users who trigger the pop-up but choose "Cancel" (indicates the confirmation step is effective).<br>• Cleanup Rate: Number of deleted plans vs. total plans created (usage metric for data hygiene). |

---

# Epic04 - Settings

## UC01: View Settings Page

| Section | Details |
| :--- | :--- |
| **UC01** | **View Settings Page** |
| **Dependencies** | • *Epic04* Settings <br> • *Objective* User Account & App Configuration Management |
| **Description** | A centralized static dashboard allowing an authenticated user to view their profile overview and access various app configurations. The screen operates strictly on a cache-first basis to ensure instant load times without background network polling. |
| **Precondition** | • The user is currently authenticated.<br>• The user's profile and configuration data exists in local device storage. |
| **Actors** | **Primary:** End User (Athlete)<br>**Secondary:** Planthor System |
| **Ordinary Sequence** | **1. User** - Taps the "Settings" icon on the bottom navigation bar OR taps the Profile Avatar in the top-right corner of the global header.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.1 System** - Instantly retrieves the user's Profile Data (Name, Join Date, Avatar), App Connection state (Strava), and Units preference from Local Cache.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.2 System** - Renders the Settings UI seamlessly without any network loading indicators. |
| **Postcondition** | The user successfully views their current app configurations and profile summary. |
| **Exceptions** | **General (EF1):** Cache Corruption -> System fails to read local data. System gracefully falls back to a default state and triggers a forced network fetch to repair the cache. |
| **Alternate Flows** | None |
| **Business Rules** | • **BR1 (Strict Cache-Only):** The page strictly reads from local device storage upon viewing. It does NOT initiate any background API calls to refresh data. Data syncing to the server only occurs when the user explicitly triggers an action (e.g., toggles a setting).<br>• **BR2 (Read-Only Profile):** The Profile section (Avatar, Name) is currently read-only on this screen and has no interactive edit functionality. |
| **UI Components & Rules** | • **Profile Header**: Displays circular Avatar, First Name, and "Joined [Month] [Year]". Not clickable.<br>• **Preferences Card**: Contains "Connect to apps" (navigates to integrations) and "Units" (displays current selection, e.g., Kilometers/Miles).<br>• **Community Card**: Contains non-functional/external links to Social Media (Facebook, Instagram, X).<br>• **Action Buttons**: Distinct red text row for "Delete Account" and a primary blue button for "Sign out" at the bottom. |
| **Target KPI** | • 100% Cache hit rate causing 0ms network latency upon page load. |

---

## UC02: Connect to Apps (Strava)

| Section | Details |
| :--- | :--- |
| **UC02** | **Connect to Apps (Strava)** |
| **Dependencies** | • *Epic04* Settings <br> • *Objective* Data Integration |
| **Description** | Initiates the OAuth connection flow from the Settings page to link a user's Strava account to Planthor for automatic activity syncing. |
| **Precondition** | • The user is authenticated.<br>• The user has navigated to the "Connect to apps" screen.<br>• Strava is currently not connected. |
| **Actors** | **Primary:** End User (Athlete)<br>**Secondary:** Planthor System<br>**Tertiary:** External Provider (Strava) |
| **Ordinary Sequence** | **1. User** - Taps the blue "CONNECT" button on the Strava card.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.1 System** - Initiates the Strava OAuth flow and redirects the user to the external Strava authorization screen.<br>**2. User** - Explicitly grants Planthor permission to access their Strava data.<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.1 External provider - Strava** - Redirects user back to Planthor with an authorization code.<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.2 System** - Exchanges the code for an access token and links it to the user's profile.<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.3 System** - Refreshes the UI: The button changes to a gray "DISCONNECT", the text "• CONNECTED" appears in green, and a green checkmark icon is displayed. |
| **Postcondition** | User's Strava account is linked. New activities from Strava will automatically sync to Planthor. |
| **Exceptions** | **Step 2 (EF1):** User Cancels Authorization on Strava screen -> User is redirected back to the "Connect to apps" screen. UI remains in the unconnected state. |
| **Alternate Flows** | None. |
| **Business Rules** | • **BR1 (OAuth Dependency):** The connection logic identically follows the OAuth handshake defined in Epic01-UC03. |
| **UI Components & Rules** | • **Strava Card (Unconnected)**: Displays Strava logo, title, description, and a primary blue "CONNECT" button. |
| **Target KPI** | • High completion rate for users who tap "CONNECT". |

---

## UC03: Disconnect App (Strava)

| Section | Details |
| :--- | :--- |
| **UC03** | **Disconnect App (Strava)** |
| **Dependencies** | • *Epic04* Settings <br> • *Objective* Data Control |
| **Description** | Allows the user to revoke Planthor's access to their Strava account, stopping future automatic activity syncing. |
| **Precondition** | • The user is authenticated.<br>• The user is on the "Connect to apps" screen.<br>• Strava is currently connected (UI shows "DISCONNECT" button). |
| **Actors** | **Primary:** End User (Athlete)<br>**Secondary:** Planthor System |
| **Ordinary Sequence** | **1. User** - Taps the gray "DISCONNECT" button on the Strava card.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.1 System** - Overlays a Confirmation Pop-up: "Are you sure you want to disconnect Strava? Your past activities won't be deleted, but new ones won't sync automatically."<br>**2. User** - Taps the "Yes, Disconnect" confirmation button.<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.1 System** - Sends a request to the backend to revoke/delete the Strava OAuth token.<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.2 System** - Refreshes the UI: The card reverts to the unconnected state (Blue "CONNECT" button, removing the green "CONNECTED" text and checkmark). |
| **Postcondition** | Strava token is revoked. Future activities will no longer sync. |
| **Exceptions** | **Step 1.1 (EF1):** User Taps "Cancel" on Pop-up -> Modal closes, Strava remains connected. |
| **Alternate Flows** | None. |
| **Business Rules** | • **BR1 (Data Integrity):** Disconnecting an app does NOT delete or alter any past activities that have already been synced to the Planthor database. It solely halts future ingestion.<br>• **BR2 (Confirmation Requirement):** A destructive action like unlinking a primary data source MUST require explicit confirmation via a modal to prevent accidental disruption of service. |
| **UI Components & Rules** | • **Strava Card (Connected)**: Displays Strava logo, "• CONNECTED" green indicator, green checkmark, and a gray secondary "DISCONNECT" button.<br>• **Confirmation Modal**: Contains warning text, a "Cancel" button, and a destructive "Yes, Disconnect" button. |
| **Target KPI** | • Low accidental disconnection rate (measured by users who tap Disconnect but then tap Cancel on the modal). |

# Epic01 - Authentication
## UC01: Log-in by Facebook Account
UI : https://www.figma.com/design/yqTi4zKDeLGvZXZiepxFAB/Planthor?node-id=0-1&t=EbUI3T9PcDe4hQva-1


| Section | Details |
| :--- | :--- |
| **UC01** | **Log-in by Facebook Account** |
| **Dependencies** | • *Epic01* Authentication <br> • *Objective* Frictionless Onboarding & Trust |
| **Description** | Single Sign-On (SSO) flow allowing an athlete to securely authenticate and generate a Planthor user profile via Facebook. |
| **Precondition** | • The user has installed the Planthor mobile application. <br> • The user is currently unauthenticated. <br> • The user possesses a valid, active Facebook account. |
| **Actors** | **Primary:** End User (Athlete)<br>**Secondary:** Planthor System<br>**Tertiary:** Third-Party OAuth Provider (Facebook) |
| **Ordinary Sequence** | **1. User** - Navigates to Planthor Login/Sign-Up screen.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.1 System** - Displays "Continue with Facebook" button.<br>**2. User** - Taps "Continue with Facebook".<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.1 System** - Redirects to Facebook OAuth consent screen.<br>**3. User** - Selects Facebook account & authorizes Planthor.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.1 External provider - Facebook** - Returns an authorization token.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.2 System** - Validates the token and checks if email is registered.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.3 System** - Provisions Profile, issues a JWT, and logs user in.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.4 System** - Redirects user to the Home page. |
| **Postcondition** | The system maps the account to the social identity, generates a session token, and redirects the user to the next appropriate screen. |
| **Exceptions** | **Step 3 (EF1):** User Denies Authorization on Facebook screen -> cancel login.<br>**General (EF2):** No Internet Connection -> show warning toast: "No connection".<br>**General (EF3):** External provider API Timeout -> show error toast: "Authentication timed out. Please try again later." |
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

## UC03: Strava Connection Prompt

| Section | Details |
| :--- | :--- |
| **UC03** | **Strava Connection Prompt** |
| **Dependencies** | • *Epic01* Authentication <br> • *Objective* Conversion & Data Enrichment |
| **Description** | Persistent Strava connection indicator and explicit OAuth integration flow for users who skipped the initial onboarding modal. |
| **Precondition** | • The user is logged into Planthor via Facebook.<br>• The user has *not* connected their Strava account.<br>• The user is viewing the Plan dashboard. |
| **Actors** | **Primary:** End User (Athlete)<br>**Secondary:** Planthor System<br>**Tertiary:** External Provider (Strava) |
| **Ordinary Sequence** | **1. User** - Views Plan dashboard UI.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.1 System** - Detects no active Strava OAuth token.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.2 System** - Displays a persistent "Not connected" indicator banner/button at the top of the Plan dashboard.<br>**2. User** - Taps the "Not connected" indicator.<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.1 System** - Halts any background polling, initiates Strava OAuth flow, and redirects the user to the Strava authorization screen.<br>**3. User** - Explicitly grants Planthor permission to access their Strava data.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.1 External provider - Strava** - Redirects user back to Planthor with authorization code.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.2 System** - Exhanges code for access/refresh token and seamlessly links it to the profile.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.3 System** - Returns user to the native Plan dashboard UI.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.4 System** - Removes "Not connected" indicator. |
| **Postcondition** | User's Strava account is connected and the "Not connected" indicator is removed from the Plan dashboard. |
| **Exceptions** | **Step 3.2 (EF1):** Token Exchange Failure / API Timeout -> User is returned to Plan dashboard. Warning toast appears: "Failed to connect to Strava. Please try again later." Indicator remains visible for future retry. |
| **Alternate Flows** | **Step 3 (AF1):** User Cancels Authorization - Taps "Cancel" on Strava auth screen. User receives System redirect back to Planthor Plan dashboard. Toast notification: "Strava connection cancelled." Indicator remains visible. |
| **Business Rules** | • System must enable automatic syncing of completed runs to directly power dashboard analytics and visualizations. |
| **Target KPI** | • Tracks the % of users who skipped the initial modal but seamlessly connect via this indicator within 7 days.<br>• Tap-Through Rate (TTR): Number of indicator taps vs. total dashboard views by unconnected users. |

---

# Epic02 - Plan dashboard

## UC01: View Active Plans

| Section | Details |
| :--- | :--- |
| **UC01** | **View Active Plans** |
| **Dependencies** | • *Epic02* Plan dashboard <br> • *Objective* Primary User Engagement |
| **Description** | The central Plan dashboard view serving as the user's primary interface. It displays the comprehensive list of active fitness plans and their dynamically calculated current progress based on the Ghost Aggregate architectural pattern. |
| **Precondition** | • The user is successfully authenticated.<br>• The user has at least one active plan (to view the populated state). |
| **Actors** | **Primary:** End User (Athlete)<br>**Secondary:** Planthor System |
| **Ordinary Sequence** | **1. User** - Opens the app and click on the primary Plans tab.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.1 System** - Fetches the user's active Plan records from the backend.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.2 System** - Computes on-the-fly Ghost Aggregate progress (activities belonging to the plan's timeframe and sport type).<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.3 System** - Renders the Active Plans list with visual progress indicators. |
| **Postcondition** | The user receives a real-time snapshot of their ongoing progress across all active fiat goals. |
| **Exceptions** | **General (EF1):** Network failure during fetch -> System displays a toast: "Failed to update data - Please try again". Plan dashboard continues to show cached data with an offline indicator. |
| **Alternate Flows** | **Alternate (AF1):** Empty State -> If the user has zero active plans, the system displays an empty state with the title "No Active Plans Yet" and subtext "You don't have any active performance plans. Start your journey today!". The Create Plan FAB (+) remains accessible. |
| **Business Rules** | • **BR1 (Ghost Aggregate Enforcement):** Plan progress is NEVER stored as a static column. The system dynamically sums matching activities occurring within the Plan's `StartDate` and `EndDate`.<br>• **BR2 (Over-Achievement Logic):** Progress calculation natively allows >100% completion (e.g., 120% / 12 out of 10 walks) without breaking UI limits or capping the aggregate sum.<br>• **BR3 (Progress Ring Color Code):** The ring and icon are Blue while in-progress (<100%) and instantly transition to Green upon reaching/surpassing the 100% threshold.<br>• **BR4 (Timezone Enforcement):** All date boundary calculations (e.g., determining if `EndDate >= Today`) MUST be evaluated based on the User's Local Timezone, not UTC, to prevent premature locking of plans. |
| **UI Components & Rules** | • **Not connected Badge**: Pill indicator. *Rule:* Displays "Not connected" ONLY if the user hasn't successfully linked an external sync source (like Strava); tapping triggers the interaction sequence defined in **EP01 - UC03**.<br>• **Refresh Icon**: Action icon. *Rule:* Displays ONLY if the user HAS successfully connected a sync source (like Strava); tapping triggers a manual background sync of activities. **UI State:** While syncing, the icon spins and a subtle "Syncing..." toast appears. Once complete, the spin stops.<br>• **Plan Card**: Container for a single plan. *Rule:* Scrollable vertically. Ordered first by In-progress plans (closest End Date), then followed by Completed plans (closest End Date).<br>• **Sport Progress Ring**: Circular indicator around the sport icon on Active Plans and All Plans pages. *Rule:* The stroke arc dynamically fills based on the % progress of that specific plan. It becomes a full Green ring if >= 100%.<br>• **Metric Display (Value / Target)**: "40 / 100 km" format. *Rule:* The numerator is the exact Ghost Aggregate calculation; unit label dynamically maps to the target.<br>• **Percentage Achieved Text**: Text string displaying the percentage. *Rule:* Displays Blue text for <100%, Green text for >= 100%.<br>• **Completion State Icons**: Contextual visual flair. *Rule:* Displays a green 'checkmark' upon hitting exactly 100%, and a green 'celebration/party popper' icon if the user over-achieves (>100%).<br>• **Details Button**: Secondary CTA on each card. *Rule:* Navigates to a detailed analytical breakdown of that specific plan's underlying activities (UC03).<br>• **View All Plans Link**: Inline text link at the list bottom. *Rule:* Navigates the user to their historical / paginated plans archive view.<br>• **Create Plan FAB (+)**: Persistent Floating Action Button. *Rule:* Primary core CTA mapped directly to trigger UC02 (Create a Plan). |
| **Target KPI** | • >80% DAU/MAU engage heavily with this specific screen.<br>• High CTR (Click-Through Rate) on the interior 'Details' CTA. |


---

## UC02: Create a Plan
UI:https://www.figma.com/design/yqTi4zKDeLGvZXZiepxFAB/Planthor?node-id=49-1260&t=n2q6LCLz7mVUijaU-0
| Section | Details |
| :--- | :--- |
| **UC02** | **Create a Plan** |
| **Dependencies** | • *Epic02* Plan dashboard <br> • *Objective* Activation & Granular Tracking |
| **Description** | Single-page form enabling an athlete to strictly declare a new 1-level fiat fitness project mapped by Sport Type to establish app stickiness. |
| **Precondition** | • The user is logged into the Planthor system.<br>• The user is viewing the Plan dashboard. |
| **Actors** | **Primary:** End User (Athlete)<br>**Secondary:** Planthor System |
| **Ordinary Sequence** | **1. User** - Taps the "Create New Plan" button on the Plan dashboard.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.1 System** - Opens the 'Create Plan' single-page view.<br>**2. User** - Fills out the overarching Plan Goal section: entering Plan Name, selecting Sport Type, setting Start Date and End Date, and defining the Goal metric.<br>**3. User** - Taps "Save Plan" at the bottom of the form.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.1 System** - Saves the Plan to the database.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.2 System** - Returns user to Plan dashboard and distinctly displays a success toast: "Plan created successfully!". The dynamic new plan is visible immediately. |
| **Postcondition** | A new 1-level Plan is saved to the database. The new plan appears immediately in the User's Plans List on the Plan dashboard. |
| **Exceptions** | **General (EF1):** User leaves mandatory fields blank -> System prevents save and highlights required inline fields natively within the UI. |
| **Alternate Flows** | **Step 2 (AF1):** User Abandons Creation - User taps physical/UI "Back" or "Cancel" before saving. System discards any unsaved data and immediately returns the user to the Plan dashboard without a confirmation prompt. |
| **Business Rules** | • **BR1 (Flat Structure):** A plan is a single-level entity defined strictly by Start/End Date, Sport Type, and Goal. It does not contain hierarchical nested child steps.<br>• **BR2 (Concurrent Overlapping):** A user may have multiple active plans for the exact same Sport Type with overlapping date ranges.<br>• **BR3 (Ghost Aggregate Pattern):** System must NOT store a hardcoded progress value inside the `Plan` record. Progress is explicitly calculated dynamically on-read by summing raw activities matching the criteria. |
| **UI Components & Rules** | • **Plan Name Input**: Text field for the plan's custom name. *Rule:* Mandatory string, max 50 characters.<br>• **Sport Type Dropdown**: Selectable list for the Sport Type. *Rule:* Mandatory selection, options: Run, Walk, Hike, Ride; default is "Run".<br>• **Target Distance Input**: Numeric input with unit label (km or mi). *Rule:* Mandatory numeric, must be > 0 and **maximum 99,999**. This 5-digit max limit prevents UI layout overflow whether the user selects km or miles, while still allowing for extreme 1-year goals.<br>• **Start Date Picker**: Calendar input for start date. *Rule:* Mandatory date, defaults to Today.<br>• **End Date Picker**: Calendar input for finish date. *Rule:* Mandatory date, must be $\ge$ Start Date.<br>• **Save Plan Button**: Primary CTA to submit. *Rule:* **Disabled by default.** Re-evaluates validity only when a field loses focus (**On-blur**). Becomes Enabled when ALL fields are valid. A final validation sweep is performed upon tapping to prevent race conditions. |
| **Error States** | **Network Timeout/Offline (ES1):** System fails to reach backend upon saving. -> *Action:* Cache plan input locally, display an actionable toast ("Unable to save at the moment. Please try again."), preventing data loss and user frustration.<br>**Server Error (5xx) (ES2):** Backend failure during plan creation. -> *Action:* Retain user's form input (do not clear fields), log the failure for monitoring, and show a user-friendly toast ("Unable to save at the moment. Please try again.").<br>**Logical Validation Error (ES3):** End Date precedes Start Date. -> *Action:* Triggered on-blur. Show explicit inline feedback ("End date must be after start date") and keep Save Plan CTA disabled.<br>**Input Validation Error (ES4):** Plan Name exceeds 50 characters. -> *Action:* Allow typing beyond 50 characters. Triggered on-blur: show an error ("Plan name cannot exceed 50 characters") and keep the Save Plan CTA disabled. This informs the user of the limit only when violated, avoiding the need for permanent UI helper text.<br>**Input Validation Error (ES5):** Target Distance is empty, zero, or exceeds 99,999. -> *Action:* Triggered on-blur. Show inline red-text feedback ("Distance must be between 1 and 99,999") and keep Save Plan CTA disabled. |
| **Target KPI** | • Plan Creation Completion Rate: % of users who start creating a plan and successfully explicitly save it.<br>• Average Plans per User: Number of plans users natively create (indicator of engagement depth). |


---

## UC03: View Plan Details

| Section | Details |
| :--- | :--- |
| **UC03** | **View Plan Details** |
| **Dependencies** | • *Epic02* Plan dashboard <br> • *Objective* Growth & Performance Analysis |
| **Description** | A drill-down view for a specific plan providing a chronological breakdown of every individual activity contributing to the total progress. It enables athletes to audit their performance logs and manage the plan's metadata. |
| **Precondition** | • The user is authenticated.<br>• The user has at least one active plan.<br>• The user has tapped the "Details" CTA on a plan card (UC01). |
| **Actors** | **Primary:** End User (Athlete)<br>**Secondary:** Planthor System |
| **Ordinary Sequence** | **1. User** - Taps "Details" on an active plan card in the Plan dashboard (UC01).<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.1 System** - Transitions to the 'Plan Details' view for the selected ID.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.2 System** - Fetches all activities from the user's linked providers (e.g., Strava).<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.3 System** - Filters raw activities by the Plan's `SportType` and `Timeframe` (Start/End Date).<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.4 System** - Renders the top-level progress summary and the chronological Activity Ledger containing expandable activity cards. |
| **Postcondition** | The user audits the specific activities feeding into their plan and can optionally initiate modification or deletion. |
| **Exceptions** | |
| **Alternate Flows** | **Alternate (AF1):** Empty Ledger -> If no activities currently match the plan criteria, the ledger displays: "No matching activities found for this period. Keep moving!" |
| **Business Rules** | • **BR1 (Strict Filtering):** Only activities whose timestamp falls within [StartDate, EndDate] (inclusive) and match the Plan's `SportType` are listed.<br>• **BR2 (Read-Only Activities):** Individual activities in the ledger are read-only; they cannot be edited or deleted within Planthor to maintain data integrity with the external source.<br>• **BR3 (Dynamic Recalculation):** Any change to the Plan's metadata (e.g., extending the End Date) must trigger an immediate recalculation of the Ghost Aggregate and refresh the ledger. |
| **UI Components & Rules** | • **Plan Summary Header**: Top-level visual container. *Rule:* Mirrors the Dashboard card layout showing progress ring, metric (40/100km), and percentage.<br>• **Overflow Menu (Three-Dots)**: Header action icon. *Rule:* Contains "Edit Plan" and "Delete Plan" options. **ONLY visible if the plan is Active (Progress < 100% AND EndDate $\ge$ Today). If achieved or expired, this menu is hidden.**<br>• **Activity Ledger**: Chronological list of activities (Newest first). *Rule:* Scrollable vertically. Each entry functions as an expandable accordion.<br>• **Performance Card (Collapsed)**: *Rule:* Displays top-level info including Title, Timestamp (e.g. March 25, 2026 at 7:26 AM), and primary core metric (Distance).<br>• **Performance Card (Expanded)**: *Rule:* Reveals a grid of detailed metrics mapped into 2 distinct groups based on Sport Type:<br>&nbsp;&nbsp;&nbsp;&nbsp;- **Group 1 (Run/Walk/Hike - Pace & Steps)**: Distance, Avg Pace, Moving Time, Elevation Gain, Max Elevation, Total Steps (or Calories).<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*(Contains: Run, Walk, Hike)*<br>&nbsp;&nbsp;&nbsp;&nbsp;- **Group 2 (Ride - Speed-based)**: Distance, Avg Speed, Moving Time, Elevation Gain, Max Elevation, Intensity/Power (or Calories).<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*(Contains: Ride)*<br>• **Back Navigation**: Header left icon. *Rule:* Returns the user directly to the Plan dashboard (UC01). |
| **Target KPI** | • Audit Frequency: Average number of detail-view visits per active plan.<br>• Plan Retention: Tracks if viewing details correlates with higher plan completion rates. |

---

## UC04: View All Plans

| Section | Details |
| :--- | :--- |
| **UC04** | **View All Plans** |
| **Dependencies** | • *Epic02* Plan dashboard <br> • *Objective* Primary User Engagement & Historical Tracking |
| **Description** | A comprehensive archive view displaying all of the user's fitness plans across their entire lifecycle (In-progress, Completed, Failed). Supports infinite scroll pagination. |
| **Precondition** | • The user is authenticated.<br>• The user tapped the "View All Plans" link from the Dashboard (UC01) or navigated via the bottom bar. |
| **Actors** | **Primary:** End User (Athlete)<br>**Secondary:** Planthor System |
| **Ordinary Sequence** | **1. User** - Taps the "View All Plans" link on the Plan dashboard.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.1 System** - Opens the "All Plans" page and requests the first page of plans (limit: 10 plans).<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.2 System** - Fetches and calculates progress for the requested plans (either dynamically or via snapshotted data, based on implementation).<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.3 System** - Renders the list, prioritizing In-progress plans, followed by past plans sorted by End Date descending.<br>**2. User** - Scrolls to the bottom of the list.<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.1 System** - Automatically fetches the next batch of 10 plans and appends them to the list (Infinite Scroll).<br>**3. User** - Taps "Details" on any plan card.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.1 System** - Navigates to the Plan Details view (UC03) for that specific plan. |
| **Postcondition** | The user successfully views their historical and current plans. |
| **Exceptions** | **Step 1.2/2.1 (EF1):** Network failure during fetch -> System displays an error toast: "Failed to load plans. Please try again." If it's the initial load, show a retry button or cached data. |
| **Alternate Flows** | **Alternate (AF1):** Empty State -> If the user has zero plans created, the system displays an empty state with the title "No Plans Yet" and subtext "You don't have any performance plans. Start your journey today!". |
| **Business Rules** | • **BR1 (Sorting Rule):** Plans currently in-progress are pinned to the top. Historical plans (past their End Date) are listed below them, sorted by End Date (newest to oldest).<br>• **BR2 (Pagination):** System retrieves plans in batches of 10 to optimize load times.<br>• **BR3 (Three-State UI Logic):**<br>&nbsp;&nbsp;&nbsp;&nbsp;**1. In-progress (Blue):** Plan `EndDate` $\ge$ Today AND Progress $<$ 100%.<br>&nbsp;&nbsp;&nbsp;&nbsp;**2. Achieved (Green):** Progress $\ge$ 100%. Displays a Green Ring, Green Text, and contextual completion icon (Checkmark for exactly 100%, Party Popper for $>100%$).<br>&nbsp;&nbsp;&nbsp;&nbsp;**3. Failed/Missed (Red):** Plan `EndDate` $<$ Today AND Progress $<$ 100%. Displays a Red Ring, Red Text, and a Red Cross icon.<br>• **BR4 (Ghost Aggregate Implementation):** The exact method of retrieving past plan progress (live calculation vs. database snapshotting) is deferred to the technical implementation layer. |
| **UI Components & Rules** | • **Not connected Badge**: Header pill indicator. *Rule:* Same as UC01; displays if Strava is not linked. Tapping triggers UC03 (Epic01).<br>• **Plan Card**: Same container UI as UC01.<br>• **Sport Progress Ring**: *Rule:* Adheres strictly to the Three-State UI Logic (Blue, Green, Red).<br>• **Details Button**: Secondary CTA on each card. *Rule:* Navigates to UC03 Plan Details. |
| **Target KPI** | • Archive Access Rate: % of active users who visit this screen.<br>• Retention Rate: Measures if users engaging with their past history show higher long-term retention. |

---

## UC05: Edit Active Plan

| Section | Details |
| :--- | :--- |
| **UC05** | **Edit Active Plan** |
| **Dependencies** | • *Epic02* Plan dashboard <br> • *Objective* Flexibility & Goal Calibration |
| **Description** | Allows an athlete to modify the parameters of an actively running fitness plan to adjust for changing circumstances, provided the plan has not yet been achieved or expired. |
| **Precondition** | • The user is authenticated.<br>• The user is viewing the 'Plan Details' view (UC03) for an **Active** plan (Progress < 100% and EndDate $\ge$ Today). |
| **Actors** | **Primary:** End User (Athlete)<br>**Secondary:** Planthor System |
| **Ordinary Sequence** | **1. User** - Taps the Overflow Menu (Three-Dots) in the Plan Details header.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.1 System** - Displays a dropdown menu with "Edit plan" and "Delete plan".<br>**2. User** - Taps "Edit plan".<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.1 System** - Opens the 'Edit Plan' view, which mirrors the Create Plan form (UC02) but is pre-filled with the plan's current data.<br>**3. User** - Modifies one or more fields (e.g., Plan Name, Target Distance, End Date).<br>**4. User** - Taps "Save Changes".<br>&nbsp;&nbsp;&nbsp;&nbsp;**4.1 System** - Validates the new inputs.<br>&nbsp;&nbsp;&nbsp;&nbsp;**4.2 System** - Overwrites the existing plan record in the database.<br>&nbsp;&nbsp;&nbsp;&nbsp;**4.3 System** - Immediately recalculates the Ghost Aggregate based on the new parameters.<br>&nbsp;&nbsp;&nbsp;&nbsp;**4.4 System** - Returns user to the Plan Details view with a success toast: "Plan updated successfully." |
| **Postcondition** | The Plan record is updated, and the Ghost Aggregate recalculates to reflect the new parameters. |
| **Exceptions** | **Step 4.1 (EF1):** User modifies End Date to a date in the past -> Triggered on-blur. System shows inline error ("End date cannot be in the past") and disables the 'Save Changes' button.<br>**General (EF2):** Validation errors strictly inherit from UC02 (e.g., Target Distance > 99,999, empty fields). |
| **Alternate Flows** | **Step 3 (AF1):** User Abandons Edit - Taps "Cancel" or "Back". System discards any unsaved changes and immediately returns the user to the Plan Details screen without a confirmation prompt. |
| **Business Rules** | • **BR1 (Strict Edit Access):** ONLY Active plans can be edited. Plans that reach 100% completion or pass their End Date are permanently locked and cannot be modified.<br>• **BR2 (Dynamic Recalculation):** Any saved change triggers a fresh calculation of the Ghost Aggregate. If the user decreases the Target Distance such that the current progress reaches $\ge$ 100%, the plan will immediately transition to the 'Achieved' locked state upon saving.<br>• **BR3 (No Audit Log):** Modifications overwrite the existing data directly; the system does not maintain a historical version log of the plan's previous parameters. |
| **UI Components & Rules** | • Shares identical UI components and validation rules with UC02 (Create a Plan), with the addition of pre-filled data. |
| **Target KPI** | • Modification Rate: % of active plans that undergo parameter adjustments. |

---

## UC06: Delete Plan

| Section | Details |
| :--- | :--- |
| **UC06** | **Delete Plan** |
| **Dependencies** | • *Epic02* Dashboard <br> • *Objective* Data Management & User Control |
| **Description** | Allows an athlete to permanently remove an **active** fitness plan from their profile. Includes a confirmation step. Achieved or expired plans cannot be deleted. |
| **Precondition** | • The user is authenticated.<br>• The user is viewing the 'Plan Details' view for an **Active** plan (Progress < 100% and EndDate $\ge$ Today). |
| **Actors** | **Primary:** End User (Athlete)<br>**Secondary:** Planthor System |
| **Ordinary Sequence** | **1. User** - Taps the Overflow Menu (Three-Dots) in the Plan Details header.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.1 System** - Displays a dropdown menu with "Edit plan" and "Delete plan" options.<br>**2. User** - Taps "Delete plan".<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.1 System** - Overlays a Confirmation Pop-up displaying the Plan's summary (Name, Sport Type, Dates, Progress) and the warning: "Are you sure you want to delete this plan? This action cannot be undone."<br>**3. User** - Taps the primary red "Delete Plan" button.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.1 System** - Permanently deletes the plan record from the backend database.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.2 System** - Dismisses the pop-up and redirects the user back to the Dashboard (UC01) with a success toast: "Plan deleted successfully." |
| **Postcondition** | The specific Plan record is removed from the database. The user is returned to the Dashboard, and the deleted plan no longer appears in any list. |
| **Exceptions** | **Step 2.1 (EF1):** User Taps "Cancel" -> Pop-up closes, user remains on the Plan Details screen. |
| **Alternate Flows** | **Step 3.1 (AF1):** Network Error during deletion -> System displays an error toast: "Failed to delete plan. Please check your connection and try again." The plan remains in the system. |
| **Business Rules** | • **BR1 (Strict Delete Access):** ONLY Active plans can be deleted. Plans that reach 100% completion or pass their End Date are permanently locked and cannot be deleted.<br>• **BR2 (Permanence):** Plan deletion is irreversible. Once confirmed, the metadata is purged from the Planthor database.<br>• **BR3 (External Data Integrity):** Deleting a plan does NOT delete or modify individual activity records imported from Strava or other providers.<br>• **BR4 (UI Preview):** The delete confirmation pop-up must explicitly show the plan's current progress to ensure the user is aware of exactly what they are removing. |
| **UI Components & Rules** | • **Confirmation Pop-up**: Modal overlay with a dim background.<br>• **Delete Icon**: Red trash can icon within a circular background at the top of the modal.<br>• **Plan Preview Card**: Small card inside the modal showing Plan Name, Sport Type, Date Range, Metric (e.g., 40/100 KM), and Percentage.<br>• **Delete Plan Button**: High-emphasis Red CTA at the bottom of the modal.<br>• **Cancel Button**: Subtle outline or ghost button for dismissal. |
| **Target KPI** | • Accidental Deletion Rate: % of users who trigger the pop-up but choose "Cancel" (indicates the confirmation step is effective).<br>• Cleanup Rate: Number of deleted plans vs. total plans created (usage metric for data hygiene). |

---

# Epic04 - Settings

## UC01: View Settings Page

| Section | Details |
| :--- | :--- |
| **UC01** | **View Settings Page** |
| **Dependencies** | • *Epic04* Settings <br> • *Objective* User Account & App Configuration Management |
| **Description** | A centralized static dashboard allowing an authenticated user to view their profile overview and access various app configurations. The screen operates strictly on a cache-first basis to ensure instant load times without background network polling. |
| **Precondition** | • The user is currently authenticated.<br>• The user's profile and configuration data exists in local device storage. |
| **Actors** | **Primary:** End User (Athlete)<br>**Secondary:** Planthor System |
| **Ordinary Sequence** | **1. User** - Taps the "Settings" icon on the bottom navigation bar OR taps the Profile Avatar in the top-right corner of the global header.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.1 System** - Instantly retrieves the user's Profile Data (Name, Join Date, Avatar), App Connection state (Strava), and Units preference from Local Cache.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.2 System** - Renders the Settings UI seamlessly without any network loading indicators. |
| **Postcondition** | The user successfully views their current app configurations and profile summary. |
| **Exceptions** | **General (EF1):** Cache Corruption -> System fails to read local data. System gracefully falls back to a default state and triggers a forced network fetch to repair the cache. |
| **Alternate Flows** | None |
| **Business Rules** | • **BR1 (Strict Cache-Only):** The page strictly reads from local device storage upon viewing. It does NOT initiate any background API calls to refresh data. Data syncing to the server only occurs when the user explicitly triggers an action (e.g., toggles a setting).<br>• **BR2 (Read-Only Profile):** The Profile section (Avatar, Name) is currently read-only on this screen and has no interactive edit functionality. |
| **UI Components & Rules** | • **Profile Header**: Displays circular Avatar, First Name, and "Joined [Month] [Year]". Not clickable.<br>• **Preferences Card**: Contains "Connect to apps" (navigates to integrations) and "Units" (displays current selection, e.g., Kilometers/Miles).<br>• **Community Card**: Contains non-functional/external links to Social Media (Facebook, Instagram, X).<br>• **Action Buttons**: Distinct red text row for "Delete Account" and a primary blue button for "Sign out" at the bottom. |
| **Target KPI** | • 100% Cache hit rate causing 0ms network latency upon page load. |

---

## UC02: Connect to Apps (Strava)

| Section | Details |
| :--- | :--- |
| **UC02** | **Connect to Apps (Strava)** |
| **Dependencies** | • *Epic04* Settings <br> • *Objective* Data Integration |
| **Description** | Initiates the OAuth connection flow from the Settings page to link a user's Strava account to Planthor for automatic activity syncing. |
| **Precondition** | • The user is authenticated.<br>• The user has navigated to the "Connect to apps" screen.<br>• Strava is currently not connected. |
| **Actors** | **Primary:** End User (Athlete)<br>**Secondary:** Planthor System<br>**Tertiary:** External Provider (Strava) |
| **Ordinary Sequence** | **1. User** - Taps the blue "CONNECT" button on the Strava card.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.1 System** - Initiates the Strava OAuth flow and redirects the user to the external Strava authorization screen.<br>**2. User** - Explicitly grants Planthor permission to access their Strava data.<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.1 External provider - Strava** - Redirects user back to Planthor with an authorization code.<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.2 System** - Exchanges the code for an access token and links it to the user's profile.<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.3 System** - Refreshes the UI: The button changes to a gray "DISCONNECT", the text "• CONNECTED" appears in green, and a green checkmark icon is displayed. |
| **Postcondition** | User's Strava account is linked. New activities from Strava will automatically sync to Planthor. |
| **Exceptions** | **Step 2 (EF1):** User Cancels Authorization on Strava screen -> User is redirected back to the "Connect to apps" screen. UI remains in the unconnected state. |
| **Alternate Flows** | None. |
| **Business Rules** | • **BR1 (OAuth Dependency):** The connection logic identically follows the OAuth handshake defined in Epic01-UC03. |
| **UI Components & Rules** | • **Strava Card (Unconnected)**: Displays Strava logo, title, description, and a primary blue "CONNECT" button. |
| **Target KPI** | • High completion rate for users who tap "CONNECT". |

---

## UC03: Disconnect App (Strava)

| Section | Details |
| :--- | :--- |
| **UC03** | **Disconnect App (Strava)** |
| **Dependencies** | • *Epic04* Settings <br> • *Objective* Data Control |
| **Description** | Allows the user to revoke Planthor's access to their Strava account, stopping future automatic activity syncing. |
| **Precondition** | • The user is authenticated.<br>• The user is on the "Connect to apps" screen.<br>• Strava is currently connected (UI shows "DISCONNECT" button). |
| **Actors** | **Primary:** End User (Athlete)<br>**Secondary:** Planthor System |
| **Ordinary Sequence** | **1. User** - Taps the gray "DISCONNECT" button on the Strava card.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.1 System** - Overlays a Confirmation Pop-up: "Are you sure you want to disconnect Strava? Your past activities won't be deleted, but new ones won't sync automatically."<br>**2. User** - Taps the "Yes, Disconnect" confirmation button.<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.1 System** - Sends a request to the backend to revoke/delete the Strava OAuth token.<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.2 System** - Refreshes the UI: The card reverts to the unconnected state (Blue "CONNECT" button, removing the green "CONNECTED" text and checkmark). |
| **Postcondition** | Strava token is revoked. Future activities will no longer sync. |
| **Exceptions** | **Step 1.1 (EF1):** User Taps "Cancel" on Pop-up -> Modal closes, Strava remains connected. |
| **Alternate Flows** | None. |
| **Business Rules** | • **BR1 (Data Integrity):** Disconnecting an app does NOT delete or alter any past activities that have already been synced to the Planthor database. It solely halts future ingestion.<br>• **BR2 (Confirmation Requirement):** A destructive action like unlinking a primary data source MUST require explicit confirmation via a modal to prevent accidental disruption of service. |
| **UI Components & Rules** | • **Strava Card (Connected)**: Displays Strava logo, "• CONNECTED" green indicator, green checkmark, and a gray secondary "DISCONNECT" button.<br>• **Confirmation Modal**: Contains warning text, a "Cancel" button, and a destructive "Yes, Disconnect" button. |
| **Target KPI** | • Low accidental disconnection rate (measured by users who tap Disconnect but then tap Cancel on the modal). |
---

## UC04: Configure Distance Unit

| Section | Details |
| :--- | :--- |
| **UC04** | **Configure Distance Unit** |
| **Dependencies** | • *Epic04* Settings <br> • *Objective* Personalization & Localization |
| **Description** | Allows the user to select their preferred system of measurement (Kilometers or Miles) for distance tracking across the entire application. |
| **Precondition** | • The user is authenticated.<br>• The user has navigated to the "Units" screen from the main Settings dashboard. |
| **Actors** | **Primary:** End User (Athlete)<br>**Secondary:** Planthor System |
| **Ordinary Sequence** | **1. User** - Views the "Units" screen.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.1 System** - Displays two options: "Kilometers" and "Miles", visually indicating the current active preference.<br>**2. User** - Taps the currently unselected unit (e.g., changes from Miles to Kilometers).<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.1 System** - Instantly updates the UI to show the checkmark on the newly selected unit.<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.2 System** - Saves the new preference to the Local Cache immediately (Optimistic UI).<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.3 System** - Dispatches an asynchronous background request to update the preference on the backend database.<br>**3. User** - Taps the Back arrow (`< Planthor`) in the header.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.1 System** - Returns the user to the main Settings dashboard. |
| **Postcondition** | The global unit preference is updated. All existing and future plan metrics across the app will dynamically reflect the newly selected measurement system. |
| **Exceptions** | **Step 2.3 (EF1):** Network failure during background sync -> System retains the local cache change to avoid disrupting the UX, and queues the backend update to retry automatically when the connection is restored. |
| **Alternate Flows** | None. |
| **Business Rules** | • **BR1 (Auto-Save/No CTA):** The selection is saved the moment the user taps an option. There is no explicit "Save" button on this screen (Frictionless UX).<br>• **BR2 (Global Conversion):** Changing the "Default distance unit" applies globally. The system must automatically convert the display values of all existing Active and Past plans on the Dashboard (e.g., a 100 km plan will seamlessly display as ~62.1 miles if the user switches to Miles).<br>• **BR3 (Mutually Exclusive):** Only one unit system can be active at a time. |
| **UI Components & Rules** | • **Global Header**: Contains back navigation icon (`<-`), "Planthor" title, notification bell, and user avatar.<br>• **Screen Title**: Large blue text "Units" at the top.<br>• **Unit Option Card**: A tappable container for each unit.<br>• **Card Content**: Primary text ("Kilometers" or "Miles") and secondary subtext ("Default distance unit").<br>• **Selection Indicator (Radio)**: <br>&nbsp;&nbsp;&nbsp;&nbsp;- *Selected State:* A filled blue circle with a white checkmark.<br>&nbsp;&nbsp;&nbsp;&nbsp;- *Unselected State:* An empty gray circular outline. |
| **Target KPI** | • Unit Toggle Rate: Frequency of changes. (Should theoretically be very low, as users typically set it once during onboarding and forget it). |

---

## UC05: Delete Account

| Section | Details |
| :--- | :--- |
| **UC05** | **Delete Account** |
| **Dependencies** | • *Epic04* Settings <br> • *Objective* Data Privacy & GDPR Compliance |
| **Description** | Allows the user to permanently delete their account and all Personally Identifiable Information (PII) from the Planthor system, including revoking third-party OAuth tokens (Strava, Facebook). |
| **Precondition** | • The user is currently authenticated.<br>• The user is viewing the Settings dashboard (UC01). |
| **Actors** | **Primary:** End User (Athlete)<br>**Secondary:** Planthor System<br>**Tertiary:** OAuth Providers (Strava, Facebook) |
| **Ordinary Sequence** | **1. User** - Taps the red "Delete Account" action text at the bottom of the Settings screen.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.1 System** - Displays a Confirmation Pop-up warning: "Are you sure? This action is permanent and all your data will be erased."<br>**2. User** - Confirms by tapping "Yes, Delete My Account".<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.1 System** - Sends a hard delete command to the Backend. The Backend revokes OAuth tokens (Facebook, Strava) and permanently deletes all PII and related Plan data.<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.2 System** - The Mobile app completely clears all local cache and tokens (Local storage).<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.3 System** - Redirects the user to the "Account Deleted Successfully" screen.<br>**3. User** - Reads the compliance notification and taps "I understand".<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.1 System** - Redirects the user back to the initial Login/Sign-up screen. |
| **Postcondition** | The account and all associated data are permanently removed from both the Backend and Local storage. Third-party access is revoked. The user is returned to the unauthenticated state. |
| **Exceptions** | **Step 1.1 (EF1):** User taps "Cancel" -> Pop-up closes, and the user remains on the Settings screen. |
| **Business Rules** | • **BR1 (Immediate Hard Delete):** Data must be deleted immediately from the Planthor database without any grace period or recovery option.<br>• **BR2 (Third-Party Token Revocation):** The system must explicitly call external APIs to invalidate Strava and Facebook tokens, cutting off access. |
| **UI Components & Rules** | • **Confirmation Pop-up**: Modal overlay containing the warning text, a "Cancel" button, and a prominent red "Yes, Delete My Account" button.<br>• **Success Screen**: A full-screen view displaying a success icon, standard GDPR compliance text (e.g., "Your data has been permanently erased in compliance with privacy regulations"), and a single "I understand" primary button. |

---

# Epic03 - Home - Social Feed

## UC01: View activities on Feed

| Section | Details |
| :--- | :--- |
| **UC01** | **View activities on Feed** |
| **Dependencies** | • *Epic03* Home - Social Feed <br> • *Objective* Primary Social Engagement & Retention |
| **Description** | Main Home feed screen serving as the athlete's primary social hub. Displays a chronological timeline of completed activities published by followed friends. |
| **Precondition** | • The user is currently authenticated.<br>• The user has navigated to the Home tab. |
| **Actors** | **Primary:** End User (Athlete)<br>**Secondary:** Planthor System |
| **Ordinary Sequence** | **1. User** - Opens the Planthor application and selects the Home tab.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.1 System** - Fetches recent activities from users currently followed by the athlete, ordered by activity timestamp descending (paginated in batches of 10).<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.2 System** - Renders the Activity Feed timeline with activity cards showing user info, sport type badge, title, performance metrics, kudos count, and comment indicators.<br>**2. User** - Scrolls down the feed timeline.<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.1 System** - Automatically triggers infinite scroll fetching of the next 10 activities upon reaching the threshold.<br>**3. User** - Performs a pull-to-refresh gesture.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.1 System** - Re-queries the feed API for the latest activities and updates the feed view. |
| **Postcondition** | User views the latest workouts of followed peers and can interact via Kudos or navigate to profiles. |
| **Exceptions** | **General (EF1):** Network failure during fetch -> System displays toast: "Failed to update feed - Check your connection." Feed continues showing cached items. |
| **Alternate Flows** | **Step 1.1 (AF1):** Empty Feed / 0 Friends Followed -> If the user follows 0 friends or followed friends have no activities, the system displays an Empty State container with the header "Your feed is quiet!", descriptive text "Follow fellow athletes to see their activities and support their journey.", and a primary blue "Find Friends" CTA button that navigates directly to **UC02 (Search friend by name)**. |
| **Business Rules** | • **BR1 (Friends-Only MVP Feed Scope):** In MVP, the feed strictly retrieves activities from athletes in the user's `Following` list.<br>• **BR2 (Pagination):** Feed retrieves 10 activity cards per page to optimize load times and memory usage.<br>• **BR3 (Relative Timestamping Rules):** Activity timestamps are dynamically computed based on the viewing user's Local Timezone ($\Delta t = \text{Current Time} - \text{Activity Timestamp}$) using the following explicit tiering hierarchy:<br>&nbsp;&nbsp;&nbsp;&nbsp;1. **$\Delta t < 1$ minute:** Display `"Just now"`.<br>&nbsp;&nbsp;&nbsp;&nbsp;2. **$1 \text{ min} \le \Delta t < 60 \text{ mins}$:** Display `"[X]m ago"` (e.g., `"5m ago"`, `"45m ago"`).<br>&nbsp;&nbsp;&nbsp;&nbsp;3. **$1 \text{ hr} \le \Delta t < 24 \text{ hrs}$ (Same Calendar Day):** Display `"[X]h ago"` (e.g., `"2h ago"`).<br>&nbsp;&nbsp;&nbsp;&nbsp;4. **Yesterday (Previous Calendar Day):** Display `"Yesterday at [h:mm A]"` (e.g., `"Yesterday at 4:15 PM"`).<br>&nbsp;&nbsp;&nbsp;&nbsp;5. **Older (Same Calendar Year):** Display `"[MMM DD] at [h:mm A]"` (e.g., `"Mar 25 at 7:30 AM"`).<br>&nbsp;&nbsp;&nbsp;&nbsp;6. **Previous Calendar Years:** Display `"[MMM DD, YYYY]"` (e.g., `"Nov 14, 2025"`).<br>• **BR4 (Ghost Aggregate Card Rendering):** Card metrics (Distance, Duration, Pace/Speed) are computed from raw verified activity records.<br>• **BR5 (Top 3 Summary Metrics Prioritization for 4 MVP Sport Types):** In MVP, the app supports strictly 4 core sport types (**Run**, **Walk**, **Hike**, **Ride**), categorized into 2 metric display groups (following Strava standards). Each activity card displays a grid of **exactly 3 key metrics**:<br>&nbsp;&nbsp;&nbsp;&nbsp;1. **Group 1 (Run, Walk, Hike - Pace-based):** `[Distance]` | `[Avg Pace (/km or /mi)]` | `[Moving Time]`.<br>&nbsp;&nbsp;&nbsp;&nbsp;2. **Group 2 (Ride - Speed-based):** `[Distance]` | `[Avg Speed (km/h or mph)]` | `[Elevation Gain (m or ft)]` (or `[Moving Time]`).<br>&nbsp;&nbsp;&nbsp;&nbsp;*(Note: Other expanded sport types like Swim, Gym, Yoga are deferred to `Future develop feature.md`)*. |
| **UI Components & Rules** | • **Header Bar**: Top header containing "Home" title, Search Friends icon (magnifying glass, triggers UC02), and Notification Bell icon.<br>• **Activity Card Header**: Contains circular User Avatar (tapping navigates to Friend Profile Wall UC04), Full Name, Timestamp, and Sport Type icon.<br>• **Activity Card Body**: Displays Activity Title, and a **3-Metric Summary Grid** adhering strictly to **BR5** priority ordering based on Sport Type.<br>• **Card Action Bar**: Contains interactive Kudos Button (thumbs up/applause icon + count, triggers UC05) and Comment Counter icon.<br>• **Empty State**: Centered illustration, header, subtext, and primary blue CTA "Find Friends". |
| **Target KPI** | • Feed Engagement Rate: >75% of DAU view the Home Feed daily.<br>• Feed Scroll Depth: Average of 15+ cards scrolled per session. |

---

## UC02: Search friend by name

| Section | Details |
| :--- | :--- |
| **UC02** | **Search friend by name** |
| **Dependencies** | • *Epic03* Home - Social Feed <br> • *Objective* Network Growth & Friend Discovery |
| **Description** | Real-time search interface enabling an athlete to locate other Planthor users by full name or username to establish follow connections. |
| **Precondition** | • The user is currently authenticated.<br>• The user tapped the Search icon on the Home feed header OR tapped "Find Friends" from the Empty State (UC01). |
| **Actors** | **Primary:** End User (Athlete)<br>**Secondary:** Planthor System |
| **Ordinary Sequence** | **1. User** - Taps the Search icon on the Home feed or the "Find Friends" CTA.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.1 System** - Opens the 'Search Friends' screen, automatically focusing the search input field and raising the native keyboard.<br>**2. User** - Types a search query (e.g., "John Doe").<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.1 System** - Debounces input for 300ms, then issues a `GET /users/search?q=John+Doe` query to the backend.<br>&nbsp;&nbsp;&nbsp;&nbsp;**2.2 System** - Renders matching search result rows containing Avatar, Full Name, Bio/Location, and a dynamic Follow button.<br>**3. User** - Taps the "Follow" button next to a result.<br>&nbsp;&nbsp;&nbsp;&nbsp;**3.1 System** - Executes the follow action (**UC03**) and immediately updates the button state to "Following".<br>**4. User** - Taps a user's row (outside the follow button).<br>&nbsp;&nbsp;&nbsp;&nbsp;**4.1 System** - Navigates to that friend's profile wall (**UC04**). |
| **Postcondition** | User successfully discovers target athlete profiles and can initiate follow actions. |
| **Exceptions** | **Step 2.1 (EF1):** Network Error / Timeout -> System displays inline toast: "Unable to search. Please check your network connection." |
| **Alternate Flows** | **Step 2.2 (AF1):** Zero Results -> If no users match the search string, system displays empty state text: "No athletes found matching '[query]'. Try searching with a different name." |
| **Business Rules** | • **BR1 (Minimum Query Length):** Search queries require a minimum of 2 characters before sending an API request.<br>• **BR2 (Case-Insensitive Substring Matching):** Matches full name or username substring regardless of letter case.<br>• **BR3 (Debounce Control):** 300ms debounce buffer prevents unnecessary API requests while typing. |
| **UI Components & Rules** | • **Search Header**: Back navigation button (`<-`), Search text input with clear (X) button.<br>• **Result Card**: Circular Avatar, Full Name label, location/bio subtext, and interactive Follow Toggle button.<br>• **Follow Toggle Button**: Displays solid blue "+ Follow" when un-followed, transitions to outline/gray "Following" when followed. |
| **Target KPI** | • Search Conversion Rate: >40% of searches result in a Follow action.<br>• Average time to locate a friend: < 3 seconds. |

---

## UC03: Follow friends

| Section | Details |
| :--- | :--- |
| **UC03** | **Follow friends** |
| **Dependencies** | • *Epic03* Home - Social Feed <br> • *Objective* Social Graph Expansion & Frictionless Interaction |
| **Description** | Asymmetric follow mechanism allowing an athlete to instantly follow or unfollow another Planthor user without requiring mutual approval requests. |
| **Precondition** | • The user is currently authenticated.<br>• The user is viewing Search Results (UC02), a Friend's Profile Wall (UC04), or an Activity Card header on the Feed (UC01). |
| **Actors** | **Primary:** End User (Athlete)<br>**Secondary:** Planthor System |
| **Ordinary Sequence** | **1. User** - Taps the "+ Follow" CTA button on an athlete's profile or search card.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.1 System** - Instantly updates UI button to the "Following" state (**Optimistic UI**).<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.2 System** - Issues an asynchronous `POST /users/{targetUserId}/follow` request to the backend.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.3 System** - Backend establishes the asymmetric follow relationship and responds with 200 OK.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.4 System** - Automatically injects the newly followed user's public activities into the current user's Home Feed cache. |
| **Postcondition** | Follow relationship is active; future activities from the followed athlete immediately populate the user's Home Feed. |
| **Exceptions** | **Step 1.2 (EF1):** Backend API Failure / Offline -> System rolls back UI button state back to "+ Follow" and displays error toast: "Failed to follow user. Please try again." |
| **Alternate Flows** | **Step 1 (AF1):** Unfollow Action -> User taps an active "Following" button -> System displays a brief confirmation modal/sheet: "Unfollow [Athlete Name]?" -> User confirms -> System updates button to "+ Follow", calls `DELETE /users/{targetUserId}/follow`, and purges their activities from the local Home Feed. |
| **Business Rules** | • **BR1 (Asymmetric Follow Model):** Follow action is instant and one-directional (like Strava). Does NOT require approval or pending state.<br>• **BR2 (Self-Follow Guard):** Users cannot follow themselves. The Follow button is hidden on the user's own profile and cards.<br>• **BR3 (Optimistic UI Execution):** Button state changes immediately on touch to ensure responsive UX; reverts gracefully upon server error. |
| **UI Components & Rules** | • **Follow Button**: <br>&nbsp;&nbsp;&nbsp;&nbsp;- *Unfollowed State:* Solid Blue button, white text "+ Follow".<br>&nbsp;&nbsp;&nbsp;&nbsp;- *Followed State:* Outline/Gray button, gray text "Following" with checkmark icon.<br>• **Unfollow Confirmation Sheet**: Bottom sheet / dialog with "Unfollow" (Red) and "Cancel" buttons. |
| **Target KPI** | • Average Friends Followed per Active User: Target 5+ friends.<br>• 30-Day Follow Retention Rate: >85%. |

---

## UC04: View friends profile/wall

| Section | Details |
| :--- | :--- |
| **UC04** | **View friends profile/wall** |
| **Dependencies** | • *Epic03* Home - Social Feed <br> • *Objective* Social Proof & Inspiration |
| **Description** | Dedicated profile wall interface for any Planthor athlete displaying their aggregate performance statistics, completed/active plans, follower counts, and public activity history timeline. |
| **Precondition** | • The user is currently authenticated.<br>• The user tapped an Avatar or Athlete Name in the Feed (UC01), Search Results (UC02), or a Kudos list. |
| **Actors** | **Primary:** End User (Athlete)<br>**Secondary:** Planthor System |
| **Ordinary Sequence** | **1. User** - Taps an athlete's Avatar or Name.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.1 System** - Navigates to the 'Friend Profile Wall' screen for the selected `userId`.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.2 System** - Fetches target user's public profile summary (Avatar, Full Name, Join Date, Bio, Following/Followers count, Aggregate Metrics).<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.3 System** - Fetches target user's public plans and chronological activity timeline.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.4 System** - Renders Profile Header, Metric Overview Cards, Plans summary, and Activity History Ledger. |
| **Postcondition** | User views the detailed wall and activity accomplishments of a fellow athlete. |
| **Exceptions** | **General (EF1):** Private Profile / Blocked State -> System displays message: "This profile is private." |
| **Alternate Flows** | **Step 1 (AF1):** Self Profile View -> If the user taps their own avatar, system redirects to their personal Profile/Settings dashboard (**Epic04-UC01**). |
| **Business Rules** | • **BR1 (Read-Only Wall):** Activities and plans shown on a friend's wall are read-only and cannot be edited or deleted by the viewing user.<br>• **BR2 (Contextual Follow Button):** Header prominently displays "+ Follow" or "Following" CTA button based on current relationship. |
| **UI Components & Rules** | • **Header Bar**: Back arrow (`<-`), Athlete Name, Share Profile icon.<br>• **Profile Summary Header**: Large Avatar, Full Name, Join Date, Bio, Following & Followers counter stats.<br>• **Aggregate Metric Cards**: Lifetime Distance, Total Workouts, Primary Sport.<br>• **Plans Section**: Carousel or list of public active/achieved plans.<br>• **Activity Timeline Ledger**: Vertical feed of past completed workouts with interactive Kudos buttons (**UC05**). |
| **Target KPI** | • Profile Wall Visits per DAU.<br>• Profile-to-Follow Conversion Rate: >30%. |

---

## UC05: Like - Kudos

| Section | Details |
| :--- | :--- |
| **UC05** | **Like - Kudos** |
| **Dependencies** | • *Epic03* Home - Social Feed <br> • *Objective* Positive Reinforcement & Social Validation |
| **Description** | Social applause feature enabling athletes to give Kudos (likes) to friends' published workout activities on the feed or profile wall. |
| **Precondition** | • The user is currently authenticated.<br>• The user is viewing an Activity Card on the Home Feed (UC01) or Friend's Wall (UC04). |
| **Actors** | **Primary:** End User (Athlete)<br>**Secondary:** Planthor System |
| **Ordinary Sequence** | **1. User** - Taps the Kudos button (thumbs-up / applause icon) on an activity card.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.1 System** - Instantly updates button UI state to Active (highlighted color) and increments displayed Kudos count by +1 (**Optimistic UI**).<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.2 System** - Sends asynchronous `POST /activities/{activityId}/kudos` request to the backend.<br>&nbsp;&nbsp;&nbsp;&nbsp;**1.3 System** - Backend records the kudos entry and triggers a background push notification to the activity owner: "[User Name] gave you Kudos on your workout!". |
| **Postcondition** | Kudos count is incremented, user state is saved as Active, and activity owner receives notification. |
| **Exceptions** | **Step 1.2 (EF1):** API Failure / Network Timeout -> System reverts UI state (decrements count by -1, un-highlights icon) and displays toast: "Failed to give Kudos. Try again." |
| **Alternate Flows** | **Step 1 (AF1):** Revoke Kudos (Unlike) -> User taps an already active Kudos icon -> System instantly un-highlights icon, decrements count by -1 (**Optimistic UI**), and sends `DELETE /activities/{activityId}/kudos` to backend. |
| **Business Rules** | • **BR1 (Binary Toggle State):** Kudos is a simple binary state (Given vs. Not Given). Tapping toggles between active and inactive.<br>• **BR2 (One Kudos Per User):** Each user can give at most 1 Kudos per activity.<br>• **BR3 (Optimistic UI & Real-Time Count):** Count label and icon state update immediately on touch without blocking UX.<br>• **BR4 (No Self-Kudos):** Users cannot give Kudos to their own activities. The Kudos icon is disabled/hidden on the user's own activity cards. |
| **UI Components & Rules** | • **Kudos Icon Button**: <br>&nbsp;&nbsp;&nbsp;&nbsp;- *Inactive State:* Gray outline icon + numeric count (e.g. "12").<br>&nbsp;&nbsp;&nbsp;&nbsp;- *Active State:* Filled Orange/Blue icon + updated numeric count (e.g. "13").<br>• **Haptic Feedback**: Trigger subtle vibration response on successful tap. |
| **Target KPI** | • Kudos per Activity Ratio: >3.5 kudos per published activity.<br>• Kudos Interaction Speed: >60% of kudos given within 2 hours of activity publication. |