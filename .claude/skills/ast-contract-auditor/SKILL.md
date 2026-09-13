---
name: ast-contract-auditor
description: Inspects TypeScript PR diffs using AST analysis to enforce contract conformity against frozen DTOs, verifying that implementation handlers strictly adhere to frozen interface types without type casting or runtime drift.
---

# AST Contract Auditor (ast-contract-auditor)

## 1. Domain Problem & Scope

### 1.1. Context & Type Safety Erosion Modes
In TypeScript applications, static typing can be circumvented during implementation through type assertions, loose indexing, or partial object literals. When autonomous developers implement frozen contracts without automated AST-level conformity auditing:
1. **Type Assertion Escapes (`as any`, `as unknown as T`)**: Developers silence compiler errors by casting incomplete objects to frozen contract types, introducing runtime bugs.
2. **Undocumented Response Fields**: Route handlers return extra internal properties (e.g. database password hashes, internal timestamps) not specified in the public DTO.
3. **Missing Contract Properties**: Handlers omit required fields that downstream consumers rely on, relying on TypeScript's structural typing quirks.
4. **Desynchronized Contract Implementations**: A handler implements an outdated version of a DTO when multiple versions exist in the codebase.
5. **Implicit Return Types**: Omitting explicit return type annotations on route handlers allows implementation drift without compiler warnings.

### 1.2. Scope & Behavioral Boundaries
The `ast-contract-auditor` skill verifies that implementation code conforms to frozen architectural contracts:
- Inspects Abstract Syntax Trees (ASTs) of modified controller, route, and service files.
- Cross-references implementation symbols with the active `FrozenContractManifest` on Blackboard.
- Detects and forbids any type casting (`as`, `<Type>`, `any`) on contract-bound symbols.
- Asserts that all public API handlers declare explicit return types matching frozen DTO interfaces.
- Emits structured AST conformity verdicts to `reviewer` before pull request sign-off.

---

## 2. Triggering Conditions & Classification

### 2.1. Positive Triggers
- Code review phase executed by `reviewer`.
- Validating developer implementations against frozen contracts (`CTR-*`).
- Pre-merge static auditing of API route handlers.
- Explicit keywords: "audit contract conformity", "AST contract check", "verify DTO implementation", "detect type bypass".

### 2.2. Negative Triggers
- Authoring and freezing contracts (delegated to `freeze-contract`).
- Checking git diffs against allowed file write paths (delegated to `diff-blast-verifier`).
- Running dynamic integration tests (delegated to `gherkin-scenario-runner`).
- Profiling vector search latency (delegated to `lancedb-indexer-profiler`).

---

## 3. Invariants & Non-Negotiable Rules

1. **ZERO_TYPE_CAST_BYPASSES = MANDATORY**: Contract-bound variable assignments and return statements must never use type assertions (`as`, `<T>`) or `any`. Defect code: `TYPE_ASSERTION_BYPASS_DETECTED`.
2. **EXPLICIT_RETURN_TYPES_MANDATORY = MANDATORY**: Every function implementing an API route must declare an explicit return type referencing a frozen DTO interface. Defect code: `IMPLICIT_RETURN_TYPE_DETECTED`.
3. **CONTRACT_CONFORMITY_STRICT = MANDATORY**: Returned object literals must contain all required contract properties and zero undocumented properties. Defect code: `CONTRACT_TYPE_MISMATCH`.
4. **FROZEN_CHECKSUM_ALIGNMENT = MANDATORY**: The interface imported by the handler must match the SHA-256 checksum recorded in the active `FrozenContractManifest`. Defect code: `OUTDATED_CONTRACT_IMPORTED`.
5. **FAIL_CLOSED_ON_AUDIT_ERROR = MANDATORY**: If AST traversal encounters syntax or resolution errors, the audit immediately returns `verdict: FAIL`.

---

## 4. Rigid Data Contracts & Schemas

### 4.1. Contract Audit Manifest Schema (`ContractAuditManifest`)
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "ContractAuditManifest",
  "type": "object",
  "required": [
    "audit_id",
    "contract_id",
    "target_files",
    "verdict",
    "violations_count",
    "violations",
    "audited_at_utc"
  ],
  "properties": {
    "audit_id": { "type": "string", "format": "uuid" },
    "contract_id": { "type": "string", "pattern": "^CTR-[a-zA-Z0-9_-]+$" },
    "target_files": {
      "type": "array",
      "items": { "type": "string" },
      "minItems": 1
    },
    "verdict": { "type": "string", "enum": ["PASS", "FAIL"] },
    "violations_count": { "type": "integer", "minimum": 0 },
    "violations": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["file_path", "line_number", "symbol_name", "violation_code", "error_message"],
        "properties": {
          "file_path": { "type": "string" },
          "line_number": { "type": "integer" },
          "symbol_name": { "type": "string" },
          "violation_code": {
            "type": "string",
            "enum": [
              "TYPE_ASSERTION_BYPASS_DETECTED",
              "IMPLICIT_RETURN_TYPE_DETECTED",
              "CONTRACT_TYPE_MISMATCH",
              "OUTDATED_CONTRACT_IMPORTED",
              "UNDOCUMENTED_FIELD_EXPOSED"
            ]
          },
          "error_message": { "type": "string" }
        },
        "additionalProperties": false
      }
    },
    "audited_at_utc": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}
