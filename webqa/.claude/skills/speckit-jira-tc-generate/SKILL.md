---
name: "speckit-jira-tc-generate"
description: "Generate functional test cases from every Jira user story under a given epic. Fetches full story content including descriptions, tables, screenshots, Figma design links, and HTML attachments. Test cases strictly derive from story content — no invented or assumed behaviour. Outputs test-cases-draft.md and test-cases.json, then prompts for TestRail upload via /speckit-qa-testrail."
argument-hint: "<JIRA_EPIC_ID> [--story <KEY>] [--dry-run] [--upload]"
compatibility: "Requires Atlassian MCP authenticated (mcp__claude_ai_Atlassian__*). TESTRAIL_* vars in .env required if using --upload. JIRA_URL, JIRA_EMAIL, JIRA_TOKEN used as fallback for direct REST calls."
metadata:
  author: "speckit-qa"
  source: "skills/speckit-jira-tc-generate"
user-invocable: true
disable-model-invocation: false
---

## User Input

```text
$ARGUMENTS
```

Parse user input **before** proceeding:

- **`<JIRA_EPIC_ID>`** (required): The Jira epic key, e.g. `SMPP-11889`. If not provided, abort and ask: "Please provide the Jira epic key (e.g., SMPP-11889)."
- **`--story <KEY>`**: Process only the single story with this key. Skip all other stories.
- **`--dry-run`**: Generate and write files but do not prompt for or invoke TestRail upload.
- **`--upload`**: After writing files and user review prompt, automatically invoke `/speckit-qa-testrail` with the generated JSON path.
- **`--dependent-epic <KEY>`**: One or more dependent epic keys whose stories should be fetched and included in the End to End Flows section. Repeat the flag for multiple epics (e.g. `--dependent-epic SMPP-1000 --dependent-epic SMPP-2000`). These stories are NOT processed for per-story test cases — they are used only for cross-epic E2E flow generation in Step 7b.

---

## Goal

Produce **functional test cases** for every user story under the given Jira epic. Every test case must be **strictly derived from content explicitly present in the Jira story** (description text, acceptance criteria, tables, screenshot context, Figma design notes, linked HTML documents). Nothing may be invented, assumed, or inferred from general domain knowledge.

Output is written to `jira-tc/<EPIC_ID>/` for human review, then uploaded to TestRail via `/speckit-qa-testrail --json-path jira-tc/<EPIC_ID>/test-cases.json`.

---

## Step 1 — Load Environment & Credentials

Read `.env` from the project root. Extract:
- `TESTRAIL_URL`, `TESTRAIL_EMAIL`, `TESTRAIL_PASSWORD`, `TESTRAIL_PROJECT_ID` (for upload step)
- `JIRA_URL`, `JIRA_EMAIL`, `JIRA_TOKEN` (REST API fallback only — Atlassian MCP is preferred)

Print: `Epic: <EPIC_ID> | Output: jira-tc/<EPIC_ID>/`

Create directory `jira-tc/<EPIC_ID>/` if it does not exist.

---

## Step 2 — Fetch Epic Details

Use the Atlassian MCP tool **`mcp__claude_ai_Atlassian__getJiraIssue`** with the epic key.

If the MCP returns an auth error, fall back to direct REST:
```
GET <JIRA_URL>/rest/api/3/issue/<EPIC_ID>?fields=summary,description,issuetype,status,priority,labels,attachment,issuelinks,customfield_10014
Authorization: Basic base64(<JIRA_EMAIL>:<JIRA_TOKEN>)
```

Extract and record:
- `epic_summary` — the epic title
- `epic_description` — text content (strip ADF structure if needed)
- `epic_status`, `epic_priority`, `epic_labels`

If the issue type is not `Epic` (or `Story`, which may represent parent in next-gen projects), warn but continue.

---

## Step 3 — Fetch All Stories Under the Epic

Use **`mcp__claude_ai_Atlassian__searchJiraIssuesUsingJql`** with JQL:

```
("Epic Link" = <EPIC_ID> OR parent = <EPIC_ID>) AND issuetype in (Story, "User Story", Task, Sub-task) ORDER BY created ASC
```

If that returns 0 results, retry with broader JQL (some projects use `Epic Link` only):
```
"Epic Link" = <EPIC_ID> ORDER BY created ASC
```

If still 0 results, retry with:
```
parent = <EPIC_ID> ORDER BY created ASC
```

Collect all issue keys. Print: `Found <N> stories: <KEY1>, <KEY2>, ...`

**Exclude backend, QA, and spike stories.** After collecting all keys, filter out any issue whose `fields.summary` matches ANY of the following patterns (case-insensitive, match anywhere in the title):
- Contains `[BE]`
- Contains `[QA]`
- Contains `[SPIKE]`
- Starts with `SPIKE:`
- Starts with `SPIKE —` or `SPIKE -`

Print: `Excluded <N> stories (backend/QA/spike): <KEY1> ("<title>"), <KEY2> ("<title>"), ...`
Print: `Processing <M> stories after exclusion: <KEY1>, <KEY2>, ...`

If `--story <KEY>` was provided, filter to that key only. Abort if the key is not in the list.

---

## Step 4 — Extract Full Content for Each Story

For **each story key** (in order), call **`mcp__claude_ai_Atlassian__getJiraIssue`** to get the full issue. Extract:

### 4a. Core Fields

| Field | ADF path / Jira field |
|---|---|
| Story title | `fields.summary` |
| Status | `fields.status.name` |
| Priority | `fields.priority.name` |
| Story points | `fields.story_points` or `fields.customfield_10016` |
| Description | `fields.description` (ADF or rendered text) |
| Acceptance Criteria | `fields.customfield_10069` or similar AC custom field; also look for "Acceptance Criteria" section heading inside description |
| Labels / Fix Versions | `fields.labels`, `fields.fixVersions` |
| Assignee / Reporter | for context only |

**Description parsing:** Extract all text content from the ADF document nodes. Preserve:
- Paragraph text
- Bullet and numbered list items verbatim
- Table data: extract each row as `[col1 | col2 | col3 ...]`
- Code block content
- Heading text with its level

### 4b. Attachments

From `fields.attachment`, collect all attachment entries. For each attachment:

| Attachment type | Action |
|---|---|
| `.png`, `.jpg`, `.jpeg`, `.gif`, `.webp` | Record as `[Screenshot: <filename> — <content_url>]`. Use **`mcp__claude_ai_Atlassian__fetch`** or **`mcp__plugin_playwright_playwright__browser_navigate`** + **`mcp__plugin_playwright_playwright__browser_take_screenshot`** to view the image. Describe its visual content in 2–4 sentences for test case context. |
| `.html`, `.htm` | Fetch via **`mcp__claude_ai_Atlassian__fetch`** using the `content` URL. Extract text/tables. Append to story content. |
| `.pdf` | Record filename only; note as `[PDF Attachment: <filename> — content not extracted]`. |
| `.md`, `.txt` | Fetch text via **`mcp__claude_ai_Atlassian__fetch`**. Append to story content. |
| Other | Record filename only for reference. |

### 4c. Figma Design Links

Scan all text content and attachment URLs for Figma URLs matching:
- `https://www.figma.com/file/...`
- `https://www.figma.com/design/...`
- `https://www.figma.com/proto/...`
- `https://www.figma.com/board/...`

For each Figma URL found:
1. Record it as `[Figma Design: <URL>]` in the story content package.
2. Attempt to use **`mcp__claude_ai_Figma__authenticate`** to check auth status. If already authenticated, note that a Figma plugin is connected.
3. Attempt **`WebFetch`** on the URL; if the page returns readable content (e.g. public share), extract any component descriptions, frame names, or annotations visible in the response.
4. If Playwright is available: use **`mcp__plugin_playwright_playwright__browser_navigate`** to navigate to the Figma URL and **`mcp__plugin_playwright_playwright__browser_take_screenshot`** to capture the design. Describe visible UI elements, layouts, labels, and interactions from the screenshot.
5. If all fetch attempts fail, record `[Figma Design: <URL> — requires Figma authentication to view full design. Note any exported screenshots for context.]`

