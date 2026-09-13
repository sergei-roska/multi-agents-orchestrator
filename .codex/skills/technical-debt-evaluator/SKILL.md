---
name: technical-debt-evaluator
description: Evaluates pull requests and codebase modules for cyclomatic complexity, cognitive load, code duplication, and architectural erosion, computing deterministic technical debt ratios and gating quality.
---

# Technical Debt Evaluator (technical-debt-evaluator)

## 1. Domain Problem & Scope

### 1.1. Context & Complexity Creep Modes
Autonomous developer agents under sprint delivery pressure often produce convoluted logic, deeply nested control flows, or copy-paste duplicates that satisfy tests but degrade codebase maintainability. Without automated technical debt evaluation:
1. **Cognitive Complexity Explosions**: Functions with deeply nested ternary operators, switch statements, and callbacks become unmaintainable by subsequent agent turns.
2. **Copy-Paste Code Duplication**: Agents duplicating entire utility functions across multiple modules introduce parallel maintenance burdens.
3. **Bloated Method Length**: Single functions growing past 100 lines of procedural code resist modular unit testing.
4. **Architectural Erosion**: Gradual accumulation of hacks, commented-out dead code, and quick-fix patches compromises clean architecture.
5. **Reviewer Attention Fatigue**: Giant, complex functions overwhelm reviewer agents, leading to superficial reviews and slipped defects.

### 1.2. Scope & Behavioral Boundaries
The `technical-debt-evaluator` skill calculates deterministic software quality metrics:
- Measures Cyclomatic Complexity (McCabe metric) and Sonar-style Cognitive Complexity per function.
- Detects token-level code duplication (clones of >= 5 lines or 50 tokens).
- Calculates the Maintainability Index (MI) and overall Technical Debt Ratio (TDR).
- Evaluates metrics against strict non-negotiable complexity ceilings.
- Rejects pull requests that degrade maintainability beyond allowable limits.

---

## 2. Triggering Conditions & Classification

### 2.1. Positive Triggers
- Code review phase executed by `reviewer`.
- Static quality gating before merging developer pull requests.
- Sprint retrospective technical debt audits.
- Explicit keywords: "evaluate technical debt", "code complexity audit", "cyclomatic complexity", "maintainability index", "detect duplication".

### 2.2. Negative Triggers
- Slicing user stories (delegated to `invest-story-slicer`).
- Verifying git diff file boundaries (delegated to `diff-blast-verifier`).
- Auditing contract interfaces (delegated to `ast-contract-auditor`).
- Dynamic scenario testing (delegated to `gherkin-scenario-runner`).

---

## 3. Invariants & Non-Negotiable Rules

1. **CYCLOMATIC_COMPLEXITY_CEILING = MANDATORY**: No single function or method may have a Cyclomatic Complexity score greater than 15. Defect code: `COMPLEXITY_CEILING_BREACH`.
2. **COGNITIVE_COMPLEXITY_BOUND = MANDATORY**: No single function may have a Cognitive Complexity score exceeding 12. Defect code: `COGNITIVE_LOAD_EXCEEDED`.
3. **ZERO_CODE_DUPLICATION = MANDATORY**: Exact duplicate code blocks >= 5 lines or 50 tokens across modules are strictly prohibited. Defect code: `DUPLICATE_CODE_DETECTED`.
4. **MAXIMUM_FUNCTION_LENGTH = MANDATORY**: No function implementation may exceed 60 lines of code (excluding docstrings and comments). Defect code: `FUNCTION_LENGTH_EXCEEDED`.
5. **TECHNICAL_DEBT_RATIO_BOUND = MANDATORY**: The aggregate Technical Debt Ratio of modified code must not exceed 5%. Defect code: `TECHNICAL_DEBT_RATIO_BREACH`.

---

## 4. Rigid Data Contracts & Schemas

### 4.1. Technical Debt Report Schema (`TechnicalDebtReport`)
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "TechnicalDebtReport",
  "type": "object",
  "required": [
    "evaluation_id",
    "target_files",
    "verdict",
    "metrics",
    "violations",
    "evaluated_at_utc"
  ],
  "properties": {
    "evaluation_id": { "type": "string", "format": "uuid" },
    "target_files": {
      "type": "array",
      "items": { "type": "string" },
      "minItems": 1
    },
    "verdict": { "type": "string", "enum": ["PASS", "FAIL"] },
    "metrics": {
      "type": "object",
      "required": ["max_cyclomatic_complexity", "max_cognitive_complexity", "duplicate_lines_count", "technical_debt_ratio"],
      "properties": {
        "max_cyclomatic_complexity": { "type": "integer", "minimum": 1 },
        "max_cognitive_complexity": { "type": "integer", "minimum": 0 },
        "duplicate_lines_count": { "type": "integer", "minimum": 0 },
        "technical_debt_ratio": { "type": "number", "minimum": 0 }
      },
      "additionalProperties": false
    },
    "violations": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["file_path", "function_name", "violation_code", "measured_value", "threshold"],
        "properties": {
          "file_path": { "type": "string" },
          "function_name": { "type": "string" },
          "violation_code": {
            "type": "string",
            "enum": [
              "COMPLEXITY_CEILING_BREACH",
              "COGNITIVE_LOAD_EXCEEDED",
              "DUPLICATE_CODE_DETECTED",
              "FUNCTION_LENGTH_EXCEEDED",
              "TECHNICAL_DEBT_RATIO_BREACH"
            ]
          },
          "measured_value": { "type": "number" },
          "threshold": { "type": "number" },
          "error_message": { "type": "string" }
        },
        "additionalProperties": false
      }
    },
    "evaluated_at_utc": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}
