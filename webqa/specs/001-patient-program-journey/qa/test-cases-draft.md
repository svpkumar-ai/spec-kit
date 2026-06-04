# QA Test Cases — Service Team Portal: Patient Program Journey with Educational Content

**Feature Directory**: `specs/001-patient-program-journey/`
**Generated**: 2026-05-27
**Source specs**:
- Product Spec: `product_specifications_service_team_portal_patient_journey_educational_content.md`
- UX Spec: `UX_specifications_service_team_portal_patient_journey_educational_content.md`
- Feature Spec: `specs/001-patient-program-journey/spec.md`

**Status**: `DRAFT` — Review carefully before running `/speckit-qa-testrail`

> **How to use this file**
> 1. Read each test case against the acceptance criteria in the source specs.
> 2. Edit steps, expected results, priorities, or preconditions as needed.
> 3. Remove test cases that are out of scope; add missing scenarios following the step-format convention.
> 4. When satisfied, change `meta.status` in `test-cases.json` from `"draft"` → `"reviewed"`.
> 5. Run `/speckit-qa-testrail` to upload to TestRail.

---

## Summary

| Child Spec | # Cases | Critical | High | Medium | Low |
|---|---|---|---|---|---|
| C1: Program Tab Shell & Milestone Menu | 7 | 0 | 5 | 2 | 0 |
| C2: Milestone Detail — Educational Content View | 8 | 0 | 6 | 2 | 0 |
| C3: Content Preview Modal | 8 | 3 | 4 | 1 | 0 |
| C4: Milestone Notes | 8 | 0 | 5 | 2 | 1 |
| C5: Patient Header — Tracker Pills & Add Action | 8 | 1 | 5 | 2 | 0 |
| C6: Portal Data Access APIs & Audit Logging | 8 | 5 | 3 | 0 | 0 |
| **Total** | **47** | **9** | **28** | **9** | **1** |

---

## C1: Program Tab Shell & Milestone Menu

> **Base Priority**: High · **AC Source**: Product Spec §Child Spec 1 · **UX Ref**: §3.1, Figma `9339:92787`
> **Roles under test**: CSR, Supervisor, Educator

---

### TC-C1-001: CSR opens Program tab and first In Progress milestone is selected by default

| Field | Value |
|---|---|
| **Objective** | Verify that the Program tab renders the three-column layout and auto-selects the first In Progress milestone for an Active patient |
| **Type** | positive |
| **Priority** | High |
| **Preconditions** | Patient is Active; at least one milestone is In Progress; at least one milestone is Locked; CSR is logged in with patient access |
| **Spec Refs** | FR-01, FR-02, C1 AC §"Given an Active patient with mixed-status milestones" |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Navigate to a patient profile page for an Active patient | Patient profile loads; the existing tab row (Overview, Program, etc.) is visible at the top of the profile |
| 2 | Click the "Program" tab | Three-column layout renders: left rail (milestone menu), centre column (milestone detail), right column ("Activity panel coming soon" placeholder) |
| 3 | Observe the milestone menu in the left rail | Each milestone renders as a row: status chip (32×32, colour-coded per Lumen tokens) + title + availability date; trophy and flag chips present at ends |
| 4 | Observe which milestone row is highlighted as selected | The first milestone whose status is "In Progress" is selected; it has a 2 px `Border/Session panel/active` ring and a thickened chip ring |
| 5 | Observe a Locked milestone row | The row uses `Fill/disabled` chip colour and `Text/disabled` label; no availability date shown; cursor is `not-allowed` |
| 6 | Click the selected In Progress milestone row | No change — row remains selected (clicking the already-selected row is a no-op) |
| 7 | Observe the centre column | Milestone detail renders for the auto-selected milestone: header line "Milestone in progress \| Educational Content", milestone title, subtitle, and X/N progress bar showing count of Required items completed |

---

### TC-C1-002: Default selection cascades through fallback levels when no In Progress milestone exists

| Field | Value |
|---|---|
| **Objective** | Verify the four-level default-selection fallback rule: In Progress → Available → Completed → Program Intro |
| **Type** | positive |
| **Priority** | High |
| **Preconditions** | Multiple test patients prepared: (a) Active with only Available milestones; (b) Active with only Completed milestones; (c) Active with all milestones Locked except Program Intro |
| **Spec Refs** | FR-01, C1 AC §"Given an Active patient with mixed-status milestones" — all fallback branches |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Open patient (a) — Active, only Available milestones — and click Program tab | Tab loads; the first Available milestone is selected; centre column shows "Milestone available" header |
| 2 | Open patient (b) — Active, only Completed milestones — and click Program tab | The first Completed milestone is selected; centre column shows "Milestone complete" header with N/N progress |
| 3 | Open patient (c) — all Locked except Program Intro — and click Program tab | Program Intro (flag chip) is selected; centre column renders Program Intro detail |
| 4 | For each of the above, observe the breadcrumb line in the centre column | Breadcrumb text matches the milestone's status: "Milestone available", "Milestone complete", or "Milestone in progress" as appropriate |

---

### TC-C1-003: Locked milestone click is blocked with accessible announcement

| Field | Value |
|---|---|
| **Objective** | Verify that clicking or keyboard-activating a Locked milestone row produces no selection change and announces "Locked milestone, cannot be selected" via aria-live |
| **Type** | negative |
| **Priority** | Medium |
| **Preconditions** | Active patient with at least one Locked milestone and one selected non-Locked milestone; screen reader or accessibility testing tool active |
| **Spec Refs** | FR-03, NFR-01, C1 AC §"Given a Locked milestone row", UX Spec §3.1 |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Open Program tab; note which milestone is currently selected in the left rail | A non-Locked milestone is selected; its row has the 2 px active border |
| 2 | Hover over a Locked milestone row | Cursor is `not-allowed`; no hover surface appears on the row |
| 3 | Click the Locked milestone row | The previously selected milestone remains selected; the Locked row shows no active state |
| 4 | Check the `aria-live` region output | The announcement "Locked milestone, cannot be selected" is emitted with `aria-live="polite"` |
| 5 | Tab keyboard focus to the Locked row and press Enter | Same no-op behaviour; `aria-live` announcement fires again |
| 6 | Verify the Locked row has `aria-disabled="true"` in DOM | `aria-disabled="true"` is set on the row element; the row remains focusable for screen reader traversal |

---

### TC-C1-004: Program tab renders correct empty state for each pre-Active lifecycle status

| Field | Value |
|---|---|
| **Objective** | Verify lifecycle-specific empty states render for Pending, Rejected, Referred, and Activation Failed patients |
| **Type** | edge_case |
| **Priority** | High |
| **Preconditions** | Test patients covering each of: Pending, Rejected, Referred, and Activation Failed (with recorded failure reason) |
| **Spec Refs** | FR-07, C1 AC §"Given lifecycle is Pending, Rejected, or Referred" and §"Given lifecycle is Activation Failed" |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Open the Program tab for a Pending patient | Left rail shows: "Program has not started. Patient is Pending."; centre column is empty; no milestone rows |
| 2 | Open the Program tab for a Rejected patient | Left rail shows: "Program has not started. Patient is Rejected." |
| 3 | Open the Program tab for a Referred patient | Left rail shows: "Program has not started. Patient is Referred." |
| 4 | Open the Program tab for an Activation Failed patient | Left rail shows the recorded activation failure reason (not a generic message); centre column is empty |
| 5 | For the Activation Failed patient, verify the failure reason text | The exact reason text recorded at activation failure is displayed (not placeholder text) |
| 6 | Confirm the Add action kebab is hidden for Pending, Rejected, and Activation Failed patients | Kebab (⋮) is not present in the patient header for these lifecycle states |

---

### TC-C1-005: API error during tab load shows error state with Retry while preserving loaded menu