### 4d. External Linked URLs

From the description text, extract all `http://` or `https://` URLs that are NOT Figma, NOT Jira, NOT Atlassian attachment URLs. For each:
1. Use **`WebFetch`** to fetch the URL.
2. If successful, append the extracted text content to the story content package.
3. If failed (auth, 404, etc.), record `[Linked URL: <URL> — could not fetch]`.

Also fetch remote issue links via **`mcp__claude_ai_Atlassian__getJiraIssueRemoteIssueLinks`** for the story. Note linked story summaries for cross-reference.

### 4e. Build Story Content Package

After extraction, assemble a structured content package for each story:

```
STORY: <KEY>
Title: <summary>
Status: <status> | Priority: <priority>

DESCRIPTION:
<full extracted text, tables, list items — verbatim>

ACCEPTANCE CRITERIA:
<extracted AC items, numbered>

ATTACHMENTS:
<list of screenshot descriptions, HTML content, PDF notes>

FIGMA DESIGNS:
<list of Figma URLs with any extracted visual descriptions>

LINKED DOCUMENTS:
<list of external URLs with extracted content summaries>
```

Print: `  Story <KEY>: <N> AC items, <N_att> attachments, <N_fig> Figma links, <N_url> external URLs`

---

## Step 5 — Build Epic-Level Context Map

After all stories are extracted, build a cross-story context map:

```
EPIC: <EPIC_ID> — <epic_summary>
Stories (<N> total):
  <KEY>: <title> [Status: <status>]
  ...

CROSS-STORY NOTES:
  - Identify stories that describe sequential flows (onboarding → dashboard → action)
  - Note shared entities referenced across stories (e.g. same user role, same data object)
  - Identify prerequisite stories (story B depends on story A being complete)
```

This context is used in Step 6 to generate cross-story E2E test cases.

---

## Step 6 — Determine Priority Per Story

For each story, assign a **base TestRail priority** using these rules (apply in order, first match wins):

| Condition (from story content) | Priority |
|---|---|
| Story involves authentication, authorization, RBAC, data access control, PII, audit logging, data integrity, security | 4 — Critical |
| Story covers a core user journey, primary role workflow, patient/HCP lifecycle state gate, system-wide process | 3 — High |
| Story covers standard UI feature, supporting function, content display, normal workflow step | 2 — Medium |
| Story covers cosmetic behavior, animation, optional UI polish, low-risk configuration | 1 — Low |

Also check: if story description contains "P1", "blocker", "critical", "must have" → bump to at least 3 — High.
If story contains "P3", "nice to have", "low priority" → set to 1 — Low.

Print: `  <KEY> → Priority: <label> (reason: <one sentence from story content>)`

---

## Step 7 — Generate Test Cases Per Story

For **each story**, generate **5–10 functional test cases** using this methodology.

### STRICT DERIVATION RULE

**Every test case, every step, every expected result MUST trace to an explicit piece of content in the story content package.** This includes:
- Text in the description
- A row in a table
- An acceptance criteria item (numbered)
- A visual element observed in a screenshot or Figma design
- Content from a fetched HTML document or linked URL

**If you cannot point to a specific source in the story content, do NOT generate the test case.** Write only what the story explicitly specifies. Do not use general domain knowledge, best practices, or inferred behavior.

At the end of each test case, populate `spec_refs` with:
- The AC item number (e.g. `AC-3`)
- The exact text snippet from the description that this test case covers (e.g. `"User sees error message when field is empty"`)
- The attachment filename if a screenshot informed the test case (e.g. `screenshot: error-state.png`)
- The Figma URL if a design frame informed the test case (e.g. `figma: https://www.figma.com/...`)

### Methodology

