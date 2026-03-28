Planthor Usecase
# Epic01 - Authentication
## UC01: Log-in by Facebook Account
UI : https://www.figma.com/design/yqTi4zKDeLGvZXZiepxFAB/Planthor?node-id=0-1&t=EbUI3T9PcDe4hQva-1
1. Overview
* **Epic:** Authentication
* **Feature:** Single Sign-On (SSO) via Facebook
* **Primary Actor:** End User (Athlete)
* **Secondary Actor:** Planthor System
* **Tertiary Actor:** Third-Party OAuth Provider (Facebook)

2. Business Perspective (Business Analyst Lens)

 2.1 Business Objectives
- **Frictionless Onboarding:** Maximize user acquisition by minimizing the time and effort required to create an account. Eliminating the need to create, remember, and verify a new password significantly reduces drop-off rates.
- **Trust & Security:** Rely on a trusted tech giant for secure authentication protocols, reducing our internal security overhead for password storage and brute-force mitigation.
- *Note:* We intentionally do NOT pull the user's name or avatar from this social account, deferring identity and profile generation to the subsequent "Connect to Strava" step to ensure our app's ecosystem feels athletic-first rather than generic-social.

> [!CAUTION]
> Trung note: We still need to pull the user's name and avatar from social account for login authentication, to fast-onboarding user without the need to manually setup avatar, name. For goal-link authentication purpose (Strava, Github) we just need to have the username to know which account of Facebook is link to which account of strava

 2.2 Success Criteria & KPIs
- **Sign-Up Conversion Rate:** >85% of users who click "Continue with Facebook" successfully complete the login or sign-up process and reach the Strava connection step.
- **Adoption Rate:** >70% of total user base opts for Social Login over traditional Email/Password (if offered).

> [!CAUTION]
> Trung note: This is important info, but we need to move this to different Page, so we have a clear Use Case information.

3. Pre-Conditions
- The user has installed the Planthor application or navigated to the Planthor web portal.
- The user is currently unauthenticated (logged out).
- The user possesses a valid, active Facebook account.


4. Post-Conditions
- **Success (New User):** A new Planthor account is created and mapped to the user's social identity (Email/Provider ID). A secure session token is generated, and the user is redirected immediately to the "Connect to Strava" onboarding screen.
- **Success (Returning User):** A secure session token is generated, and the user is redirected to the User's Dashboard.
- **Failure:** The user remains unauthenticated on the login screen. No account is created, and an appropriate error message is displayed.


5. Main Success Scenario (Happy Path)
* 1. **Trigger:** The user navigates to the Planthor Login/Sign-Up screen.
* 2. **System Response:** The system displays the social login button: "Continue with Facebook".
* 3. **User Action:** The user taps "Continue with Facebook".
* 4. **System Response:** The application redirects the user to the Facebook OAuth consent screen.
* 5. **User Action:** The user selects their Facebook account and authorizes Planthor to authenticate them (sharing only their Email Address and fundamental Account ID).
* 6. **System Response (Facebook):** Facebook authenticates the user and returns an authorization token/code to the Planthor backend.
* 7. **System Response (Planthor):** The backend validates the token and checks if the email address is already registered in the Planthor database.
* 8. **System Response:** Seeing it's a new email, the backend provisions a bare-bones new User Profile (Email & Auth Provider ID), issues a JWT for the local session, and seamlessly logs the user in.
* 9. **System Response:** The app redirects the user to the mandatory "Connect to Strava" onboarding screen.


6. Alternate Flows
- **AF1: Returning User Log-In:**
  - *Context:* The user previously created an account using Facebook.
  - *Flow:* At step 7, the system recognizes the email/Provider ID. It skips the profile generation step, issues a new JWT, and logs the user in directly to the User's Dashboard.


7. Exception Flows & Error States
 7.1 Client-Side / User-Driven Errors
- **EF1: User Denies Authorization:**
  - *Trigger:* At the OAuth consent screen, the user hits "Cancel" or denies Planthor access.
  - *State:* The app returns to the Login screen. A non-intrusive modal or banner appears: "Authentication cancelled. We need basic access to securely create your account. Please try again."
- **EF2: No Internet Connection:**
  - *Trigger:* The user taps the social login button while offline.
  - *State:* The button briefly shows a loading spinner, then resets. A toast notification appears: "No internet connection detected. Please connect and try again."


 7.2 Server-Side / Provider Errors
