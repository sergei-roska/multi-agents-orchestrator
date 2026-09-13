---
name: ast-grep-analyzer
description: Performs structural AST pattern matching and anti-pattern detection across TypeScript/JavaScript codebases using ast-grep, identifying architectural boundary violations, forbidden syntax nodes, and unhandled async promises.
---

# AST-Grep Analyzer (ast-grep-analyzer)

## 1. Domain Problem & Scope

### 1.1. Context & Structural Inspection Blind Spots
Naive regex-based static analysis or text searching (like standard ripgrep) cannot comprehend syntax structures, variable scopes, or type annotations. In multi-agent autonomous engineering pipelines, text-only inspection leads to severe blind spots:
1. **False Positive & Negative Noise**: Text matching matches keywords inside comments or strings while missing multi-line statements or aliased imports.
2. **Unhandled Floating Promises**: Asynchronous operations invoked without `await` or `.catch()` silently drop exceptions and trigger race conditions in agent runtimes.
3. **Architectural Boundary Cross-Talk**: Downstream layers directly importing private internal modules of adjacent subsystems bypass domain facades.
4. **Forbidden Syntax Nodes**: Developers introducing deprecated node APIs, raw `eval()`, or ungrounded dynamic `require()` statements escape textual linters.
5. **AST Complexity Blindness**: Code exhibiting nested callback pyramids or cyclomatic overload goes undetected until production latency spikes.

### 1.2. Scope & Behavioral Boundaries
The `ast-grep-analyzer` skill provides syntax-aware structural code inspection:
- Executes structural pattern matching using Abstract Syntax Tree (AST) selectors (via `ast-grep` or tree-sitter queries).
- Enforces strict architectural import boundaries (e.g. `domain` modules must not import from `presentation` or `infrastructure`).
- Identifies unhandled floating promises and missing asynchronous error handlers.
- Detects unsafe language features (`eval`, `with`, non-strict equality, raw process exits).
- Emits structured AST violation diagnostics with line numbers, code spans, and fix suggestions to Blackboard.

---

## 2. Triggering Conditions & Classification

### 2.1. Positive Triggers
- Architectural audits executed by `architect`.
- Static quality gates during code review (`reviewer`).
- Verifying cross-module import boundaries before pull request approval.
- Auditing codebase for floating promises or unhandled async calls.
- Explicit keywords: "ast-grep", "AST pattern search", "structural linting", "detect floating promise", "architecture boundary check".

### 2.2. Negative Triggers
- Simple textual or substring searching across files (use standard search).
- Measuring test code coverage (delegated to `gherkin-scenario-runner`).
- Profiling vector index performance (delegated to `lancedb-indexer-profiler`).
- Cryptographically freezing contracts (delegated to `freeze-contract`).

---

## 3. Invariants & Non-Negotiable Rules

1. **STRUCTURAL_ACCURACY_MANDATORY = MANDATORY**: Pattern matches must operate on syntax tree nodes, not raw token strings. Matches inside comments or string literals must be ignored. Defect code: `AST_SYNTAX_VIOLATION`.
2. **ZERO_UNHANDLED_PROMISES = MANDATORY**: Every function call returning a Promise must be explicitly `await`ed, returned, or chained with `.catch()`. Floating promises trigger immediate rejection. Defect code: `UNHANDLED_PROMISE_DETECTED`.
3. **FORBIDDEN_IMPORT_BOUNDARY = MANDATORY**: Layer violation rules (e.g., domain importing infrastructure) are absolute. Any offending `ImportDeclaration` fails the audit. Defect code: `ILLEGAL_IMPORT_DETECTED`.
4. **REPRODUCIBLE_MATCH_TRACES = MANDATORY**: Every detected violation must record file path, start line, end line, syntax node kind, and offending code snippet.
5. **FAIL_CLOSED_ON_PARSER_ERROR = MANDATORY**: If a source file fails AST parsing due to syntax invalidity, the analyzer halts with `verdict: FAIL`. Defect code: `AST_PARSER_FAILURE`.

---

## 4. Rigid Data Contracts & Schemas

### 4.1. AST Analysis Report Schema (`AstGrepAnalysisReport`)
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "AstGrepAnalysisReport",
  "type": "object",
  "required": [
    "audit_id",
    "target_directory",
    "verdict",
    "scanned_files_count",
    "violations_count",
    "violations",
    "analyzed_at_utc"
  ],
  "properties": {
    "audit_id": { "type": "string", "format": "uuid" },
    "target_directory": { "type": "string" },
    "verdict": { "type": "string", "enum": ["PASS", "FAIL"] },
    "scanned_files_count": { "type": "integer", "minimum": 1 },
    "violations_count": { "type": "integer", "minimum": 0 },
    "violations": {
      "type": "array",
      "items": {
        "type": "object",
        "required": [
          "file_path",
          "rule_id",
          "node_kind",
          "start_line",
          "end_line",
          "snippet",
          "error_message"
        ],
        "properties": {
          "file_path": { "type": "string" },
          "rule_id": {
            "type": "string",
            "enum": [
              "AST_SYNTAX_VIOLATION",
              "UNHANDLED_PROMISE_DETECTED",
              "ILLEGAL_IMPORT_DETECTED",
              "AST_PARSER_FAILURE",
              "FORBIDDEN_CALL_EXPRESSION"
            ]
          },
          "node_kind": { "type": "string" },
          "start_line": { "type": "integer" },
          "end_line": { "type": "integer" },
          "snippet": { "type": "string" },
          "error_message": { "type": "string" },
          "remediation": { "type": "string" }
        },
        "additionalProperties": false
      }
    },
    "analyzed_at_utc": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}
