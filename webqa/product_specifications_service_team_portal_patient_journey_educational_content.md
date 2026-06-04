# Product Specifications: Service Team Portal — Patient Program Journey with Educational Content

## 0. Document Purpose

Engineering-ready breakdown of the Service Team Portal Patient Program Journey feature. Consumes PRD + UX spec (latest revisions, 14 May 2026) and produces one Master Spec (Epic) plus six Child Specs sized to become Jira stories after grooming.

| Metadata | Value |
|---|---|
| Owner | Arjita Gupta |
| Status | Draft v2 |
| Last Updated | 14 May 2026 |
| Source PRD | `PRD_service_team_portal_patient_journey_educational_content.md` |
| Source UX spec | `UX_specifications_service_team_portal_patient_journey_educational_content.md` |
| Figma file | `Csld1cTvWVFAptgJ128O3v` — frames `8617:90410`, `9339:92787`, `9396:136940`, `9393:75660` |
| Target release | Current release (alongside SMPP Program Completion & Drop-Out epic) |
| Phasing | All children deliver together |
| Team assignments | Left blank — to be assigned in eng PMO grooming |

```
EPIC — Service Team Portal: Patient Program Journey with Educational Content
├── Child 1 — Program tab shell & milestone menu
├── Child 2 — Milestone detail (Educational Content view)
├── Child 3 — Content preview modal
├── Child 4 — Milestone Notes
├── Child 5 — Patient header: Program tracker pills + Add action submenu
└── Child 6 — Portal data access: content + engagement APIs & audit logging
```

---

# MASTER SPEC: Service Team Portal — Patient Program Journey with Educational Content

## M.1 Summary

Adds a new **Program Journey** tab to the existing patient profile in the Service Team Portal. The tab renders the patient's full program journey — milestones, topics, individual educational content items — together with engagement signals and a read-only in-portal preview of the content the patient sees. Surfaces are lifecycle-aware across all seven v3.0 Patient Status states (Pending, Rejected, Referred, Activation Failed, Active, Completed, Dropped Out) and Hybrid-aware (each completed topic surfaces its `completionPath`: `materials` or `session`). Read-only across the tab with one exception: per-milestone **Milestone Notes** for CSR / Supervisor / Educator. Patient header gets a non-interactive Program tracker pill row and a role + lifecycle-gated Add action submenu. Portal-only — no patient-facing app changes.

## M.2 Business Value & Strategic Fit

Closes a known service-team visibility gap. CSRs answer content questions without leaving the portal; Supervisors gain content-level engagement for compliance; Educators prepare hybrid coaching calls from one screen. Prepares the platform for the Educator write capabilities scoped to the hybrid follow-on PRD.

## M.3 Success Metrics

Time-to-answer "where am I" calls < 15 s (establish baseline) · in-call "open the app" requests ↓ ≥ 50% · Educator current-milestone find-time < 30 s for ≥ 90% · Supervisor weekly adoption ≥ 70% within 60 days · p95 tab initial render < 2 s.

## M.4 Scope

**In scope.** Program tab shell + milestone menu (C1); Milestone detail with Required/Supporting grouping, completionPath, as-of-exit (C2); content preview modal (C3); Milestone Notes (C4); Program tracker pills + Add action submenu (C5); read-only consumer of content + engagement APIs + notes service + audit logging (C6).

**Out of scope.** Educator/CSR/Supervisor write actions on patient state (hybrid follow-on owns Educator marks); learning-path customization; cohort dashboard; row-level "View Journey" quick action; mobile app changes; HCP visibility; rendering Welcome Call / Education Session activities (their own state machines / surfaces).

## M.5 Target Users

CSRs (in-call support); Supervisors (engagement + compliance review); Educators (hybrid coaching prep); Compliance/Ops (secondary, downstream reporting consumer — no new endpoints).

## M.6 High-Level Architecture

```
Service Team Portal (Web)
  Patient profile header  ← Child 5 (tracker pills + Add action)
  Tabs: Overview · Program
    └─ Program tab        ← Child 1 (shell + menu)
       ├─ Milestone detail ← Child 2
       │   └─ open item    → Child 3 (content preview modal)
       └─ Milestone Notes  ← Child 4
                ↓ (all UI children call into)
  Portal data access      ← Child 6
   (content read · engagement read · notes CRUD · audit log write
    · RBAC enforcement · access-window status · as-of-exit snapshot)
```

