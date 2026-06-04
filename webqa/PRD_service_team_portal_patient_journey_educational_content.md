# PRD: Service Team Portal — Patient Program Journey with Educational Content

## 1. Overview

When a patient on the Digital + Hybrid Patient Support Program calls the support line today, the service team has no in-portal view of where the patient sits in their program. CSRs can see lifecycle status and a basic profile but cannot answer the most common in-call questions — *"what topic am I on?"*, *"how do I find that quiz I started?"*, *"what's next?"* — without leaving the portal or asking the patient to navigate the mobile app. Supervisors reviewing engagement for compliance have no content-level visibility. Educators preparing for hybrid coaching calls reconstruct each patient's progress from multiple systems before every session.

This feature adds a **Patient Program Journey** view to the Service Team Portal, scoped to one patient at a time and surfaced as a dedicated tab inside the existing patient profile. The view renders the patient's full journey — milestones, topics, and every individual educational content item (articles, videos, flashcard sets, quizzes) — and lets the service team open and read each item in the portal, with the same rendering the patient sees in the mobile app. Each item carries engagement signals (time spent, quiz score, last opened) so Supervisors can read a patient's behaviour without leaving the portal. The view is **read-only** in this release; role differences across CSR, Supervisor, and Educator are configured in the portal's existing RBAC layer. The tab renders an appropriate experience for every state in the unified Patient Status v3.0 model — Pending, Rejected, Referred, Activation Failed, Active, Completed, and Dropped Out — including a frozen "as-of-exit" view for patients who have left the program.

| Metadata | Value |
|---|---|
| Owner | Arjita Gupta |
| Status | Draft |
| Last Updated | 14 May 2026 |
| Related Documents | *Digital + Hybrid PSP: Patient Status, Program Outreach and Access Window, Program Completion & Patient Drop-Out* (current release PRD); *Solution Brief — DxPSP v3.0 Hybrid Journey* (5 May 2026) |
| Target Release | Current release (ships alongside the SMPP Program Completion & Drop-Out epic) |

---

## 2. Goals & Success Metrics

**Goals**

- **G1:** A service team member can determine, within seconds, where any patient is in their program — current milestone, current topic, current item.
- **G2:** A service team member can read or view the same educational content the patient sees, without leaving the portal.
- **G3:** Supervisors can read content-level engagement signals per patient as input to compliance review and outreach prioritization.
- **G4:** Educators can brief themselves on a hybrid patient's journey from a single screen before a coaching call.
- **G5:** The Journey view stays continuously consistent with the v3.0 unified Patient Status model — including the new *Rejected* state and Hybrid completion paths defined in the Solution Brief.

**Success Metrics**

| Metric | Target |
|---|---|
| Median time-to-answer for "where am I in the program?" calls | < 15 seconds (establish pre-launch baseline) |
| % of inbound calls where CSR asks the patient to navigate the app to find content | Reduce by ≥ 50% vs. pre-launch baseline |
| % of Educators who can locate a hybrid patient's current milestone in under 30 seconds | ≥ 90% in post-launch survey |
| % of Supervisors who open the Journey tab at least weekly | ≥ 70% within 60 days of launch |
| Journey tab initial render time (p95) for an active patient | < 2 seconds |

---

## 3. In Scope / Out of Scope

**✅ In Scope**

