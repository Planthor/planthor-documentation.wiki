# Full Test Suite: Planthor Programs (iOS Application)

> **Status:** Active  
> **Owner:** Planthor quality  
> **Last verified:** 2026-09-01  
> **Canonical source:** GitHub Wiki (`master`)


This document contains the comprehensive test suite for **Epic 02 - Plan Dashboard**, focused strictly on the iOS Application. The suite is broken down into Test Scenarios (high-level functionality), Test Cases (specific conditions), and granular Test Execution Steps.

---

## 1. Test Scenario: View Active Plans on Dashboard (US01)
**Description:** Validate that the dashboard accurately displays all active fiat plans with dynamically calculated Ghost Aggregate progress.

### TC1.1: Verify Active Plans load successfully with in-progress metrics
- **Preconditions:** User is authenticated and has at least one active plan with partially completed synced activities.
- **Execution Steps:**
  1. Launch the iOS app.
  2. Navigate to the primary "Plans" tab on the bottom navigation bar.
  3. Wait for the active plans list to render.
  4. Verify the plan cards are ordered by End Date (closest date first).
  5. Verify the "Ghost Aggregate" progress is correctly calculated (e.g., text displays "40 / 100 km").
  6. Verify the circular progress ring is colored **Blue** and arc fills to the correct percentage.

### TC1.2: Verify over-achievement calculation (>100%)
- **Preconditions:** User has an active plan where synced matching activities exceed the Target Distance.
- **Execution Steps:**
  1. Navigate to the "Plans" tab.
  2. Locate the over-achieved plan card.
  3. Verify the progress ring is fully filled and colored **Green**.
  4. Verify a "celebration/party popper" icon is displayed natively in the UI.
  5. Verify the UI layout does not break or cap the aggregate sum (e.g., shows "120 / 100 km").

### TC1.3: Verify Dashboard Empty State
- **Preconditions:** User is authenticated but has exactly zero active plans.
- **Execution Steps:**
  1. Navigate to the "Plans" tab.
  2. Verify the empty state graphic/title "No Active Plans Yet" is displayed.
  3. Verify the subtext "You don't have any performance plans. Start your journey today!" is displayed.
  4. Verify the Create Plan FAB (+) is visible and tappable.

### TC1.4: Verify offline fallback behavior (iOS Specific)
- **Preconditions:** User has at least one active plan. Device is in Airplane mode (no internet).
- **Execution Steps:**
  1. Disconnect the iOS device from the internet.
  2. Force kill and relaunch the app.
  3. Navigate to the "Plans" tab.
  4. Verify the system displays the locally cached plan data seamlessly.
  5. Verify a native iOS toast or indicator appears stating: "Failed to update data - Please try again".

---

## 2. Test Scenario: Create a New Plan (US02)
**Description:** Validate the plan creation form, native iOS input components, and business rule validations.

### TC2.1: Verify successful Plan creation
- **Preconditions:** User is authenticated and on the Dashboard.
- **Execution Steps:**
  1. Tap the Create Plan FAB (+).
  2. Enter a valid Plan Name in the text field (e.g., "Spring Marathon Prep").
  3. Select "Run" from the Sport Type dropdown.
  4. Enter "50" in the Target Distance input.
  5. Select today's date using the native iOS Date Picker for Start Date.
  6. Select a date 30 days from today for End Date.
  7. Verify the "Save Plan" button becomes enabled.
  8. Tap "Save Plan".
  9. Verify the user is redirected to the Dashboard.
  10. Verify a success toast "Plan created successfully!" is displayed.
  11. Verify the newly created plan is immediately visible on the Dashboard.

### TC2.2: Verify Date Picker validation (End Date < Start Date)
- **Preconditions:** User is on the 'Create Plan' form.
- **Execution Steps:**
  1. Use the iOS Date Picker to set the Start Date to today.
  2. Use the iOS Date Picker to set the End Date to yesterday.
  3. Tap outside the input field to trigger the `on-blur` event.
  4. Verify an inline red validation error appears: "End date must be after start date".
  5. Verify the "Save Plan" CTA remains disabled.

### TC2.3: Verify Target Distance Boundary validation
- **Preconditions:** User is on the 'Create Plan' form.
- **Execution Steps:**
  1. Enter "100000" in the Target Distance input.
  2. Tap outside to trigger `on-blur`.
  3. Verify the inline error: "Distance must be between 1 and 99,999".
  4. Change the input to "0" and trigger `on-blur`.
  5. Verify the same inline error appears.
  6. Verify the "Save Plan" CTA remains disabled in both instances.

---

## 3. Test Scenario: View Plan Details & Activity Ledger (US03)
**Description:** Validate that the Ghost Aggregate correctly filters and maps raw activities to a specific plan context.

### TC3.1: Verify Activity Ledger filtering and sorting
- **Preconditions:** User has an active "Run" plan with Strava activities containing both Runs and Rides.
- **Execution Steps:**
  1. Tap "Details" on the active "Run" plan card from the Dashboard.
  2. Wait for the Activity Ledger to load.
  3. Verify the ledger ONLY displays "Run" activities (Rides must be excluded).
  4. Verify all displayed activities have a timestamp strictly between the Plan's Start Date and End Date.
  5. Verify the activities are sorted chronologically, newest first.

