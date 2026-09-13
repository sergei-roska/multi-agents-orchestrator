---
name: scope-baseline-auditor
description: Audits active sprint deliverables and pull requests against the initial approved scope baseline, detecting unauthorized feature expansion, requirements inflation, and story creep.
---

# Scope Baseline Auditor (scope-baseline-auditor)

## 1. Domain Problem & Scope

### 1.1. Context & Scope Creep Failure Modes
During autonomous agent sprint execution, agents frequently introduce unrequested functionality, speculative utilities, or unbudgeted secondary features. When left unmonitored:
1. **Silent Sprint Scope Creep**: Additional functionality added incrementally inflates ticket complexity, delaying release schedules.
2. **Requirements Inflation**: Developers add unrequested knobs, flags, or configuration parameters that increase long-term testing and maintenance overhead.
3. **Deadlock from Unbudgeted Dependencies**: Introducing unplanned third-party libraries or internal subsystems triggers unforeseen security and integration bottlenecks.
4. **Context Window Token Exhaustion**: Bloated work packages overflow downstream agent context budgets during code review and QA testing.
5. **Sprint Velocity Degradation**: Teams miss sprint goals because capacity was consumed by out-of-scope speculative engineering.

### 1.2. Scope & Behavioral Boundaries
The `scope-baseline-auditor` skill provides continuous scope surveillance across the delivery lifecycle:
- Compares active sprint deliverables, pull requests, and commit histories against the signed-off Sprint Scope Baseline.
- Computes delta metrics (added requirements, modified user stories, unexpected files, extra API endpoints).
- Asserts that any scope modification exceeding 10% requires an approved Change Request (CR).
- Flags unbudgeted architectural additions and halts downstream promotion until formal sign-off.
- Emits structured scope audit reports to Blackboard.

---

## 2. Triggering Conditions & Classification

### 2.1. Positive Triggers
- Mid-sprint progress reviews executed by `project-manager`.
- Pre-merge pull request auditing for out-of-scope changes.
- Ingestion of feature enhancement requests mid-iteration.
- Explicit keywords: "audit scope", "scope baseline", "detect scope creep", "requirements inflation", "unbudgeted feature check".

### 2.2. Negative Triggers
- Slicing raw requirements into initial user stories (delegated to `invest-story-slicer`).
- Inspecting code diffs against file blast radius (delegated to `diff-blast-verifier`).
- Linting technical debt or code quality metrics (delegated to `technical-debt-evaluator`).
- Pre-sprint readiness admission checks (delegated to `dor-validator`).

---

## 3. Invariants & Non-Negotiable Rules

1. **BASELINE_IMMUTABILITY = MANDATORY**: The sprint scope baseline is cryptographically hashed at sprint kickoff and cannot be silently modified. Defect code: `BASELINE_TAMPER_DETECTED`.
2. **ZERO_UNAPPROVED_SCOPE_EXPANSION = MANDATORY**: Any newly introduced feature, endpoint, or user story without an approved Change Request triggers an immediate audit failure. Defect code: `UNAUTHORIZED_FEATURE_ADDED`.
3. **SCOPE_EXPANSION_THRESHOLD = MANDATORY**: Any approved scope adjustments must not exceed 10% of total baseline story points within a single sprint. Defect code: `BASELINE_DRIFT_EXCEEDED`.
4. **DELIVERABLE_TRACEABILITY = MANDATORY**: Every file mutation, endpoint, and PR must link directly to an approved ticket ID in the baseline. Defect code: `UNTRACKED_DELIVERABLE_FOUND`.
5. **FORMAL_CHANGE_CONTROL = MANDATORY**: Emergency mid-sprint additions must provide a signed Change Request token (`CR-*`). Defect code: `CHANGE_REQUEST_MISSING`.

---

## 4. Rigid Data Contracts & Schemas

### 4.1. Scope Baseline Audit Manifest Schema (`ScopeBaselineManifest`)
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "ScopeBaselineManifest",
  "type": "object",
  "required": [
    "audit_id",
    "sprint_id",
    "verdict",
    "baseline_points",
    "current_points",
    "scope_drift_percentage",
    "unauthorized_items",
    "audited_at_utc"
  ],
  "properties": {
    "audit_id": { "type": "string", "format": "uuid" },
    "sprint_id": { "type": "string", "pattern": "^SPRINT-[0-9]+$" },
    "verdict": { "type": "string", "enum": ["COMPLIANT", "CREEP_DETECTED"] },
    "baseline_points": { "type": "integer", "minimum": 1 },
    "current_points": { "type": "integer", "minimum": 1 },
    "scope_drift_percentage": { "type": "number" },
    "unauthorized_items": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["item_id", "type", "description"],
        "properties": {
          "item_id": { "type": "string" },
          "type": { "type": "string", "enum": ["story", "endpoint", "dependency", "file"] },
          "description": { "type": "string" }
        },
        "additionalProperties": false
      }
    },
    "audited_at_utc": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}
