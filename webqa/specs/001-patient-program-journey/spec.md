# Feature Specification: Service Team Portal — Patient Program Journey with Educational Content

**Feature Branch**: `001-patient-program-journey`

**Created**: 2026-05-27

**Status**: Ready for QA

**Source PRD**: `../../product_specifications_service_team_portal_patient_journey_educational_content.md`
**Source UX Spec**: `../../UX_specifications_service_team_portal_patient_journey_educational_content.md`
**Figma File**: `Csld1cTvWVFAptgJ128O3v` — frames `8617:90410`, `9339:92787`, `9396:136940`, `9393:75660`

---

## User Scenarios & Testing

### User Story C1 — Program Tab Shell & Milestone Menu (Priority: P1)

A service team member (CSR, Supervisor, or Educator) opens the patient profile and navigates to the **Program** tab to see the patient's full program journey at a glance. The milestone menu in the left rail shows all milestones colour-coded by status, with correct selection behaviour and lifecycle-aware empty states.

**Why this priority**: The tab shell and menu are the entry point for all other children. Nothing else in this epic functions without them. Blocks the entire epic if not delivered first.

**Independent Test**: Can be tested by navigating to any patient profile, clicking the Program tab, and verifying the milestone menu renders with correct chips, status colours, and initial selection.

**Acceptance Scenarios**:

1. **Given** an Active patient with In Progress milestones, **When** the user clicks the Program tab, **Then** the three-column layout renders and the first In Progress milestone is selected by default.
2. **Given** an Active patient with no In Progress milestones, **When** the tab opens, **Then** the first Available milestone is selected; if none Available, then first Completed; if none Completed, then Program Intro.
3. **Given** a Locked milestone row, **When** clicked, **Then** no selection change occurs and `aria-live` announces "Locked milestone, cannot be selected".
4. **Given** lifecycle is Pending, Rejected, or Referred, **When** the tab opens, **Then** menu region shows "Program has not started. Patient is {status}."
5. **Given** lifecycle is Activation Failed, **When** the tab opens, **Then** menu shows the recorded activation failure reason.
6. **Given** the content/engagement API errors on load, **When** the tab renders, **Then** a tab-level error with Retry + View patient details appears; any already-loaded menu rows remain usable.

---

### User Story C2 — Milestone Detail: Educational Content View (Priority: P1)

After selecting a milestone from the menu, the service team member sees the full milestone detail in the centre column: progress bar (Required items only), Required and Supporting content sections, per-item completion indicators (three semantics), Hybrid completionPath annotation, and an as-of-exit frozen view for post-program patients.

**Why this priority**: This is the primary read surface for CSR in-call support (Journey 1) and Educator coaching prep (Journey 3). No other child delivers standalone value without this.

**Independent Test**: Select any milestone for an Active patient and verify Required/Supporting sections, completion indicators, and progress count are accurate.

**Acceptance Scenarios**:

1. **Given** a milestone is selected, **When** the detail renders, **Then** header shows `Milestone {state} | Educational Content`, title, subtitle, and X/N progress bar where X/N counts Required items only.
2. **Given** a milestone with both Required and Supporting items, **When** the detail renders, **Then** "Getting started" and "Supporting activities" sections appear in order; "Supporting activities" hides entirely if empty.
3. **Given** an item completed by patient in the mobile app, **When** the row renders, **Then** right side shows mobile icon + date + green check.
4. **Given** an item completed in an educator session (Hybrid), **When** the row renders, **Then** right side shows date + green check without mobile icon.
5. **Given** engagement data is missing or stale beyond SLO, **When** the row renders, **Then** "Engagement data may be delayed" badge replaces zeros; no zero values are shown.
6. **Given** a Hybrid topic is completed, **When** the detail renders, **Then** the topic's `completionPath` (`materials` or `session`) is surfaced as an annotation.
7. **Given** lifecycle is Completed or Dropped Out, **When** the detail renders, **Then** all state is frozen at exit timestamp and a top banner reads "Journey as of {exit date}…"

