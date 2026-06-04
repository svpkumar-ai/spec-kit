---
name: "speckit-spec-tc-generate"
description: "Generate comprehensive end-to-end user-flow test cases from spec.md, product specification, and UX specification files. Outputs test-cases-draft.md and test-cases.json in the feature's qa/ directory for human review before TestRail upload."
argument-hint: "[--child <ID>] [--format markdown|json|both] [--source-product <path>] [--source-ux <path>]"
compatibility: "Requires spec-kit project structure with .specify/ directory and a feature spec.md"
metadata:
  author: "speckit-qa"
  source: "templates/commands/qa-generate.md"
user-invocable: true
disable-model-invocation: false
---

## User Input

```text
$ARGUMENTS
```

You **MUST** parse and honour user input before proceeding (if not empty):
- `--child <ID>`: process only the child spec whose section heading contains `<ID>` (e.g. `C1`, `Child 1`, `CHILD SPEC 1`)
- `--format markdown|json|both`: output format (default: `both`)
- `--source-product <path>`: explicit path to the product specification markdown file
- `--source-ux <path>`: explicit path to the UX specification markdown file

## Pre-Execution Checks

**Check for extension hooks (before qa-generate)**:
- Check if `.specify/extensions.yml` exists in the project root.
- If it exists, read it and look for entries under the `hooks.before_qa_generate` key.
- If the YAML cannot be parsed or is invalid, skip hook checking silently and continue.
- Filter out hooks where `enabled` is explicitly `false`. Treat hooks without an `enabled` field as enabled by default.
- For each remaining hook, do **not** attempt to interpret or evaluate hook `condition` expressions:
  - If the hook has no `condition` field, or it is null/empty, treat the hook as executable.
  - If the hook defines a non-empty `condition`, skip the hook and leave condition evaluation to the HookExecutor.
- When constructing slash commands from hook command names, replace dots (`.`) with hyphens (`-`). For example, `speckit.git.commit` → `/speckit-git-commit`.
- For each executable hook, output based on its `optional` flag:
  - **Optional hook** (`optional: true`):
    ```
    ## Extension Hooks
    **Optional Pre-Hook**: {extension}
    Command: `/{command}`
    Description: {description}
    Prompt: {prompt}
    To execute: `/{command}`
    ```
  - **Mandatory hook** (`optional: false`):
    ```
    ## Extension Hooks
    **Automatic Pre-Hook**: {extension}
    Executing: `/{command}`
    EXECUTE_COMMAND: {command}
    Wait for the result of the hook command before proceeding.
    ```
- If no hooks are registered or `.specify/extensions.yml` does not exist, skip silently.

## Goal

Generate comprehensive **end-to-end user-flow test cases** for every child spec / user story in the current feature. Each test case represents a complete multi-step user goal — never a single UI element check. Output is written to the feature's `qa/` directory for QA review and optional TestRail upload via `/speckit-qa-testrail`.

## Execution Steps

### 1. Resolve Feature Directory & Parse Arguments

Run `.specify/scripts/bash/check-prerequisites.sh --json` once from repo root and parse the JSON output for `FEATURE_DIR`. If the script is unavailable, fall back to reading `.specify/feature.json` for the current feature path.

For single quotes in args: use escape syntax `'I'\''m Groot'` or double quotes.

Derive:
- `SPEC_FILE` = `FEATURE_DIR/spec.md`
- `QA_DIR`    = `FEATURE_DIR/qa/`
- `DRAFT_OUT` = `FEATURE_DIR/qa/test-cases-draft.md`
- `JSON_OUT`  = `FEATURE_DIR/qa/test-cases.json`

Create `QA_DIR` if it does not exist.

Abort with a clear error message if `spec.md` is missing; instruct the user to run `/speckit-specify` first.

### 2. Locate Source Specification Files

Source specs enrich test generation with acceptance criteria, Figma frame references, and UX behaviour detail beyond what spec.md alone contains.

**Search order (stop at first match per type):**

*Product spec:*
1. Value from `--source-product` argument (if provided).
2. Any `product_specifications_*.md` in the same directory as `spec.md`.
3. Any `product_specifications_*.md` in the feature's parent or project root.
4. Any file whose name contains `product_spec` or `product-spec` in the project.

*UX spec:*
1. Value from `--source-ux` argument (if provided).
2. Any `UX_specifications_*.md` or `ux_specifications_*.md` alongside `spec.md`.
3. Same breadth as product spec search, looking for `ux_spec` or `ux-spec`.

