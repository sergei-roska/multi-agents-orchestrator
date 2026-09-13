---
name: gherkin-scenario-runner
description: Translates Gherkin acceptance criteria (Given/When/Then) into automated end-to-end and integration test suites, executes tests in sandboxed environments, and generates deterministic pass/fail reports.
---

# Gherkin Scenario Runner (gherkin-scenario-runner)

## 1. Domain Problem & Scope

### 1.1. Context & Verification Failure Modes
User acceptance criteria defined in ticket descriptions often remain informal prose without automated enforcement. This causes:
1. **Regression Gaps**: Developer code passes low-level unit tests while failing user-facing acceptance workflows.
2. **Ambiguous Definition of Done**: Subjective interpretation of whether a ticket is truly "Done".
3. **Flaky Assertions**: Ad-hoc test scripts sharing mutable state introduce non-deterministic pass/fail oscillations.

### 1.2. Scope & Behavioral Boundaries
The `gherkin-scenario-runner` skill standardizes behavioral test execution:
- Parses Given/When/Then scenarios from ticket acceptance criteria.
- Maps steps to automated test runners (Vitest for backend services, Playwright for dashboard UI).
- Executes scenarios in isolated test environments (Docker/Node test harness).
- Captures stdout/stderr, assertion failures, and execution timings per scenario.
- Emits structured pass/fail verdicts to Blackboard.

---

## 2. Triggering Conditions & Classification

### 2.1. Positive Triggers
- Quality assurance verification executed by `qa`.
- Validating ticket completion against Definition of Done (DoD).
- Running behavioral regression suites before releases.
- Explicit keywords: "run gherkin", "behavioral testing", "acceptance test execution", "e2e validation".

### 2.2. Negative Triggers
- Static code analysis or linting (delegated to `diff-blast-verifier`).
- Writing unit tests co-located with implementation (delegated to `developer`).
- Stress and latency benchmarking (delegated to `lancedb-indexer-profiler`).

---

## 3. Invariants & Non-Negotiable Rules

1. **SCENARIO_INDEPENDENCE = MANDATORY**: Every Gherkin scenario must execute in complete isolation without dependencies on prior scenario state.
2. **BINARY_VERDICT = MANDATORY**: The test run emits `PASS` if and only if 100% of non-quarantined scenarios pass. A single failure produces `FAIL`.
3. **DETERMINISTIC_TEARDOWN = MANDATORY**: Test runs must clean up temporary database rows, mock servers, and socket connections in a `finally` block.
4. **STRUCTURED_DIAGNOSTICS = MANDATORY**: On scenario failure, the runner must capture the exact failed step (Given, When, or Then), expected vs actual value, and stack trace.

---

## 4. Rigid Data Contracts & Schemas

### 4.1. Gherkin Test Report Schema
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "GherkinTestReport",
  "type": "object",
  "required": ["ticket_id", "verdict", "total_scenarios", "passed", "failed", "scenarios", "duration_ms"],
  "properties": {
    "ticket_id": { "type": "string" },
    "verdict": { "type": "string", "enum": ["PASS", "FAIL"] },
    "total_scenarios": { "type": "integer" },
    "passed": { "type": "integer" },
    "failed": { "type": "integer" },
    "duration_ms": { "type": "integer" },
    "scenarios": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["scenario_name", "status", "duration_ms"],
        "properties": {
          "scenario_name": { "type": "string" },
          "status": { "type": "string", "enum": ["PASSED", "FAILED", "SKIPPED"] },
          "failed_step": { "type": ["string", "null"] },
          "error_message": { "type": ["string", "null"] },
          "duration_ms": { "type": "integer" }
        }
      }
    }
  },
  "additionalProperties": false
}
```

---

## 5. Execution Algorithm

1. **Ingest Criteria**: Read acceptance criteria from ticket metadata on Blackboard.
2. **Locate Test Specs**: Identify corresponding test files in `tests/e2e/` or `tests/integration/`.
3. **Provision Sandbox**: Ensure test database or mock services are running.
4. **Execute Runner**: Invoke test runner (e.g. `npx vitest run tests/e2e/ticket-xxx.test.ts`).
5. **Parse Results**: Extract passed, failed, and skipped counts along with error traces.
6. **Assign Verdict**: If `failed == 0`, set `verdict = "PASS"`, else `verdict = "FAIL"`.
7. **Publish Hand-off**: Write report to `agent-memory` tagged `["verification", "role:qa", "verdict:<PASS|FAIL>"]`.