---

### User Story C3 — Content Preview Modal (Priority: P2)

Any service team member can open a read-only preview of any content item exactly as the patient sees it in the mobile app, without leaving the portal. Every successful preview open writes an audit log entry. Completed patients with a closed access window see an informational banner.

**Why this priority**: Closes the key service-team visibility gap (PRD business value). Depends on C2 for the trigger.

**Independent Test**: Click any content item row and verify the modal opens, traps focus, renders content read-only, closes on Esc, and restores focus to the originating row.

**Acceptance Scenarios**:

1. **Given** an item row is activated (click or Enter/Space), **When** the modal opens, **Then** focus moves into the modal, focus is trapped inside, and content renders for that item.
2. **Given** the modal is open, **When** the user presses Escape or activates Close, **Then** the modal closes and focus returns to the row that opened it.
3. **Given** any of the six resource types (Article, Video, Quiz, Flashcards, Questionnaire, To-do) is opened, **When** the modal renders, **Then** content is shown in read-only form with no submit or edit affordances; Quiz also shows the patient's recorded answers and score where attempted.
4. **Given** the patient is Completed and the access window has closed, **When** any item's modal renders, **Then** a banner reads "The patient no longer has access to this content in the app."
5. **Given** the modal renders successfully, **When** the render completes, **Then** an audit log entry is written with `patientId`, `contentItemId`, `role`, `userId`, `timestamp`, `eventType="JOURNEY_CONTENT_PREVIEW_OPENED"`.
6. **Given** the content cannot load, **When** the open is attempted, **Then** an inline error with Retry + Close renders; no audit entry is written until a successful render.

---

### User Story C4 — Milestone Notes (Priority: P2)

Educators, CSRs, and Supervisors can add per-milestone notes in a collapsible panel beneath the milestone detail. Notes are append-only and scoped to `{patientId, milestoneId}`. An unsaved-note guard prevents accidental loss when switching milestones or navigating away.

**Why this priority**: The only write surface in the entire tab. Depends on C1 (selection) and C2 (layout co-existence).

**Independent Test**: Expand the Notes panel, type text, save, and verify the note appears at the top of the list with a success toast.

**Acceptance Scenarios**:

1. **Given** the Notes panel is collapsed, **When** the user clicks any part of the header row, **Then** the panel expands and the chevron rotates 180° over 150 ms ease-out (instant under `prefers-reduced-motion`).
2. **Given** the input is focused with no text, **When** the state is observed, **Then** Save is disabled and Discard is hidden.
3. **Given** the user enters at least one non-whitespace character, **When** the input changes, **Then** Save becomes enabled and Discard appears.
4. **Given** Save is activated and API returns success, **When** the response arrives, **Then** the new note appears at the top of the list, the input clears, and a Lumen toast "Note saved" displays.
5. **Given** Save is activated and the API errors, **When** the response returns, **Then** an inline error with Retry appears; draft text is preserved in the input.
6. **Given** the input contains non-whitespace draft text and the user attempts to change the selected milestone, **When** the action is triggered, **Then** an alertdialog "Unsaved note — Please save it or discard before leaving" appears.
7. **Given** the user collapses the panel with draft text in the input, **When** the header renders collapsed, **Then** a danger-styled "Unsaved note" pill is visible on the header.

---

### User Story C5 — Patient Header: Program Tracker Pills & Add Action Submenu (Priority: P3)

The patient profile header is extended with a non-interactive row of program tracker pills (one per milestone, colour-coded by status) and a role + lifecycle-gated Add action kebab submenu. The header is sticky and visible across all portal tabs.

**Why this priority**: Enhances at-a-glance program visibility; not blocking. Depends on C1's milestone-list data source and the existing PSP action flows.

**Independent Test**: View any patient header, verify pills match milestone statuses, and open the kebab for an Active patient to verify the correct submenu items per role.

