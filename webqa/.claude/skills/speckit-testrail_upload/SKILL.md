---
name: "speckit-testrail-upload"
description: "Upload reviewed test cases from qa/test-cases.json to TestRail: creates a new suite, one section per child spec, and adds all test cases with correct priorities and step formatting. Requires TESTRAIL_URL, TESTRAIL_EMAIL, TESTRAIL_PASSWORD, TESTRAIL_PROJECT_ID in .env."
argument-hint: "[--suite-id <N>] [--dry-run] [--child <ID>]"
compatibility: "Requires spec-kit project structure with .specify/ directory, qa/test-cases.json, and TestRail credentials in .env"
metadata:
  author: "speckit-qa"
  source: "templates/commands/qa-testrail.md"
user-invocable: true
disable-model-invocation: false
---

## User Input

```text
$ARGUMENTS
```

Parse and honour user input before proceeding:
- `--suite-id <N>`: add sections into an existing TestRail suite instead of creating a new one
- `--dry-run`: validate credentials and print what would be created; do not write to TestRail
- `--child <ID>`: upload only the sections for the specified child spec (e.g. `C3`)
- `--json-path <path>`: use the test-cases.json at the given path instead of the default `FEATURE_DIR/qa/test-cases.json`. Use this when uploading from a Jira-generated test suite (e.g. `jira-tc/SMPP-11889/test-cases.json`).

## Pre-Execution Checks

**Check for extension hooks (before qa-testrail)**:
- Check if `.specify/extensions.yml` exists in the project root.
- If it exists, read it and look for entries under the `hooks.before_qa_testrail` key.
- Apply the same hook resolution and output logic as described in `/speckit-qa-generate`.
- If no hooks exist, skip silently.

## Goal

Upload the reviewed and approved `qa/test-cases.json` artifact to TestRail as a new test suite (or into an existing suite via `--suite-id`). Each child spec becomes a **section**; each test case becomes a **TestRail test case** using the "Test Case (Steps)" template with correct priority, references, and step formatting.

This is the production upload step. Run **after** human review of `test-cases-draft.md`.

## Pre-Upload Validation

Before writing anything to TestRail, validate all of the following:

1. **JSON file exists**: `FEATURE_DIR/qa/test-cases.json` must be present. If missing, instruct user to run `/speckit-qa-generate` first.
2. **JSON is valid**: Parse and validate the top-level shape (`meta`, `children` array). Abort on parse error with the offending line.
3. **Status check**: If `meta.status` is `"draft"` and `--dry-run` is NOT set, warn the user:
   ```
   ⚠️  test-cases.json status is "draft". Have you reviewed test-cases-draft.md?
   Set meta.status to "reviewed" in the JSON to suppress this warning, or pass --dry-run.
   Continue anyway? (yes/no)
   ```
   Wait for explicit "yes" before proceeding. If non-interactive, abort with exit code 1.
4. **Credentials**: Confirm that `TESTRAIL_URL`, `TESTRAIL_EMAIL`, `TESTRAIL_PASSWORD`, and `TESTRAIL_PROJECT_ID` are available (from `.env` or environment). If any are missing, list them and abort.
5. **Connectivity**: Attempt a lightweight TestRail API call (`GET /index.php?/api/v2/get_project/{project_id}`) to verify connectivity and credentials before any write operation.

## Execution Steps

### 1. Resolve Feature Directory & Load JSON

**If `--json-path <path>` was provided:**
- Use `<path>` directly as the location of `test-cases.json`. Skip the prerequisites script.
- Set `FEATURE_DIR` to the parent directory of the provided path (e.g. for `jira-tc/SMPP-11889/test-cases.json`, `FEATURE_DIR = jira-tc/SMPP-11889`).

**Otherwise:**
- Run `.specify/scripts/bash/check-prerequisites.sh --json` and parse for `FEATURE_DIR`.
- Load and parse `FEATURE_DIR/qa/test-cases.json`.

Load and parse the resolved `test-cases.json` path.

### 2. Resolve TestRail Suite

**If `--suite-id` is provided:**
- Verify the suite exists via `GET /index.php?/api/v2/get_suite/{suite_id}`.
- Print: `Using existing suite ID {suite_id}: "{suite_name}"`.

**Otherwise — search for existing suite:**
- Call `GET /index.php?/api/v2/get_suites/{project_id}`.
- Look for a suite whose name starts with the same feature name prefix (match: `meta.testrail_suite_name` prefix or exact).
- If found: prompt user: `Found existing suite "{name}" (ID {id}). Reuse it? (yes/no)`.
  - yes → use it; no → create a new one.
