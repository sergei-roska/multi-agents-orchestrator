---
name: dor-validator
description: Evaluates and gates incoming sprint backlog items against the Definition of Ready (DoR), verifying acceptance criteria completeness, dependency resolution, architectural contract alignment, and point sizing.
---

# Definition of Ready Validator (dor-validator)

## 1. Domain Problem & Scope

### 1.1. Context & Backlog Ingestion Failure Modes
When agile multi-agent delivery teams admit feature tickets into sprint backlogs without formal readiness gates, development velocity collapses due to incomplete requirements. Without deterministic Definition of Ready (DoR) validation:
1. **Unvetted Backlog Admission**: Tickets lacking clear business value or technical bounds enter the sprint, causing developers to pause mid-task to seek clarification.
2. **Orphaned Blocked Dependencies**: Stories depending on unmerged API contracts or unprovisioned infrastructure enter active development, deadlocking downstream workers.
3. **Missing or Incomplete Gherkin Scenarios**: Vague acceptance criteria ("must work reliably") prevent automated QA harness generation and trigger contentious review cycles.
4. **Underspecified Architectural Contracts**: Developer agents write speculative schemas when contracts are not frozen, violating system-wide type safety.
5. **Oversized Ticket Ingestion**: Work items exceeding point limits (> 5 points) slip into execution, causing token exhaustion and context fragmentation.

### 1.2. Scope & Behavioral Boundaries
The `dor-validator` skill provides strict binary pre-sprint admission gating:
- Inspects incoming user stories against the project Definition of Ready checklist.
- Verifies that all required metadata fields (Title, User Story, Role, Story Points, Acceptance Criteria) are non-empty and well-formed.
- Validates that external dependencies (upstream tickets, frozen contracts, third-party adapters) are satisfied or resolved.
- Evaluates Gherkin scenarios for syntactic and semantic completeness (Given/When/Then present and non-empty).
- Emits a deterministic admission verdict (`READY` or `REJECTED`) and blocks unready tickets from entering the active sprint board.

---

## 2. Triggering Conditions & Classification

### 2.1. Positive Triggers
- Sprint planning and backlog grooming sessions executed by `project-manager`.
- Gating tickets transitioning from `BACKLOG` to `TO_DO` / `IN_SPRINT`.
- Intake validation following story slicing (`invest-story-slicer`).
- Explicit keywords: "validate DoR", "Definition of Ready", "check ticket readiness", "gate backlog item", "sprint admission check".

### 2.2. Negative Triggers
- Verifying code diffs against blast radius (delegated to `diff-blast-verifier`).
- Validating ticket completion against Definition of Done (DoD) (delegated to `gherkin-scenario-runner`).
- Slicing monolithic epics into smaller user stories (delegated to `invest-story-slicer`).
- Authoring architectural contracts (delegated to `freeze-contract`).

---

## 3. Invariants & Non-Negotiable Rules

1. **DOR_GATING_BINARY = MANDATORY**: Backlog admission is strictly binary. A ticket is either `READY` (100% checklist passing) or `REJECTED`. Partial or conditional readiness is forbidden. Defect code: `DOR_REJECT_INCOMPLETE`.
2. **COMPLETE_GHERKIN_REQUIRED = MANDATORY**: Every admitted ticket must have at least one valid Given/When/Then acceptance criterion. Prose-only criteria are rejected. Defect code: `DOR_GHERKIN_INVALID`.
3. **DEPENDENCY_CHAIN_RESOLVED = MANDATORY**: All upstream blocking tickets (`blocked_by`) must be in `DONE` status before admission. Defect code: `DOR_DEPENDENCY_UNRESOLVED`.
4. **CONTRACT_ALIGNMENT_VERIFIED = MANDATORY**: Tickets requiring schema mutations or interface implementations must reference an active `CTR-*` frozen contract ID. Defect code: `DOR_CONTRACT_MISSING`.
5. **STORY_POINT_BOUND = MANDATORY**: Admitted tickets must have story points assigned from the set {1, 2, 3, 5}. Any ticket with > 5 points or missing estimation must be rejected. Defect code: `DOR_POINTS_OVER_LIMIT`.
6. **ZERO_TBD_FIELDS = MANDATORY**: Tickets containing placeholder strings ("TBD", "TODO", "N/A", "pending") in acceptance criteria or descriptions are rejected immediately.

---

## 4. Rigid Data Contracts & Schemas

### 4.1. DoR Validation Manifest Schema (`DoRValidationManifest`)
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "DoRValidationManifest",
  "type": "object",
  "required": [
    "validation_id",
    "ticket_id",
    "verdict",
    "checklist_results",
    "blocking_reasons",
    "evaluated_at_utc"
  ],
  "properties": {
    "validation_id": { "type": "string", "format": "uuid" },
    "ticket_id": { "type": "string", "pattern": "^STORY-[0-9]+$" },
    "verdict": { "type": "string", "enum": ["READY", "REJECTED"] },
    "checklist_results": {
      "type": "object",
      "required": [
        "has_business_value",
        "has_valid_user_story",
        "has_gherkin_criteria",
        "has_valid_points",
        "dependencies_resolved",
        "contracts_referenced",
        "zero_placeholders"
      ],
      "properties": {
        "has_business_value": { "type": "boolean" },
        "has_valid_user_story": { "type": "boolean" },
        "has_gherkin_criteria": { "type": "boolean" },
        "has_valid_points": { "type": "boolean" },
        "dependencies_resolved": { "type": "boolean" },
        "contracts_referenced": { "type": "boolean" },
        "zero_placeholders": { "type": "boolean" }
      },
      "additionalProperties": false
    },
    "blocking_reasons": {
      "type": "array",
      "items": { "type": "string" }
    },
    "evaluated_at_utc": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}
