---
name: "speckit-jira-tc-coverage"
description: "Review test case coverage against all requirements in Jira user stories under an epic. Re-fetches story content from Jira, maps every AC item and explicit requirement to test cases, identifies gaps, and writes a detailed coverage report. Run after /speckit-jira-tc-generate."
argument-hint: "<JIRA_EPIC_ID> [--story <KEY>] [--format markdown|json|both]"
compatibility: "Requires Atlassian MCP authenticated and jira-tc/<EPIC_ID>/test-cases.json to exist (run /speckit-jira-tc-generate first). JIRA_URL, JIRA_EMAIL, JIRA_TOKEN in .env as REST fallback."
metadata:
  author: "speckit-qa"
  source: "skills/speckit-jira-tc-coverage"
user-invocable: true
disable-model-invocation: false
---

## User Input

```text
$ARGUMENTS
```

Parse user input **before** proceeding:

- **`<JIRA_EPIC_ID>`** (required): The Jira epic key, e.g. `SMPP-11889`. If not provided, abort and ask the user for it.
- **`--story <KEY>`**: Limit the coverage review to a single story.
- **`--format markdown|json|both`**: Output format. Default: `both`.

---

## Goal

Produce a **requirements coverage report** that maps every explicitly stated requirement in each Jira story to test cases in `test-cases.json`. For each requirement not covered — or only partially covered — emit a gap entry with actionable remediation guidance.

The report must reflect **only what is explicitly stated in the story content**. Do not flag gaps for behavior that is not stated in the stories.

---

## Step 1 — Load Environment & Verify Inputs

Read `.env` from the project root. Extract `JIRA_URL`, `JIRA_EMAIL`, `JIRA_TOKEN`.

Check that `jira-tc/<EPIC_ID>/test-cases.json` exists. If missing, abort:
```
Error: jira-tc/<EPIC_ID>/test-cases.json not found.
Run /speckit-jira-tc-generate <EPIC_ID> first.
```

Load and parse `jira-tc/<EPIC_ID>/test-cases.json`. Validate shape: must have `meta` and `children` array. Abort on parse error.

Print: `Coverage Review: <EPIC_ID> | Test cases loaded: <total TC count>`

---

## Step 2 — Re-fetch Story Content from Jira

For each story key listed in `meta.source_stories` (or all children if that field is absent), re-fetch the full story content using **`mcp__claude_ai_Atlassian__getJiraIssue`**.

If `--story <KEY>` is provided, fetch only that story.

For each story, extract **all explicit requirements**. A requirement is any item that is explicitly stated in the story that defines what the software must do or how it must behave. Collect from:

### Requirement Sources (in priority order)

**Source A — Acceptance Criteria Field**
If the story has a dedicated AC field (`customfield_10069` or similar), extract every line/bullet as a separate requirement. Number them `AC-1`, `AC-2`, etc.

**Source B — AC Section in Description**
Look for headings or bold labels such as "Acceptance Criteria:", "AC:", "Acceptance:", "Definition of Done:" inside the description. Extract every bullet/line as `AC-<N>`.

**Source C — Given/When/Then Blocks**
Extract every `Given`, `When`, `Then`, `And` clause as a separate requirement. Label them `GWT-<N>`.

**Source D — Numbered or Bulleted Requirements**
Extract every bullet point or numbered list item in the description that describes a functional behavior (what the user can do, what the system must do, what must be shown, what must be validated). Label them `FR-<N>`.

**Source E — Tables**
Extract every row in every table in the description. Each row that defines a rule, field constraint, permission, role, or behavior is a requirement. Label them `TBL-<table_N>-ROW-<row_N>`.

**Source F — Screenshot-Visible State**
If screenshots were previously viewed and described (check `spec_refs` in the loaded test cases), include any UI states visible in those screenshots as requirements if not already captured in A–E. Label them `VIS-<N>`.

**Source G — Figma Design Elements**
If Figma design URLs are present in the description (scan the description for `figma.com` URLs), attempt to re-fetch them using the same approach as `/speckit-jira-tc-generate` Step 4c. Any observable UI element, interaction, or labeled state is a requirement. Label them `FIG-<N>`.

**Source H — Linked HTML/External Documents**
Re-fetch any external URLs from the description. Extract requirements from those documents. Label them `DOC-<N>`.

Do NOT generate requirements for content that could not be fetched. Note those as `⚠ Content not fetched: <URL>` in the report.