- **EF3: Provider Outage / Timeout:**
  - *Trigger:* Facebook's API is unresponsive.
  - *State:* After a 10-second timeout, the loading spinner stops. A polite error banner appears: "We're having trouble connecting to Facebook. Please try again in a few moments."


8. Data & Analytics Requirements (Telemetry)
- **Event Tracking:** `view_login_screen`, `click_continue_with_facebook`, `oauth_consent_granted`, `oauth_consent_denied`, `login_success`, `login_failure` (with failure reason).
- **Data Attributes:**
  - `is_new_user` (boolean) to distinguish between sign-ups and logins.





## UC02 - Log Out

**1. Overview**
**Feature:** User Log Out
**Primary Actor:** End User (Athlete)
**Secondary Actor:** Planthor System
**Tertiary Actor:** None

**2. Business Perspective (Business Analyst Lens)**
**2.1 Business Objectives**
- **Security & Privacy:** Ensure that athletes can securely terminate their session, especially when using shared devices, to protect their personal health data and Strava integration metrics.
- **Resource Management:** Efficiently terminate server-side sessions and clean up local cached data to reduce unnecessary background syncing or polling against the Strava API.

**2.2 Success Criteria & KPIs**
- **Logout Success Rate:** 100% of initiated logouts result in successfully cleared local storage and revoked JWTs.
- **Support Tickets:** Near-zero support inquiries reporting "unable to log out" or unauthorized access on previously used devices.

