# UX Specifications: Service Team Portal — Patient Program Journey with Educational Content

## 0. Document Purpose

Bridge between the PRD and production Figma. Inputs: PRD, four Figma frames, *Solution Brief — DxPSP v3.0 Hybrid Journey*. **Design system:** Lumen. **Primary breakpoint:** 1440 px. Tokens below are actual Lumen names pulled from the Figma file.

| Metadata | Value |
|---|---|
| Owner | Arjita Gupta |
| Status | Draft v2 |
| Last Updated | 14 May 2026 |
| Figma file | `Csld1cTvWVFAptgJ128O3v` (Service Team Portal — Global) |
| Figma frames | `8617:90410` · `9339:92787` · `9396:136940` · `9393:75660` |

**PRD reconciliation.** Design exceeds PRD on six items; UX spec proceeds on the design and the PRD should absorb: Milestone Notes write action (amends FR-09); Locked/Available/In progress/Completed taxonomy (amends FR-03); Required/Supporting groupings (amends FR-02); six resource types incl. Questionnaire and To-do; three completion-indicator semantics (amends FR-04); header submenu set.

---

## 1. Information Architecture

Three-column tab content inside the existing patient profile — left rail (Milestone menu), centre (Milestone detail + Milestone Notes), right (Activity panel — placeholder "Activity panel coming soon"). Patient header sticks above; Messaging dock at the bottom of the portal shell. See Figma `8617:90410`.

Navigation within the tab is selection-only — clicking a milestone re-renders the centre column; no URL change. Switching patients is a full-page navigation that resets selection.

Z-index: base 0 · sticky header 100 · hover callouts 500 · submenu 1000 · inline dialogs 2000 · toasts 5000.

---

## 2. Design System Context

**Status colour mapping** (Lumen tokens, from Figma):

| Status | Fill | Accent / text |
|---|---|---|
| Locked | `Fill/disabled` | `Text/disabled` · `Gray/06` |
| Available | `Fill/Tags/In Progress` | `Calendula Gold/05` |
| In progress | `Fill/Tags/Scheduled` | `Daybreak Blue/05`–`/06` |
| Completed | `Fill/Tags/Completed` (or `Polar Green/01`) | `Polar Green/03` · `Text/Success` |