```

### 4.2. Scope Creep Defect Report Schema (`ScopeCreepDefectReport`)
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "ScopeCreepDefectReport",
  "type": "object",
  "required": ["defect_id", "sprint_id", "violation_code", "error_message", "timestamp_utc"],
  "properties": {
    "defect_id": { "type": "string", "format": "uuid" },
    "sprint_id": { "type": "string" },
    "violation_code": {
      "type": "string",
      "enum": [
        "SCOPE_CREEP_DETECTED",
        "UNAUTHORIZED_FEATURE_ADDED",
        "BASELINE_DRIFT_EXCEEDED",
        "UNTRACKED_DELIVERABLE_FOUND",
        "CHANGE_REQUEST_MISSING",
        "BASELINE_TAMPER_DETECTED"
      ]
    },
    "error_message": { "type": "string" },
    "violating_items": {
      "type": "array",
      "items": { "type": "string" }
    },
    "timestamp_utc": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}
```

---

## 5. Formal Execution Algorithm

### Step 1: Load Approved Scope Baseline
1. Ingest initial sprint baseline manifest from Blackboard (`SPRINT-<id>`).
2. Verify baseline cryptographic hash.
3. Record initial ticket list, story points, and planned deliverables.

### Step 2: Ingest Current Sprint State
1. Enumerate all active tickets, open pull requests, and merged commits.
2. Query backend routes to discover newly added HTTP endpoints.
3. Extract package dependency changes (`package.json`).

### Step 3: Compute Scope Delta & Drift
1. Calculate `current_points = sum(active_ticket_points)`.
2. Compute `delta_points = current_points - baseline_points`.
3. Compute `scope_drift_percentage = (delta_points / baseline_points) * 100`.
4. Identify any active work items not present in the original baseline.

### Step 4: Verify Change Requests for Additions
1. For each newly discovered item:
   - Check if an approved Change Request (`CR-*`) exists on Blackboard.
   - IF no valid CR exists: add item to `unauthorized_items`.

### Step 5: Evaluate Audit Invariants & Verdict
1. IF `len(unauthorized_items) > 0`:
   - Set `verdict = "CREEP_DETECTED"`.
   - Emit Defect Report: `UNAUTHORIZED_FEATURE_ADDED`.
2. ELSE IF `scope_drift_percentage > 10.0`:
   - Set `verdict = "CREEP_DETECTED"`.
   - Emit Defect Report: `BASELINE_DRIFT_EXCEEDED`.
3. ELSE:
   - Set `verdict = "COMPLIANT"`.

### Step 6: Blackboard Publication
1. Construct `ScopeBaselineManifest`.
2. Persist to Blackboard tagged `["scope-audit", "sprint:<sprint_id>", "verdict:<verdict>"]`.
3. Emit terminal telemetry marker.

---

## 6. Concrete Telemetry & Defect Codes

### 6.1. Telemetry Log Markers
- `=== SCOPE BASELINE AUDITOR INITIATED: [sprint_id] ===`
- `[SCOPE_BASELINE] Baseline points: [base], Current points: [curr], Drift: [drift]%`
- `[SCOPE_DELTA] Found [count] out-of-baseline additions`
- `=== SCOPE BASELINE AUDITOR COMPLETED: [sprint_id] Verdict: [COMPLIANT|CREEP_DETECTED] ===`
- `[SCOPE_ALERT] Creep detected: [unauthorized_items]`

### 6.2. Defect Codes
- `SCOPE_CREEP_DETECTED`: Sprint scope expanded beyond acceptable limits.
- `UNAUTHORIZED_FEATURE_ADDED`: Work item introduced without an approved Change Request.
- `BASELINE_DRIFT_EXCEEDED`: Approved scope expansion exceeded 10% single-sprint ceiling.
- `UNTRACKED_DELIVERABLE_FOUND`: File or endpoint added without mapping to a valid ticket.
- `CHANGE_REQUEST_MISSING`: Scope mutation lacks formal sign-off token.
- `BASELINE_TAMPER_DETECTED`: Baseline definition hash altered post-kickoff.

---

## 7. Few-Shot Operational Walkthroughs

### 7.1. Scenario 1: Compliant Sprint Audit
**Sprint**: `SPRINT-12` (Baseline: 24 points across 8 stories).
**Audit Trace**:
- Current active stories: 8 stories, 24 points.
- Endpoints: exactly matches planned routes.
- Unauthorized items: 0. Drift: 0.0%.
- Verdict: `COMPLIANT`. Emits `=== SCOPE BASELINE AUDITOR COMPLETED: SPRINT-12 Verdict: COMPLIANT ===`.

### 7.2. Scenario 2: Catching Speculative Endpoint Addition
**Sprint**: `SPRINT-12`.
**Developer Action**: Developer created an extra endpoint `POST /api/v1/auth/export-metrics` not specified in any user story.
**Audit Trace**:
- Discovery scans controller routes and detects `export-metrics`.
- Cross-references baseline stories: no story requested this endpoint.
- Change request lookup: no CR found on Blackboard.
- Invariant 2 trips: `UNAUTHORIZED_FEATURE_ADDED`.
- Verdict: `CREEP_DETECTED`. PR blocked until endpoint removed or CR approved.