**Acceptance Scenarios**:

1. **Given** a patient with N topic milestones plus Program Intro and Outro, **When** the header renders, **Then** N+2 pills appear (flag, 1..N, trophy) coloured by each milestone's status using the Lumen status tokens.
2. **Given** any pill is hovered or keyboard-focused, **When** a callout appears, **Then** topic pills show `{status} / Topic {n}: {title}`; non-topic pills show `{status} / {title}`.
3. **Given** the patient is Referred and any role activates the kebab, **When** the submenu opens, **Then** items are exactly: "Send non-app consent link" and "Re-send SMS invite".
4. **Given** the patient is Active and the user role is Supervisor, **When** the submenu opens, **Then** items include "Change program status" and "Disable chat for patient" (rendered in danger styling).
5. **Given** the patient is Active and the user role is CSR, **When** the submenu opens, **Then** only "Change program status" appears; "Disable chat for patient" is not visible.
6. **Given** the patient is Completed, Pending, Rejected, or Activation Failed, **When** the header renders, **Then** the kebab is not present.

---

### User Story C6 — Portal Data Access: Content + Engagement APIs & Audit Logging (Priority: P1)

The backend integration layer exposes (or adapts) existing APIs for the service-team portal consumer: milestone list, content item list with engagement signals, notes CRUD (append-only), audit log writes, RBAC enforcement, access-window status, and as-of-exit snapshots.

**Why this priority**: All five UI children are consumers of C6. RBAC and audit logging carry compliance requirements. This is the highest-risk delivery item (open question: do existing APIs serve a portal consumer?).

**Independent Test**: Call the milestone-list endpoint for an Active patient and verify the response schema; call with an unauthorised user and verify 403 with no data leakage.

**Acceptance Scenarios**:

1. **Given** an authorised user calls `milestone-list`, **When** the response is built, **Then** each milestone carries: `id`, `type` (flag/topic/trophy), `order`, `title`, `status`, and `availabilityDate` for non-Locked milestones.
2. **Given** `item-list` is called for a milestone, **When** the response is built, **Then** each item carries: `id`, `resourceType` (one of six), `section` (getting_started/supporting), completion state, timestamp (where applicable), engagement signals, and `engagementDelayed` flag.
3. **Given** a Hybrid topic is completed, **When** the item response is built, **Then** the topic carries `completionPath: "materials"` or `"session"`.
4. **Given** lifecycle is pre-Active (Pending/Rejected/Referred) or Activation Failed, **When** `milestone-list` is called, **Then** response carries `programStarted: false` plus `rejectedReason` or `activationFailureReason` where applicable.
5. **Given** lifecycle is Completed or Dropped Out, **When** any endpoint is called, **Then** responses reflect state as-of the exit timestamp.
6. **Given** a successful content preview open fires an audit write, **When** the request arrives, **Then** a record persists with all required fields and is idempotent via client-supplied UUID.
7. **Given** a user without patient access calls any endpoint, **When** the request is evaluated, **Then** a 403 is returned with no patient data in the response body.

---

## Requirements

### Functional Requirements