*Service Team Portal*
- A new **Program Journey** tab inside the existing patient profile, available wherever the patient profile is available.
- Milestone-level summary, with each milestone's status and last-advance timestamp.
- Topic-level breakdown under each milestone, with status and last-interaction timestamp; surfaces the topic's `completionPath` (`materials` or `session`) for Hybrid patients per the Solution Brief.
- Item-level breakdown — articles, videos, flashcard sets, quizzes — with status per item (not started / in progress / completed / skipped).
- **In-portal content preview** — opening any content item shows the same content the patient sees: article body, video player, flashcard set, quiz questions (with the patient's answers and score where attempted).
- **Engagement signals** per content item: time spent (where instrumented), quiz score (for quizzes), last-opened timestamp.
- Lifecycle-aware rendering for every Patient Status v3.0 state — including empty states for Pending, Rejected, Referred, and Activation Failed, and a frozen as-of-exit view for Completed and Dropped Out.
- Role-based capability rendering driven by the portal's existing RBAC.

*Backend*
- Read-only portal access to the same content and engagement data sources that serve the mobile app, scoped to the requesting user's portal permissions.

**🚫 Out of Scope** *(with reason)*

- **Educator write actions** (marking milestone materials complete on behalf of a hybrid patient) — deferred to the hybrid follow-on document to preserve the digital-first / hybrid follow-on sequencing.
- **CSR / Supervisor write actions** (resend content, reset milestone, assign supplementary content) — deferred so the visibility surface can be validated in isolation before write paths are added.
- **Rendering Welcome Call and Education Session activities** (introduced in the Solution Brief) — deferred. The Journey view focuses on educational content; Welcome Call and Education Session activities live in their own state machines and surfaces.
- **Cohort-level Journey dashboard for Supervisors** — deferred; single-patient view ships first.
- **Patient-list row-level "View Journey" quick action** — deferred; entry is the patient profile tab only, to keep portal navigation predictable.
- **Mobile app changes** — none. This is a portal-only feature.
- **HCP / prescriber access to journey data** — deferred, consistent with the existing PSP PRD's deferral of HCP-facing surfaces.

---

## 4. Target Users

**CSRs.** Frontline service team members who take inbound patient calls. The dominant use case is in-call: a patient asks where they are or how to find a piece of content, and the CSR resolves it without leaving the portal or asking the patient to read their screen.

**Supervisors.** Oversight role with full patient list access, already established as the consumer of the Dropout Reason and Status Date columns. For this view, Supervisors are the primary audience for engagement signals — they open the Journey tab to spot stalled topics and low-engagement items, inform outreach, and contextualize compliance reports.

**Educators (hybrid program).** Educators support hybrid patients through periodic 1:1 calls. They use the Journey tab to prepare — reviewing milestone state, previewing the next topic's content, and noting supplementary materials worth raising during the call. The Educator's write capability remains in the hybrid follow-on PRD.

**Secondary: Compliance and Operations.** Downstream consumers of the same engagement signals via existing reporting infrastructure. This feature does not change reporting endpoints — it visualises existing data.

---

## 5. User Journeys

### Journey 1 — CSR answers a content question on a call

*As a CSR, I want to see exactly where a patient is in their program and preview the content they're asking about, so that I can resolve the call without asking the patient to navigate the app.*

1. Patient calls support with a question about a specific topic or quiz.
2. CSR opens the patient profile in the portal and selects the **Program Journey** tab.
3. The tab loads with the patient's current milestone and topic visually emphasized.
4. CSR drills into the relevant topic and opens the specific content item.
5. The content preview renders the same content the patient sees.
6. CSR reads or watches alongside the patient and resolves the question.

*Edge cases:* Patient is in Pending, Rejected, or Referred state — tab shows an empty state explaining the program has not started. Engagement data has not synced — affected items are labelled "Engagement data may be delayed" (FR-05).

### Journey 2 — Supervisor reviews engagement before compliance reporting

*As a Supervisor, I want to read content-level engagement signals for a patient, so that I can decide whether to escalate, prioritize for outreach, or note the patient in a compliance report.*

1. Supervisor identifies a candidate patient from the patient list using the Status Date column.
2. Supervisor opens the profile and selects the **Program Journey** tab.
3. The tab renders milestones, topic completion timestamps and `completionPath`, time spent per item, and quiz scores.
4. Supervisor identifies stalled topics or items with no engagement.
5. Supervisor records observations in the appropriate operational system.

*Edge cases:* Items the patient has never opened show "Not started" rather than a zero value, so a Supervisor does not misread missing interaction as low engagement.

### Journey 3 — Educator prepares for a hybrid coaching call

*As an Educator, I want to brief myself on a hybrid patient's journey from a single screen, so that I can run an informed coaching call.*

1. Before the call, the Educator opens the patient's profile and selects the **Program Journey** tab.
2. Educator reviews completion across milestones — including which topics have already resolved via the *session* path versus the *materials* path — identifies the upcoming required topic, and previews the underlying content items.
3. Educator notes any supplementary materials worth surfacing during the call.

*Note:* Educator's ability to mark milestone materials complete on the patient's behalf is *not* in this release.

### Journey 4 — Reviewing a post-exit patient

*As a CSR or Supervisor, I want to view the journey of a patient who has Completed, Dropped Out, Activation Failed, or whose referral was Rejected, so that I can answer a post-exit question or audit what was completed before exit.*

1. Service team member opens the profile of a Completed, Dropped Out, Activation Failed, or Rejected patient.
2. The Journey tab renders the patient's journey *frozen at the exit timestamp* (Completed / Dropped Out) or renders the appropriate empty-state for non-enrolled patients (Activation Failed / Rejected / Pending / Referred).
3. Content preview remains available subject to the program access window rules (see FR-13).

---

## 6. Requirements

### Functional Requirements

| ID | Requirement | Priority | Rationale |
|---|---|---|---|
| FR-01 | The Service Team Portal shall expose a **Program Journey** tab inside the existing patient profile, available to every role with patient profile access. | Must | A single canonical entry point keeps portal navigation predictable. |
| FR-02 | The Journey tab shall render the patient's program journey as a three-level hierarchy: milestones → topics → individual content items. | Must | The team needs progress at every level of granularity for support, compliance, and coaching prep. |
| FR-03 | Each milestone, topic, and content item shall display a status: **not started**, **in progress**, **completed**, or **skipped** (where applicable). | Must | Statuses must be unambiguous and match the mobile app exactly. |
| FR-04 | Each content item shall display the engagement signals available for it: time spent, quiz score (for quizzes), and last-opened timestamp. | Must | Primary input for Supervisor compliance review and CSR support context. |
| FR-05 | Where engagement data is missing or stale (e.g., the patient's mobile app has not yet synced), affected items shall be labelled **"Engagement data may be delayed"** instead of rendering a zero value. | Must | Prevents the service team from misreading missing data as low engagement. |
| FR-06 | The Journey view shall support an in-portal **read-only content preview** for every content type: article body, video (playable inline), flashcard set (browsable), quiz (questions plus the patient's answers and score where attempted). | Must | The team must see what the patient sees, in the same form. |
| FR-07 | The Journey tab shall render correctly for every state in the v3.0 Patient Status model: Pending, Rejected, Referred, Activation Failed, Active, Completed, Dropped Out. For Pending, Rejected, and Referred, the tab shall display an empty state explaining the program has not started. | Must | The tab must be safe to open for any patient regardless of lifecycle state and must stay aligned with the unified v3.0 status model from the Solution Brief. |
| FR-08 | For Completed and Dropped Out patients, the Journey shall render **as-of-exit** — frozen at the lifecycle transition timestamp. | Must | The service team needs to audit what was completed before exit. |
| FR-09 | The Journey view shall be **read-only** in this release. No control shall write back to patient state, content state, lifecycle, task, or notification state. | Must | Establishes the scope boundary. Write actions for all roles are deferred. |
| FR-10 | Role-based capability differences across CSR, Supervisor, and Educator shall be expressed in the existing Service Team Portal RBAC layer, not hard-coded into the view. | Must | Future capability additions must be possible without re-architecting the tab. |
| FR-11 | The milestone summary at the top of the tab shall load within the portal's standard patient-profile-tab performance budget. Topic and item-level data may be lazy-loaded on expansion. | Must | The tab must stay responsive on long journeys. |
| FR-12 | The Journey view shall not trigger any patient-facing notifications, lifecycle transitions, task changes, or access-window changes. | Must | Eliminates risk of interference with the lifecycle, dropout, and access-window logic owned by the existing PSP PRD. |
| FR-13 | When a Completed patient's Program Access Window has closed (per the existing PSP PRD), the Journey tab shall continue to render to the service team, but content preview surfaces shall display a banner indicating the patient no longer has app access. | Should | Service team still needs post-window visibility; surfacing access state prevents the team from telling a patient "open it in your app." |
| FR-14 | The top of the Journey tab shall display the patient's current Patient Status, Status Date, and Status Reason (where applicable), mirroring the values shown in the patient list. | Must | Single source of truth on screen. |
| FR-15 | For Hybrid patients, each topic shall surface its recorded `completionPath` (`materials` or `session`) once the topic is in the **completed** state. | Must | Reflects the unified Hybrid completion model in the Solution Brief. Without it, Educators and Supervisors cannot tell *how* a topic resolved. |

### Non-Functional Requirements

| Requirement | Priority | Detail |
|---|---|---|
| NFR-01 — Accessibility | Must | The Journey tab and all content preview surfaces shall meet WCAG 2.1 AA, consistent with the patient-facing accessibility baseline established in the existing PSP PRD. |
| NFR-02 — Performance | Must | Initial render (milestone summary) p95 ≤ 2 seconds for an Active patient with up to 24 weeks of activity. Expanding a topic to load items p95 ≤ 1 second. |
| NFR-03 — Browser support | Must | Match the existing Service Team Portal's supported-browser matrix. |
| NFR-04 — Data freshness | Should | Engagement signals shall reflect mobile app activity within the existing engagement pipeline's SLO. Beyond SLO, FR-05 labelling applies. |
| NFR-05 — Audit | Must | Every content preview opened in the portal shall be captured in the existing service team audit log, including patient ID, content item ID, role, user ID, and timestamp. |
| NFR-06 — Privacy | Must | The Journey view shall expose no information the requesting user is not already entitled to see for that patient. No new PHI surface. |
| NFR-07 — Regulatory | Must | The Journey view shall not introduce features that constitute clinical decision support or alter the digital health product's regulatory classification. |

---

## 7. UX / Design

This PRD defines *what* must be built. Visual and interaction details are defined in the UX Specifications document that consumes this PRD.

The UX Spec must cover: information architecture for the Program Journey tab and its placement within the existing patient profile; visual states for milestones, topics, and items across all status values plus the "Engagement data may be delayed" treatment; empty states for Pending, Rejected, Referred, and Activation Failed patients, and the as-of-exit treatment for Completed and Dropped Out; content preview specifications for each content type, including the patient's recorded answers for quizzes; the `completionPath` indicator for Hybrid topics (FR-15); loading and lazy-loading patterns; keyboard navigation and screen reader behaviour; the FR-13 banner treatment for closed access windows; and any visual differences across roles.

---

## 8. Dependencies

- **Service Team Portal RBAC.** Role-based capability differences across CSR, Supervisor, and Educator must be expressed in the existing portal RBAC layer rather than in view logic. This is the only confirmed cross-team dependency for this release.

**Assumption (open for engineering validation; see Section 9):** content rendering and engagement data are expected to reuse the same APIs that serve the patient mobile app today. If those APIs do not support a service-team consumer, or do not expose engagement signals plus the topic `completionPath` from the Solution Brief's Hybrid completion model, an additional Content / Engagement service dependency will need to be added before scope is locked.

---

## 9. Risks & Open Questions

| Risk / Question | Owner | Status |
|---|---|---|
| Engagement signal accuracy — time-spent and last-opened depend on mobile app instrumentation that can be lossy, especially offline. Risk that the service team draws incorrect conclusions about engagement. FR-05 mitigates by labelling delayed data; an SOP for the service team may also be needed. | PM + Engineering | Open |
| **Open question:** Do existing mobile-app-facing content and engagement APIs support a portal-side service-team consumer, AND do they expose topic `completionPath`? If not, scope must include API extension work. | PM + Engineering | Open — must be answered before scope is locked |
| **Open question:** For a Completed patient whose access window has closed, should the in-portal content preview remain available (FR-13 currently proposes yes, with a banner), or should preview be restricted to status + structure only? | PM + Compliance | Open |
| **Open question:** Is the existing portal RBAC expressive enough to distinguish Educator, CSR, and Supervisor capabilities even though no Educator write actions ship in this release? | PM + Engineering | Open |
| **Open question:** Should the Journey tab also surface Welcome Call and Education Session activities (introduced in the Solution Brief), or are those scoped exclusively to their own surfaces? Current PRD treats them as out of scope. | PM + Design | Open |

---

## 10. Glossary

- **Patient Program Journey** — The end-to-end ordered sequence of milestones, topics, and educational content items a patient progresses through across the Patient Support Program.
- **Milestone** — A grouping of one or more topics that together represent a meaningful progress checkpoint in the program.
- **Topic** — A unit of educational content composed of one or more individual content items; in the Hybrid model, a topic can complete via either an Education Session or its Education Materials.
- **Content item** — An individual piece of educational material: an article, a video, a flashcard set, or a quiz.
- **completionPath** — A recorded value on a completed topic indicating *how* it completed: `materials` or `session`. Defined in the Solution Brief's Hybrid completion model.
- **Engagement signal** — A measurable indicator of patient interaction with a content item: time spent, quiz score, last-opened timestamp.
- **Service Team Portal** — The internal web application used by CSRs, Supervisors, and Educators to manage patient records.
- **Patient Status (v3.0 unified model)** — The seven lifecycle states a patient can occupy in the unified digital + hybrid model: Pending, Rejected, Referred, Activation Failed, Active, Completed, Dropped Out.
- **Program Access Window** — The configurable period during which an enrolled patient retains access to the mobile app and program content. Surfaced read-only in this view.
- **As-of-exit** — The frozen journey state for a patient who has left the program (Completed or Dropped Out), captured at the timestamp of their lifecycle transition.
- **RBAC** — Role-based access control; the mechanism by which the Service Team Portal grants per-role capabilities.
