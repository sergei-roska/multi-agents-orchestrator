---
name: concurrency-race-tester
description: Executes parallel stress probes, thread interleaving, and simulated network jitter to expose race conditions, deadlocks, and lost updates in concurrent Node.js/TypeScript code.
---

# Concurrency Race Tester (concurrency-race-tester)

## 1. Domain Problem & Scope

### 1.1. Context & Concurrent Chaos Failure Modes
In high-throughput multi-agent environments, multiple agents and API consumers make simultaneous read and write requests to shared data structures, database tables, and connection pools. When concurrency control is weak:
1. **Lost Updates & Phantom Writes**: Two parallel requests read the same initial state and write back contradictory updates, overwriting each other silently.
2. **Double-Spend & Over-Allocation**: Simultaneous balance deductions or inventory allocations pass balance checks before either transaction commits.
3. **Database Connection Pool Deadlocks**: Two transactions acquire locks on resources in opposite orders (A->B vs B->A), freezing execution threads.
4. **Shared In-Memory Variable Races**: Asynchronous callbacks mutating global objects or module-scoped arrays without locks corrupt memory.
5. **Time-of-Check to Time-of-Use (TOCTOU) Flaws**: A precondition check passes, but state mutates before the executing action finishes.

### 1.2. Scope & Behavioral Boundaries
The `concurrency-race-tester` skill systematically probes for concurrency defects:
- Spawns parallel worker bursts (50 to 500 concurrent operations) against target endpoints and functions.
- Injects simulated network jitter and asynchronous micro-delays between check and mutation phases.
- Verifies post-execution mathematical invariants (e.g. final balance == initial balance - total deductions).
- Detects database deadlocks, transaction lock timeouts, and thread starvation.
- Emits structured concurrency audit reports to Blackboard.

---

## 2. Triggering Conditions & Classification

### 2.1. Positive Triggers
- QA verification phase executed by `qa` on financial, stateful, or transactional workflows.
- Auditing database repository methods and mutex implementations.
- Pre-release concurrency stress testing.
- Explicit keywords: "race condition test", "concurrency stress", "lost update detection", "deadlock test", "parallel burst probe".

### 2.2. Negative Triggers
- Single-threaded unit testing (delegated to `developer`).
- Behavioral Gherkin acceptance testing (delegated to `gherkin-scenario-runner`).
- Profiling vector search latency (delegated to `lancedb-indexer-profiler`).
- Isolating non-deterministic tests (delegated to `flaky-quarantine-manager`).

---

## 3. Invariants & Non-Negotiable Rules

1. **CONCURRENCY_BURST_MINIMUM = MANDATORY**: Race testing must execute at least 50 simultaneous concurrent requests against the target function. Defect code: `INSUFFICIENT_CONCURRENCY_BURST`.
2. **ZERO_LOST_UPDATES = MANDATORY**: The final state must match the exact mathematical sum of all successful concurrent operations. Any discrepancy triggers an immediate race defect. Defect code: `LOST_UPDATE_ANOMALY`.
3. **ZERO_DEADLOCKS = MANDATORY**: No transaction or execution thread may freeze indefinitely or encounter SQL deadlock errors. Defect code: `DEADLOCK_DETECTED`.
4. **ISOLATED_TEST_SANDBOX = MANDATORY**: Concurrency probes must execute against dedicated test tables with pre-allocated accounts to avoid contaminating shared test environments.
5. **DEADLINE_TIMEOUT_BOUND = MANDATORY**: Concurrency tests must terminate within a maximum of 60 seconds. Defect code: `CONCURRENCY_TIMEOUT_EXCEEDED`.

---

## 4. Rigid Data Contracts & Schemas

### 4.1. Concurrency Stress Report Schema (`ConcurrencyStressReport`)
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "ConcurrencyStressReport",
  "type": "object",
  "required": [
    "test_id",
    "target_operation",
    "concurrency_level",
    "verdict",
    "total_requests",
    "successful_requests",
    "failed_requests",
    "anomalies_detected",
    "duration_ms",
    "executed_at_utc"
  ],
  "properties": {
    "test_id": { "type": "string", "format": "uuid" },
    "target_operation": { "type": "string" },
    "concurrency_level": { "type": "integer", "minimum": 50 },
    "verdict": { "type": "string", "enum": ["PASS", "FAIL"] },
    "total_requests": { "type": "integer" },
    "successful_requests": { "type": "integer" },
    "failed_requests": { "type": "integer" },
    "anomalies_detected": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["anomaly_type", "expected", "actual", "details"],
        "properties": {
          "anomaly_type": {
            "type": "string",
            "enum": ["LOST_UPDATE_ANOMALY", "DEADLOCK_DETECTED", "TOCTOU_RACE_CONDITION", "NEGATIVE_BALANCE"]
          },
          "expected": { "type": "string" },
          "actual": { "type": "string" },
          "details": { "type": "string" }
        },
        "additionalProperties": false
      }
    },
    "duration_ms": { "type": "integer" },
    "executed_at_utc": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}