```

### 4.2. DoR Defect Report Schema (`DoRDefectReport`)
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "DoRDefectReport",
  "type": "object",
  "required": ["defect_id", "ticket_id", "violation_code", "error_message", "timestamp_utc"],
  "properties": {
    "defect_id": { "type": "string", "format": "uuid" },
    "ticket_id": { "type": "string" },
    "violation_code": {
      "type": "string",
      "enum": [
        "DOR_REJECT_INCOMPLETE",
        "DOR_GHERKIN_INVALID",
        "DOR_DEPENDENCY_UNRESOLVED",
        "DOR_CONTRACT_MISSING",
        "DOR_POINTS_OVER_LIMIT",
        "DOR_PLACEHOLDER_DETECTED"
      ]
    },
    "error_message": { "type": "string" },
    "timestamp_utc": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}
```

---

## 5. Formal Execution Algorithm

### Step 1: Ingest Ticket Metadata
1. Load ticket data structure from Blackboard (`agent-memory`) or issue tracking payload.
2. Initialize `blocking_reasons = []` and checklist boolean flags to `false`.

### Step 2: User Story & Business Value Verification
1. Assert user story follows canonical format: "As a [role], I want [capability] so that [benefit]".
2. Assert business value field explains measurable user or operational impact.
3. Update `has_business_value` and `has_valid_user_story`.

### Step 3: Acceptance Criteria & Gherkin Audit
1. Inspect `acceptance_criteria` list.
2. Verify at least one scenario exists with non-empty `given`, `when`, and `then` clauses.
3. Scan criteria text for placeholder tokens: "TBD", "TODO", "WIP", "later".
4. Update `has_gherkin_criteria` and `zero_placeholders`.

### Step 4: Estimation & Point Sizing Verification
1. Inspect `story_points` field.
2. IF `story_points` in `{1, 2, 3, 5}`:
   - Set `has_valid_points = true`.
3. ELSE:
   - Set `has_valid_points = false`.
   - Append "Story points missing or exceeds maximum limit of 5" to `blocking_reasons`.

### Step 5: Dependency Resolution & Contract Alignment Check
1. Query Blackboard for all tickets listed in `blocked_by`.
2. Assert status of each dependency is `DONE`.
3. IF ticket involves backend routes or payload modifications, verify presence of `contract_id` matching `^CTR-`.
4. Update `dependencies_resolved` and `contracts_referenced`.

### Step 6: Verdict Determination & Admission Gating
1. IF all checklist items are `true`:
   - Set `verdict = "READY"`.
2. ELSE:
   - Set `verdict = "REJECTED"`.
   - Emit `DoRDefectReport`.
3. Construct `DoRValidationManifest`.
4. Persist manifest to Blackboard tagged `["dor-validation", "ticket:<ticket_id>", "verdict:<verdict>"]`.

---

## 6. Concrete Telemetry & Defect Codes

### 6.1. Telemetry Log Markers
- `=== DOR VALIDATOR INITIATED: [ticket_id] ===`
- `[DOR_CHECK] Story format and business value verified for [ticket_id]`
- `[DOR_CRITERIA_CHECK] Acceptance criteria audit: [count] Gherkin scenarios`
- `[DOR_DEP_CHECK] Dependencies: [dep_count] resolved, Contract: [contract_id]`
- `=== DOR VALIDATOR COMPLETED: [ticket_id] Verdict: [READY|REJECTED] ===`
- `[DOR_REJECTION] Blocked admission: [reasons]`

### 6.2. Defect Codes
- `DOR_REJECT_INCOMPLETE`: Ticket missing mandatory fields (description, role, criteria).
- `DOR_GHERKIN_INVALID`: Acceptance criteria lack Given/When/Then structure.
- `DOR_DEPENDENCY_UNRESOLVED`: Upstream ticket dependency not completed.
- `DOR_CONTRACT_MISSING`: Interface modification missing frozen contract reference.
- `DOR_POINTS_OVER_LIMIT`: Story points undefined or exceeds 5 points.
- `DOR_PLACEHOLDER_DETECTED`: Description or criteria contains placeholder markers.

---

## 7. Few-Shot Operational Walkthroughs

### 7.1. Scenario 1: Admitting a Fully Ready Story
**Ticket**: `STORY-101` (User Login with Email and Password).
**Checklist Trace**:
- User story: valid format ("As a registered user...").
- Acceptance criteria: 2 Gherkin scenarios with Given/When/Then.
- Points: 3 (valid Fibonacci).
- Dependencies: none. Contract: `CTR-AUTH-001` (FROZEN).
- Placeholders: 0 detected.
- Outcome: All flags true. Verdict: `READY`. Emits `=== DOR VALIDATOR COMPLETED: STORY-101 Verdict: READY ===`.

### 7.2. Scenario 2: Rejecting a Story with Unresolved Upstream Dependency
**Ticket**: `STORY-104` (Admin Impersonation).
**Trace**:
- Dependencies listed: `STORY-101` (Status: `IN_PROGRESS`).
- DoR validator evaluates dependencies: `STORY-101` not in `DONE`.
- Invariant 3 trips: `DOR_DEPENDENCY_UNRESOLVED`.
- Verdict: `REJECTED`. Manifest documents dependency block. Ticket kept in backlog.