### TC3.2: Verify Group 1 Metric Expansion
- **Preconditions:** User is viewing the Activity Ledger for a Run, Walk, or Hike plan.
- **Execution Steps:**
  1. Tap an activity card in the ledger to expand the accordion.
  2. Verify the expanded view strictly shows Group 1 metrics: Distance, Avg Pace, Moving Time, Elevation Gain, Max Elevation, and Total Steps (or Calories).

### TC3.3: Verify contextual Edit action visibility
- **Preconditions:** User has one Active plan and one Achieved plan.
- **Execution Steps:**
  1. Tap "Details" on the Active plan (Progress < 100% and EndDate >= Today).
  2. Verify the soft-blue Edit Plan (Pencil) icon is visible in the top Summary Card.
  3. Tap "Back" to return to the Dashboard/All Plans list.
  4. Tap "Details" on the Achieved plan (Progress >= 100%).
  5. Verify the Edit Plan (Pencil) icon is completely hidden.

---

## 4. Test Scenario: View All Plans / Archive (US04)
**Description:** Validate historical tracking, pagination, and the Three-State UI logic.

### TC4.1: Verify Infinite Scroll Pagination
- **Preconditions:** User has at least 15 historical/active plans in the database.
- **Execution Steps:**
  1. Tap the "View All Plans" link at the bottom of the Dashboard.
  2. Verify exactly 10 plans are loaded initially.
  3. Scroll aggressively to the bottom of the view.
  4. Verify a native iOS loading spinner briefly appears.
  5. Verify the next batch of plans (remaining 5) is appended seamlessly to the list without resetting the scroll position.

### TC4.2: Verify Three-State UI logic rendering
- **Preconditions:** User is viewing the "All Plans" list containing mixed state plans.
- **Execution Steps:**
  1. Locate an In-Progress plan. Verify its progress ring and text are **Blue**.
  2. Locate an Achieved plan (Progress >= 100%). Verify its ring/text are **Green**, and a contextual completion icon (checkmark or party popper) is present.
  3. Locate a Failed/Missed plan (EndDate < Today and Progress < 100%). Verify its ring/text are **Red**, accompanied by a Red Cross icon.

### TC4.3: Verify strict sorting order
- **Preconditions:** User is viewing the "All Plans" list containing mixed state plans.
- **Execution Steps:**
  1. Verify all In-Progress (Active) plans are pinned to the top of the list.
  2. Verify all historical plans (Achieved or Failed) are listed beneath the In-Progress plans.
  3. Verify the historical plans are sorted strictly by End Date descending (newest End Date first).

---

## 5. Test Scenario: Edit Active Plan (US05)
**Description:** Validate that adjustments to active plans immediately trigger Ghost Aggregate recalculations.

### TC5.1: Verify successful modification and dynamic recalculation
- **Preconditions:** User is on the Edit Plan view for an active plan (e.g., Target: 100km, Current Progress: 40km).
- **Execution Steps:**
  1. Change the Target Distance from 100 to 80.
  2. Tap the solid blue "SAVE PLAN" CTA.
  3. Verify the system redirects the user back to the Plan Details screen.
  4. Verify the success toast "Plan updated successfully" appears.
  5. Verify the Ghost Aggregate immediately recalculates (UI should instantly update to show 40 / 80 km, and the progress ring adjusts to 50%).

### TC5.2: Verify immediate transition to Achieved State on Edit
- **Preconditions:** User is on the Edit Plan view for an active plan (e.g., Target: 100km, Current Progress: 60km).
- **Execution Steps:**
  1. Change the Target Distance to 50 (which is less than the already synced 60km).
  2. Tap "SAVE PLAN".
  3. Verify the user is redirected to the Plan Details screen.
  4. Verify the plan instantly transitions to the locked 'Achieved' state (Green ring, 120%).
  5. Verify the Edit Plan (Pencil) icon immediately disappears from the UI since the plan is now locked.

---

## 6. Test Scenario: Delete Plan (US06)
**Description:** Validate the destructive action flow, confirmation modals, and data integrity safeguards.

### TC6.1: Verify iOS Delete Confirmation Modal
- **Preconditions:** User is on the Edit Plan view.
- **Execution Steps:**
  1. Scroll to the bottom and tap the outlined red "Delete Plan" button.
  2. Verify a native iOS modal overlay appears, dimming the background.
  3. Verify the mini Plan Preview Card displays the correct plan data.
  4. Verify the warning text: "Are you sure you want to delete this plan? This action cannot be undone."
  5. Tap the ghost "Cancel" button.
  6. Verify the modal dismisses gracefully and the user remains on the Edit Plan screen.

### TC6.2: Verify successful permanent deletion
- **Preconditions:** User is viewing the Delete Confirmation Modal.
- **Execution Steps:**
  1. Tap the high-emphasis red "Delete Plan" button inside the modal.
  2. Verify the modal dismisses.
  3. Verify the user is redirected to the Dashboard.
  4. Verify the success toast "Plan deleted successfully." appears.
  5. Verify the deleted plan is entirely absent from both the Active Plans and All Plans lists.

### TC6.3: Verify External Data Integrity Preservation (Backend/Data verification)
- **Preconditions:** User successfully executed TC6.2.
- **Execution Steps:**
  1. (Backend/Tester validation): Query the external Activity Logs (e.g., Strava imports) associated with the deleted plan's timeframe and sport type.
  2. Verify that NO individual activity records were modified, unlinked, or deleted from the core user database as a result of deleting the fiat plan.
