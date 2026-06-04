---
name: "speckit-spec-tc-coverage"
description: "Review test case coverage against all requirements in spec.md, product spec, and UX spec for the current feature. Re-reads source spec files, maps every requirement to test cases, identifies gaps, and writes a detailed coverage report. Run after /speckit-spec-tc-generate."
argument-hint: "[--child <ID>] [--format markdown|json|both]"
compatibility: "Requires spec-kit project structure with .specify/ directory and qa/test-cases.json (run /speckit-spec-tc-generate first)."
metadata:
  author: "speckit-qa"
  source: "skills/speckit-spec-tc-coverage"
user-invocable: true
disable-model-invocation: false
---

## User Input

```text
$ARGUMENTS
```

Parse user input **before** proceeding:

- **`--child <ID>`**: Limit the coverage review to a single child spec (e.g. `C1`, `Child 1`).
- **`--format markdown|json|both`**: Output format. Default: `both`.

---

## Goal

Produce a **requirements coverage report** that maps every explicitly stated requirement in the feature's spec files to test cases in `qa/test-cases.json`. For each requirement not covered — or only partially covered — emit a gap entry with actionable remediation guidance.

The report must reflect **only what is explicitly stated in the spec files**. Do not flag gaps for behavior that is not stated in those documents.

---

## Step 1 — Resolve Feature Directory & Load Inputs

Run `.specify/scripts/bash/check-prerequisites.sh --json` once from the repo root and parse the JSON output for `FEATURE_DIR`. If the script is unavailable, fall back to reading `.specify/feature.json`.

Derive paths:
- `SPEC_FILE`   = `FEATURE_DIR/spec.md`
- `QA_DIR`      = `FEATURE_DIR/qa/`
- `TC_JSON`     = `FEATURE_DIR/qa/test-cases.json`
- `REPORT_MD`   = `FEATURE_DIR/qa/coverage-report.md`
- `REPORT_JSON` = `FEATURE_DIR/qa/coverage-report.json`

Check that `TC_JSON` exists. If missing, abort:
```
Error: FEATURE_DIR/qa/test-cases.json not found.
Run /speckit-spec-tc-generate first.
```

Load and parse `TC_JSON`. Validate shape: must have `meta` and `children` array. Abort on parse error.

Print: `Coverage Review: <meta.feature> | Test cases loaded: <total TC count>`

---

## Step 2 — Locate and Re-read Source Spec Files

Re-read ALL spec files that were used during test generation. Do not rely on any content cached in `test-cases.json`.

**Search order (stop at first match per type):**

*Product spec:*
1. Any `product_specifications_*.md` in the same directory as `spec.md`.
2. Any `product_specifications_*.md` in the feature's parent or project root.
3. Any file whose name contains `product_spec` or `product-spec` in the project.

*UX spec:*
1. Any `UX_specifications_*.md` or `ux_specifications_*.md` alongside `spec.md`.
2. Same breadth as product spec search, looking for `ux_spec` or `ux-spec`.

Report: `Spec files: spec.md ✓ | product spec: <path or "not found"> | UX spec: <path or "not found">`

If `--child <ID>` is provided, extract requirements only from sections relevant to that child spec.

---

## Step 3 — Extract All Explicit Requirements

For each child spec in `children` (or the single child if `--child` was given), extract **all explicit requirements** from the spec files. A requirement is any item explicitly stated that defines what the software must do or how it must behave.

### Requirement Sources (in priority order)

**Source A — Acceptance Criteria Blocks (product spec)**
Look for headings or bold labels such as "Acceptance Criteria:", "AC:", "Acceptance:", "Definition of Done:" under each child spec section in the product spec. Extract every bullet/line as a separate requirement. Label them `AC-<N>`.

**Source B — Functional Requirements (product spec / spec.md)**
Extract every numbered or bulleted item prefixed with `FR-` in source files. Preserve the original ID (e.g. `FR-01`). For bulleted functional behavior descriptions without an `FR-` prefix, assign sequential labels `FR-<N>` starting after the last explicit FR number.

**Source C — Non-Functional Requirements**
Extract every `NFR-` labeled item. Preserve original IDs.

**Source D — Given/When/Then Blocks**
Extract every `Given`, `When`, `Then`, `And` clause as a separate requirement. Label them `GWT-<N>`.