| Field | Value |
|---|---|
| **Objective** | Verify that a content/engagement API failure on tab load shows a tab-level error with Retry, without destroying any already-loaded menu data |
| **Type** | negative |
| **Priority** | Medium |
| **Preconditions** | Active patient; network can be throttled/intercepted to simulate API error on content load (milestone-list loads, item-list fails) |
| **Spec Refs** | FR-07, NFR-02, C1 AC §"Given the content/engagement API errors" |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Intercept/block the engagement/content API response to return a 500 error | Preparation complete |
| 2 | Open the Program tab for the Active patient | Milestone menu in the left rail renders (milestone-list loaded successfully); centre column shows a tab-level error component |
| 3 | Observe the error component | Error message is visible; two action buttons present: "Retry" and "View patient details"; no raw error code exposed to user |
| 4 | Click "Retry" | A new request fires to the content/engagement API; loading skeleton appears in the centre column |
| 5 | Restore the API to return a successful response and click Retry | Centre column renders milestone detail for the currently selected milestone |
| 6 | While the error is present, click a different milestone in the left rail | Left rail selection updates; centre column still shows the error component scoped to the newly selected milestone's detail |

---

### TC-C1-006: End-to-end CSR in-call flow — profile open to reading content in the Program tab

| Field | Value |
|---|---|
| **Objective** | Validate the full Journey 1 (CSR in-call) end-to-end: from patient list to identifying the patient's current milestone and content item within a target of 15 s |
| **Type** | e2e_cross_story |
| **Priority** | High |
| **Preconditions** | Active patient with at least one In Progress milestone containing Required content items; CSR is logged in; C1 and C2 are deployed |
| **Spec Refs** | FR-01, FR-02, FR-06, SC-001, Product Spec §M.4 Journey J1 |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | From the patient list, search for and open the patient profile | Profile opens on the Overview tab by default |
| 2 | Click the Program tab | Three-column layout renders; the first In Progress milestone is auto-selected |
| 3 | Read the milestone header and progress bar in the centre column | Header shows "Milestone in progress \| Educational Content" with the milestone title; progress bar shows X/N Required items completed |
| 4 | Scan the "Getting started" section content item list | Required items list with completion indicators; the item currently in progress has `Polar Green/01` background highlight |
| 5 | Activate (click) the highlighted in-progress item row | Content preview modal opens for that item; content renders read-only |
| 6 | Close the modal with Esc | Modal closes; focus returns to the item row |
| 7 | Return to the milestone menu and click a Completed milestone | Milestone detail updates; progress bar shows N/N; all items show completion indicators |
| 8 | Measure total elapsed time for steps 1–7 | Ideally < 15 s (SC-001 baseline); log elapsed time for UAT baseline measurement |

---

### TC-C1-007: Milestone selection event triggers unsaved-note guard when Notes has a draft

| Field | Value |
|---|---|
| **Objective** | Verify that the milestone menu emits a selection change that is intercepted by the Notes guard when a draft note exists (cross-child C1↔C4 integration) |
| **Type** | e2e_cross_story |
| **Priority** | High |
| **Preconditions** | Active patient with multiple milestones; currently selected milestone's Notes panel is expanded with unsaved draft text; C1 and C4 are deployed |
| **Spec Refs** | FR-09, C1 §1.6 dependency on C4, C4 AC §"Unsaved note dialog" |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Open Program tab; select a milestone; expand the Notes panel | Notes panel is open; textarea is visible |
| 2 | Type draft note text in the Notes textarea (do not save) | Input has non-whitespace text; Save button is enabled; Discard button is visible |
| 3 | Click a different milestone row in the left rail | An `alertdialog` appears: "Unsaved note — Please save it or discard before leaving"; milestone selection does NOT change |
| 4 | Dismiss the dialog by clicking "Discard" | Draft text is cleared; panel collapses or stays open; selected milestone switches to the newly clicked one |
| 5 | Type another draft note; click a different milestone; this time click "Save" in the dialog | Note is saved (success toast "Note saved" appears); then milestone selection switches to the new one |
| 6 | Attempt to navigate to another patient with unsaved draft | Same `alertdialog` appears blocking the navigation until draft is resolved |

---

## C2: Milestone Detail — Educational Content View

> **Base Priority**: High · **AC Source**: Product Spec §Child Spec 2 · **UX Ref**: §3.2, Figma `8617:90410`, `9396:136940`

---

### TC-C2-001: Required and Supporting content sections render with correct visibility rules

| Field | Value |
|---|---|
| **Objective** | Verify that "Getting started" and "Supporting activities" sections render in correct order, and that "Supporting activities" hides entirely when empty |
| **Type** | positive |
| **Priority** | High |
| **Preconditions** | Two test milestones: (a) milestone with both Required and Supporting items; (b) milestone with Required items only (no Supporting) |
| **Spec Refs** | FR-02, C2 AC §"Given a milestone has Required and Supporting items", UX Spec §3.2 |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Select milestone (a) that has both Required and Supporting items | Centre column renders; "Getting started" section (labelled with Required badge) appears first |
| 2 | Observe the section below "Getting started" | "Supporting activities" section (Optional badge) appears below Getting started with its items listed |
| 3 | Verify item order within sections | Required items appear under "Getting started"; Supporting items appear under "Supporting activities"; no cross-section mixing |
| 4 | Select milestone (b) that has Required items only | "Getting started" section renders normally with all Required items |
| 5 | Observe whether "Supporting activities" section is present | "Supporting activities" section is absent from the DOM entirely (not hidden with CSS — fully omitted) |
| 6 | Verify the progress bar for each milestone | Progress bar shows X/N where N = count of items in "Getting started" (Required) only; Supporting items do not increment N |

---

### TC-C2-002: Three completion indicator semantics display correctly for each completion type

| Field | Value |
|---|---|
| **Objective** | Verify the three distinct right-side completion indicators: not started, completed in app, and completed in educator session |
| **Type** | positive |
| **Priority** | Medium |
| **Preconditions** | A milestone containing: at least one not-started item, one item completed by patient in the mobile app (with date), one item completed in an educator session (Hybrid) |
| **Spec Refs** | FR-04, C2 AC §"Given an item is completed", UX Spec §3.2 Content Item Row |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Select the test milestone | Centre column renders with all three item types visible |
| 2 | Locate a not-started item row | Right side of the row is empty — no indicator; row has default background |
| 3 | Locate an item completed by patient in the mobile app | Right side shows: mobile phone icon + `{DD Mon}` date + green check mark (Polar Green check); all three elements present |
| 4 | Locate an item completed in educator session | Right side shows: `{DD Mon}` date + green check mark; mobile phone icon is absent |
| 5 | Locate the currently in-progress item (latest opened Required item, not yet completed) | Row background is `Polar Green/01`; no completion check on right side |
| 6 | Hover over the completion date on an app-completed item | Tooltip shows full ISO timestamp of completion |

---

### TC-C2-003: Engagement-delayed badge replaces completion indicator when data is stale

| Field | Value |
|---|---|
| **Objective** | Verify that "Engagement data may be delayed" badge renders when engagement data is missing or stale, and that no zero values are shown in place of actual data |
| **Type** | edge_case |
| **Priority** | Medium |
| **Preconditions** | A milestone where engagement data is marked `engagementDelayed: true` in the API response; or simulate by mocking API to return stale data marker |
| **Spec Refs** | FR-05, C2 AC §"Given engagement data is missing or stale beyond SLO", UX Spec §3.2 Engagement Delayed |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Select a milestone that has stale engagement data | Item rows render in the centre column |
| 2 | Observe the right-side indicator on items with `engagementDelayed: true` | A neutral Lumen Badge displays text "Engagement data may be delayed"; no completion date or check mark is shown |
| 3 | Verify that zero values are absent | No "0 of 0" counts, no "0%" or "0 completions" text is rendered for affected items |
| 4 | Hover over the "Engagement data may be delayed" badge | Tooltip appears with the full timestamp of the last successful data sync |
| 5 | Observe the progress bar X/N in the header | Progress bar does not decrement X due to delayed items; delayed items are excluded from the count rather than counted as 0 |
| 6 | Refresh the page after engagement data becomes available (or restore mock) | The badge disappears; completion indicators render normally for items that now have fresh data |