Report found paths (or "not found — proceeding with spec.md only") before continuing.

### 3. Build Cross-Spec Epic Context

Read ALL of:
- `spec.md` (full)
- Product spec (if found) — specifically the Master Spec summary, child spec summaries, and every child spec's Acceptance Criteria block
- UX spec (if found) — specifically component specifications (§3), edge cases (§8), and user flows (§4)

From this combined reading, construct an **epic context map**:

```
EPIC OVERVIEW
  Title   : <feature name from spec.md>
  Goal    : <one paragraph summary from Master Spec>
  Children: <ordered list of child spec IDs and their one-line summaries>

CROSS-SPEC FLOW GUIDANCE:
  Identify which children hand off state to or receive state from adjacent children.
  Note key shared entities: patient lifecycle states, milestone selection events,
  content access patterns, RBAC roles.
```

This context is passed into every child's test generation step to anchor cross-story E2E flows.

### 4. Identify Child Specs

Parse the combined spec context to identify child specs / user stories. Accept any of these patterns:
- `# CHILD SPEC N:` or `## Child N` or `### Child Spec N` headings in product spec
- `### User Story N` headings in spec.md
- Sections in spec.md that correspond to independent deliverables

Build a list: `[{ id, heading, summary, acceptance_criteria, ux_references }]`.

If `--child <ID>` argument is provided, filter the list to that one child only.

Report the child list before generating.

### 5. Per-Child Priority Determination

For each child, determine a **base TestRail priority** using the following AI judgment rules (do not ask the user):

Apply this heuristic based on what the child spec covers:

| Coverage theme | Priority |
|---|---|
| Security, authentication, RBAC, PII exposure, access control, audit logging, data integrity | 4 — Critical |
| Core user journey, essential portal function, primary role workflow, lifecycle-gating | 3 — High |
| Standard UI feature, supporting content rendering, normal business flow | 2 — Medium |
| Cosmetic behaviour, motion/animation, optional/nice-to-have interaction | 1 — Low |

Also consider the Jira-priority-equivalent language in the spec ("P1", "blocker", "critical").

Report: `Child N → Priority: <label> (reason: <one sentence>)`

### 6. Per-Child Test Case Generation

For **each child spec**, generate **5–10 test cases** following the methodology below. Apply the same judgment and rigour used by a senior QA engineer who has read the full product and UX spec.

---

#### METHODOLOGY — READ CAREFULLY BEFORE GENERATING

**Rule 1 — Complete User Flows Only.**
Every test case MUST represent a multi-step user goal. Minimum 4 steps, maximum 10.
"Verify button is visible" is **FORBIDDEN** as a standalone test case.

**Rule 2 — Step Structure.**
Each step = one user action + one observable system response.
Bad:  `action: "Click Save"` / `expected: ""`
Good: `action: "Click Save button"` / `expected: "Spinner replaces button label; after success, toast 'Note saved' appears and input clears"`

**Rule 3 — Derive from Acceptance Criteria, Not Just Titles.**
Read every Gherkin Given/When/Then block and every bullet in the AC. A test case must exercise a specific AC scenario — not paraphrase the child's summary title.

**Rule 4 — Use UX Spec for Fidelity.**
Reference actual screen names, field labels, button text, error messages, status chip colors, and role names exactly as named in the UX spec (§3). For example: use `"Engagement data may be delayed"` badge text, not "engagement warning".

**Rule 5 — Cross-Spec E2E Flows.**
Include at least **1–2 cross-spec E2E test cases per child** that:
- Start from a prior child's end state as precondition (e.g. "Milestone menu shows 'In progress' chip — Child 1 complete")
- Exercise the current child's functionality
- Verify the handoff into the next child or a downstream effect

**Rule 6 — Validation Inside Steps.**
Error messages, toast notifications, state-change animations, and ARIA announcements belong inside step `expected` fields — not as separate test cases.

**Rule 7 — Coverage Depth by Priority.**
- Critical (4): All flows — happy paths, every edge case, every error state, permission boundaries, data-validation extremes, idempotency.
- High (3): Main happy paths, key error/edge cases, permission-related flows, cross-spec transitions.
- Medium (2): Main happy paths, most important error scenario, key cross-spec handoffs.
- Low (1): Primary happy path and critical cross-spec dependencies only.

**Rule 8 — Title from User Goal.**
Titles derive from the **user's goal**, not the UI element name.
Bad:  `"Test the Save button"`
Good: `"Educator saves a coaching note for the selected milestone"`

