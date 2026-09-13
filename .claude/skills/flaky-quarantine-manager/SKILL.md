---
name: flaky-quarantine-manager
description: Detects, isolates, and quarantines non-deterministic or oscillating test scenarios in Vitest/Playwright suites, preventing false CI test failures while enforcing strict quarantine bug tracking.
---

# Flaky Quarantine Manager (flaky-quarantine-manager)

## 1. Domain Problem & Scope

### 1.1. Context & CI Paralysis Failure Modes
Non-deterministic or flaky tests (tests that pass and fail intermittently without code changes) cause severe disruption in autonomous CI/CD pipelines. When left unmanaged:
1. **CI/CD Pipeline Paralysis**: Flaky tests block pull requests arbitrarily, forcing repetitive rebuilds and wasting agent compute resources.
2. **Alert Fatigue & Ignored Regressions**: Teams start ignoring test failures, allowing genuine functional regressions to slip undetected into main branches.
3. **Hidden Concurrency Bugs**: Flakiness often indicates genuine underlying race conditions, timing dependencies, or leaky shared states.
4. **Permanent Test Erosion**: Developers simply delete or permanently comment out failing tests, eroding total test coverage.
5. **Context Window Token Exhaustion**: Agent reviewers re-analyzing the same spurious test failure consume valuable context budget.

### 1.2. Scope & Behavioral Boundaries
The `flaky-quarantine-manager` skill standardizes flaky test detection and isolation:
- Executes multi-run statistical repetition probes (e.g. 5x consecutive runs) to identify oscillating pass/fail outcomes.
- Moves verified flaky scenarios into an isolated quarantine test suite (`tests/quarantine/`).
- Disables quarantined tests from gating main branch CI while running them in non-blocking telemetry mode.
- Enforces an expiration budget (maximum 14 days) and mandatory tracking ticket for every quarantined test.
- Automatically de-quarantines tests once 50 consecutive runs pass in staging.

---

## 2. Triggering Conditions & Classification

### 2.1. Positive Triggers
- QA verification phase executed by `qa`.
- Investigating intermittent CI pipeline test failures.
- Running quarantine health checks and expiration audits.
- Explicit keywords: "flaky test", "quarantine test", "intermittent failure", "isolate flaky scenario", "test oscillation".

### 2.2. Negative Triggers
- Executing standard deterministic Gherkin test suites (delegated to `gherkin-scenario-runner`).
- Testing concurrent race conditions under stress (delegated to `concurrency-race-tester`).
- Profiling vector search latency (delegated to `lancedb-indexer-profiler`).
- Reviewing git diffs (delegated to `diff-blast-verifier`).

---

## 3. Invariants & Non-Negotiable Rules

1. **DETERMINISTIC_QUARANTINE_ISOLATION = MANDATORY**: A test may only be quarantined if oscillation is demonstrated across identical commits (e.g. at least 1 PASS and 1 FAIL across 5 repeated runs). Defect code: `NON_OSCILLATING_TEST_QUARANTINE_REJECTED`.
2. **MANDATORY_DEFECT_TICKET = MANDATORY**: Every quarantined test must link to an active bug ticket (`BUG-*`) with role assignment. Defect code: `UNTRACKED_QUARANTINE_ATTEMPTED`.
3. **QUARANTINE_EXPIRATION_LIMIT = MANDATORY**: Quarantined tests must be resolved or permanently refactored within 14 calendar days. Defect code: `EXPIRED_QUARANTINE_DETECTED`.
4. **ZERO_SILENT_SKIP = MANDATORY**: Using `test.skip()` without moving to quarantine or linking a bug ticket is strictly prohibited. Defect code: `UNTRACKED_TEST_SKIP`.
5. **MAXIMUM_QUARANTINE_CAPACITY = MANDATORY**: The active quarantine pool must not exceed 5% of the total test suite. Defect code: `QUARANTINE_QUOTA_EXCEEDED`.

---

## 4. Rigid Data Contracts & Schemas

### 4.1. Quarantine Manifest Schema (`QuarantineManifest`)
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "QuarantineManifest",
  "type": "object",
  "required": ["quarantine_id", "total_quarantined", "quarantined_tests", "updated_at_utc"],
  "properties": {
    "quarantine_id": { "type": "string", "pattern": "^QMN-[a-zA-Z0-9_-]+$" },
    "total_quarantined": { "type": "integer", "minimum": 0 },
    "quarantined_tests": {
      "type": "array",
      "items": {
        "type": "object",
        "required": [
          "test_id",
          "file_path",
          "test_title",
          "defect_ticket_id",
          "quarantined_at_utc",
          "expires_at_utc",
          "pass_rate_percentage"
        ],
        "properties": {
          "test_id": { "type": "string" },
          "file_path": { "type": "string" },
          "test_title": { "type": "string" },
          "defect_ticket_id": { "type": "string", "pattern": "^BUG-[0-9]+$" },
          "quarantined_at_utc": { "type": "string", "format": "date-time" },
          "expires_at_utc": { "type": "string", "format": "date-time" },
          "pass_rate_percentage": { "type": "number" }
        },
        "additionalProperties": false
      }
    },
    "updated_at_utc": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}