---

### TC-C2-004: Hybrid completionPath annotation renders correctly for session-completed topics

| Field | Value |
|---|---|
| **Objective** | Verify that completed Hybrid topics surface their completionPath ("materials" or "session") as a visible annotation |
| **Type** | positive |
| **Priority** | High |
| **Preconditions** | A Hybrid patient with at least one topic completed via `completionPath: "session"` and one via `completionPath: "materials"` |
| **Spec Refs** | FR-15, C2 AC §"Given a Hybrid topic is completed", UX Spec §3.2 Hybrid completionPath (open: visual treatment TBD) |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Open Program tab for a Hybrid patient; select a completed topic milestone | Milestone detail renders with completion indicators |
| 2 | Locate an item/topic completed via `completionPath: "session"` | A visible annotation indicating "Completed in session" (or equivalent label) appears near the item or topic header |
| 3 | Locate an item/topic completed via `completionPath: "materials"` | A visible annotation indicating "Completed via materials" (or equivalent) appears |
| 4 | Verify non-Hybrid completed items do not show a completionPath annotation | Items without a `completionPath` field show no annotation — only the standard completion indicator |
| 5 | Verify the annotation does not obscure the date or check-mark indicator | Both the completionPath annotation and the standard completion indicator coexist without overlap |

---

### TC-C2-005: Completed patient journey is frozen at exit timestamp with banner

| Field | Value |
|---|---|
| **Objective** | Verify the as-of-exit frozen state for a Completed patient: banner present, all milestone/item states frozen at exit timestamp, no live data shown |
| **Type** | edge_case |
| **Priority** | High |
| **Preconditions** | A Completed patient with a known program exit date; program activity exists both before and after the exit date (to confirm data cutoff) |
| **Spec Refs** | FR-08, C2 AC §"Given lifecycle is Completed or Dropped Out", UX Spec §3.2 As-of-exit |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Open Program tab for the Completed patient | Programme tab renders; top banner is visible: "Journey as of {exit date}. This patient is no longer active in the program." |
| 2 | Observe the exit date in the banner | Date matches the recorded program completion date from the patient record |
| 3 | Select various milestones in the left rail | All milestone statuses reflect state as-of the exit timestamp; no post-exit activity shown |
| 4 | Select a milestone that would have been In Progress at exit | Status chip shows "In progress" (or whatever state it was at exit); not updated to any post-exit state |
| 5 | Observe the progress bar in the centre column | X/N values reflect completion as-of exit; no post-exit completions counted |
| 6 | Attempt to navigate away and back to the same patient | Banner reappears; frozen state persists — data is not refreshed from live state on re-navigation |

---

### TC-C2-006: Dropped Out patient journey is frozen with exit banner

| Field | Value |
|---|---|
| **Objective** | Verify that a Dropped Out patient's journey is treated identically to a Completed patient — frozen at exit timestamp with informational banner |
| **Type** | edge_case |
| **Priority** | High |
| **Preconditions** | A Dropped Out patient with a recorded drop-out date |
| **Spec Refs** | FR-07, FR-08, C2 AC §"Given lifecycle is Completed or Dropped Out" |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Open Program tab for Dropped Out patient | Top banner reads: "Journey as of {drop-out date}. This patient is no longer active in the program." |
| 2 | Observe the milestone menu | Milestones are shown with statuses frozen at drop-out timestamp |
| 3 | Select a milestone and observe content items | Completion states, dates, and engagement data all reflect state as-of drop-out |
| 4 | Verify the Add action kebab in the header | Per C5 AC, Dropped Out patient shows "Change program status" in the submenu; kebab is NOT hidden |

---

### TC-C2-007: Educator coaching prep — full Journey 3 milestone scan through content detail

| Field | Value |
|---|---|
| **Objective** | Validate the Educator's hybrid coaching preparation flow (Journey 3): scanning milestone menu, reviewing content detail, previewing content, and checking notes |
| **Type** | e2e_cross_story |
| **Priority** | High |
| **Preconditions** | Active patient in a Hybrid program; at least one milestone In Progress with Required items; Milestone Notes exist for a prior milestone; C1, C2, C3, C4 are deployed |
| **Spec Refs** | FR-02, FR-04, FR-09, FR-15, SC-003, Product Spec §M.4 Journey J3 |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Open patient profile as Educator; click Program tab | Tab renders; first In Progress milestone is auto-selected; centre column shows detail |
| 2 | Scan the milestone menu for the next required milestone | Milestone chips are colour-coded; In Progress milestones have `Daybreak Blue` chip colour |
| 3 | Select the In Progress milestone | Centre column shows "Getting started" section with Required items; completionPath annotations visible on any completed Hybrid topics |
| 4 | Review completion indicators on Required items | Items show correct indicators (app completion vs session completion vs in-progress background) |
| 5 | Activate an upcoming Required item to preview content | Content preview modal opens (C3); content renders read-only |
| 6 | Close the modal; navigate to a completed prior milestone | Prior milestone shows N/N progress; all items show completion indicators |
| 7 | Scroll to the Milestone Notes panel for the prior milestone | Notes panel shows previously saved notes in newest-first order |
| 8 | Elapsed time from step 1 to step 7 | Educator can complete full prep in < 30 s for ≥ 90% of test attempts (SC-003) |

---

### TC-C2-008: Supervisor compliance review — stalled milestone identification (Journey 2)

| Field | Value |
|---|---|
| **Objective** | Validate Journey 2 (Supervisor compliance): identify a stalled patient milestone, observe engagement signals, and note engagement-delayed status |
| **Type** | e2e_cross_story |
| **Priority** | High |
| **Preconditions** | Active patient with a milestone that has been Available for > 30 days with low completion; some engagement items have `engagementDelayed: true`; user is logged in as Supervisor |
| **Spec Refs** | FR-04, FR-05, SC-004, Product Spec §M.4 Journey J2 |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Open patient profile as Supervisor; click Program tab | Tab renders; milestone menu visible |
| 2 | Scan the milestone menu for a milestone with Available status (not In Progress) | Available milestone chips display `Calendula Gold` colour (Fill/Tags/In Progress token) |
| 3 | Select the stalled Available milestone | Centre column shows 0/N or low X/N progress; most items are not started |
| 4 | Identify items with `engagementDelayed: true` | "Engagement data may be delayed" badge visible on those items; no zero values rendered |
| 5 | Hover over the engagement-delayed badge | Tooltip shows last successful sync timestamp |
| 6 | Note that delayed data does not imply non-completion | Decision: per PRD FR-05, badge is informational; Supervisor records in operational system rather than assuming non-completion |

---

## C3: Content Preview Modal

> **Base Priority**: High · **AC Source**: Product Spec §Child Spec 3 · **UX Ref**: §3.2 Content Item Row sub-spec
> **Roles under test**: CSR, Supervisor, Educator

---

### TC-C3-001: Article item opens in read-only modal with correct focus-trap and keyboard behaviour

| Field | Value |
|---|---|
| **Objective** | Verify that activating an Article content item opens a Lumen Modal (large size) with proper focus trap, Esc/Close behaviour, and focus restoration |
| **Type** | positive |
| **Priority** | High |
| **Preconditions** | Active patient milestone with at least one Article content item; C1 and C2 rendered with item rows visible |
| **Spec Refs** | FR-06, NFR-01, C3 AC §"Given an item row is activated", UX Spec §3.2, Accessibility §6 |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | On the milestone detail, click an Article item row | Content preview modal opens; focus moves to the first focusable element inside the modal |
| 2 | Tab through the modal | Focus remains trapped inside the modal; Tab from last focusable element wraps to first |
| 3 | Observe the modal content | Article content renders in read-only form; no edit affordances, no submit button; modal size is large |
| 4 | Observe the modal accessibility attributes | `role="dialog"`, `aria-modal="true"`, accessible name matching the item title |
| 5 | Press Escape | Modal closes; focus returns to the Article item row that triggered the open |
| 6 | Re-open the modal; click the Close (×) button | Modal closes; focus returns to the originating row |
| 7 | Activate the same item row with keyboard (Tab to row, press Enter) | Modal opens identically to click activation |