```

### 4.2. AST Grep Defect Report Schema (`AstGrepDefectReport`)
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "AstGrepDefectReport",
  "type": "object",
  "required": ["defect_id", "rule_id", "violating_file", "error_message", "timestamp_utc"],
  "properties": {
    "defect_id": { "type": "string", "format": "uuid" },
    "rule_id": { "type": "string" },
    "violating_file": { "type": "string" },
    "error_message": { "type": "string" },
    "start_line": { "type": "integer" },
    "timestamp_utc": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}
```

---

## 5. Formal Execution Algorithm

### Step 1: Ingest Target Source Files & Rule Configurations
1. Enumerate target TypeScript/JavaScript files in the workspace.
2. Load AST rules (e.g. `no-floating-promises`, `import-boundaries`, `no-eval`).

### Step 2: AST Construction & Parsing
1. Parse source code into concrete syntax trees using tree-sitter or equivalent parser.
2. Catch parsing exceptions; if a file has invalid syntax:
   - Emit Defect Report: `AST_PARSER_FAILURE`.
   - Record fatal violation and set `verdict = "FAIL"`.

### Step 3: Structural Pattern Matching
1. Query syntax trees for matching selectors:
   - Floating promises: `ExpressionStatement > CallExpression[type = Promise]` without `await`.
   - Forbidden imports: `ImportDeclaration[source = /infrastructure\/.*/]` within `src/domain/**`.
   - Unsafe nodes: `CallExpression[callee = "eval"]`.

### Step 4: Violation Collation & Span Mapping
1. For each match, map node byte offsets to 1-indexed `start_line` and `end_line`.
2. Extract exact code snippet from source buffer.
3. Append formatted entry to `violations` list.

### Step 5: Verdict Determination
1. IF `len(violations) == 0`:
   - Set `verdict = "PASS"`.
2. ELSE:
   - Set `verdict = "FAIL"`.
3. Construct `AstGrepAnalysisReport`.

### Step 6: Blackboard Publication
1. Write analysis report to Blackboard (`agent-memory`) tagged `["ast-audit", "role:architect", "verdict:<verdict>"]`.
2. Emit terminal telemetry marker.

---

## 6. Concrete Telemetry & Defect Codes

### 6.1. Telemetry Log Markers
- `=== AST-GREP ANALYZER INITIATED: [target_directory] ===`
- `[AST_PARSE_PASS] Successfully parsed [count] source files`
- `[AST_RULE_MATCH] Rule: [rule_id] matched at [file_path]:[line]`
- `=== AST-GREP ANALYZER COMPLETED: Scanned: [files] Violations: [count] Verdict: [PASS|FAIL] ===`

### 6.2. Defect Codes
- `AST_SYNTAX_VIOLATION`: AST node violates declared structural rule.
- `UNHANDLED_PROMISE_DETECTED`: Asynchronous function call missing await or rejection handler.
- `ILLEGAL_IMPORT_DETECTED`: Import statement violates architectural layer boundary.
- `AST_PARSER_FAILURE`: Source file contains invalid syntax and could not be parsed into AST.
- `FORBIDDEN_CALL_EXPRESSION`: Call to unsafe builtin function detected (`eval`, `Function`).

---

## 7. Few-Shot Operational Walkthroughs

### 7.1. Scenario 1: Clean AST Boundary Audit
**Target Directory**: `src/domain/orders/`.
**Audit Trace**:
- Files scanned: 14 TypeScript files.
- Rules evaluated: `import-boundaries`, `no-floating-promises`.
- AST queries yield 0 matches.
- Verdict: `PASS`. Emits `=== AST-GREP ANALYZER COMPLETED: Scanned: 14 Violations: 0 Verdict: PASS ===`.

### 7.2. Scenario 2: Detecting Floating Promise in Controller
**Target File**: `src/controllers/TelemetryController.ts`.
**Offending Code**:
```typescript
export async function streamTurn(req: Request, res: Response) {
  eventBus.publishTelemetry(req.body); // missing await!
  res.status(200).send({ status: "OK" });
}
```
**Audit Trace**:
- AST selector matches `ExpressionStatement > CallExpression[name="publishTelemetry"]` returning Promise.
- Invariant 2 trips: `UNHANDLED_PROMISE_DETECTED` at line 2.
- Verdict: `FAIL`. Defect report generated with remediation advice: "Add await keyword before eventBus.publishTelemetry".