**Source E — UX Spec Behaviours**
Extract every described component state, error message, empty state, animation, badge/chip label, button text, or field constraint from the UX spec (§3 Component Specifications, §4 User Flows, §8 Edge Cases). Label them `UX-<N>`.

**Source F — Tables**
Extract every row in every table in any spec file that defines a rule, field constraint, permission, role, or behavior. Label them `TBL-<table_N>-ROW-<row_N>`.

**Source G — Edge Cases Section**
If the UX spec has an explicit edge case section (§8 or similar), extract every listed edge case as a requirement. Label them `EDGE-<N>`.

Do NOT generate requirements for section headings, prose summaries, or illustrative examples that do not define concrete behavior. Note unfetchable external URLs as `⚠ Content not fetched: <URL>` in the report.

---

## Step 4 — Build Requirements Registry

For each child, build a requirements registry:

```json
{
  "child_id": "C1",
  "child_title": "<title>",
  "requirements": [
    {
      "id": "AC-1",
      "source": "acceptance_criteria",
      "text": "<exact text of the requirement>",
      "source_file": "<spec file path>",
      "type": "functional|validation|permission|ui|data|e2e|nfr"
    }
  ]
}
```

Classify each requirement type:
- `functional` — what a user can do or what the system does
- `validation` — field validation, error messages, input constraints
- `permission` — role-based access, visibility, restrictions
- `ui` — specific label text, component state, visual element (from UX spec)
- `data` — data format, field values, table content
- `e2e` — cross-child flow or dependency
- `nfr` — non-functional: performance, accessibility, logging, audit

Print: `  Child <ID>: <N> requirements extracted`

---

## Step 5 — Map Test Cases to Requirements

For each requirement in the registry, scan every test case in the corresponding child's `test_cases` array (and all children's test cases for `e2e` requirements).

A test case **covers** a requirement if **any** of the following is true:
1. The requirement's `id` (e.g. `FR-01`, `AC-1`) appears verbatim in the test case's `spec_refs` array.
2. The requirement text appears as a substring (case-insensitive) in any item of the test case's `spec_refs` array.
3. The test case's `steps[].action` or `steps[].expected` text contains the requirement's key phrase (extract the most specific 5–10 word phrase from the requirement and search for it).
4. The test case `objective` or `title` directly paraphrases the requirement's primary intent.

Coverage status categories:
- **Covered** — at least one test case satisfies one of the above conditions
- **Partially Covered** — a test case touches the requirement but does not exercise all conditions (e.g. tests happy path but not the specific error state the requirement describes)
- **Not Covered** — no test case maps to this requirement

For partial coverage, note which condition of the requirement is missing.

---

## Step 6 — Calculate Coverage Metrics

Compute per-child and overall metrics:

```
Per-child:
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
  nfr:          ...

Overall feature:
  total_requirements:    N
  coverage_pct:          X%
  gap_count:             (not_covered + partially_covered)
  risk_level:            Critical | High | Medium | Low
```

Risk level:
- `Critical` — any Critical-priority child has uncovered AC items, OR coverage < 60%
- `High` — coverage between 60–80%, OR any `permission` or `nfr` requirement is uncovered
- `Medium` — coverage between 80–95%
- `Low` — coverage ≥ 95%

---

## Step 7 — Generate Gap Entries

For each uncovered or partially-covered requirement, generate a gap entry:

```markdown
### GAP-<N>: <Child ID> — <Requirement ID>

| Field | Value |
|---|---|
| **Child Spec** | <Child ID>: <child title> |
| **Requirement** | <requirement ID> (<type>) |
| **Requirement Text** | "<exact text>" |
| **Source** | <spec file path> |
| **Coverage Status** | Not Covered / Partially Covered |
| **Partial Gap** | <what aspect is missing, if partial> |
| **Risk** | Critical / High / Medium / Low |
| **Suggested Test Case Title** | "<descriptive title for the missing TC>" |
| **Suggested Approach** | <1–2 sentence description of what to test and how> |
```

Prioritize gaps: permission and nfr first, then functional, then validation, ui, data, e2e.

---

## Step 8 — Write Coverage Report (Markdown)

Write `REPORT_MD` (`FEATURE_DIR/qa/coverage-report.md`):