## M.7 Dependencies

Existing Service Team Portal RBAC layer (only confirmed cross-team dep). **Assumption** (Child 6 gates Epic timing): existing mobile-app-facing content + engagement APIs serve a portal consumer with the response shapes Child 6 needs (incl. topic `completionPath`).

## M.8 Risks & Open Questions

Engagement signal accuracy (offline lossy → Child 2 FR-05 mitigates; SOP may be needed). Confirm content + engagement API support a service-team consumer AND expose `completionPath` (must answer before sprint commit). Closed-access-window preview behaviour (proposed: preview with banner per FR-13). Portal RBAC expressive enough for role differentiation (gate Child 5/6 grooming). Whether Welcome Call / Education Session activities should be surfaced in Journey view (currently OOS).

## M.9 Release Plan

| Phase | Scope | Target |
|---|---|---|
| Single release | All six children integrated and shipped together | Current release |

## M.10 Acceptance for Master Spec

Epic is done when: (a) all six children pass their DoD (Appendix B); (b) the four PRD journeys pass end-to-end on a test patient set covering all seven lifecycle states; (c) engagement-delayed flag verified working; (d) PRD amended to absorb UX-spec reconciliation items.

---

# CHILD SPEC 1: Program tab shell & milestone menu

## 1.1 Context

Adds the **Program** tab to the existing patient profile and the milestone menu in its left rail. Owns selection state for the active milestone and emits it to Children 2 and 4. Owns all lifecycle-aware empty / loading / error states for the tab.

## 1.2 Goal

After Child 1, opening the Program tab on any patient at any of the seven lifecycle states renders a correctly-shelled tab. The menu lists every milestone (flag, 1..N, trophy) with status-coloured chips; selection emits an event that other children consume.

## 1.3 Acceptance Criteria

**Summary:** Tab appears; menu lists milestones with status chips; non-Locked rows are interactive; initial selection rule (first In progress → first Available → first Completed → Program Intro); lifecycle-aware empty and error states.

```
Given a patient profile is open
When the user clicks Program tab
Then the three-column layout renders

Given an Active patient with mixed-status milestones
When the tab opens
Then default selection is first In progress, else first Available, else first Completed, else Program Intro

Given a Locked milestone row
When clicked
Then no selection; aria-live polite: "Locked milestone, cannot be selected"

Given lifecycle is Pending, Rejected, or Referred
When the tab opens
Then the menu region shows "Program has not started. Patient is {status}."

Given lifecycle is Activation Failed
When the tab opens
Then the menu region shows the recorded reason

Given the content / engagement API errors
When the tab opens
Then a tab-level error with Retry + View patient details renders; menu (if loaded) stays usable
```

## 1.4 Technical Considerations

Selection lives in tab-scoped state; emit on change. Lazy load item data per milestone (Child 2 fetches on expansion). Skeletons during initial load; honour NFR-02 (p95 ≤ 2 s milestone summary). Endpoints used (named): milestone-list, patient lifecycle/status.

## 1.5 Design References

UX Spec §1, §3.1, §8. PRD FRs: FR-01, FR-02, FR-03, FR-07, FR-10, FR-11, FR-14. Figma frame `9339:92787`.

## 1.6 Dependencies

C2 (consumes selection event), C4 (selection-change must wait on unsaved-note guard), C6 (milestone-list + lifecycle reads).

---

# CHILD SPEC 2: Milestone detail (Educational Content view)

## 2.1 Context

Renders the centre column for the selected milestone: header + progress bar, Required and Supporting sections, content item rows for all six resource types, three completion-indicator semantics, the Hybrid `completionPath` annotation on completed topics, and the as-of-exit treatment.

## 2.2 Goal

Render any milestone's detail accurately for any lifecycle state, including frozen as-of-exit rendering, Engagement-delayed labelling, and Hybrid completion path surfacing (PRD FR-15).

## 2.3 Acceptance Criteria

**Summary:** Header reflects state; X/N counts Required only; six resource types; three completion semantics; engagement-delayed badge replaces zeros; Hybrid topics surface `completionPath`; as-of-exit frozen with banner.

