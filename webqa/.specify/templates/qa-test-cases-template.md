# QA Test Cases — [FEATURE NAME]

**Feature Directory**: `[FEATURE_DIR]`
**Generated**: [TIMESTAMP]
**Source specs**:
- Product Spec: [PRODUCT_SPEC_PATH]
- UX Spec: [UX_SPEC_PATH]
- Feature Spec: [SPEC_MD_PATH]

**Status**: `DRAFT` — Review carefully before running `/speckit-qa-testrail`

> **How to use this file**
> 1. Read each test case against the acceptance criteria in the source specs.
> 2. Edit steps, expected results, priorities, or preconditions as needed.
> 3. Remove test cases that are out of scope or duplicates.
> 4. Add missing scenarios by following the step-format convention.
> 5. When satisfied, change `meta.status` in `test-cases.json` from `"draft"` → `"reviewed"`.
> 6. Run `/speckit-qa-testrail` to upload to TestRail.

---

## Summary

| Child Spec | # Cases | Critical | High | Medium | Low |
|---|---|---|---|---|---|
| [C1: Title] | N | n | n | n | n |
| [C2: Title] | N | n | n | n | n |
| **Total** | **N** | **n** | **n** | **n** | **n** |

---

<!--
  ============================================================================
  TEMPLATE INSTRUCTIONS (remove this block when populating):

  For each child spec, create a section using the pattern below.
  - One H2 heading per child spec
  - One H3 heading per test case (ID format: TC-C<N>-<NNN>)
  - Every test case requires: Objective, Type, Priority, Preconditions, Spec Refs, Steps table
  - Steps table: # | User Action | Expected Result
  - Priority labels: Critical / High / Medium / Low
  - Type values: positive | negative | edge_case | permission | e2e_cross_story

  Test case IDs are stable: TC-C1-001 always refers to the same scenario.
  Do not renumber existing IDs when adding new ones — append at the end.
  ============================================================================
-->

---

## [C1]: [Child Spec 1 Title]

> **Base Priority**: [High/Medium/etc.] · **AC Source**: Product Spec §Child Spec 1

### TC-C1-001: [User-Goal-Oriented Title]

| Field | Value |
|---|---|
| **Objective** | [One sentence — what user goal does this test validate?] |
| **Type** | positive |
| **Priority** | High |
| **Preconditions** | [Comma-separated setup; reference prior child state where relevant] |
| **Spec Refs** | [FR-01, NFR-02, AC: "Given ... Then ..."] |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | [Concrete user action with role and screen context] | [Observable system response — UI, API, state change] |
| 2 | [Next action] | [Next expected result] |
| 3 | [Continue for 4–10 steps] | [...] |

---

### TC-C1-002: [Title]

| Field | Value |
|---|---|
| **Objective** | [...] |
| **Type** | negative |
| **Priority** | Medium |
| **Preconditions** | [...] |
| **Spec Refs** | [...] |

**Steps:**

| # | User Action | Expected Result |
|---|---|---|
| 1 | [...] | [...] |

---

<!-- Repeat TC blocks for each test case and each child spec -->

---

## [C2]: [Child Spec 2 Title]

> **Base Priority**: [...] · **AC Source**: Product Spec §Child Spec 2

<!-- Add test cases here following the same pattern -->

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
| `edge_case` | Boundary or unusual condition — lifecycle state extremes, empty states, stale data |
| `permission` | RBAC/role-based access — verifies correct visibility per role |
| `e2e_cross_story` | Spans multiple child specs — preconditions from a prior child, effects into a later child |