```

### 4.2. Technical Debt Defect Report Schema (`TechnicalDebtDefectReport`)
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "TechnicalDebtDefectReport",
  "type": "object",
  "required": ["defect_id", "violation_code", "file_path", "measured_value", "threshold", "error_message", "timestamp_utc"],
  "properties": {
    "defect_id": { "type": "string", "format": "uuid" },
    "violation_code": { "type": "string" },
    "file_path": { "type": "string" },
    "measured_value": { "type": "number" },
    "threshold": { "type": "number" },
    "error_message": { "type": "string" },
    "timestamp_utc": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}
```

---

## 5. Formal Execution Algorithm

### Step 1: Ingest PR Files & AST Construction
1. Load modified files from pull request or commit diff.
2. Parse files into ASTs; extract function and method declarations.

### Step 2: Compute Cyclomatic & Cognitive Complexity
1. For each function:
   - Calculate McCabe Cyclomatic Complexity: `edges - nodes + 2 * components`.
   - Calculate Cognitive Complexity: increment for nesting levels, logical operator chains, and control flow breaks.
2. IF `cyclomatic > 15`: record `COMPLEXITY_CEILING_BREACH`.
3. IF `cognitive > 12`: record `COGNITIVE_LOAD_EXCEEDED`.

### Step 3: Function Length & Line Accounting
1. Count non-comment, non-empty lines of code (SLOC) per function.
2. IF `sloc > 60`: record `FUNCTION_LENGTH_EXCEEDED`.

### Step 4: Token-Level Duplicate Code Analysis
1. Hash tokenized sequences of length >= 50 tokens.
2. Detect identical hashes across distinct modules.
3. IF duplication found: record `DUPLICATE_CODE_DETECTED`.

### Step 5: Derive Technical Debt Ratio & Issue Verdict
1. Calculate estimated remediation time vs development time.
2. Compute `technical_debt_ratio = (remediation_hours / development_hours) * 100`.
3. IF `len(violations) == 0` AND `technical_debt_ratio <= 5.0`:
   - Set `verdict = "PASS"`.
4. ELSE:
   - Set `verdict = "FAIL"`.
5. Construct `TechnicalDebtReport`.

### Step 6: Blackboard Publication
1. Write report to Blackboard (`agent-memory`) tagged `["tech-debt", "role:reviewer", "verdict:<verdict>"]`.
2. Emit terminal telemetry marker.

---

## 6. Concrete Telemetry & Defect Codes

### 6.1. Telemetry Log Markers
- `=== TECH DEBT EVALUATOR INITIATED: [files_count] files ===`
- `[TECH_DEBT_COMPLEXITY] Max Cyclomatic: [cyclo], Max Cognitive: [cog]`
- `[TECH_DEBT_DUPLICATION] Duplicate lines: [count]`
- `=== TECH DEBT EVALUATOR COMPLETED: Verdict: [PASS|FAIL] TDR: [tdr]% ===`

### 6.2. Defect Codes
- `COMPLEXITY_CEILING_BREACH`: Cyclomatic complexity exceeded threshold of 15.
- `COGNITIVE_LOAD_EXCEEDED`: Cognitive complexity exceeded threshold of 12.
- `DUPLICATE_CODE_DETECTED`: Duplicate code block detected across modules.
- `FUNCTION_LENGTH_EXCEEDED`: Function length exceeded 60 SLOC.
- `TECHNICAL_DEBT_RATIO_BREACH`: Technical debt ratio exceeded 5% limit.

---

## 7. Few-Shot Operational Walkthroughs

### 7.1. Scenario 1: Clean Codebase Quality Audit
**Target**: `src/services/AuthService.ts`.
**Metrics**:
- Max cyclomatic complexity: 6 (threshold 15).
- Max cognitive complexity: 5 (threshold 12).
- Max function length: 32 lines.
- Duplication: 0 lines.
- Verdict: `PASS`. Emits `=== TECH DEBT EVALUATOR COMPLETED: Verdict: PASS ===`.

### 7.2. Scenario 2: Catching Monolithic Nested Handler
**Target Function**: `processOrderPayload` in `OrderService.ts`.
**Metrics**:
- 8 nested `if-else` and `switch` statements.
- Cyclomatic complexity: 22 (> 15).
- Cognitive complexity: 28 (> 12).
- Function length: 94 lines (> 60).
- Violations: 3. Verdict: `FAIL`.
- Report requires refactoring into Strategy pattern or FSM before merge.