```
Given a milestone is selected
When the detail renders
Then header line "Milestone {state} | Educational Content", title, subtitle, and X/N progress bar appear (X/N = Required items only)

Given a milestone has Required and Supporting items
When the detail renders
Then "Getting started" (Required) and "Supporting activities" (Optional) sections render in order; Supporting hides if empty

Given an item is completed
When the row renders
Then the right side shows: mobile icon + date + green check (patient-in-app) or date + green check only (educator-in-session)

Given engagement data is missing or stale beyond SLO
When the row renders
Then a neutral "Engagement data may be delayed" badge appears; no zero values render

Given a Hybrid topic is completed
When the detail renders
Then the topic's completionPath (materials or session) is surfaced

Given lifecycle is Completed or Dropped Out
When the detail renders
Then state is frozen at exit timestamp; top banner "Journey as of {exit date}…"
```

## 2.4 Technical Considerations

`section: 'getting_started' | 'supporting'` per item. `completionPath` per completed topic. "In progress" row = latest opened, not-yet-completed Required item. As-of-exit prefers snapshot over live filtering (confirm at C6 grooming).

## 2.5 Design References

See PRD §6 (FR-02, FR-03, FR-04, FR-05, FR-08, FR-14, FR-15) and UX Spec §3.2. Figma `8617:90410`, `9396:136940`.

## 2.6 Dependencies

