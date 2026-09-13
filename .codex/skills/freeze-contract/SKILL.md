---
name: freeze-contract
description: Authors, validates, and cryptographically locks TypeScript DTO interfaces, state machine definitions, and JSON schemas before implementation begins, preventing interface drift across parallel developer streams.
---

# Freeze Contract (freeze-contract)

## 1. Domain Problem & Scope

### 1.1. Context & Contract Drift Failure Modes
When multiple autonomous subagents develop code in parallel without frozen interfaces:
1. **Interface Drift**: Developer A invents a payload shape that conflicts with Developer B's consumer assumptions.
2. **Hidden Refactoring Breakages**: Modifying a shared interface during feature implementation cascades into broken unit tests across independent modules.
3. **Type Assertions Bypasses**: Developers resort to `any` or loose type casting to bypass uncoordinated schema modifications.

### 1.2. Scope & Behavioral Boundaries
The `freeze-contract` skill provides formal locking of TypeScript interfaces and JSON schemas:
- Authors strict TypeScript interfaces, DTOs, and state transition schemas.
- Validates syntax and type consistency using the TypeScript compiler (`tsc --noEmit`).
- Computes SHA-256 cryptographic checksums of the interface definitions.
- Persists the contract state as `FROZEN` on the Semantic Blackboard (`agent-memory`).
- Any modification to a `FROZEN` contract requires an explicit Architecture Decision Record (ADR) update.

---

## 2. Triggering Conditions & Classification

### 2.1. Positive Triggers
- Architecture phase preceding implementation dispatch by `architect`.
- Designing new backend service interfaces, SSE payload schemas, or FSM transition tables.
- Defining public REST/JSON-RPC API schemas.
- Explicit keywords: "freeze contract", "lock interface", "freeze schemas", "TS contract", "immutable DTO".

### 2.2. Negative Triggers
- Writing service implementation logic (delegated to `fsm-state-implementer`).
- Code review of git diffs (delegated to `diff-blast-verifier`).
- End-to-end integration testing (delegated to `gherkin-scenario-runner`).

---

## 3. Invariants & Non-Negotiable Rules

1. **IMMUTABILITY_WHEN_FROZEN = MANDATORY**: Once marked `FROZEN` and tagged on Blackboard, interfaces cannot be edited by downstream subagents without an approved ADR.
2. **ZERO_ANY_TYPES = MANDATORY**: Frozen TypeScript contracts must never use the `any` type. All fields must be explicitly typed with strict generics and union types.
3. **TYPE_CHECK_VERIFICATION = MANDATORY**: A contract cannot be frozen unless `tsc --noEmit` validates without errors or warnings.
4. **CRYPTOGRAPHIC_CHECKSUM = MANDATORY**: Every frozen contract record must store a SHA-256 hash of the interface contents.
5. **DETERMINISTIC_NULLABILITY = MANDATORY**: All optional fields must be marked with explicit `?` and documented with default fallback behaviors.

---

## 4. Rigid Data Contracts & Schemas

### 4.1. Frozen Contract Manifest Schema
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "FrozenContractManifest",
  "type": "object",
  "required": ["contract_id", "version", "status", "sha256_checksum", "interfaces", "target_paths"],
  "properties": {
    "contract_id": { "type": "string", "pattern": "^CTR-[a-zA-Z0-9_-]+$" },
    "version": { "type": "string", "pattern": "^[0-9]+\\.[0-9]+\\.[0-9]+$" },
    "status": { "type": "string", "enum": ["DRAFT", "FROZEN", "DEPRECATED"] },
    "sha256_checksum": { "type": "string", "pattern": "^[a-f0-9]{64}$" },
    "interfaces": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["name", "kind", "source_code"],
        "properties": {
          "name": { "type": "string" },
          "kind": { "type": "string", "enum": ["interface", "type", "enum", "schema"] },
          "source_code": { "type": "string" }
        }
      },
      "minItems": 1
    },
    "target_paths": {
      "type": "array",
      "items": { "type": "string" },
      "minItems": 1
    }
  },
  "additionalProperties": false
}
```

---

## 5. Execution Algorithm

1. **Ingest Requirements**: Read feature requirements and domain model from Blackboard.
2. **Draft Interfaces**: Define TypeScript interfaces, enums, and request/response DTOs.
3. **Compile Check**: Run `tsc --noEmit` to verify type completeness and structural correctness.
4. **Compute Hash**: Calculate SHA-256 checksum over normalized interface code.
5. **Persist Contract**: Store Frozen Contract Manifest in `agent-memory` tagged `["contract", "status:FROZEN", "id:<contract_id>"]`.
6. **Emit Hand-off**: Deliver contract pointer to downstream Developer and Reviewer roles.