Other tokens: selected row → `Border/Session panel/active` (#252525); danger (Disable chat, Discard, Unsaved-note pill) → `Text/critical` / `Icon/critical` (#e60000); surface bg → `Surface/background`; brand → `BrightInsight/Primary/Blue`; link → `Text/Link/Default`. Resource tiles use `Color/Accent/accent-1..4` (Article=accent-1, Flashcards=accent-2, Video=accent-3, Questionnaire=accent-4; Quiz + To-do TBD).

**Typography** (Poppins labels/headings, Inter paragraph): milestone title `Heading/Small/Medium` · section labels `Heading/X Small` · row titles `Label/Large/Medium` · meta `Label/Medium/Regular` · timestamps `Paragraph/Small/Regular` · badges `Label/X Small/Medium`.

**Spacing.** 4 px grid · cards `Padding/Components/Cards/horizontal` (16) · section gap `Padding/General/Gap/XL` (16) · inter-row `Padding/General/Gap/L` (8). **Radii.** Cards/Containers 14 · Tags 20 · Buttons 24 · Pop ups 24 · Form fields 8. **Shadows.** Cards `Elevation 2` · submenu `Elevation 3` · modals `Elevation 4`.

---

## 3. Component Specifications

### 3.1 Milestone Menu (left rail) — Figma `9339:92787`

Stack of milestone rows. Row = 32×32 status chip + title (`Label/Large/Medium`) + availability date (`Paragraph/Small/Regular`). Chip types: `flag` (Program Intro), numbered `1..N` (topics), `trophy` (Outro).

**Status × interaction.** Rows share the same anatomy; only the chip colour (per §2 status mapping) and selection state differ.
- **Inactive:** chip per status colour; Locked rows hide the Available date and use `not-allowed` cursor.
- **Hover** (Available / In progress / Complete only): row gains hover surface, caret appears right-aligned, `pointer` cursor.
- **Active (selected):** chip ring thickens; row gets 2 px `Border/Session panel/active`; caret hidden.
- **Locked click:** no-op; announce "Locked milestone, cannot be selected" via `aria-live` polite. Optional shake (suppressed under reduced-motion).

Click selects, emits a selection event consumed by §3.2 and §3.3. Rows scroll independently; patient header sticky.

### 3.2 Milestone Detail (centre) — Figma `8617:90410`

**Anatomy:** breadcrumb-line `Milestone {state} | Educational Content` → milestone title (`Heading/Small/Medium`) → subtitle "Follow your patient's journey through their assigned education resources." → progress bar `X of N complete` (Required items only) → **Getting started** section (Required badge) → **Supporting activities** section (Optional badge) → Milestone Notes (§3.4).

**Header states.** Available → `Milestone available`, 0/N. In progress → `Milestone in progress`, X/N. Completed → `Milestone complete`, N/N.

**Section rules.** Getting started always renders; if empty, show empty-state row ("No required activities configured for this milestone"). Supporting activities hides entirely if empty.

**Hybrid `completionPath` (PRD FR-15).** Once a topic is in **completed**, surface its recorded path (`materials` or `session`) as a small annotation on the topic header or item meta line. Visual treatment open (§10).

**As-of-exit (Completed / Dropped Out).** Top banner: "Journey as of {exit date}. This patient is no longer active in the program." All states frozen at exit timestamp.

#### Content Item Row (sub-component) — Figma `9396:136940`

40×40 type tile (per resource type colour) + title + resource-type label + right-aligned completion indicator.

**Six resource types:** Article, Video, Quiz, Flashcards, Questionnaire, To-do (see §2 for tile colours).

**Completion semantics** (three visual states):

| State | Right-side indicator |
|---|---|
| Not started | (none) |
| Completed by patient in app | `📱 {DD Mon} ✓` (mobile icon + date + green check) |
| Completed in educator session (Hybrid) | `{DD Mon} ✓` (date + green check, no mobile icon) |
| Currently in progress | row gains `Polar Green/01` background; no check yet (derived: latest opened, not-yet-completed Required item) |

**Engagement delayed (PRD FR-05).** Replace or co-locate indicator with neutral Lumen `Badge` "Engagement data may be delayed". Hover indicator → tooltip with full timestamp.

**Long titles.** Wrap 2 lines, truncate, full title in tooltip. Click / Enter / Space opens content preview modal (component spec deferred to follow-on UX item).

### 3.3 Milestone Notes (collapsible) — Figma `9396:136940`

Header row (chevron + label) expanding to scrollable notes list + textarea + Save/Discard buttons.

**Behavioural states:** collapsed · expanded-empty · expanded-with-notes · input focused/empty (Save disabled) · typing (Save enabled, Discard appears) · saving · saved-toast · save-error · unsaved-note-collapsed (`Text/critical` "Unsaved note" pill on header) · unsaved-note-dialog.

**Rules.**
- Max-height 50% of viewport; notes list scrolls; input pinned at bottom.
- Click header (anywhere) toggles. Chevron rotates 180° in 150 ms ease-out; instant under `prefers-reduced-motion`.
- Textarea: `Enter` inserts newline; `Cmd/Ctrl+Enter` saves; `Escape` triggers Discard confirmation if dirty, else collapses.
- Auto-collapse on milestone change only if no dirty draft; if dirty, raise unsaved-note dialog before letting §3.1 change selection.
- Append-only; no edit/delete this release. Newest-first order (open question §10).
- Save success: append to top, clear input, Lumen `Toast` "Note saved".

### 3.4 Patient Header — Program Tracker Pills + Add Action — Figma `9393:75660`

**Tracker pills (read-only).** Row of N+2 pills (flag, 1..N, trophy). Pill fill uses the §2 status mapping. Non-interactive. Hover/focus → callout (z 500). Copy: topic pills `{status} / Topic {n}: {title}`; non-topic `{status} / {title}`.

**Add action submenu (kebab `⋮`).** Lumen `Menu` anchored bottom-right; click/Enter opens; Esc / outside-click / selection closes.

| Lifecycle status | Items (gated by role) |
|---|---|
| Referred | Send non-app consent link · Re-send SMS invite |
| Active — CSR | Change program status |
| Active — Supervisor | Change program status · **Disable chat for patient** (danger styling) |
| Completed | Kebab hidden until PM resolves §10 |
| Dropped Out | Change program status |
| Pending / Rejected / Activation Failed | Kebab hidden |

Action targets live in existing PSP flows; this component only surfaces items.

---

## 4. User Flows (Mermaid; mirror the four PRD journeys)

### 4.1 CSR in-call content question (Journey 1)
```mermaid
flowchart TD
A[Patient calls]-->B[Open profile]-->C[Program tab]
C-->D{Lifecycle?}
D-->|Pending/Rejected/Referred|E[Empty: Program has not started]
D-->|Active or post-exit|F[Menu renders, current selected]
F-->G[Click target milestone]-->H[Detail: Getting started + Supporting]
H-->I[Click item]-->J[Read-only preview]-->K[Resolve call]
```

### 4.2 Supervisor compliance review (Journey 2)
```mermaid
flowchart TD
A[Identify candidate]-->B[Open profile]-->C[Program tab]
C-->D[Scan menu for stalled rows]-->E[Open suspect milestone]
E-->F[Review item statuses + engagement]
F-->G{Engagement-delayed?}
G-->|Yes|H[Note lag; do not infer non-completion]
G-->|No|I[Confirm low engagement]
H-->J[Record in operational system]
I-->J
```

### 4.3 Educator hybrid coaching prep (Journey 3)
```mermaid
flowchart TD
A[Open profile]-->B[Program tab]-->C[Scan menu]
C-->D[Open next required milestone]-->E[Review Required + completionPath]
E-->F[Preview upcoming content]-->G[Expand Notes for prior session notes]-->H[Prep complete]
```

### 4.4 Post-exit review (Journey 4)
```mermaid
flowchart TD
A[Open post-exit profile]-->B{Status?}
B-->|Completed/Dropped Out|C[As-of-exit banner + frozen journey]
B-->|Activation Failed|D[Empty with reason]
B-->|Rejected|E[Empty: referral rejected]
C-->F{Open item?}
F-->|Yes|G{Completed + window closed?}
G-->|Yes|H[Preview with: patient no longer has app access]
G-->|No|I[Preview opens]
```

FigJam diagrams can be added later via the Figma connector (requires plan selection in the widget).

---

## 5. Motion

| Interaction | Duration | Curve | Reduced motion |
|---|---|---|---|
| Notes chevron + panel expand | 150 ms | ease-out | Instant |
| Menu row hover surface | 100 ms | ease-out | Instant |
| Submenu / tooltip fade | Lumen defaults | ease-out | Opacity-only ≤100 ms |
| Locked-row shake | Lumen feedback | spring | Suppressed |
| Modal / toast | Lumen defaults | — | Honour Lumen defaults |

---

## 6. Accessibility (internal-tool baseline)

| Surface | Roles / ARIA / keyboard |
|---|---|
| Tracker pill | `role="img"`, `aria-label="{status}: {title}"`; Tab in, `←/→` between, Esc clears |
| Kebab + submenu | `aria-haspopup="menu"`, `aria-expanded`; menu items `↑/↓`, `Enter`/`Space`, `Esc` |
| Milestone menu | `role="listbox"` + `option`/`aria-selected`; Locked → `aria-disabled="true"`, focusable, activation no-op + `aria-live` polite |
| Item row | `role="button"`; accessible name = title + resource type + completion status |
| Notes header | `aria-expanded`, `aria-controls`; panel `role="region"` + `aria-label` |
| Notes textarea | `Enter` = newline; `Cmd/Ctrl+Enter` = save; `Escape` = discard with confirm |
| Unsaved-note dialog | `role="alertdialog"`, focus on primary action |
| Content preview modal | Focus trap, `aria-modal`, `Esc` closes, focus returns to triggering row |
| Engagement-delayed | Embed phrase in row's accessible name |

Focus ring: Lumen default; verify visibility against `Fill/Tags/In Progress` and `Fill/disabled` backgrounds.

---

## 7. Responsive

≥ 1440: full three-column (designed). 1280–1439: same, right Activity panel compresses. 1024–1279: hide Activity panel; menu + detail share width. < 1024 / mobile: out of scope.

---

## 8. Edge Cases & Empty States

| Scenario | Behaviour |
|---|---|
| Pending / Rejected / Referred | Menu empty state with current status text |
| Activation Failed | Empty state with recorded reason |
| Completed / Dropped Out | Frozen as-of-exit + banner |
| Completed + access window closed | Preview opens with "no longer has app access" banner |
| Engagement delayed | Neutral badge; no zero values rendered |
| Empty Supporting activities | Section hidden |
| Empty Getting started | Empty-state message in section |
| Loading initial | 6 skeleton bars (menu) + 1 block + 3 short bars (detail) |
| Loading topic expand | Inline spinner in expanding section |
| API error | Tab-level error with Retry + View patient details |
| Notes save error | Inline error in panel with Retry; draft preserved |
| Long titles | Wrap 2 lines + truncate + tooltip (German stress-test frame confirmed) |
| Many notes | Scroll inside panel max-height; newest first |

---

## 9. Figma File Structure

Pages: Cover · Tokens · Patient header · Milestone menu · Milestone detail · Content item rows · Milestone notes · Lifecycle empties · Flows.

**Variants required:** `Milestone chip` (type × status × size); `Milestone menu row` (status × interaction); `Content item row` (resource type × completion state); `Status badge` (Required / Optional / Engagement delayed / Unsaved note); `Notes panel` (8 states from §3.3); `Add action menu` (lifecycle × role); `Tracker pill callout` (topic / non-topic); `Unsaved-note dialog`. Naming `Component / Variant / Sub-variant`; auto-layout everywhere; flows page frames `Flow {n}.{step} — {summary}`.

---

## 10. Open UX Questions

| Question | Owner |
|---|---|
| Notes order — newest at top or chronological? (default newest-first) | PM + Design |
| Completed-status submenu — design says TBD; ship kebab hidden until resolved | PM |
| Pending / Rejected / Activation Failed — kebab hidden or disabled-with-tooltip? | PM + Design |
| Quiz and To-do tile colours not in current accent scale | Design |
| Content preview as modal vs. side panel | Design |
| `completionPath` visual treatment (annotation vs. badge) on completed topics | Design |
| Notes character cap + author display (initials vs. full name) | PM + Design |

---

## 11. Handoff Checklist

- [ ] Every PRD FR / NFR with UI implication covered above.
- [ ] Every component in §3 has its full state catalogue against Lumen tokens.
- [ ] Motion entries carry duration + curve + reduced-motion behaviour.
- [ ] §6 ARIA + keyboard reviewed by accessibility.
- [ ] Figma file built per §9.
- [ ] §10 open questions resolved or accepted as "ship with default."
- [ ] PRD updated to absorb §0 reconciliation items.