C1 (selection event), C3 (opened on row activation), C4 (coexists in centre column; must not consume Notes' reserved space), C6 (item list, engagement signals, completionPath, as-of-exit snapshot).

---

# CHILD SPEC 3: Content preview modal

## 3.1 Context

Read-only modal that renders any item the way the patient sees it in the mobile app, plus the closed-access-window banner for Completed patients (PRD FR-13). Every open writes to the service team audit log via C6.

## 3.2 Goal

Open any item read-only with focus-trap behaviour expected of Lumen modals, render all six resource types fairly, surface the access-window banner when applicable, and record audit log entries.

## 3.3 Acceptance Criteria

**Plain-language summary:** Modal opens on item activation, traps focus, closes on Esc/X, returns focus to triggering row. Renders Article/Video/Quiz/Flashcards/Questionnaire/To-do read-only. Shows closed-window banner where applicable. Writes audit log.

```
Given an item row is activated (click or Enter/Space)
When the modal opens
Then focus moves into the modal, focus is trapped, and the content renders for that item

Given the modal is open
When the user presses Escape or activates Close
Then the modal closes and focus returns to the originating row

Given any of the six resource types is opened
When the modal renders
Then content is shown in read-only form (Quiz also shows the patient's recorded answers and score where attempted) — no submit/edit affordances

Given the patient is Completed and the access window has closed
When any item's modal renders
Then a banner reads "The patient no longer has access to this content in the app."

Given the modal renders successfully
When the render completes
Then an audit log entry is written via C6 with patientId, contentItemId, role, userId, timestamp, eventType="JOURNEY_CONTENT_PREVIEW_OPENED"

Given the content cannot load
When the open is attempted
Then an inline error with Retry + Close renders; no audit entry until success
```

## 3.4 Technical Considerations

Lumen `Modal` size large (open question: side-panel alternative). Audit write is fire-and-forget (non-blocking, retried). Idempotency via client-supplied UUID per logical open. Reuse mobile renderer per type if possible.

## 3.5 Design References

UX Spec §3.2 sub-section ("Content Item Row"). PRD FRs: FR-06, FR-13, NFR-05, NFR-06.

## 3.6 Dependencies

C2 (trigger), C6 (content read + audit log writes + access-window status), Lumen `Modal`.

---

# CHILD SPEC 4: Milestone Notes

## 4.1 Context

Per-milestone collapsible notes panel. The only write surface inside the Journey tab. Append-only — no edit or delete in this release.

## 4.2 Goal

Deliver add/save/discard flow, max-height 50% viewport, unsaved-note guard on milestone change, auto-collapse rules, and danger-styled "Unsaved note" pill on collapsed header.

## 4.3 Acceptance Criteria

**Plain-language summary:** Header click toggles; chevron rotates 150 ms ease-out (instant under reduced-motion); Save enables on first non-whitespace char; Discard appears alongside; Cmd/Ctrl+Enter saves; Esc discards with confirm; unsaved-note dialog on milestone change or navigation.

```
Given the Notes panel is collapsed
When the user clicks any part of the header row
Then the panel expands; chevron rotates 180° over 150 ms ease-out (instant under prefers-reduced-motion)

Given the user has clicked into the input area with no text
When the input is focused
Then Save is disabled and Discard is hidden

Given the user enters at least one non-whitespace character
When the input changes
Then Save becomes enabled and Discard appears

Given Save is activated
When the API returns success
Then the new note appears at the top of the list, the input clears, and a Lumen toast "Note saved" displays

Given Save is activated and the API errors
When the response returns
Then an inline error with Retry appears; draft text is preserved

Given the input contains non-whitespace draft text
When the user changes selected milestone, switches tab, or navigates to another patient
Then an alertdialog "Unsaved note — Please save it or discard before leaving" appears

Given the user has collapsed the panel with draft text still in the input
When the header renders collapsed
Then a danger-styled "Unsaved note" pill appears on the header
```

## 4.4 Technical Considerations

Notes scoped to `{patientId, milestoneId}`. Append-only — no PUT/PATCH/DELETE. Author from session, never client-supplied. Auto-collapse on milestone change must wait on the unsaved-note guard. Target sub-1 s p95 save round-trip.

## 4.5 Design References

UX Spec §3.3. PRD: FR-09 to be amended (Notes as write action). Figma frame `9396:136940`.

## 4.6 Dependencies

C1 (selection event + guard registration), C6 (notes list + create endpoints), Lumen `Toast`, `Dialog`, `Textarea`.

---

# CHILD SPEC 5: Patient header — Program tracker pills + Add action submenu

## 5.1 Context

Extends the existing patient header with a non-interactive Program tracker pill row and an Add action submenu (kebab) whose contents are gated by lifecycle status and role.

## 5.2 Goal

Deliver a sticky header that surfaces program state at a glance and exposes the correct action set per role × lifecycle.

## 5.3 Acceptance Criteria

**Plain-language summary:** Pill row colours by status; non-interactive; hover/focus callout; topic vs non-topic callout copy; kebab opens submenu with role + lifecycle gating; "Disable chat for patient" is Supervisor-only in danger styling; Completed/Pending/Rejected/Activation Failed hide kebab.

```
Given the patient has N topic milestones plus Program Intro and Outro
When the header renders
Then the tracker pill row has N+2 pills (flag, 1..N, trophy) coloured by each milestone's status

Given any pill renders
When the user hovers or keyboard-focuses it
Then a callout appears: topic pills "{status} / Topic {n}: {title}"; non-topic pills "{status} / {title}"

Given the user activates the kebab
When the submenu opens
Then its items reflect the patient's lifecycle and the user's role

Given the patient is Referred
When any service-team role opens the submenu
Then items are exactly: "Send non-app consent link", "Re-send SMS invite"

Given the patient is Active and the user is a Supervisor
When the submenu opens
Then items are: "Change program status", "Disable chat for patient" (in danger styling)

Given the patient is Completed, Pending, Rejected, or Activation Failed
When the header renders
Then the kebab is hidden
```

## 5.4 Technical Considerations

Pill colours derived from the same milestone-list source as C1. Submenu visibility is a single tested function `f(role, lifecycleStatus) → ItemSet`. Action targets route to existing PSP flows; this child only surfaces items.

## 5.5 Design References

UX Spec §3.4. PRD FRs: FR-14 + header submenu set surfaced in UX reconciliation. Figma frame `9393:75660`.

## 5.6 Dependencies

C1 (shared milestone-list source), C6 (lifecycle + RBAC introspection), existing Change Program Status / chat-disable / consent-link flows.

---

# CHILD SPEC 6: Portal data access — content + engagement APIs & audit logging

## 6.1 Context

Backend integration: read-only service-team consumer of content + engagement data; read/write notes service; audit log writer; RBAC enforcement.

## 6.2 Goal

Confirm at grooming whether existing mobile-app-facing APIs satisfy these needs or new endpoints are required, then deliver the responses Children 1–5 need.

## 6.3 Acceptance Criteria

**Summary:** Endpoints serve UI children's response shapes (incl. `engagementDelayed`, three completion states, `completionPath`, lifecycle-aware shapes, as-of-exit snapshots). Append-only notes. Audit on preview opens. RBAC server-side.

```
Given a user with patient access
When milestone-list is called
Then per milestone: id, type (flag/topic/trophy), order, title, status, availability date for non-Locked

Given a milestone is requested
When item-list is called
Then each item carries: id, resourceType (one of six), section (getting_started/supporting), completion state, timestamp where applicable, engagement signals, engagementDelayed flag

Given a Hybrid topic is completed
When the response is built
Then the topic carries completionPath: "materials" or "session"

Given lifecycle is pre-Active (Pending / Rejected / Referred) or non-enrolled (Activation Failed)
When milestone-list is called
Then responses carry programStarted=false plus rejectedReason / activationFailureReason where applicable

Given lifecycle is Completed or Dropped Out
When endpoints are called
Then responses reflect as-of the exit timestamp

Given a successful content preview open
When the audit write fires
Then a record persists with patientId, contentItemId, role, userId, timestamp, eventType (idempotent via client UUID)

Given a user without patient access
When any endpoint is called
Then 403 returns; no patient data leaked
```

## 6.4 Technical Considerations

PRIMARY OPEN QUESTION: do existing APIs serve a service-team consumer with these shapes? Resolve before sprint commit. Notes append-only with size cap. RBAC server-side. As-of-exit via snapshot on lifecycle transition. Perf aligned with NFR-02.

## 6.5 Design References

See PRD §6 (FR-02, FR-04, FR-05, FR-07, FR-08, FR-13, FR-15, NFR-02, NFR-05, NFR-06) and UX Spec §0 + §3.2 + §8.

## 6.6 Dependencies

All five UI children consume C6. External: existing Content Service, Patient Engagement Service, Portal RBAC, audit log infrastructure.

---

## Appendix A — Cross-Spec Acceptance Mapping

| PRD FR / NFR | Owning child(ren) |
|---|---|
| FR-01 Program tab | C1 |
| FR-02 Three-level hierarchy | C1 (milestones), C2 (items) |
| FR-03 Status taxonomy | C1, C2 |
| FR-04 Engagement signals | C2 (display), C6 (data) |
| FR-05 Delayed-data labelling | C2, C6 |
| FR-06 Content preview | C3, C6 |
| FR-07 Lifecycle-aware rendering (7 states inc. Rejected) | C1 (empty states), C2, C6 |
| FR-08 As-of-exit | C2, C6 |
| FR-09 Read-only — to be amended for Notes | C4 (write), others read-only |
| FR-10 RBAC | C5, C6 |
| FR-11 Performance + lazy load | C1, C2, C6 |
| FR-12 No patient-facing side effects | implicit across all UI children |
| FR-13 Closed-window banner | C3, C6 |
| FR-14 Status / Date / Reason at top | C1, C5 |
| FR-15 completionPath on completed topics | C2 (display), C6 (data) |
| NFR-01 Accessibility | all UI children |
| NFR-02 Performance | C1, C2, C6 |
| NFR-05 Audit | C3, C6 |
| NFR-06 No new PHI surface | all |

| PRD journey | Children |
|---|---|
| J1 — CSR in-call | C1, C2, C3, C6 |
| J2 — Supervisor compliance | C1, C2, C6 |
| J3 — Educator coaching prep | C1, C2, C3, C4, C6 |
| J4 — Post-exit review | C1, C2, C3, C6 |

## Appendix B — Definition of Done (per child)

- [ ] All Gherkin ACs pass on a representative test set covering every lifecycle status (Pending, Rejected, Referred, Activation Failed, Active mid-program, Active near program-end, Completed within window, Completed with closed window, Dropped Out).
- [ ] Component tests cover every state from the UX spec for components in this child.
- [ ] Integration tests cover the cross-child contracts in §1.6.
- [ ] Keyboard + screen reader checks pass per UX Spec §6.
- [ ] Performance budgets validated at p95 against a 24-week-activity patient.
- [ ] No regression in existing patient profile / patient list.
- [ ] No PHI leakage beyond what the existing profile exposes (NFR-06).
- [ ] Audit log entries exist where the child should emit them.
- [ ] PRD references current revision (FR-15, 7-state lifecycle).
- [ ] §10 open questions for this child resolved or accepted as "ship with default."
- [ ] QA sign-off recorded.