**Rule 9 — Priority Varies Per Test Case.**
Do NOT assign the same priority_id to every test case in a child. A child with base High priority may have individual Critical test cases (RBAC, audit log) and Medium ones (animation, cosmetic label). Calibrate per scenario risk.

**Rule 10 — Test Types.**
Assign one of: `positive` · `negative` · `edge_case` · `permission` · `e2e_cross_story`

---

#### Output shape per test case (internal model):

```json
{
  "id": "TC-<CHILD_ID>-<NNN>",
  "title": "...",
  "objective": "One sentence — the user goal validated by this test",
  "preconditions": "Comma-separated setup; reference prior child state where applicable",
  "steps": [
    { "action": "...", "expected": "..." }
  ],
  "test_type": "positive|negative|edge_case|permission|e2e_cross_story",
  "priority_id": 1|2|3|4,
  "child_ref": "C<N>",
  "spec_refs": ["FR-NN", "NFR-NN", "AC line text snippet"]
}
```

### 7. Write Markdown Draft (test-cases-draft.md)

Write `DRAFT_OUT` using the qa-test-cases-template if it exists at `.specify/templates/qa-test-cases-template.md`, otherwise use the structure below.

```markdown
# QA Test Cases — [Feature Name]
**Feature Directory**: [FEATURE_DIR]
**Generated**: [TIMESTAMP]
**Source specs**: [list of source files used]
**Status**: DRAFT — Review before uploading to TestRail

---
## Summary

| Child Spec | Test Cases | Priority Distribution |
|---|---|---|
| C1: ... | N | Critical: n, High: n, Medium: n, Low: n |

---
## [CHILD_ID]: [Child Spec Title]

> **Base Priority**: [label] · **Jira/Story Refs**: [any]
> **Acceptance Criteria source**: [product spec section]

### TC-[ID]-001: [Title]

| Field | Value |
|---|---|
| **Objective** | ... |
| **Type** | positive/negative/edge_case/permission/e2e_cross_story |
| **Priority** | Critical / High / Medium / Low |
| **Preconditions** | ... |
| **Spec Refs** | FR-XX, NFR-XX |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | ... | ... |
| 2 | ... | ... |

---
```

Repeat for every test case and every child.

### 8. Write JSON File (test-cases.json)

Write `JSON_OUT` with the structure:

```json
{
  "meta": {
    "feature": "<feature name>",
    "feature_dir": "<FEATURE_DIR>",
    "generated_at": "<ISO timestamp>",
    "source_specs": ["<paths>"],
    "status": "draft",
    "testrail_suite_name": "<feature name> — Auto-Generated Test Suite"
  },
  "children": [
    {
      "id": "C1",
      "title": "...",
      "base_priority_id": 3,
      "test_cases": [ { ...TC object... } ]
    }
  ]
}
```

Skip JSON output if `--format markdown` was specified.
Skip markdown output if `--format json` was specified.

### 9. Post-Execution Hooks & Summary Report

**Check for extension hooks (after qa-generate)**:
Follow the same hook-checking logic as the Pre-Execution Checks, but look under `hooks.after_qa_generate`.

Print a summary:

```
══════════════════════════════════════════════════════
  QA Test Case Generation Complete
  Feature      : <name>
  Children     : <N> processed
  Test Cases   : <total> generated
  Draft file   : qa/test-cases-draft.md
  JSON file    : qa/test-cases.json
  Next step    : Review the draft, then run /speckit-qa-testrail to upload
══════════════════════════════════════════════════════
```

## Operating Principles

**Spec-driven, not assumption-driven.** Every test case must trace to at least one Acceptance Criteria item, Functional Requirement, or UX Spec behaviour. Do not invent scenarios that have no basis in the source documents.

**QA voice.** Write steps and expected results as a QA engineer would — concrete, role-aware, referencing actual UI labels and API field names from the specs. Avoid vague language ("verify it works", "check the output").

**Token efficiency.** Load only the sections of source specs needed per child. Do not include raw spec text in output. Summarise, synthesise, and generate.

**Non-destructive.** If `test-cases-draft.md` already exists, ask the user whether to overwrite or append before writing. If the user is not present (non-interactive), append with a datestamped header.

**Graceful degradation.** If source spec files are not found, proceed with spec.md only and note the reduced fidelity in the output header. Never abort due to missing optional files.

**Idempotent IDs.** Test case IDs use `TC-C<child_number>-<3-digit-sequence>` (e.g. `TC-C1-001`). Re-running the skill regenerates all IDs from scratch.