---

### TC-C3-002: All six resource types render read-only with correct type-specific behaviour

| Field | Value |
|---|---|
| **Objective** | Verify that all six resource types (Article, Video, Quiz, Flashcards, Questionnaire, To-do) render in read-only form with no submit or edit affordances; Quiz additionally shows patient answers and score |
| **Type** | positive |
| **Priority** | High |
| **Preconditions** | A milestone containing at least one of each resource type; all items have been interacted with by the patient (so answers/scores exist for Quiz) |
| **Spec Refs** | FR-06, C3 AC §"Given any of the six resource types is opened", UX Spec §2 resource type tile colours |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Open the Article item modal | Article content renders in a read-only rich-text view; no editing cursor or form fields |
| 2 | Open the Video item modal | Video player renders; play controls are present for viewing; no upload or replace controls |
| 3 | Open the Quiz item modal | Quiz questions render with the patient's recorded answer selections highlighted; correct/incorrect indicators visible; total score shown; no re-submit button present |
| 4 | Open the Flashcards item modal | Flashcard deck renders; flip interaction may be available (read-only browse); no edit affordances |
| 5 | Open the Questionnaire item modal | Questionnaire questions and the patient's recorded answers render read-only; no submit affordance |
| 6 | Open the To-do item modal | To-do list renders with patient's checked/unchecked items; checkboxes are read-only (not interactive) |
| 7 | For each type, verify the type tile colour matches UX Spec §2 | Article=accent-1, Flashcards=accent-2, Video=accent-3, Questionnaire=accent-4 tile colours; Quiz and To-do per design resolution |

---

### TC-C3-003: Audit log entry written on each successful content preview open

| Field | Value |
|---|---|
| **Objective** | Verify that every successful modal render writes an audit log entry with all required fields, and that idempotency via client UUID prevents duplicate entries on re-open |
| **Type** | positive |
| **Priority** | Critical |
| **Preconditions** | Active patient; CSR logged in; access to audit log query or backend logs; two distinct content items available |
| **Spec Refs** | NFR-05, C3 AC §"Given the modal renders successfully", C6 AC §"Given a successful content preview open" |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Open a content item modal (Item A); wait for it to fully render | Modal renders successfully |
| 2 | Query the audit log for recent entries for this patient | One entry exists: `eventType="JOURNEY_CONTENT_PREVIEW_OPENED"`, `patientId=<correct>`, `contentItemId=<Item A>`, `role=CSR`, `userId=<correct>`, `timestamp=<within 5 s of open>` |
| 3 | Close the modal and re-open the same item using the same client UUID (or immediately re-click) | Modal opens again |
| 4 | Query audit log again | Only one additional entry if a new client UUID was generated; if same UUID was reused, no duplicate entry (idempotency confirmed) |
| 5 | Open a second content item (Item B) | Modal opens for Item B |
| 6 | Query audit log | A new, separate entry exists for Item B with `contentItemId=<Item B>`; previous Item A entry unchanged |
| 7 | Log in as Supervisor and open Item A | New audit entry exists with `role=Supervisor` and the Supervisor's `userId` |

---

### TC-C3-004: Completed patient with closed access window sees informational banner in modal

| Field | Value |
|---|---|
| **Objective** | Verify that the access-window banner renders for Completed patients whose app access window has closed |
| **Type** | edge_case |
| **Priority** | High |
| **Preconditions** | A Completed patient whose access window has expired (C6 returns `accessWindowClosed: true`); any content item is openable |
| **Spec Refs** | FR-13, C3 AC §"Given the patient is Completed and the access window has closed" |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Open Program tab for the Completed patient | Journey is frozen at exit timestamp (C2 as-of-exit behaviour) |
| 2 | Activate any content item row | Content preview modal opens |
| 3 | Observe the modal header area | A banner is visible reading: "The patient no longer has access to this content in the app." |
| 4 | Verify content is still visible | The content renders normally in read-only form behind or below the banner; the portal agent can still see the content |
| 5 | Open a second item | Banner appears in that modal too — banner applies to all items for this patient, not just one specific item |
| 6 | Open the same items for an Active patient (whose access window is open) | No banner appears — banner is lifecycle + access-window conditional |

---

### TC-C3-005: Modal error state shows retry without writing a partial audit log entry

| Field | Value |
|---|---|
| **Objective** | Verify that when content fails to load, an inline error with Retry renders and no audit log entry is written until a successful render |
| **Type** | negative |
| **Priority** | High |
| **Preconditions** | Active patient; network interceptor can simulate content load failure (500 from content API) |
| **Spec Refs** | C3 AC §"Given the content cannot load", NFR-05 audit integrity |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Intercept the content-fetch API to return a 500 error | Preparation complete |
| 2 | Activate a content item row | Modal opens; instead of content, an inline error component renders |
| 3 | Observe the error component | Error message is user-friendly (no stack trace); two actions: "Retry" and "Close" |
| 4 | Query audit log | No audit entry exists for this open attempt — entry is not written on failure |
| 5 | Click Retry | New request fires; if still failing, error state persists |
| 6 | Restore API to return success and click Retry | Content renders; success toast or silent success |
| 7 | Query audit log after successful retry | One audit entry now exists with correct fields; timestamp reflects the successful render time |

---

### TC-C3-006: Supervisor compliance review — opening multiple content items in sequence

| Field | Value |
|---|---|
| **Objective** | Validate the Supervisor compliance review flow (Journey 2 extension): opening multiple items in sequence, verifying each audit entry, without UI state degradation |
| **Type** | e2e_cross_story |
| **Priority** | High |
| **Preconditions** | Active patient milestone with 3+ Required items; user logged in as Supervisor; C1, C2, C3 deployed |
| **Spec Refs** | FR-06, NFR-05, SC-004, Product Spec §M.4 Journey J2 |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Open patient Profile as Supervisor; navigate to Program tab | Tab renders; milestone selected |
| 2 | Open Item 1 from the "Getting started" section | Modal opens with Item 1 content; audit log entry written |
| 3 | Close Item 1; open Item 2 | Modal closes cleanly; focus returns to Item 1 row; then Item 2 modal opens |
| 4 | Close Item 2; open Item 3 | Same clean open/close cycle |
| 5 | Query audit log | Three separate entries — one per item, with correct contentItemId and Supervisor role |
| 6 | Navigate to a different milestone and open an item there | Modal opens for the new milestone's item; no residual state from previous milestone's items |
| 7 | Verify the milestone detail is still correct after returning from multiple modal openings | Completion indicators, progress bar, and section layout are unchanged from before any modals were opened |

---

### TC-C3-007: Modal audit idempotency — duplicate client UUID does not create duplicate log entry

| Field | Value |
|---|---|
| **Objective** | Verify that the audit log write is idempotent: submitting the same client-supplied UUID twice results in only one log entry |
| **Type** | permission |
| **Priority** | Critical |
| **Preconditions** | Access to API-level testing or ability to replay the audit write request with the same client UUID |
| **Spec Refs** | NFR-05, C3 §3.4 "Idempotency via client-supplied UUID", C6 AC §"a record persists...idempotent via client UUID" |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Open a content item; capture the client UUID sent in the audit write request | UUID captured |
| 2 | Query audit log — confirm one entry with this UUID | One entry exists |
| 3 | Replay the audit write API request with the same client UUID | API returns 200 (or 204); does not return 201 Created for a duplicate |
| 4 | Query audit log again | Still exactly one entry for this UUID — no duplicate |
| 5 | Replay with a different UUID for the same item | A new, second entry is created (UUID is the idempotency key, not the item itself) |