**Rule 1 — Complete User Flows.**
Every test case must represent a multi-step user goal. Minimum 4 steps, maximum 12.
"Verify the button is visible" is FORBIDDEN as a standalone test case.

**Rule 2 — Step Structure.**
Each step = one user action + one observable system response.
- Bad: `action: "Click Save"` / `expected: ""`
- Good: `action: "Click the 'Save Changes' button"` / `expected: "A spinner appears; after 2s, a green toast 'Saved successfully' appears at the top of the screen and the form returns to read-only state"`

Use exact UI label names, field names, button text, error messages, role names, status labels **exactly as they appear in the story content**. Do not paraphrase.

**Rule 3 — Derive from Acceptance Criteria First.**
Read every AC item, every Given/When/Then clause, every bulleted requirement in the description. Each test case must map to at least one AC item or explicit requirement.

**Rule 4 — Tables and Data Constraints.**
If the story contains tables with field constraints, validation rules, or data examples, generate test cases that exercise those exact values. Do not invent values not shown in the story.

**Rule 5 — Cross-Story E2E Flows.**
Include 1–2 cross-story test cases per story where the story content describes a dependency or handoff. Use the epic context map from Step 5. The precondition must reference the prior story key and its end state.

**Rule 6 — Negative and Edge Cases.**
Generate negative/edge test cases ONLY when the story explicitly describes an error state, validation, or boundary condition. Do not invent error scenarios.

**Rule 7 — Priority Calibration Per Test Case.**
Do not assign the same priority to every test case. A story with base High priority can have individual Critical TCs (security, access control) and Medium TCs (UI display). Calibrate to risk of the specific scenario.

**Rule 8 — Test Types.**
Assign one of: `positive` · `negative` · `edge_case` · `permission` · `e2e_cross_story`

**Rule 9 — Title from User Goal.**
- Bad: `"Test the Save button functionality"`
- Good: `"Educator saves coaching note for active milestone and sees confirmation"`

**Rule 10 — Screenshot-Informed Tests.**
If a screenshot was viewed and described, test cases may reference the UI elements observed. Cite the screenshot filename in `spec_refs`. If the screenshot shows a specific screen state, generate a test case that reaches and verifies that state.

**Rule 11 — Figma-Informed Tests.**
If Figma design content was extracted, use observed component labels, interaction notes, and screen names as the authoritative source for expected UI behavior in test steps.

**Rule 12 — Absence Assertions.**
When a requirement explicitly states that a UI element, button, or feature is NOT present (language: "not shown", "removed", "hidden", "absent", "does not appear", "no X button", "without X"), generate a dedicated test case that explicitly navigates to that UI state and verifies the element is absent. Do not rely on other tests that implicitly pass through the same state — the absence must be the test's stated objective.

**Rule 13 — Complete Enumeration Coverage.**
When a requirement explicitly lists N states, values, roles, or scenarios (e.g. "available from states: OPEN, RESCHEDULED, MISSED, UNREACHABLE, DECLINED, COMPLETED, CANCELLED"), generate test cases that together cover ALL enumerated items. If the prior test already covers a subset, generate a supplementary test case for each uncovered item. Never leave an explicitly listed item untested.

**Rule 14 — Configurable Default Testing.**
When a requirement states a behavior is "configurable" with a "default" value (e.g. "maximum attempts configurable per program, default 3"), generate two separate test cases: one verifying the default value produces correct behavior, and one verifying that a non-default configured value also produces correct behavior. The non-default test must use a distinct value from the default (e.g. if default is 3, test with 2 or 5).

**Rule 15 — Field Unlock Chain / Progressive Disclosure.**
When a requirement describes a sequential unlock pattern ("A is mandatory to unlock B; B unlocks C"), generate a test case that explicitly verifies the GATE behavior — not just the happy path. The test must verify: (a) field B is disabled/locked before A is filled; (b) after filling A, B becomes enabled; (c) field C is disabled before B is filled; (d) after filling B, C becomes enabled. A test case that only fills all fields in order does NOT satisfy this rule.

