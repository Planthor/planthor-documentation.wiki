Planthor Usecase
# Epic01 - Authentication
## UC01 - UC01: Log-in by Facebook / Google Account


 1. Overview
**Epic:** Authentication
**Feature:** Single Sign-On (SSO) via Facebook and Google
**Primary Actor:** End User (Athlete)
**Secondary Actor:** Planthor System
**Tertiary Actor:** Third-Party OAuth Providers (Facebook, Google)


 2. Business Perspective (Business Analyst Lens)
 2.1 Business Objectives
- **Frictionless Onboarding:** Maximize user acquisition by minimizing the time and effort required to create an account. Eliminating the need to create, remember, and verify a new password significantly reduces drop-off rates.
- **Trust & Security:** Rely on trusted tech giants for secure authentication protocols, reducing our internal security overhead for password storage and brute-force mitigation.
- *Note:* We intentionally do NOT pull the user's name or avatar from these social accounts, deferring identity and profile generation to the subsequent "Connect to Strava" step to ensure our app's ecosystem feels athletic-first rather than generic-social.


 2.2 Success Criteria & KPIs
- **Sign-Up Conversion Rate:** >85% of users who click "Continue with Google/Facebook" successfully complete the login or sign-up process and reach the Strava connection step.
- **Adoption Rate:** >70% of total user base opts for Social Login over traditional Email/Password (if offered).


 3. Pre-Conditions
- The user has installed the Planthor application or navigated to the Planthor web portal.
- The user is currently unauthenticated (logged out).
- The user possesses a valid, active Google or Facebook account.


 4. Post-Conditions
- **Success (New User):** A new Planthor account is created and mapped to the user's social identity (Email/Provider ID). A secure session token is generated, and the user is redirected immediately to the "Connect to Strava" onboarding screen.
- **Success (Returning User):** A secure session token is generated, and the user is redirected to the User's Dashboard.
- **Failure:** The user remains unauthenticated on the login screen. No account is created, and an appropriate error message is displayed.


 5. Main Success Scenario (Happy Path)
1. **Trigger:** The user navigates to the Planthor Login/Sign-Up screen.
2. **System Response:** The system displays the social login buttons: "Continue with Google" and "Continue with Facebook".
3. **User Action:** The user taps "Continue with Google" (for example).
4. **System Response:** The application redirects the user to the Google OAuth consent screen.
5. **User Action:** The user selects their Google account and authorizes Planthor to authenticate them (sharing only their Email Address and fundamental Account ID).
6. **System Response (Google):** Google authenticates the user and returns an authorization token/code to the Planthor backend.
7. **System Response (Planthor):** The backend validates the token and checks if the email address is already registered in the Planthor database.
8. **System Response:** Seeing it's a new email, the backend provisions a bare-bones new User Profile (Email & Auth Provider ID), issues a JWT for the local session, and seamlessly logs the user in.
9. **System Response:** The app redirects the user to the mandatory "Connect to Strava" onboarding screen.


 6. Alternate Flows
- **AF1: Returning User Log-In:**
  - *Context:* The user previously created an account using Google.
  - *Flow:* At step 7, the system recognizes the email/Provider ID. It skips the profile generation step, issues a new JWT, and logs the user in directly to the User's Dashboard.
- **AF2: Cross-Provider Account Linking (Email Collision):**
  - *Context:* The user previously signed up with "Continue with Google". Today, they tap "Continue with Facebook" (which uses the exact same email).
  - *Flow:* To prevent duplicate accounts, the system detects the email collision. It securely links the new provider (Facebook) to the existing User Profile, allowing the user to log in via either method moving forward.


 7. Exception Flows & Error States
 7.1 Client-Side / User-Driven Errors
- **EF1: User Denies Authorization:**
  - *Trigger:* At the OAuth consent screen, the user hits "Cancel" or denies Planthor access.
  - *State:* The app returns to the Login screen. A non-intrusive modal or banner appears: "Authentication cancelled. We need basic access to securely create your account. Please try again."
- **EF2: No Internet Connection:**
  - *Trigger:* The user taps a social login button while offline.
  - *State:* The button briefly shows a loading spinner, then resets. A toast notification appears: "No internet connection detected. Please connect and try again."


 7.2 Server-Side / Provider Errors
- **EF3: Provider Outage / Timeout:**
  - *Trigger:* Google or Facebook's API is unresponsive.
  - *State:* After a 10-second timeout, the loading spinner stops. A polite error banner appears: "We're having trouble connecting to [Provider]. Please try again in a few moments."


 8. Data & Analytics Requirements (Telemetry)
- **Event Tracking:** `view_login_screen`, `click_continue_with_google`, `click_continue_with_facebook`, `oauth_consent_granted`, `oauth_consent_denied`, `login_success`, `login_failure` (with failure reason).
- **Data Attributes:**
  - `is_new_user` (boolean) to distinguish between sign-ups and logins.
  - `auth_provider` (Google vs Facebook) to track which platform is driving more acquisition.