- If not found: create a new suite using `meta.testrail_suite_name` as the name and the following description:
  ```
  Feature: {meta.feature}
  Feature Dir: {meta.feature_dir}
  Generated: {meta.generated_at}
  Source specs: {meta.source_specs joined by ", "}

  Auto-generated user-flow test cases from product specification and UX specification.
  Each section corresponds to one child spec / user story.
  Uploaded via /speckit-qa-testrail.
  ```

### 3. Upload Sections & Test Cases

For each child in `children` (filtered by `--child` if provided):

**a. Create section:**
```
POST /index.php?/api/v2/add_section/{project_id}
{
  "suite_id": <suite_id>,
  "name": "{child.id}: {child.title}",
  "description": "Child spec: {child.id} | Base Priority: {priority_label} | Spec refs: {child.spec_refs}"
}
```

**b. For each test case in child.test_cases:**

Map `priority_id` directly to TestRail priority IDs:
| JSON priority_id | TestRail priority_id | Label |
|---|---|---|
| 1 | 1 | Low |
| 2 | 2 | Medium |
| 3 | 3 | High |
| 4 | 4 | Critical |

Map `test_type` to TestRail `type_id`:
| test_type | type_id |
|---|---|
| positive | 6 (Functional) |
| negative | 6 (Functional) |
| edge_case | 6 (Functional) |
| permission | 6 (Functional) |
| e2e_cross_story | 6 (Functional) |
| smoke | 11 (Smoke & Sanity) |

Build `custom_preconds` from:
```
Objective: {tc.objective}
Preconditions: {tc.preconditions}
Test Type: {tc.test_type}
Spec Refs: {tc.spec_refs joined by ", "}
```

Build `custom_steps_separated` array:
```json
[
  { "content": "{step.action}", "expected": "{step.expected}" }
]
```

POST to `add_case`:
```
POST /index.php?/api/v2/add_case/{section_id}
{
  "title": "{tc.title}",
  "template_id": 2,
  "type_id": <mapped>,
  "priority_id": <mapped>,
  "refs": "{tc.child_ref}",
  "custom_automation_type": 0,
  "custom_preconds": "...",
  "custom_steps_separated": [...]
}
```

Print progress per case: `  ✓ TC-{id}: {title}`

**c. Rate limiting:** sleep 100 ms between case uploads. On HTTP 429, retry after the `Retry-After` header value (or 5 s default).

**d. On any API error:** print `  ✗ TC-{id}: {error_message}` and continue with remaining cases. Collect failures for the summary.

### 4. Update JSON Status

After successful upload (not dry-run), update `meta.status` from `"reviewed"` → `"uploaded"` and add `meta.testrail_suite_id` and `meta.uploaded_at` to the JSON file.

### 5. Dry-Run Mode

If `--dry-run` is active:
- Print the full upload plan (suite name, sections, case titles, priorities) without calling any TestRail write APIs.
- Print `DRY RUN COMPLETE — no changes made to TestRail.`

### 6. Post-Execution Hooks & Summary

**Check for extension hooks (after qa-testrail)**:
Follow the same hook-checking logic, looking under `hooks.after_qa_testrail`.

Print summary:

```
══════════════════════════════════════════════════════
  TestRail Upload Complete
  Suite ID     : <id>
  Suite URL    : {TESTRAIL_URL}/index.php?/suites/view/<id>
  Sections     : <N> created
  Cases added  : <success_count>
  Failures     : <failure_count>
  Next step    : Open the suite URL to verify and create a test run
══════════════════════════════════════════════════════
```

If there were failures, list them after the summary box with error details.

## Operating Principles

**Human-in-the-loop by default.** The draft status check and the explicit "reviewed" gate exist to prevent unreviewed AI output from populating TestRail directly. Never suppress these gates without explicit user opt-in.

**Idempotency awareness.** This skill does not attempt to de-duplicate against existing TestRail cases. Running it twice creates duplicate cases. If the user wants to update existing cases, they must use `--suite-id` and manually manage duplicates in TestRail.

**Non-destructive on error.** Never delete or modify an existing TestRail suite or section. Only appends new sections and cases.

**Credentials security.** Never print `TESTRAIL_PASSWORD` or `TESTRAIL_TOKEN` in output. Mask as `***`.

**Graceful degradation.** If `flow_test_case_generator.py` is present in the project root and the Python environment is available, this skill may optionally delegate the TestRail API calls to it using `python flow_test_case_generator.py --mode stories --stories <keys>`. Prefer direct REST calls if the Python dependency is not installed.