**Rule 16 — Dismissal and Cancellation Flows.**
When a modal, panel, or multi-step flow has explicit dismissal mechanisms described in the story ("Skip for now", "Cancel", "Close (X)", "Back", "Dismiss"), generate a dedicated test case for EACH named dismissal path. The test must verify: (a) the modal/panel closes, (b) no data is persisted or mutated, (c) the underlying system state is unchanged. One test case per distinct dismissal mechanism.

**Rule 17 — Required-Field Gate (Negative).**
When a requirement states "X is required before Y is available/enabled/active" (e.g. "educator selection required before save actions are available"), generate a negative test case that: (a) opens the UI with X not yet provided, (b) explicitly verifies Y is disabled or absent, (c) provides X, (d) verifies Y becomes enabled. The positive test case (happy path with X provided) does NOT satisfy this rule.

**Rule 18 — Same Component from Multiple Entry Points.**
When the story explicitly describes the SAME UI component (panel, modal, form) as accessible from multiple distinct entry points (e.g. "the same combined panel described in SMPP-11915, also accessible from the patient header"), generate at least one test case per entry point that verifies the component's content and structure — not just its end-state outcomes. If there are N described entry points, there must be N test cases covering the component's UI content.

**Rule 19 — Exact UI Copy and Banner Text.**
When a requirement specifies exact quoted text that must appear in the UI (banner copy, error messages, helper text, modal headings, badge labels), generate a test case whose expected result explicitly asserts the presence of that exact quoted string. Paraphrasing is not acceptable. The expected result must quote the requirement text verbatim.

**Rule 20 — Clear / Reset Action.**
When a requirement describes a clear, reset, undo, or restore action on a form or panel ("Clear link resets the form", "max_attempts resets to 0"), generate a test case that: (a) fills or sets the affected fields to non-empty/non-default values, (b) triggers the clear/reset action, (c) explicitly verifies each affected field returns to its empty or default state. This is a distinct test case, not a step within a larger flow test.

**Rule 21 — Multi-Program / Multi-Context Coverage.**
When a requirement explicitly contrasts behavior across two program types, user roles, or system configurations (e.g. "Digital: No; Hybrid: Yes", "CSR role vs Admin role", "IsRequired = true vs false"), generate test cases for BOTH sides of the contrast. Testing only one side leaves the other branch uncovered. Each side must be a separate test case with its own precondition specifying the relevant program type or configuration.

**Rule 22 — API / Network Pass-Through Verification.**
When a requirement explicitly states that a frontend value is passed through from the API without transformation or computation ("completionPath read directly from activity completion record — no additional computation required"), generate a test case that intercepts or inspects the network response and verifies the exact API-returned value matches what is rendered in the UI. The test steps must include: observe the network/API response; compare the response field value to the displayed UI value; assert they match exactly.

**Rule 23 — Exhaustive Named-Entity Coverage.**
When a requirement states "this applies to ALL X" and explicitly names the entities (e.g. "applies to all milestones: Program Introduction and Topics 1–5"), the test cases for that requirement must together cover ALL explicitly named entities, not just a representative sample. If a single test case cannot cover all entities, generate multiple test cases or a parameterized test case with all entities listed as data rows.

### Output shape per test case

```json
{
  "id": "TC-<STORY_KEY_NORMALIZED>-<NNN>",
  "title": "...",
  "objective": "One sentence — the user goal validated by this test",
  "preconditions": "Comma-separated setup; include prior story state for E2E cases",
  "steps": [
    { "action": "...", "expected": "..." }
  ],
  "test_type": "positive|negative|edge_case|permission|e2e_cross_story",
  "priority_id": 1|2|3|4,
  "automation_type": "Not Automated",
  "child_ref": "<STORY_KEY>",
  "spec_refs": ["AC-N: <exact AC text>", "desc: <exact quote from description>", "screenshot: <filename>", "figma: <url>"]
}
```

`automation_type` is always `"Not Automated"` for every test case generated by this skill — no exceptions.