---

### TC-C3-008: Post-exit review — content preview for Completed patient within access window

| Field | Value |
|---|---|
| **Objective** | Validate the Post-Exit Review flow (Journey 4): Completed patient still within access window has no banner; content previews open normally |
| **Type** | e2e_cross_story |
| **Priority** | Medium |
| **Preconditions** | A Completed patient whose access window is still open (recently completed); C1, C2, C3 deployed |
| **Spec Refs** | FR-08, FR-13, Product Spec §M.4 Journey J4 |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Open patient profile; click Program tab | As-of-exit banner is visible: "Journey as of {exit date}..." |
| 2 | Navigate the frozen milestone menu | All milestones show statuses as-of exit; no live updates |
| 3 | Activate a content item | Modal opens; **no** "patient no longer has access" banner — access window is still open |
| 4 | Close modal; verify audit log | Audit entry written normally |
| 5 | Simulate the access window closing (or use a patient with closed window) | Re-opening the same item now shows the "no longer has access" banner |

---

## C4: Milestone Notes

> **Base Priority**: Medium · **AC Source**: Product Spec §Child Spec 4 · **UX Ref**: §3.3, Figma `9396:136940`

---

### TC-C4-001: Educator adds and saves a milestone note successfully

| Field | Value |
|---|---|
| **Objective** | Verify the full add-note happy path: expand panel, type note, save, see note appended at top with success toast |
| **Type** | positive |
| **Priority** | High |
| **Preconditions** | Active patient with selected milestone; user logged in as Educator; Notes panel is in collapsed state |
| **Spec Refs** | FR-09, C4 AC §"Given Save is activated" |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Navigate to the Program tab; select any In Progress milestone | Milestone detail renders in centre column; Notes panel is visible at the bottom, collapsed |
| 2 | Click anywhere on the Notes panel header row | Panel expands; chevron rotates 180° over 150 ms ease-out; textarea is visible; existing notes (if any) appear above the textarea |
| 3 | Click into the textarea | Save button is disabled; Discard button is hidden |
| 4 | Type a note: "Patient reviewed Module 1 videos; prefers visual content. Schedule session for Q&A." | Save button becomes enabled; Discard button appears |
| 5 | Click Save | API request fires; Save button shows loading state |
| 6 | API returns success | New note appears at the top of the notes list with the author's name (from session) and current timestamp; textarea clears; Lumen toast "Note saved" appears |
| 7 | Close the toast or let it auto-dismiss; verify the note list | Previously saved note is now second; new note is at the top in newest-first order |

---

### TC-C4-002: Save button disabled until non-whitespace text is entered

| Field | Value |
|---|---|
| **Objective** | Verify that Save remains disabled for empty input or whitespace-only input, and becomes enabled on first non-whitespace character |
| **Type** | negative |
| **Priority** | Medium |
| **Preconditions** | Notes panel expanded; textarea is empty |
| **Spec Refs** | C4 AC §"Given the user has clicked into the input area with no text" |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Expand Notes panel; click into textarea | Save is disabled; Discard is hidden |
| 2 | Type only spaces (5 spaces) | Save remains disabled; whitespace-only input does not enable Save |
| 3 | Type a Tab character | Save remains disabled |
| 4 | Type one regular character after the spaces (e.g. "a") | Save becomes enabled; Discard appears |
| 5 | Delete the "a" leaving only spaces | Save returns to disabled |
| 6 | Clear all content from the textarea | Save is disabled; Discard disappears |

---

### TC-C4-003: Unsaved note guard blocks milestone change and patient navigation

| Field | Value |
|---|---|
| **Objective** | Verify the unsaved-note guard fires on milestone change, tab switch, and navigation to another patient when a draft exists |
| **Type** | edge_case |
| **Priority** | High |
| **Preconditions** | Notes panel expanded with non-whitespace draft text; multiple milestones available; another patient exists in the portal |
| **Spec Refs** | C4 AC §"Given the input contains non-whitespace draft text", UX Spec §3.3 Rules |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Expand Notes panel; type draft text | Draft text present; Save enabled |
| 2 | Click a different milestone in the left rail | `alertdialog` appears: "Unsaved note — Please save it or discard before leaving"; milestone selection does NOT change |
| 3 | Click "Discard" in the dialog | Draft text clears; selected milestone switches; Notes panel auto-collapses or stays open per state |
| 4 | Type another draft; attempt to click the "Overview" tab | Same alertdialog appears; tab switch is blocked |
| 5 | Click "Save" in the dialog | Note saves (success toast); then tab/selection switches |
| 6 | Type a third draft; attempt to navigate to a different patient via breadcrumb/search | Alertdialog blocks navigation; user must resolve the draft |
| 7 | Verify that if the draft is only whitespace, navigation is NOT blocked | Whitespace-only draft does not trigger the guard (consistent with Save disabled for whitespace) |

---

### TC-C4-004: Keyboard shortcuts — Cmd+Enter saves, Esc triggers discard confirmation

| Field | Value |
|---|---|
| **Objective** | Verify that Cmd/Ctrl+Enter saves and Esc opens discard confirmation when the Notes textarea has a draft |
| **Type** | positive |
| **Priority** | Medium |
| **Preconditions** | Notes panel expanded; cursor is in the textarea |
| **Spec Refs** | C4 AC §"Given Save is activated" (keyboard), UX Spec §3.3 Textarea behaviours |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Expand Notes panel; click into textarea; type note text | Save enabled |
| 2 | Press Enter (without Cmd/Ctrl) | A newline is inserted in the textarea — Enter is NOT a save shortcut |
| 3 | Press Cmd+Enter (macOS) or Ctrl+Enter (Windows/Linux) | Save fires; note appended to list; toast "Note saved"; textarea clears |
| 4 | Type a new note; press Esc | An alertdialog or inline confirmation appears asking to discard the draft |
| 5 | Confirm discard | Draft clears; textarea is empty; Save disabled |
| 6 | Type a new note; press Esc; cancel the discard | Draft is preserved; textarea retains the text |

---

### TC-C4-005: Danger-styled "Unsaved note" pill shows on collapsed header with draft text