- **FR-01**: Portal MUST render a Program tab on every patient profile across all seven lifecycle states.
- **FR-02**: Program tab MUST show a three-level content hierarchy: milestones → topics → content items.
- **FR-03**: Milestone status MUST use the four-state taxonomy: Locked, Available, In progress, Completed.
- **FR-04**: Each content item row MUST show engagement signals (completion date, completion type) sourced from the Patient Engagement Service.
- **FR-05**: Content item rows MUST show a "Engagement data may be delayed" badge when engagement data is stale beyond SLO; zero values MUST NOT be rendered.
- **FR-06**: Any content item MUST be openable in a read-only in-portal content preview modal.
- **FR-07**: All rendering MUST be lifecycle-aware across seven states: Pending, Rejected, Referred, Activation Failed, Active, Completed, Dropped Out.
- **FR-08**: Completed and Dropped Out patients MUST have the journey frozen at exit timestamp with a visible banner.
- **FR-09**: Milestone Notes MUST be addable per milestone; notes are append-only (no edit or delete in this release).
- **FR-10**: Add action submenu items MUST be gated by patient lifecycle status AND user role (CSR / Supervisor / Educator).
- **FR-11**: Program tab MUST meet p95 initial render ≤ 2 s against a 24-week-activity patient. Milestone item data MUST be lazily loaded.
- **FR-12**: No action in the Program tab MUST trigger a patient-facing side effect (portal-only changes only).
- **FR-13**: Content preview modal MUST show a "patient no longer has app access" banner for Completed patients with a closed access window.
- **FR-14**: Patient header tracker pills MUST be non-interactive with hover/focus callout showing milestone status and title.
- **FR-15**: Completed Hybrid topics MUST surface their `completionPath` (`materials` or `session`) as an annotation.

### Non-Functional Requirements

- **NFR-01**: All interactive surfaces MUST meet WCAG 2.1 AA for keyboard navigation and screen reader compatibility (see UX Spec §6).
- **NFR-02**: p95 milestone-list API response ≤ 500 ms; p95 tab initial render ≤ 2 s (measured against 24-week patient).
- **NFR-03**: Design system: Lumen. Typography: Poppins (headings) + Inter (body). Primary breakpoint: 1440 px.
- **NFR-04**: Motion: Notes chevron 150 ms ease-out; instant under `prefers-reduced-motion`.
- **NFR-05**: Every content preview open MUST write an idempotent audit log entry via the Portal audit log infrastructure.
- **NFR-06**: No new PHI surface beyond what the existing patient profile already exposes.

### Key Entities

- **Patient**: has lifecycle status (one of 7), associated program, milestone list.
- **Milestone**: has type (flag/topic/trophy), order, title, status (Locked/Available/In progress/Completed), availability date.
- **Content Item**: belongs to milestone + section (getting_started/supporting), has resourceType (Article/Video/Quiz/Flashcards/Questionnaire/To-do), completion state (not started/completed-app/completed-session), engagement signals.
- **MilestoneNote**: scoped to `{patientId, milestoneId}`, append-only, carries author (from session), timestamp, text.
- **AuditLogEntry**: `patientId`, `contentItemId`, `role`, `userId`, `timestamp`, `eventType`, `clientUUID` (idempotency key).
- **UserRole**: CSR · Supervisor · Educator (determines Add action submenu visibility).

---

## Success Criteria

- **SC-001**: CSR can answer "where is this patient in their program?" in < 15 s (establish baseline in UAT).
- **SC-002**: In-call "open the app" requests reduced by ≥ 50% after launch (30-day post-launch measure).
- **SC-003**: Educator finds the current milestone for a patient in < 30 s for ≥ 90% of test attempts.
- **SC-004**: Supervisor weekly adoption ≥ 70% within 60 days of launch.
- **SC-005**: p95 tab initial render < 2 s against a 24-week-activity patient (automated performance test).
- **SC-006**: Zero PHI leakage events confirmed in post-launch security audit.
- **SC-007**: All four PRD user journeys (J1–J4) pass end-to-end on a test patient set covering all 7 lifecycle states.

---

## Assumptions

- Existing mobile-app-facing Content Service and Patient Engagement Service APIs can serve a portal consumer with the response shapes C6 requires — including `completionPath` on completed Hybrid topics. **This assumption gates sprint commit for C6.**
- Portal RBAC layer is expressive enough to differentiate CSR / Supervisor / Educator for Add action submenu gating.
- Welcome Call and Education Session activities are out of scope for this feature; they have separate state machines.
- All seven patient lifecycle states (including Rejected — added in v3.0) are supported by the existing portal patient profile.
- Right-column "Activity panel" is a placeholder in this release ("Activity panel coming soon").
- Mobile app changes are out of scope.