Story key normalization for ID: remove hyphens (`SMPP-1235` → `SMPP1235`), so TC ID becomes e.g. `TC-SMPP1235-001`.

---

## Step 7b — Generate End to End Flow Test Cases

This step produces integration test cases that span **multiple stories** within the epic and, if `--dependent-epic` flags were provided, across those epics as well. These test cases go into a dedicated **"End to End Flows"** section in the output — separate from per-story test cases.

### 7b.1 — Fetch Dependent Epic Stories (if `--dependent-epic` provided)

For each `--dependent-epic <KEY>` supplied by the user:
1. Call **`mcp__claude_ai_Atlassian__getJiraIssue`** on the epic key to get its summary.
2. Fetch all stories under that epic using the same JQL strategy from Step 3.
3. Apply the same exclusion filter (`[BE]`, `[QA]`, `[SPIKE]`) to those stories.
4. For each non-excluded story, call **`mcp__claude_ai_Atlassian__getJiraIssue`** to get title and a brief description extract (first 500 chars of description text). Do NOT do full content extraction — these stories are context only.

Print: `Dependent epic <KEY>: <M> stories loaded for E2E context`

### 7b.2 — Identify Integration Seams

Using the epic context map from Step 5, plus dependent epic story titles and descriptions, identify **integration seams**: points where a user action in one story triggers a state change that is the precondition for another story's flow. Look for:

- Lifecycle state transitions that unlock a downstream story (e.g. referral → task creation → call initiation)
- Data objects created in one story that are consumed by another (e.g. educator assignment in one story feeds session scheduling in another)
- User role handoffs (CSR completes → patient sees → admin reports)
- Cross-epic dependencies where a story in a dependent epic produces input consumed by a story in the primary epic (or vice versa)

Document each seam as:
```
SEAM-<N>: <Story A KEY> "<brief title>" → <Story B KEY> "<brief title>"
Handoff: <one sentence describing what data or state passes between them>
```

### 7b.3 — Generate E2E Flow Test Cases

For each identified seam (and for significant multi-seam chains), generate **1–3 end-to-end test cases** that traverse the full flow from start to finish across the involved stories. Rules:

- Minimum 6 steps, maximum 15. Each step spans an action in a specific story context.
- Preconditions must name the starting state explicitly.
- Steps must be labeled with which story they exercise, e.g. `[SMPP-11906] Refer patient to Hybrid program` / `[SMPP-11907] CSR opens task from queue and clicks Start call`.
- Expected results must reference observable system state (status badges, data persisted, UI shown) not just "system processes the request".
- `test_type` is always `e2e_cross_story` for all tests in this section.
- `automation_type` is always `"Not Automated"`.
- `child_ref` lists ALL story keys the test case touches, comma-separated.
- `spec_refs` must cite the AC items from each touched story that the test exercises.

Use IDs in the format `TC-E2E-<EPIC_ID_NORMALIZED>-<NNN>`, e.g. `TC-E2E-SMPP11889-001`.

Generate test cases for these E2E scenario types (cover all that are applicable given the story content):
1. **Happy path full journey** — the complete user journey from first trigger to final terminal state, touching every major story in order
2. **Failure and recovery path** — a journey that hits a failure state mid-flow (e.g. missed calls → unreachable → reopen) and recovers to a terminal state
3. **Cross-program contrast** — if the epic covers multiple program types (Digital/Hybrid), one E2E per program type through the full journey
4. **Cross-epic handoff** — if `--dependent-epic` was provided, at least one test case that crosses the epic boundary (action in dependent epic → consequence in primary epic, or vice versa)

If no meaningful integration seams exist (e.g. all stories are independent), print:
```
⚠ No multi-story integration seams found — End to End Flows section will be empty.
```
and skip this section.

### 7b.4 — Output Shape

Same TC JSON shape as Step 7, with `child_ref` as a comma-separated list of story keys:

```json
{
  "id": "TC-E2E-<EPIC_NORMALIZED>-<NNN>",
  "title": "...",
  "objective": "One sentence — the full user journey validated by this test",
  "preconditions": "Starting state, program type, user role, any seed data required",
  "steps": [
    { "story": "<KEY>", "action": "...", "expected": "..." }
  ],
  "test_type": "e2e_cross_story",
  "priority_id": 3,
  "automation_type": "Not Automated",
  "child_ref": "<KEY1>, <KEY2>, <KEY3>",
  "spec_refs": ["<KEY1> AC-N: <text>", "<KEY2> AC-M: <text>"]
}
```

Print: `  E2E Flows: <N> integration test cases generated across <M> story seams`

---

## Step 8 — Write Markdown Draft

Write `jira-tc/<EPIC_ID>/test-cases-draft.md`:

```markdown
# QA Test Cases — <epic_summary>
**Epic**: <EPIC_ID> — <JIRA_URL>/browse/<EPIC_ID>
**Generated**: <ISO timestamp>
**Stories processed**: <N>
**Status**: DRAFT — Review before uploading to TestRail

---
## Coverage Summary

| Story | Title | Test Cases | Priority Distribution |
|---|---|---|---|
| <KEY> | <title> | N | Critical: n, High: n, Medium: n, Low: n |

---
## <STORY_KEY>: <Story Title>

> **Jira**: [<KEY>](<JIRA_URL>/browse/<KEY>) | **Status**: <status> | **Priority**: <priority>
> **Base Test Priority**: <label>

### Sources Used
- Description: <yes/no — N characters extracted>
- Acceptance Criteria: <N items found>
- Attachments: <list filenames>
- Figma Designs: <list URLs or "none found">
- External Links: <list URLs or "none found">

### TC-<ID>-001: <Title>

| Field | Value |
|---|---|
| **Objective** | ... |
| **Type** | positive/negative/edge_case/permission/e2e_cross_story |
| **Priority** | Critical / High / Medium / Low |
| **Automation Type** | Not Automated |
| **Preconditions** | ... |
| **Spec Refs** | AC-1: "...", desc: "...", screenshot: filename.png |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | ... | ... |
| 2 | ... | ... |

---
```

Repeat for every test case and every story.

After the last per-story section, append the End to End Flows section:

```markdown
---
## End to End Flows

> Integration test cases spanning multiple stories within this epic (and dependent epics where provided).
> These tests validate complete user journeys across story boundaries.

| Seam | Stories | E2E Test Cases |
|---|---|---|
| <SEAM-1 title> | <KEY1> → <KEY2> | TC-E2E-<EPIC>-001 |

---

### TC-E2E-<EPIC>-001: <Title>

| Field | Value |
|---|---|
| **Objective** | ... |
| **Type** | e2e_cross_story |
| **Priority** | High |
| **Automation Type** | Not Automated |
| **Stories Covered** | <KEY1>, <KEY2>, <KEY3> |
| **Preconditions** | ... |
| **Spec Refs** | <KEY1> AC-1: "...", <KEY2> AC-3: "..." |

**Steps:**

| # | Story | User Action | Expected Result |
|---|---|---|---|
| 1 | [<KEY1>](<URL>) | ... | ... |
| 2 | [<KEY2>](<URL>) | ... | ... |

---
```

If the E2E Flows section is empty (no seams found), omit the section entirely from the markdown output.

If `test-cases-draft.md` already exists, ask: "test-cases-draft.md already exists. Overwrite? (yes/no)". In non-interactive mode, append with a datestamped header.

---

## Step 9 — Write JSON File

Write `jira-tc/<EPIC_ID>/test-cases.json`:

```json
{
  "meta": {
    "feature": "<epic_summary>",
    "epic_id": "<EPIC_ID>",
    "feature_dir": "jira-tc/<EPIC_ID>",
    "generated_at": "<ISO timestamp>",
    "source": "jira-epic",
    "jira_epic_url": "<JIRA_URL>/browse/<EPIC_ID>",
    "source_stories": ["<KEY1>", "<KEY2>"],
    "excluded_stories": ["<KEY3> ([BE] title)", "<KEY4> ([QA] title)"],
    "dependent_epics": ["<DEP_EPIC_KEY1>"],
    "status": "draft",
    "testrail_suite_name": "<epic_summary>"
  },
  "children": [
    {
      "id": "<STORY_KEY>",
      "title": "<story summary>",
      "jira_issue_key": "<STORY_KEY>",
      "jira_issue_url": "<JIRA_URL>/browse/<STORY_KEY>",
      "base_priority_id": 3,
      "spec_refs": ["AC items list", "description excerpt"],
      "test_cases": [
        {
          "id": "TC-<STORY_KEY_NORMALIZED>-001",
          "automation_type": "Not Automated",
          "...": "all other TC fields"
        }
      ]
    }
  ],
  "e2e_flows": {
    "title": "End to End Flows",
    "seams": [
      { "id": "SEAM-1", "from": "<KEY1>", "to": "<KEY2>", "handoff": "<one sentence>" }
    ],
    "test_cases": [
      {
        "id": "TC-E2E-<EPIC_NORMALIZED>-001",
        "title": "...",
        "objective": "...",
        "preconditions": "...",
        "steps": [
          { "story": "<KEY>", "action": "...", "expected": "..." }
        ],
        "test_type": "e2e_cross_story",
        "priority_id": 3,
        "automation_type": "Not Automated",
        "child_ref": "<KEY1>, <KEY2>, <KEY3>",
        "spec_refs": ["<KEY1> AC-N: <text>", "<KEY2> AC-M: <text>"]
      }
    ]
  }
}
```

`e2e_flows` is always present. If no seams were found, set `"seams": []` and `"test_cases": []`.

---

## Step 10 — Summary and Next Steps

Print:

```
══════════════════════════════════════════════════════
  Jira → Test Case Generation Complete
  Epic         : <EPIC_ID> — <epic_summary>
  Stories      : <N> processed  (<X> excluded: [BE]/QA/SPIKE)
  Test Cases   : <total> generated  (<per-story> per-story + <e2e> E2E flows)
  Automation   : Not Automated (all test cases)
  Draft file   : jira-tc/<EPIC_ID>/test-cases-draft.md
  JSON file    : jira-tc/<EPIC_ID>/test-cases.json
══════════════════════════════════════════════════════
```

**If `--dry-run`:** print `DRY RUN — TestRail upload skipped.` and stop.

**If `--upload`:** Invoke `/speckit-qa-testrail --json-path jira-tc/<EPIC_ID>/test-cases.json`.

**Otherwise:** print:
```
Next steps:
  1. Review  : jira-tc/<EPIC_ID>/test-cases-draft.md
  2. Upload  : /speckit-qa-testrail --json-path jira-tc/<EPIC_ID>/test-cases.json
  3. Coverage: /speckit-jira-tc-coverage <EPIC_ID>
```

---

## Operating Principles

**Strictly spec-derived.** Never generate a test case that cannot be traced to an explicit line of content from the Jira story. The `spec_refs` field is mandatory and must contain real quotes or references.

**No assumed behavior.** Do not test behaviors that "should" exist based on general knowledge of the domain (e.g., do not add "user cannot access other users' data" unless RBAC or access control is explicitly mentioned in the story).

**Visual content matters.** Screenshots and Figma designs are first-class sources. If a screenshot shows a specific UI state, generate a test case that reaches and validates that exact state. Cite the screenshot in `spec_refs`.

**Tables are requirements.** Every row in a table in the Jira description (validation rules, field specs, role permissions, etc.) is a potential test case. Cover all table rows, especially for negative and edge cases.

**Content not fetched = noted but not invented.** If a screenshot could not be viewed or a Figma link could not be accessed, note it in the test-cases-draft.md under the story's "Sources Used" section as "⚠ Could not fetch: <URL>". Do not invent test cases for content you could not read.

**Rate limiting.** When making multiple Atlassian MCP calls in sequence, do not make more than 5 rapid-fire calls without pausing briefly to avoid rate limits.