```

### 4.2. Flaky Test Detection Report Schema (`FlakyTestDetectionReport`)
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "FlakyTestDetectionReport",
  "type": "object",
  "required": [
    "detection_id",
    "test_id",
    "runs_total",
    "runs_passed",
    "runs_failed",
    "is_flaky",
    "timestamp_utc"
  ],
  "properties": {
    "detection_id": { "type": "string", "format": "uuid" },
    "test_id": { "type": "string" },
    "runs_total": { "type": "integer", "minimum": 3 },
    "runs_passed": { "type": "integer", "minimum": 0 },
    "runs_failed": { "type": "integer", "minimum": 0 },
    "is_flaky": { "type": "boolean" },
    "error_signatures": {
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

### Step 1: Detect Test Oscillation
1. When a test fails in CI, trigger automated repetition probe: execute test 5 times consecutively.
2. Record `runs_passed` and `runs_failed`.
3. IF `runs_passed > 0` AND `runs_failed > 0`:
   - Mark `is_flaky = true`.
   - Record error signatures and stack traces.

### Step 2: Validate Quarantine Criteria
1. Verify `is_flaky == true` (rejection if test failed 5/5 times: that is a true defect, not flaky).
2. Query active `QuarantineManifest`: assert `total_quarantined + 1 <= max_capacity`.
3. Require `defect_ticket_id` parameter.

### Step 3: Isolate and Tag Quarantined Test
1. Move test to `tests/quarantine/` or annotate with `@quarantine` tag.
2. Exclude `@quarantine` tag from blocking CI runs.
3. Include in nightly non-blocking telemetry runs.

### Step 4: Update Quarantine Manifest
1. Calculate `expires_at_utc = now() + 14 days`.
2. Append entry to `quarantined_tests` list.
3. Persist manifest to Blackboard (`agent-memory`) tagged `["qa", "quarantine-manifest"]`.

### Step 5: De-Quarantine Evaluation
1. In nightly runs, track consecutive passes for quarantined tests.
2. IF a test passes 50 consecutive runs:
   - Remove from quarantine manifest.
   - Return test to main test suite.
   - Close linked bug ticket.

---

## 6. Concrete Telemetry & Defect Codes

### 6.1. Telemetry Log Markers
- `=== FLAKY DETECTION PROBE STARTED: [test_id] ===`
- `[FLAKY_PROBE_RESULT] Runs: [total], Passed: [pass], Failed: [fail]`
- `[QUARANTINE_ADDED] Test [test_id] quarantined. Ticket: [ticket_id]`
- `[QUARANTINE_RESTORED] Test [test_id] restored after 50 consecutive passes`
- `=== FLAKY QUARANTINE MANAGER COMPLETED ===`

### 6.2. Defect Codes
- `FLAKY_OSCILLATION_CONFIRMED`: Test demonstrated non-deterministic execution across runs.
- `QUARANTINE_QUOTA_EXCEEDED`: Quarantine pool exceeded maximum threshold (5%).
- `EXPIRED_QUARANTINE_DETECTED`: Quarantined test exceeded 14-day limit without resolution.
- `UNTRACKED_TEST_SKIP`: Test was disabled without quarantine entry or bug ticket.
- `NON_OSCILLATING_TEST_QUARANTINE_REJECTED`: Test failed consistently; quarantine rejected.

---

## 7. Few-Shot Operational Walkthroughs

### 7.1. Scenario 1: Quarantining Oscillating E2E Test
**Test**: `tests/e2e/login_timing.test.ts`.
**Probe Trace**:
1. Run 1: PASS. Run 2: FAIL (TimeoutError). Run 3: PASS. Run 4: FAIL. Run 5: PASS.
2. Oscillation confirmed: 3 passes, 2 failures.
3. Bug ticket created: `BUG-204`.
4. Test tagged `@quarantine`. Main CI pipeline unblocked.
5. Manifest updated on Blackboard.

### 7.2. Scenario 2: Rejecting Quarantine for Consistent Regression
**Test**: `tests/services/auth.test.ts`.
**Probe Trace**:
1. Run 1 to 5: all 5 runs fail with `InvalidTokenError`.
2. Flaky detector evaluates: `runs_passed = 0`.
3. Invariant 1 trips: `NON_OSCILLATING_TEST_QUARANTINE_REJECTED`.
4. Quarantine denied. Test remains in main suite as an active blocker for developer fix.