```markdown
# Test Coverage Report — <meta.feature>
**Feature Directory**: <FEATURE_DIR>
**Generated**: <ISO timestamp>
**Test Cases Source**: qa/test-cases.json
**Source Specs**: <list of spec files read>

---

## Executive Summary

| Metric | Value |
|---|---|
| Total Child Specs | N |
| Total Requirements Extracted | N |
| Requirements Covered | N (X%) |
| Requirements Partially Covered | N (Y%) |
| Requirements Not Covered | N (Z%) |
| Overall Coverage | X% |
| **Risk Level** | Critical / High / Medium / Low |

---

## Coverage by Child Spec

| Child | Title | Requirements | Covered | Partial | Not Covered | Coverage % |
|---|---|---|---|---|---|---|
| C1 | ... | N | M | P | Q | X% |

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
| NFR | ... | ... | ... | ... | ... |

---

## Full Requirements Traceability Matrix

<For each child>:

### <Child ID>: <Child Title>

| Requirement | Text | Type | Status | Test Case(s) |
|---|---|---|---|---|
| FR-01 | "..." | functional | ✅ Covered | TC-C1-001, TC-C1-003 |
| AC-2 | "..." | validation | ⚠ Partial | TC-C1-002 (happy path only) |
| UX-3 | "..." | ui | ❌ Not Covered | — |

---

## Gaps and Remediation

<total gap count> gaps identified. <N> critical, <M> high, <P> medium, <Q> low.

<gap entries from Step 7, ordered by risk>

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

## Step 9 — Write JSON Coverage Report (if `--format json` or `both`)

Write `REPORT_JSON` (`FEATURE_DIR/qa/coverage-report.json`):

```json
{
  "meta": {
    "feature": "<meta.feature>",
    "feature_dir": "<FEATURE_DIR>",
    "generated_at": "<ISO timestamp>",
    "source_specs": ["<paths>"],
    "total_requirements": N,
    "covered": M,
    "partially_covered": P,
    "not_covered": Q,
    "coverage_pct": X,
    "risk_level": "Critical|High|Medium|Low"
  },
  "children": [
    {
      "child_id": "C1",
      "child_title": "...",
      "requirements": [
        {
          "id": "FR-01",
          "text": "...",
          "type": "functional",
          "status": "covered|partial|not_covered",
          "test_cases": ["TC-C1-001"],
          "gap": null
        }
      ]
    }
  ],
  "gaps": [
    {
      "gap_id": "GAP-1",
      "child_id": "C1",
      "requirement_id": "UX-3",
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

## Step 10 — Print Summary

```
══════════════════════════════════════════════════════
  Coverage Review Complete
  Feature      : <meta.feature>
  Children     : <N> reviewed
  Requirements : <total> extracted
  Coverage     : <M> covered, <P> partial, <Q> not covered (<X>%)
  Risk Level   : <Critical|High|Medium|Low>
  Gaps         : <total gaps> (<N_crit> critical, <N_high> high)
  Report       : qa/coverage-report.md
══════════════════════════════════════════════════════
```

If risk level is Critical or High, print:
```
⚠ ACTION REQUIRED: <N> critical/high-risk gaps found.
Review qa/coverage-report.md and add missing test cases before TestRail upload.
To regenerate test cases with gap remediation: /speckit-spec-tc-generate
```

---

## Operating Principles

**Re-read authoritative sources.** Always re-read spec files from disk rather than relying solely on content stored in `test-cases.json`. Specs may have changed since test generation.

**Only flag real gaps.** A gap is missing coverage for something the spec explicitly states. Do not flag missing tests for behaviors the spec does not mention.

**Traceability over completeness.** A test case that is hard to trace to a requirement does not count as covering it. Partial credit (`⚠ Partial`) is given when coverage is ambiguous or only the happy path is exercised.

**Gap quality over quantity.** Provide actionable, specific suggested test titles and approaches. Vague gap descriptions like "add more tests" are not acceptable.

**Tables are first-class requirements.** Every table row that specifies a rule is a requirement. Coverage for table-sourced requirements should be verified most carefully, as these are easy to miss.

**UX spec fidelity matters.** Requirements extracted from the UX spec (exact label text, chip colors, error message wording) are real requirements. A test case that exercises the flow but never asserts the specific UI label is only a partial cover.
