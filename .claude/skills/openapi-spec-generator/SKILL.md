---
name: openapi-spec-generator
description: Extracts TypeScript route handlers, DTO interfaces, and schema validators to compile valid OpenAPI 3.1 YAML/JSON specifications, synchronizing API documentation with code reality.
---

# OpenAPI Spec Generator (openapi-spec-generator)

## 1. Domain Problem & Scope

### 1.1. Context & Documentation Drift Modes
Backend API documentation maintained manually inevitably drifts from the underlying code implementation. This manifests as:
1. **Outdated Schemas**: Endpoint documentation showing deprecated payload fields or omitting newly required parameters.
2. **Missing Status Codes**: Undocumented error responses (e.g. 429 Too Many Requests, 401 Unauthorized) breaking client SDK integration.
3. **Invalid Specs**: Syntax errors or broken `$ref` pointers in OpenAPI JSON/YAML preventing Swagger UI and client generation from working.

### 1.2. Scope & Behavioral Boundaries
The `openapi-spec-generator` skill automates OpenAPI 3.1 document compilation:
- Inspects backend route definitions, HTTP methods, and URL parameters.
- Maps TypeScript request/response DTOs directly into valid OpenAPI 3.1 schema components.
- Validates the complete output specification against OpenAPI 3.1 JSON schemas using CLI linters (Spectral or swagger-cli).
- Generates both standalone `docs/openapi.json` and human-readable Markdown endpoint catalogs.
- Enforces strict 7-bit ASCII English and eliminates book typography in all generated documentation.

---

## 2. Triggering Conditions & Classification

### 2.1. Positive Triggers
- Generating or synchronizing API reference documentation executed by `tech-writer`.
- Release preparation following DevOps deployment.
- Exporting API specifications for external consumer SDK generation.
- Explicit keywords: "OpenAPI generator", "Swagger spec", "API documentation", "sync openapi.json".

### 2.2. Negative Triggers
- Writing backend HTTP route handlers (delegated to `developer`).
- Designing initial interface contracts (delegated to `freeze-contract`).
- Performance profiling of API endpoints (delegated to `performance`).

---

## 3. Invariants & Non-Negotiable Rules

1. **VALID_OPENAPI_3_1 = MANDATORY**: Emitted files must strictly pass validation against the OpenAPI 3.1 JSON Schema specification without syntax errors or unresolvable `$ref` references.
2. **ZERO_UNDOCUMENTED_ROUTES = MANDATORY**: Every public route exposed by the backend must have a corresponding path item with `operationId`, `summary`, and at least one 2xx response.
3. **STRICT_ASCII_ENFORCEMENT = MANDATORY**: All summaries, descriptions, and markdown documentation must use strictly 7-bit ASCII characters.
4. **IDEMPOTENT_COMPILATION = MANDATORY**: Running the generator on unchanged source code must produce bit-for-bit identical OpenAPI specifications.

---

## 4. Rigid Data Contracts & Schemas

### 4.1. Spec Generation Manifest Schema
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "OpenAPISpecManifest",
  "type": "object",
  "required": ["spec_version", "endpoints_count", "schemas_count", "output_path", "validation_status"],
  "properties": {
    "spec_version": { "type": "string", "enum": ["3.1.0"] },
    "endpoints_count": { "type": "integer" },
    "schemas_count": { "type": "integer" },
    "output_path": { "type": "string" },
    "validation_status": { "type": "string", "enum": ["VALID", "INVALID"] },
    "validation_errors": {
      "type": "array",
      "items": { "type": "string" }
    }
  },
  "additionalProperties": false
}
```

---

## 5. Execution Algorithm

1. **Route Discovery**: Scan backend controller and router files to extract HTTP routes, methods, and auth middleware.
2. **Schema Extraction**: Cross-reference route handlers with frozen DTO interfaces in `src/types/` or `contracts/`.
3. **Assemble OpenAPI Document**: Construct JSON object with `openapi: "3.1.0"`, `info`, `paths`, and `components.schemas`.
4. **Validate Specification**: Run schema validator against the generated document.
5. **Persist Artifact**: Write canonical `docs/openapi.json` (and `docs/openapi.yaml`).
6. **Update Docs Catalog**: Update `docs/README.md` with links to newly documented endpoints.
7. **Publish Hand-off**: Write handoff record to `agent-memory` tagged `["tech-writer", "openapi:sync", "verdict:PASS"]`.