| Field | Value |
|---|---|
| **Objective** | Verify that collapsing the Notes panel with an active draft shows a danger-styled "Unsaved note" pill on the header |
| **Type** | edge_case |
| **Priority** | Medium |
| **Preconditions** | Notes panel expanded; non-whitespace text in the textarea |
| **Spec Refs** | C4 AC §"Given the user has collapsed the panel with draft text", UX Spec §3.3 `unsaved-note-collapsed` state |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Expand Notes panel; type draft text | Panel open; text present |
| 2 | Click the Notes header to collapse the panel | Panel collapses; chevron rotates back |
| 3 | Observe the collapsed header | A pill labelled "Unsaved note" is visible on the header row; pill is styled with `Text/critical` / `Icon/critical` red colouring (#e60000) |
| 4 | Click the header to expand again | Panel expands; draft text is still present in the textarea |
| 5 | Save the draft | Note saved; textarea clears; "Unsaved note" pill disappears from the header |
| 6 | Re-collapse the empty panel | No "Unsaved note" pill — pill only appears with active draft |

---

### TC-C4-006: Notes API error preserves draft and shows inline retry

| Field | Value |
|---|---|
| **Objective** | Verify that a save failure preserves the draft text in the textarea and shows an inline error with Retry |
| **Type** | negative |
| **Priority** | High |
| **Preconditions** | Notes panel open; network interceptor simulates 500 error on notes create endpoint |
| **Spec Refs** | C4 AC §"Given Save is activated and the API errors" |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Intercept notes create API to return 500 | Preparation complete |
| 2 | Type a note; click Save | API request fires; loading state shows |
| 3 | API returns 500 | An inline error message appears within the Notes panel; "Note saved" toast does NOT appear |
| 4 | Verify the draft is preserved | The note text is still present in the textarea, unmodified |
| 5 | Verify the error includes a Retry option | A "Retry" action/button is visible near the error message |
| 6 | Restore API; click Retry | Save succeeds; note appears at top of list; toast "Note saved"; textarea clears; error message disappears |

---

### TC-C4-007: Educator hybrid prep — review prior milestone notes before starting a session

| Field | Value |
|---|---|
| **Objective** | Validate the cross-child Educator flow: reading prior milestone notes as part of coaching preparation before adding a new session note |
| **Type** | e2e_cross_story |
| **Priority** | High |
| **Preconditions** | Active Hybrid patient; prior milestone has 2+ saved notes from previous sessions; current In Progress milestone has no notes yet; C1, C2, C4 deployed |
| **Spec Refs** | FR-09, SC-003, Product Spec §M.4 Journey J3 |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Open patient profile as Educator; click Program tab | Tab renders; auto-selection to first In Progress milestone |
| 2 | Select the prior completed milestone (one step back in the menu) | Milestone detail renders for prior milestone |
| 3 | Expand the Milestone Notes panel | Notes panel opens; prior session notes visible in newest-first order |
| 4 | Read the two prior notes | Notes show author, timestamp, and full text — educator can review preparation from last session |
| 5 | Switch to the current In Progress milestone | Unsaved-note guard does NOT fire (panel is read-only, no draft text) |
| 6 | Expand Notes for the current milestone; type a new pre-session note | "Reviewing Module 3 — patient asked about medication timing in last call." |
| 7 | Save the note | Note appears at top; success toast shown |
| 8 | Reconfirm the prior milestone's notes are unchanged | Navigate back to prior milestone; its notes list is unaffected |

---

### TC-C4-008: Notes panel chevron animation and expand/collapse accessibility

| Field | Value |
|---|---|
| **Objective** | Verify Notes panel chevron animation, `aria-expanded` toggling, and reduced-motion compliance |
| **Type** | positive |
| **Priority** | Low |
| **Preconditions** | Notes panel visible; accessible name and ARIA roles set per UX Spec §6 |
| **Spec Refs** | NFR-01, NFR-04, UX Spec §3.3, §5 Motion, §6 Accessibility |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Observe the Notes panel header `aria-expanded` attribute when collapsed | `aria-expanded="false"` |
| 2 | Click header to expand | Chevron animates 180° over 150 ms ease-out; panel opens; `aria-expanded="true"` |
| 3 | Enable `prefers-reduced-motion: reduce` in browser/OS | No change to functionality |
| 4 | Collapse and re-expand Notes panel | Chevron snaps instantly — no animation; panel still opens/closes correctly |
| 5 | Verify the panel has `role="region"` and `aria-label` | Panel region has accessible label (e.g. "Milestone Notes") per UX Spec §6 |

---

## C5: Patient Header — Program Tracker Pills & Add Action Submenu

> **Base Priority**: High · **AC Source**: Product Spec §Child Spec 5 · **UX Ref**: §3.4, Figma `9393:75660`

---

### TC-C5-001: Program tracker pill row renders N+2 pills with correct status colours

| Field | Value |
|---|---|
| **Objective** | Verify the tracker pill row renders the correct number of pills (flag + N topics + trophy) with status colours matching the milestone-list data |
| **Type** | positive |
| **Priority** | Medium |
| **Preconditions** | Active patient with 5 topic milestones (N=5); milestone statuses span all four states: Locked, Available, In Progress, Completed |
| **Spec Refs** | FR-14, C5 AC §"Given the patient has N topic milestones", UX Spec §3.4, UX Spec §2 status colour tokens |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Open any patient profile page for the Active patient | Patient header is visible at the top of the profile |
| 2 | Observe the tracker pill row | 7 pills present: flag (Intro), 5 numbered (topics 1–5), trophy (Outro) |
| 3 | Verify pill colours for each status | Locked: `Fill/disabled` fill + `Text/disabled` label; Available: `Fill/Tags/In Progress` (`Calendula Gold`); In Progress: `Fill/Tags/Scheduled` (`Daybreak Blue`); Completed: `Fill/Tags/Completed` (`Polar Green`) |
| 4 | Verify the pill row is non-interactive | Cursor is default (not pointer); clicking a pill does not navigate or select anything |
| 5 | Verify that the pill colours match the milestone menu colours on the Program tab | Navigate to Program tab; milestone chip statuses match header pill statuses for the same milestones |
| 6 | Navigate to a different tab (e.g. Overview) | Tracker pill row remains visible — header is sticky across all tabs |

---

### TC-C5-002: Pill callout shows correct copy for topic and non-topic pills

| Field | Value |
|---|---|
| **Objective** | Verify hover/focus callout renders with correct copy: topic pills show "status / Topic N: title", non-topic pills show "status / title" |
| **Type** | positive |
| **Priority** | Medium |
| **Preconditions** | Active patient with at least one topic pill and the Program Intro (flag) and Outro (trophy) pills |
| **Spec Refs** | C5 AC §"Given any pill renders" (hover/focus callout), UX Spec §3.4 |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Hover over a numbered topic pill (e.g. pill "2") | Callout appears at z-index 500; text reads: "{status} / Topic 2: {milestone title}" |
| 2 | Hover over the flag (Program Intro) pill | Callout text reads: "{status} / {Program Intro title}" — no "Topic N:" prefix |
| 3 | Hover over the trophy (Outro) pill | Callout text reads: "{status} / {Outro title}" — no "Topic N:" prefix |
| 4 | Tab keyboard focus to a topic pill | Callout appears identically to hover; pill has `role="img"` with `aria-label` matching the callout text |
| 5 | Verify callout disappears on mouseout/blur | Callout closes when focus moves away |
| 6 | Open the callout for a Locked topic pill | Callout shows: "Locked / Topic {N}: {title}" — Locked status is also labelled |

---

### TC-C5-003: Referred patient submenu shows exactly the correct action set

| Field | Value |
|---|---|
| **Objective** | Verify that the kebab submenu for a Referred patient shows exactly two actions: "Send non-app consent link" and "Re-send SMS invite" — for any role |
| **Type** | positive |
| **Priority** | High |
| **Preconditions** | A Referred patient; logged in as CSR |
| **Spec Refs** | FR-10, C5 AC §"Given the patient is Referred", UX Spec §3.4 submenu table |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Open a Referred patient profile | Header kebab (⋮) is visible |
| 2 | Click the kebab | Lumen Menu opens anchored to the button; `aria-haspopup="menu"` and `aria-expanded="true"` on the button |
| 3 | Count and read the menu items | Exactly two items: "Send non-app consent link" and "Re-send SMS invite" — no other items |
| 4 | Press Escape | Menu closes; `aria-expanded="false"` |
| 5 | Log in as Supervisor; open the same patient and activate the kebab | Same two items appear — submenu for Referred patients is identical across all roles |
| 6 | Log in as Educator; confirm the same result | Same two items |

---

### TC-C5-004: Active patient — Supervisor sees "Disable chat" in danger styling

| Field | Value |
|---|---|
| **Objective** | Verify that a Supervisor opening the kebab for an Active patient sees both "Change program status" and "Disable chat for patient" (in danger styling), while CSR sees only the first item |
| **Type** | positive |
| **Priority** | Critical |
| **Preconditions** | An Active patient; two browser sessions — one as CSR, one as Supervisor |
| **Spec Refs** | FR-10, C5 AC §"Given the patient is Active and the user is a Supervisor", UX Spec §3.4, UX Spec §2 danger styling (`Text/critical` #e60000) |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Open Active patient profile as Supervisor; activate kebab | Menu opens |
| 2 | Observe the menu items | Two items present: "Change program status" (default styling) and "Disable chat for patient" |
| 3 | Inspect "Disable chat for patient" styling | Text and/or icon rendered in `Text/critical` colour (#e60000) — danger styling per UX Spec §2 |
| 4 | Open same patient as CSR; activate kebab | Menu opens |
| 5 | Observe CSR menu items | Only "Change program status" is present; "Disable chat for patient" is absent — not just hidden, not in DOM |
| 6 | Inspect the DOM for the CSR session | No `disabled` "Disable chat" button present — the item is server-side or client-side omitted entirely |
| 7 | Navigate using keyboard in the Supervisor menu | Both items are navigable with ↑/↓ arrows; Enter activates the focused item |

---

### TC-C5-005: Completed patient header hides the kebab menu

| Field | Value |
|---|---|
| **Objective** | Verify that Completed, Pending, Rejected, and Activation Failed patients do not show the kebab at all (per UX Spec resolution pending for Completed; currently hidden) |
| **Type** | negative |
| **Priority** | High |
| **Preconditions** | Test patients in each of: Completed, Pending, Rejected, Activation Failed states |
| **Spec Refs** | C5 AC §"Given the patient is Completed, Pending, Rejected, or Activation Failed", UX Spec §3.4 note "Kebab hidden until PM resolves §10" |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Open a Completed patient profile | Patient header renders; kebab (⋮) button is not present |
| 2 | Open a Pending patient profile | Kebab is absent |
| 3 | Open a Rejected patient profile | Kebab is absent |
| 4 | Open an Activation Failed patient profile | Kebab is absent |
| 5 | Inspect the DOM for each lifecycle state | No kebab button element exists in the DOM (not merely hidden/invisible) |
| 6 | Open an Active patient profile | Kebab IS present — confirms the absence above is lifecycle-gated, not a bug |

---

### TC-C5-006: Dropped Out patient kebab shows "Change program status"

| Field | Value |
|---|---|
| **Objective** | Verify Dropped Out patient shows the kebab and that it contains "Change program status" (per UX Spec §3.4 table) |
| **Type** | positive |
| **Priority** | High |
| **Preconditions** | A Dropped Out patient |
| **Spec Refs** | C5 AC, UX Spec §3.4 "Dropped Out → Change program status" |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Open a Dropped Out patient profile | Kebab (⋮) is present in the header |
| 2 | Activate the kebab | Menu opens with "Change program status" item |
| 3 | Verify no other items are present | Only "Change program status" — "Disable chat" and consent/SMS items are absent |
| 4 | Activate "Change program status" | Routes to the existing PSP Change Program Status flow (no new flow scope for C5) |

---

### TC-C5-007: Supervisor completes a status change via the Add action submenu

| Field | Value |
|---|---|
| **Objective** | Validate the end-to-end Add action flow: Supervisor opens kebab, selects "Change program status", completes the existing PSP flow, and returns to the portal with updated header state |
| **Type** | e2e_cross_story |
| **Priority** | High |
| **Preconditions** | Active patient; Supervisor logged in; existing Change Program Status PSP flow is functional |
| **Spec Refs** | FR-10, C5 AC, existing PSP flows |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Open Active patient profile as Supervisor; observe tracker pills | Pills show current milestone statuses |
| 2 | Activate the kebab; click "Change program status" | Routes to the existing PSP Change Program Status modal/flow |
| 3 | Complete the status change (e.g. change to Completed) | PSP flow completes; user is returned to the patient profile |
| 4 | Observe the patient header | Header reflects the new lifecycle status; tracker pills update to reflect frozen/exit state if applicable |
| 5 | Navigate to Program tab | As-of-exit banner is visible (C2 frozen state); milestones reflect new status |
| 6 | Observe kebab visibility | If status changed to Completed, kebab should now be hidden (TC-C5-005) |

---

### TC-C5-008: Kebab submenu keyboard navigation and close behaviours

| Field | Value |
|---|---|
| **Objective** | Verify full keyboard accessibility of the Add action submenu: open, navigate, select, and dismiss behaviours |
| **Type** | positive |
| **Priority** | Medium |
| **Preconditions** | Referred patient (2 submenu items); keyboard-only navigation |
| **Spec Refs** | NFR-01, UX Spec §6 Kebab + submenu ARIA table |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Tab keyboard focus to the kebab button | Focus ring visible on button; `aria-haspopup="menu"` declared |
| 2 | Press Enter or Space | Menu opens; focus moves to the first menu item; `aria-expanded="true"` on button |
| 3 | Press ↓ (down arrow) | Focus moves to the second menu item |
| 4 | Press ↑ (up arrow) | Focus returns to the first menu item |
| 5 | Press Escape | Menu closes; focus returns to the kebab button; `aria-expanded="false"` |
| 6 | Re-open menu; click outside the submenu | Menu closes; focus stays wherever the click landed |

---

## C6: Portal Data Access — Content + Engagement APIs & Audit Logging

> **Base Priority**: Critical · **AC Source**: Product Spec §Child Spec 6 · **UX Ref**: §0, §3.2, §8
> **Note**: These test cases target the API/integration layer. Execute via API test client (Postman, REST Assured, etc.) or automated integration tests.

---

### TC-C6-001: Milestone list endpoint returns correct schema for Active patient

| Field | Value |
|---|---|
| **Objective** | Verify that the milestone-list endpoint returns the correct per-milestone schema including all required fields for an Active patient |
| **Type** | positive |
| **Priority** | Critical |
| **Preconditions** | Active patient with milestones in all four statuses; valid service-team portal credentials with patient access |
| **Spec Refs** | FR-02, FR-03, C6 AC §"Given a user with patient access, When milestone-list is called" |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Authenticate as a portal user with access to the test patient | Auth token obtained |
| 2 | Call `GET /milestone-list?patientId={id}` (or equivalent endpoint) | HTTP 200 response |
| 3 | Validate top-level response fields | `programStarted: true` present |
| 4 | For each milestone in the response array, validate required fields | Each milestone has: `id` (string), `type` ("flag" \| "topic" \| "trophy"), `order` (integer), `title` (string), `status` ("Locked" \| "Available" \| "In progress" \| "Completed") |
| 5 | Validate availability date for non-Locked milestones | `availabilityDate` is present and a valid ISO date string for Available, In progress, and Completed milestones; absent or null for Locked milestones |
| 6 | Validate ordering | Milestones are ordered by `order` field ascending; flag first, trophy last |

---

### TC-C6-002: Item list endpoint includes all required fields including engagementDelayed flag

| Field | Value |
|---|---|
| **Objective** | Verify the item-list endpoint returns all fields required by C2 and C3, including the `engagementDelayed` boolean |
| **Type** | positive |
| **Priority** | Critical |
| **Preconditions** | A milestone with multiple items of different resource types; at least one item has delayed engagement data |
| **Spec Refs** | FR-04, FR-05, C6 AC §"Given a milestone is requested, When item-list is called" |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Call `GET /milestone/{milestoneId}/items?patientId={id}` | HTTP 200 response |
| 2 | Validate per-item required fields | Each item has: `id`, `resourceType` (one of six: Article/Video/Quiz/Flashcards/Questionnaire/To-do), `section` ("getting_started" \| "supporting"), `completionState` (string enum), `engagementDelayed` (boolean) |
| 3 | Validate completion timestamp | `completionTimestamp` present as ISO string for completed items; null/absent for not-started |
| 4 | Validate `engagementDelayed` flag | For items with stale data, `engagementDelayed: true`; for fresh data, `false` |
| 5 | Verify no zero values are returned for engagement when delayed | When `engagementDelayed: true`, engagement count fields are null/absent — not zero |
| 6 | Validate section distribution | Items in "getting_started" correspond to Required; items in "supporting" correspond to Optional |

---

### TC-C6-003: Hybrid topic response includes completionPath field

| Field | Value |
|---|---|
| **Objective** | Verify that the API includes `completionPath` on completed Hybrid topics with correct values |
| **Type** | positive |
| **Priority** | High |
| **Preconditions** | A Hybrid patient with at least one topic completed via "session" and one via "materials" |
| **Spec Refs** | FR-15, C6 AC §"Given a Hybrid topic is completed" |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Call the item-list endpoint for a Hybrid patient's completed topic milestone | HTTP 200 |
| 2 | Locate a topic item completed via session | `completionPath: "session"` present on the item object |
| 3 | Locate a topic item completed via materials | `completionPath: "materials"` present |
| 4 | Locate an in-progress or not-started topic | `completionPath` is null or absent — only appears on completed items |
| 5 | Locate a non-Hybrid patient's completed topic | `completionPath` is null or absent — field is Hybrid-specific |

---

### TC-C6-004: Pre-enrollment patient response carries programStarted: false with reason

| Field | Value |
|---|---|
| **Objective** | Verify that milestone-list returns `programStarted: false` for pre-Active lifecycle states, with appropriate reason fields |
| **Type** | edge_case |
| **Priority** | High |
| **Preconditions** | Test patients in each of: Pending, Rejected (with rejectedReason), Referred, Activation Failed (with activationFailureReason) |
| **Spec Refs** | FR-07, C6 AC §"Given lifecycle is pre-Active or non-enrolled" |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Call milestone-list for a Pending patient | `programStarted: false`; no milestones array (or empty); no rejectedReason or activationFailureReason |
| 2 | Call milestone-list for a Rejected patient | `programStarted: false`; `rejectedReason` field present and matches recorded reason |
| 3 | Call milestone-list for a Referred patient | `programStarted: false`; no reason fields |
| 4 | Call milestone-list for an Activation Failed patient | `programStarted: false`; `activationFailureReason` field present and non-empty |
| 5 | Confirm no milestone data leaks | Milestone array is absent or empty for all pre-Active states |

---

### TC-C6-005: As-of-exit snapshot served for Completed and Dropped Out patients

| Field | Value |
|---|---|
| **Objective** | Verify that API responses for Completed and Dropped Out patients reflect state as-of the exit timestamp and do not return live/post-exit data |
| **Type** | edge_case |
| **Priority** | High |
| **Preconditions** | A Completed patient with activity recorded after the exit date (to confirm the cutoff); known exit timestamp |
| **Spec Refs** | FR-08, C6 AC §"Given lifecycle is Completed or Dropped Out" |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Call milestone-list for the Completed patient | Response includes an `exitTimestamp` field; milestone statuses reflect state at exit |
| 2 | Identify a milestone that changed state after the exit date | Milestone status in the response reflects the pre-exit state, not the current state |
| 3 | Call item-list for a milestone | Item completion states are as-of exit; post-exit completions not included |
| 4 | Verify `exitTimestamp` in response | `exitTimestamp` matches the patient's recorded Completed/Dropped Out date |
| 5 | Repeat for a Dropped Out patient | Same as-of-exit behaviour; `exitTimestamp` reflects drop-out date |

---

### TC-C6-006: Unauthorized user receives 403 with no patient data in response body

| Field | Value |
|---|---|
| **Objective** | Verify RBAC enforcement: any user without explicit patient access receives 403 with zero patient data leaked in the response |
| **Type** | permission |
| **Priority** | Critical |
| **Preconditions** | Two user accounts: (a) authorised user with patient access; (b) unauthorised user without access to the test patient; valid auth tokens for both |
| **Spec Refs** | FR-10, NFR-06, C6 AC §"Given a user without patient access, When any endpoint is called" |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Call milestone-list with the **unauthorised** user's token | HTTP 403 Forbidden |
| 2 | Inspect the 403 response body | Body contains only an error code/message; no `patientId`, no milestone data, no PII |
| 3 | Call item-list with the unauthorised token | HTTP 403; no item data in body |
| 4 | Call the notes list endpoint with the unauthorised token | HTTP 403; no note content in body |
| 5 | Call the audit log endpoint with the unauthorised token | HTTP 403; no audit records in body |
| 6 | Repeat steps 1–5 with an **expired** token (not unauthorised) | HTTP 401 Unauthorized (distinct from 403); no data leaked |
| 7 | Call with the **authorised** user's token | HTTP 200; data returns correctly — confirms the 403 above is access-based, not a bug |

---

### TC-C6-007: Audit log entry persisted with all required fields and correct idempotency

| Field | Value |
|---|---|
| **Objective** | Verify the audit write API persists entries with all required fields and honours the client UUID for idempotency |
| **Type** | positive |
| **Priority** | Critical |
| **Preconditions** | Access to the audit write endpoint and audit query endpoint; a valid `clientUUID` that has not been used before |
| **Spec Refs** | NFR-05, C6 AC §"Given a successful content preview open, When the audit write fires" |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | POST an audit write with all required fields and a fresh UUID | HTTP 200/201; entry created |
| 2 | Query the audit log for the created entry | Entry exists with: `patientId`, `contentItemId`, `role`, `userId`, `timestamp` (ISO), `eventType="JOURNEY_CONTENT_PREVIEW_OPENED"`, `clientUUID` |
| 3 | POST the identical audit write again using the same UUID | HTTP 200 (idempotent success, not 201) |
| 4 | Query the audit log | Still only ONE entry for that UUID |
| 5 | POST with a different UUID for the same patient + item | A second, distinct entry is created (UUID is the idempotency key) |
| 6 | Verify timestamp accuracy | Stored timestamp is within 5 s of the time the POST was received |

---

### TC-C6-008: Notes append-only endpoint creates note without overwriting existing notes

| Field | Value |
|---|---|
| **Objective** | Verify the notes create endpoint is truly append-only: new notes are added without modifying or deleting existing notes; no PUT/PATCH/DELETE is available |
| **Type** | positive |
| **Priority** | Critical |
| **Preconditions** | A milestone with 2 existing notes; valid service-team portal user credentials |
| **Spec Refs** | FR-09, C6 §"Notes append-only with size cap", C4 §4.4 "Append-only — no PUT/PATCH/DELETE" |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | Call GET notes for the milestone | Response shows 2 existing notes with their IDs, content, and timestamps |
| 2 | POST a new note to the notes create endpoint | HTTP 201; new note created |
| 3 | Call GET notes again | Response shows 3 notes; original 2 notes are unchanged (same content, timestamps, IDs) |
| 4 | Attempt PUT on an existing note ID | HTTP 405 Method Not Allowed (or 404 if no PUT route exists) |
| 5 | Attempt PATCH on an existing note ID | HTTP 405 Method Not Allowed |
| 6 | Attempt DELETE on an existing note ID | HTTP 405 Method Not Allowed |
| 7 | Verify author field | New note's `author` field is populated from the session user — client-supplied author is rejected or ignored |

---

## Appendix: Priority Reference

| ID | Label | When to use |
|---|---|---|
| 4 | Critical | Security, RBAC, authentication, PII exposure, audit logging, data integrity, access control |
| 3 | High | Core user journey, essential portal feature, primary role workflow, lifecycle-gating |
| 2 | Medium | Standard UI feature, supporting content rendering, normal business flow |
| 1 | Low | Cosmetic behaviour, motion/animation, optional or nice-to-have interaction |

## Appendix: Test Type Reference

| Type | Meaning |
|---|---|
| `positive` | Happy path — user completes the intended goal without errors |
| `negative` | Error/invalid input path — system handles failure gracefully |
| `edge_case` | Boundary or unusual condition — lifecycle extremes, empty states, stale data, frozen journey |
| `permission` | RBAC/role-based access — verifies correct visibility per role |
| `e2e_cross_story` | Spans multiple child specs — preconditions from a prior child, effects into a later child |