```

### 4.2. Race Condition Defect Report Schema (`RaceConditionDefectReport`)
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "RaceConditionDefectReport",
  "type": "object",
  "required": ["defect_id", "target_operation", "violation_code", "error_message", "timestamp_utc"],
  "properties": {
    "defect_id": { "type": "string", "format": "uuid" },
    "target_operation": { "type": "string" },
    "violation_code": {
      "type": "string",
      "enum": [
        "LOST_UPDATE_ANOMALY",
        "DEADLOCK_DETECTED",
        "TOCTOU_RACE_CONDITION",
        "CONCURRENCY_TIMEOUT_EXCEEDED"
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

### Step 1: Initialize Test Baseline State
1. Seed test database with initial record (e.g., account balance = 1,000, inventory stock = 100).
2. Record `initial_state_value`.

### Step 2: Spawn Concurrent Worker Burst
1. Configure `concurrency_level = 100` parallel workers using `Promise.all`.
2. Each worker attempts to execute target mutation (e.g. deduct 1 unit) simultaneously.
3. Injects micro-jitter (0-5ms delay) between read and write calls to maximize interleaving.

### Step 3: Collect Outcomes & Monitor Errors
1. Capture all worker responses: track `successful_requests` and `failed_requests`.
2. Intercept any database errors: check for deadlock signatures (`ER_LOCK_DEADLOCK`, `40P01`).
3. IF deadlock error caught: record `DEADLOCK_DETECTED`.

### Step 4: Mathematical Invariant Assertion
1. Query final state from database: record `actual_final_state`.
2. Compute `expected_final_state = initial_state_value - (successful_requests * deduction_amount)`.
3. IF `actual_final_state != expected_final_state`:
   - Record anomaly: `LOST_UPDATE_ANOMALY`.

### Step 5: Verdict & Blackboard Publication
1. IF `len(anomalies_detected) == 0`:
   - Set `verdict = "PASS"`.
2. ELSE:
   - Set `verdict = "FAIL"`.
3. Construct `ConcurrencyStressReport`.
4. Persist to Blackboard (`agent-memory`) tagged `["qa", "concurrency-test", "verdict:<verdict>"]`.

---

## 6. Concrete Telemetry & Defect Codes

### 6.1. Telemetry Log Markers
- `=== CONCURRENCY TEST STARTED: [target_operation] Workers: [count] ===`
- `[CONCURRENCY_BURST] Dispatched [count] parallel invocations`
- `[CONCURRENCY_STATE_AUDIT] Initial: [init], Expected: [exp], Actual: [act]`
- `=== CONCURRENCY TEST COMPLETED: Verdict: [PASS|FAIL] Anomalies: [count] ===`

### 6.2. Defect Codes
- `LOST_UPDATE_ANOMALY`: Final state diverged from expected mathematical outcome.
- `DEADLOCK_DETECTED`: Database lock contention caused transaction deadlock.
- `TOCTOU_RACE_CONDITION`: Time-of-check to time-of-use race condition detected.
- `CONCURRENCY_TIMEOUT_EXCEEDED`: Concurrent execution timed out before completion.

---

## 7. Few-Shot Operational Walkthroughs

### 7.1. Scenario 1: Passing Concurrency Check on Optimistic Locking
**Target**: `OrderService.reserveInventory` (optimistic versioning).
**Trace**:
- Initial stock: 100.
- 100 concurrent workers dispatch reserve request.
- Database uses optimistic locking (`WHERE version = :v`).
- Outcomes: 100 successful reservations, 0 deadlocks.
- Final stock: 0 == Expected 0.
- Verdict: `PASS`. Emits `=== CONCURRENCY TEST COMPLETED: Verdict: PASS ===`.

### 7.2. Scenario 2: Detecting Lost Update on Raw In-Memory Mutation
**Target**: `TokenCounter.increment`.
**Trace**:
- Initial counter: 0.
- 100 parallel async workers read `count`, yield event loop, then write `count + 1`.
- Total requests: 100. Expected final counter: 100.
- Actual final counter: 47 (53 lost updates due to un-atomic async mutation).
- Anomaly: `LOST_UPDATE_ANOMALY` logged.
- Verdict: `FAIL`. Developer instructed to use atomic Redis counter or mutex.