---

## Step 3 — Build Requirements Registry

For each story, build a requirements registry:

```json
{
  "story_key": "<KEY>",
  "story_title": "<summary>",
  "requirements": [
    {
      "id": "AC-1",
      "source": "acceptance_criteria",
      "text": "<exact text of the requirement>",
      "source_url": "<jira story URL>",
      "type": "functional|validation|permission|ui|data|e2e"
    }
  ]
}
```

Classify each requirement type:
- `functional` — what a user can do or what the system does
- `validation` — field validation, error messages, input constraints
- `permission` — role-based access, visibility, restrictions
- `ui` — specific label text, component state, visual element
- `data` — data format, field values, table content
- `e2e` — cross-story flow or dependency

Print: `  Story <KEY>: <N> requirements extracted`

---

## Step 4 — Map Test Cases to Requirements

For each requirement in the registry, scan every test case in `children` for that story's `test_cases` array.

A test case **covers** a requirement if **any** of the following is true:
1. The requirement's `id` (e.g. `AC-1`) appears verbatim in the test case's `spec_refs` array.
2. The requirement text appears as a substring (case-insensitive) in any test case's `spec_refs` item.
3. The test case's `steps[].action` or `steps[].expected` text contains the requirement's key phrase (extract the most specific 5–10 word phrase from the requirement text and search for it).
4. The test case `objective` or `title` directly paraphrases the requirement's primary intent.

Coverage status categories:
- **Covered** — at least one test case satisfies one of the above conditions
- **Partially Covered** — a test case touches the requirement but does not exercise all conditions (e.g. tests happy path but not the specific error state the requirement describes)
- **Not Covered** — no test case maps to this requirement

For partial coverage, note which condition of the requirement is missing.

---

## Step 5 — Calculate Coverage Metrics

Compute per-story and overall metrics:

```
Per-story:
  total_requirements:    N
  covered:               M
  partially_covered:     P
  not_covered:           Q
  coverage_pct:          (covered + 0.5 * partially_covered) / total * 100

By requirement type:
  functional:   X covered of Y total
  validation:   ...
  permission:   ...
  ui:           ...
  data:         ...
  e2e:          ...

Overall epic:
  total_requirements:    N
  coverage_pct:          X%
  gap_count:             (not_covered + partially_covered)
  risk_level:            Critical | High | Medium | Low
```

Risk level:
- `Critical` — any Critical-priority story has uncovered AC items, OR coverage < 60%
- `High` — coverage between 60–80%, OR any High-priority story has uncovered permission/security requirements
- `Medium` — coverage between 80–95%
- `Low` — coverage ≥ 95%

---

## Step 6 — Generate Gap Entries

For each uncovered or partially-covered requirement, generate a gap entry:

```markdown
### GAP-<N>: <Story KEY> — <Requirement ID>

| Field | Value |
|---|---|
| **Story** | [<KEY>](<JIRA_URL>/browse/<KEY>) — <story title> |
| **Requirement** | <requirement ID> (<type>) |
| **Requirement Text** | "<exact text>" |
| **Coverage Status** | Not Covered / Partially Covered |
| **Partial Gap** | <what aspect is missing, if partial> |
| **Risk** | Critical / High / Medium / Low |
| **Suggested Test Case Title** | "<descriptive title for the missing TC>" |
| **Suggested Approach** | <1–2 sentence description of what to test and how> |
```

Prioritize gaps: Critical-type requirements first, then permission, then functional, then validation, ui, data, e2e.

---

## Step 7 — Write Coverage Report

Write `jira-tc/<EPIC_ID>/coverage-report.md`:

```markdown
# Test Coverage Report — <epic_summary>
**Epic**: <EPIC_ID> — <JIRA_URL>/browse/<EPIC_ID>
**Generated**: <ISO timestamp>
**Test Cases Source**: jira-tc/<EPIC_ID>/test-cases.json

---

## Executive Summary

| Metric | Value |
|---|---|
| Total User Stories | N |
| Total Requirements Extracted | N |
| Requirements Covered | N (X%) |
| Requirements Partially Covered | N (Y%) |
| Requirements Not Covered | N (Z%) |
| Overall Coverage | X% |
| **Risk Level** | Critical / High / Medium / Low |

---

## Coverage by Story

| Story | Title | Requirements | Covered | Partial | Not Covered | Coverage % |
|---|---|---|---|---|---|---|
| [KEY](URL) | ... | N | M | P | Q | X% |

---

## Coverage by Requirement Type

| Type | Total | Covered | Partial | Not Covered | Coverage % |
|---|---|---|---|---|---|---|
| Functional | ... | ... | ... | ... | ... |
| Validation | ... | ... | ... | ... | ... |
| Permission | ... | ... | ... | ... | ... |
| UI | ... | ... | ... | ... | ... |
| Data | ... | ... | ... | ... | ... |
| E2E | ... | ... | ... | ... | ... |

---

## Full Requirements Traceability Matrix

<For each story>:

### <KEY>: <Story Title>

| Requirement | Text | Type | Status | Test Case(s) |
|---|---|---|---|---|
| AC-1 | "..." | functional | ✅ Covered | TC-SMPP1235-001, TC-SMPP1235-003 |
| AC-2 | "..." | validation | ⚠ Partial | TC-SMPP1235-002 (happy path only) |
| FR-3 | "..." | permission | ❌ Not Covered | — |

---

## Gaps and Remediation

<total gap count> gaps identified. <N> critical, <M> high, <P> medium, <Q> low.

<gap entries from Step 6, ordered by risk>

---

## Recommendations

1. **Immediate (Critical/High gaps):** <list critical and high gaps that must be addressed before TestRail upload>
2. **Pre-release:** <list medium gaps>
3. **Post-release backlog:** <list low gaps>

---

## Content Not Fetched

The following linked content was not accessible and may contain additional requirements not reflected in this report:
<list of ⚠ Content not fetched: <URL> items, or "None — all linked content was accessible">
```

---

## Step 8 — Write JSON Coverage Report (if `--format json` or `both`)

Write `jira-tc/<EPIC_ID>/coverage-report.json`:

```json
{
  "meta": {
    "epic_id": "<EPIC_ID>",
    "generated_at": "<ISO timestamp>",
    "total_requirements": N,
    "covered": M,
    "partially_covered": P,
    "not_covered": Q,
    "coverage_pct": X,
    "risk_level": "Critical|High|Medium|Low"
  },
  "stories": [
    {
      "story_key": "<KEY>",
      "story_title": "...",
      "requirements": [
        {
          "id": "AC-1",
          "text": "...",
          "type": "functional",
          "status": "covered|partial|not_covered",
          "test_cases": ["TC-SMPP1235-001"],
          "gap": null
        }
      ]
    }
  ],
  "gaps": [
    {
      "gap_id": "GAP-1",
      "story_key": "<KEY>",
      "requirement_id": "FR-3",
      "requirement_text": "...",
      "status": "not_covered",
      "risk": "High",
      "suggested_test_title": "...",
      "suggested_approach": "..."
    }
  ]
}
```

---

## Step 9 — Print Summary

```
══════════════════════════════════════════════════════
  Coverage Review Complete
  Epic         : <EPIC_ID> — <epic_summary>
  Stories      : <N> reviewed
  Requirements : <total> extracted
  Coverage     : <M> covered, <P> partial, <Q> not covered (<X>%)
  Risk Level   : <Critical|High|Medium|Low>
  Gaps         : <total gaps> (<N_crit> critical, <N_high> high)
  Report       : jira-tc/<EPIC_ID>/coverage-report.md
══════════════════════════════════════════════════════
```

If risk level is Critical or High, print:
```
⚠ ACTION REQUIRED: <N> critical/high-risk gaps found.
Review coverage-report.md and add missing test cases before TestRail upload.
To regenerate test cases with gap remediation: /speckit-jira-tc-generate <EPIC_ID>
```

---

## Operating Principles

**Re-fetch authoritative content.** Always re-fetch the Jira stories from the source rather than relying solely on the JSON file's stored content. Story descriptions may have changed since test generation.

**Only flag real gaps.** A gap is missing coverage for something the story explicitly says. Do not flag missing tests for behaviors the story does not mention.

**Traceability over completeness.** A test case that is hard to trace to a requirement does not count as covering it. Partial credit (`⚠ Partial`) is given when coverage is ambiguous.

**Gap quality over quantity.** Provide actionable, specific suggested test titles and approaches. Vague gap descriptions like "add more tests" are not acceptable.

**Tables are first-class requirements.** Every table row that specifies a rule is a requirement. Coverage for table-sourced requirements should be verified most carefully, as these are easy to miss.