```

### 4.2. Contract Conformity Defect Report Schema (`ContractConformityDefectReport`)
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "ContractConformityDefectReport",
  "type": "object",
  "required": ["defect_id", "contract_id", "violation_code", "violating_symbol", "file_path", "line_number", "error_message", "timestamp_utc"],
  "properties": {
    "defect_id": { "type": "string", "format": "uuid" },
    "contract_id": { "type": "string" },
    "violation_code": { "type": "string" },
    "violating_symbol": { "type": "string" },
    "file_path": { "type": "string" },
    "line_number": { "type": "integer" },
    "error_message": { "type": "string" },
    "timestamp_utc": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}
```

---

## 5. Formal Execution Algorithm

### Step 1: Ingest Frozen Contract Manifest
1. Load active contract manifest (`CTR-*`) from Blackboard (`agent-memory`).
2. Extract declared interface definitions and expected SHA-256 hash.

### Step 2: Parse Implementation AST
1. Parse developer modified files into Abstract Syntax Trees.
2. Identify route handlers and controller methods bound to the contract.

### Step 3: AST Inspection for Type Assertions
1. Walk AST nodes inside handler bodies.
2. Search for `AsExpression` or `TypeAssertionExpression` nodes bound to contract types:
   - Example: `return payload as LoginResponseDTO;`.
3. IF detected:
   - Record violation: `TYPE_ASSERTION_BYPASS_DETECTED`.

### Step 4: Return Type Annotation Verification
1. Inspect function signatures of route handlers.
2. Assert that `typeAnnotation` exists and references the frozen DTO.
3. IF missing:
   - Record violation: `IMPLICIT_RETURN_TYPE_DETECTED`.

### Step 5: Object Literal Property Conformance
1. Analyze returned object literal expression properties against frozen contract DTO.
2. IF extra properties present: record `UNDOCUMENTED_FIELD_EXPOSED`.
3. IF mandatory fields missing: record `CONTRACT_TYPE_MISMATCH`.

### Step 6: Verdict Formulation & Publication
1. IF `len(violations) == 0`:
   - Set `verdict = "PASS"`.
2. ELSE:
   - Set `verdict = "FAIL"`.
3. Construct `ContractAuditManifest`.
4. Persist to Blackboard tagged `["contract-audit", "contract:<id>", "verdict:<verdict>"]`.

---

## 6. Concrete Telemetry & Defect Codes

### 6.1. Telemetry Log Markers
- `=== AST CONTRACT AUDITOR INITIATED: [contract_id] ===`
- `[CONTRACT_AST_PARSE] Parsed [count] target implementation files`
- `[CONTRACT_TYPE_CHECK] Verified explicit return type on [symbol_name]`
- `=== AST CONTRACT AUDITOR COMPLETED: Verdict: [PASS|FAIL] Violations: [count] ===`
- `[CONTRACT_VIOLATION] Type assertion bypass detected at [file]:[line]`

### 6.2. Defect Codes
- `TYPE_ASSERTION_BYPASS_DETECTED`: Type assertion (`as Type`) used to bypass static type checks.
- `IMPLICIT_RETURN_TYPE_DETECTED`: Handler missing explicit return type annotation.
- `CONTRACT_TYPE_MISMATCH`: Object literal does not conform to frozen interface schema.
- `OUTDATED_CONTRACT_IMPORTED`: Implementation imports contract checksum that differs from active manifest.
- `UNDOCUMENTED_FIELD_EXPOSED`: Object returns properties not defined in frozen contract.

---

## 7. Few-Shot Operational Walkthroughs

### 7.1. Scenario 1: Clean Implementation Audit
**Contract**: `CTR-AUTH-001` (`LoginResponseDTO`).
**Handler**:
```typescript
export async function login(req: Request): Promise<LoginResponseDTO> {
  const token = await authService.authenticate(req.body);
  return { token, expiresIn: 3600 };
}
```
**Audit Trace**:
- Explicit return type `Promise<LoginResponseDTO>` verified.
- No `as` assertions.
- Returned properties match interface exactly.
- Verdict: `PASS`. Emits `=== AST CONTRACT AUDITOR COMPLETED: Verdict: PASS ===`.

### 7.2. Scenario 2: Catching Type Assertion Bypass
**Handler**:
```typescript
export async function login(req: Request): Promise<LoginResponseDTO> {
  const result = await authService.rawCall();
  return result as any as LoginResponseDTO; // FORBIDDEN!
}
```
**Audit Trace**:
- AST detects nested `AsExpression` node casting through `any`.
- Invariant 1 trips: `TYPE_ASSERTION_BYPASS_DETECTED` at line 3.
- Verdict: `FAIL`. PR rejected with instruction to construct a typed object.