**3. Pre-Conditions**
- The user is currently authenticated and has an active session in the Planthor application.
- The user is actively using the application (e.g., viewing the User's Dashboard or Settings screen).

**4. Post-Conditions**
- **Success:** The user's local session token (JWT) is cleared, locally cached personal data is purged, and the backend invalidates the session. The user is redirected to the Login screen.
- **Failure:** The user remains authenticated, and an error message is presented explaining why the action could not be completed.

**5. Main Success Scenario (Happy Path)**
1. **Trigger:** The user navigates to the "Profile / Settings" interface and taps the "Log Out" CTA.
2. **System Response:** The system presents a confirmation modal: "Are you sure you want to log out?"
3. **User Action:** The user confirms by tapping "Yes, Log Out".
4. **System Response:** The application sends a `POST /logout` request to the Planthor backend to explicitly invalidate the active JWT.
5. **System Response (Planthor):** The backend successfully invalidates the token, blacklists it if necessary, and responds with a 200 OK.
6. **System Response:** The mobile app/web client irreversibly purges all local disk storage (access tokens, locally cached Strava runs, and user profile data) to ensure total privacy.
7. **System Response:** The application successfully redirects the user to the unauthenticated Login/Sign-Up splash screen.

**6. Alternate Flows**
- **AF1: Offline Log Out (Forced Local Clear):**
  - *Context:* The user attempts to log out while in a dead zone or with no active internet connection.
  - *Flow:* The application identifies the offline state. To prioritize security, it immediately purges all local storage and redirects the user to the Login screen. It simultaneously queues a background task to invalidate the JWT on the server the next time the device regains connectivity, ensuring the token cannot be reused elsewhere.

**7. Exception Flows & Error States**
**7.1 Client-Side / User-Driven Errors**
- **EF1: User Cancels Log Out:**
  - *Trigger:* At the confirmation modal, the user taps "Cancel".
  - *State:* The modal closes gracefully. The user remains fully authenticated and remains on the Settings screen.

**7.2 Server-Side / Provider Errors**
- **EF2: Backend Timeout During Log Out:**
  - *Trigger:* The `POST /logout` request times out due to server latency or outage.
  - *State:* The application defaults to the Offline Log Out fail-safe (AF1). It clears the local state, visibly logs the user out from their device, and queues the server-side invalidation flag for retry.

**8. Data & Analytics Requirements (Telemetry)**
- **Event Tracking:** `click_logout`, `logout_confirmed`, `logout_cancelled`, `logout_success_online`, `logout_success_offline`.
- **Data Attributes tracked upon save:** 
  - `session_duration` (minutes: calculated time since the last login event).
- **Privacy & Compliance:** Ensure that the "Log Out" action instantly and irretrievably scrubs local PII (Personally Identifiable Information) from the device cache, fully complying with standard data protection protocols (GDPR/CCPA frameworks).



# Epic02 - Dashboard
## UC01: Dashboard Landing & Strava Connection pop-up

 1. Overview
* **Epic:** User's Dashboard
* **Feature:** Initial dashboard load, Strava connection prompt, and plan visualization.
* **Primary Actor:** End User (Athlete)

 2. Business Perspective (Business Analyst Lens)
 2.1 Business Objectives
* **Seamless Onboarding:** Encourage users to connect their Strava account immediately without hard-blocking access to the core tool.
* **Engagement:** Provide immediate visual feedback on their training progress.
 2.2 Success Criteria & KPIs
* **Strava Connection Rate:** >75% of new users connect to Strava within their first session.

 3. Pre-Conditions
* The user has logged in successfully via Facebook.

 4. Post-Conditions
* **Success:** User connects to Strava or dismisses the prompt, landing on a fully rendered dashboard showing their active/past plans.

 5. Main Success Scenario (Happy Path - First Login)
1. **Trigger:** User lands on the dashboard for the very first time.
2. **System Response:** Display the Dashboard UI in the background, but immediately overlay a Modal Popup: "Connect to Strava to track your progress automatically."
3. **User Action:** User taps "Connect to Strava".
4. **System Response:** Initiates Strava OAuth flow. Upon success, returns user to dashboard.
5. **System Response:** The modal is gone. The top of the dashboard now displays an "Activity Summary" section (enabled by Strava).
6. **System Response:** Below the summary, the system renders the user's running plans (empty state if none exist).

 6. Alternate Flows
* **AF1: User Dismisses Modal (Approach A sequence)**
    * *Flow:* At step 3, user taps "Ask me later" or closes the modal.
    * *System Response:* The modal closes. A persistent "Connect to Strava" widget remains visible at the top of the dashboard. The user can view/create plans normally without being blocked.

 7. Exception Flows & Error States
* **EF1: Strava Auth Failure:**
    * *State:* If Strava connection fails, user is returned to the dashboard. An error toast appears: "Failed to connect to Strava. Please try again." The persistent widget remains.

 8. Data & Analytics Requirements
* **Event Tracking:** `view_dashboard_first_time`, `view_strava_modal`, `click_connect_strava_modal`, `dismiss_strava_modal`, `click_connect_strava_widget`.



## UC02: Strava Connection Prompt

**1. Overview**
* **Epic:** User's Dashboard
* **Feature:** Persistent Strava connection indicator and OAuth integration flow.
* **Primary Actor:** End User (Athlete)

**2. Business Perspective (Business Analyst Lens)**
**2.1 Business Objectives**
* **Conversion:** Maximize the number of users connecting their Strava accounts post-onboarding.
* **Data Enrichment:** Enable automatic syncing of completed runs to power dashboard analytics and visualizations.
**2.2 Success Criteria & KPIs**
* **Post-Onboarding Connection Rate:** % of users who skipped the initial modal but connect via this indicator within 7 days.
* **Click-Through Rate (CTR):** Number of indicator clicks vs. total dashboard views by unconnected users.

**3. Pre-Conditions**
* The user is logged into Planthor via Facebook.
* The user has *not* connected their Strava account.
* The user is viewing the Dashboard.

**4. Post-Conditions**
* **Success:** User's Strava account is connected. The indicator is removed from the dashboard, and Strava activity summaries are fetched and displayed.

**5. Main Success Scenario (Happy Path - Direct Integration)**

1. **System Response:** System renders the Dashboard and detects no active Strava OAuth token for the user.
2. **System Response:** System displays a persistent "Connect Strava" indicator banner or button at the top of the dashboard.
3. **User Action:** User clicks the "Connect Strava" indicator.
4. **System Response:** System halts any background polling and immediately initiates the Strava OAuth flow, redirecting the user to the Strava authorization web page or app link.
5. **User Action:** User explicitly grants Planthor permission to access their Strava data.
6. **System Response:** Strava redirects the user back to Planthor with an authorization code.
7. **System Response:** Planthor backend gracefully exchanges the code for an access and refresh token, linking it to the user's profile.
8. **System Response:** System seamlessly returns the user to the Dashboard UI.
9. **System Response:** The "Connect Strava" indicator is programmatically removed. The Activity Summary section unlocks and is immediately populated with recent Strava performance data.

**6. Alternate Flows**
* **AF1: User Cancels Authorization**
    * *Flow:* At step 5, the user clicks "Cancel" on the Strava authorization page.
    * *System Response:* User is redirected back to the Planthor Dashboard. A toast notification appears: "Strava connection cancelled." The indicator remains fully visible and active constraint checks continue.

**7. Exception Flows & Error States**
* **EF1: Token Exchange Failure / API Timeout**
    * *State:* At step 7, if the Planthor backend cannot reach Strava or the authorization code is invalid/expired.
    * *System Response:* User is returned to the Dashboard. A warning toast appears: "Failed to connect to Strava. Please try again later." The indicator remains visible to allow a future retry.

**8. Data & Analytics Requirements**
* **Event Tracking:** `view_connect_strava_indicator`, `click_connect_strava_indicator`, `strava_oauth_success`, `strava_oauth_cancelled`, `strava_oauth_error`.

## UC03: Create a Plan

**1. Overview**
* **Epic:** User's Dashboard
* **Feature:** Single-page form to create a new fitness plan with manual step breakdowns.
* **Primary Actor:** End User (Athlete)

**2. Business Perspective (Business Analyst Lens)**

**2.1 Business Objectives**
* **Activation:** Encourage users to declare an active fitness project upon joining to establish stickiness.
* **Granular Tracking:** By forcing a Sport Type per plan, enable Strava integration to accurately credit distance/time directly into the correct bucket (e.g., swims count toward the swim plan, runs to the run plan).

**2.2 Success Criteria & KPIs**
* **Plan Creation Completion Rate:** % of users who start creating a plan and successfully save it.
* **Average Steps per Plan:** Number of smaller steps users add to their overarching goal (a strong indicator of engagement depth).

**3. Pre-Conditions**
* The user is logged into Planthor system.
* The user is viewing the Dashboard.

**4. Post-Conditions**
* **Success:** A new Plan is saved to the database along with its nested steps. The new plan appears immediately in the User's Plans List on the Dashboard.

**5. Main Success Scenario (Happy Path - Single Page Form)**

1. **User Action:** User clicks the "Create New Plan" button on the Dashboard.
2. **System Response:** System opens the 'Create Plan' single-page view.
3. **User Action:** User fills out the overarching Plan Goal section: entering **Plan Name** (e.g., "Run 100km in 2026"), selecting **Sport Type** (e.g., Running, Swimming, Walking), setting the Overall **Start Date** and **End Date**, and defining the total **Distance or Time Goal**.
4. **User Action:** User scrolls down to the 'Milestones/Steps' section and clicks "Add Step".
5. **System Response:** System dynamically injects a new blank step row into the form.
6. **User Action:** User enters details for the step (e.g., "Week 1: Run 2km") and assigns a specific deadline/target date for this step.
7. **User Action:** User repeats steps 4-6 to add all their manually calculated breakdown steps.
8. **User Action:** User clicks "Save Plan" at the bottom of the form.
9. **System Response:** System validates that all dates on the smaller steps rigidly fall within the overarching Plan Start/End dates.
10. **System Response:** System saves the Plan and its sub-steps to the database.
11. **System Response:** System returns the user to the Dashboard and displays a success toast/banner: "Plan created successfully!". The dynamic new plan is uniquely mapped by its Sport Type and is immediately visible.

**6. Alternate Flows**
* **AF1: User Abandons Creation**
    * *Flow:* At any point before step 8, the user clicks physical/UI "Back" or "Cancel".
    * *System Response:* System prompts a dirty-state warning: "You have unsaved changes. Discard plan?" If user confirms, system discards data and returns user to the Dashboard.

**7. Exception Flows & Error States**
* **EF1: Step Dates Exceed Overarching Plan Dates**
    * *State:* At step 9, the system detects a step has a deadline outside the Plan's defined Duration limit.
    * *System Response:* System blocks the save action, highlights the invalid step row in red, and displays an inline error: "Step dates must fall within the main plan duration."

**8. Data & Analytics Requirements**
* **Event Tracking:** `click_create_plan_initiate`, `select_sport_type`, `click_add_plan_step`, `error_invalid_plan_dates`, `click_save_plan`, `create_plan_success`.

