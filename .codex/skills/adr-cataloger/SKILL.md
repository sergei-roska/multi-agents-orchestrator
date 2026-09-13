---
name: adr-cataloger
description: Authors, numbers, catalogs, and cross-references Architecture Decision Records (ADR) using the Michael Nygard template, enforcing immutable decision history and status transitions.
---

# ADR Cataloger (adr-cataloger)

## 1. Domain Problem & Scope

### 1.1. Context & Architectural Amnesia Modes
As autonomous multi-agent engineering teams design systems, key architectural choices (such as protocol selections, database engines, or security constraints) are made during brainstorming and design reviews. When decisions are not systematically cataloged:
1. **Architectural Amnesia & Re-Litigation**: Teams forget why a design decision was made, re-debating the same architectural topics every sprint.
2. **Conflicting Decision Records**: Multiple agents author ADRs with colliding numbers (e.g. two separate `ADR-002` documents), corrupting the decision log.
3. **Incomplete Decision Context**: ADRs omitting consequences, context, or status leave subsequent developers confused about operational tradeoffs.
4. **Unlinked Superseded Records**: When an older decision is replaced, failing to mark the old ADR as `SUPERSEDED` causes developers to implement obsolete designs.
5. **Formatting Drift**: Inconsistent templates and non-standard markdown prevent automated tooling from parsing decision catalogs.

### 1.2. Scope & Behavioral Boundaries
The `adr-cataloger` skill manages the formal lifecycle of Architecture Decision Records:
- Enforces the canonical Michael Nygard ADR format (Title, Status, Context, Decision, Consequences).
- Maintains strict monotonic sequential numbering (`ADR-001`, `ADR-002`, `ADR-003`).
- Updates the central `docs/adr/README.md` index catalog with status badges and links.
- Automatically cross-links superseded and superseding decisions (`Superseded by ADR-005`).
- Enforces strict 7-bit ASCII English and plain text typography.

---

## 2. Triggering Conditions & Classification

### 2.1. Positive Triggers
- Documenting architectural choices executed by `tech-writer` or `architect`.
- Command invocation: `/doc adr <subject>`.
- Formally superseding or deprecating an existing architectural decision.
- Explicit keywords: "author ADR", "Architecture Decision Record", "catalog ADR", "supersede decision", "Nygard template".

### 2.2. Negative Triggers
- Generating OpenAPI endpoint specifications (delegated to `openapi-spec-generator`).
- Freezing TypeScript interface contracts (delegated to `freeze-contract`).
- Linting technical debt (delegated to `technical-debt-evaluator`).
- Slicing sprint user stories (delegated to `invest-story-slicer`).

---

## 3. Invariants & Non-Negotiable Rules

1. **MONOTONIC_NUMBERING_MANDATORY = MANDATORY**: ADR numbers must increment strictly sequentially without gaps or collisions. Defect code: `ADR_NUMBERING_COLLISION`.
2. **NYGARD_STRUCTURE_COMPLIANCE = MANDATORY**: Every ADR must contain all five standard sections: Title, Status, Context, Decision, and Consequences. Defect code: `INVALID_NYGARD_STRUCTURE`.
3. **DECISION_STATUS_LIFECYCLE = MANDATORY**: Status must be exactly one of: `PROPOSED`, `ACCEPTED`, `REJECTED`, `DEPRECATED`, `SUPERSEDED`. Defect code: `ILLEGAL_STATUS_TRANSITION`.
4. **SUPERSEDED_CROSS_REFERENCE = MANDATORY**: Any ADR marked `SUPERSEDED` must contain an explicit markdown link to the replacing ADR. Defect code: `MISSING_SUPERSEDED_LINK`.
5. **STRICT_7BIT_ASCII = MANDATORY**: All ADR files must be strictly 7-bit ASCII English without typographic quotes or non-standard characters. Defect code: `NON_ASCII_CONTENT_DETECTED`.

---

## 4. Rigid Data Contracts & Schemas

### 4.1. ADR Catalog Manifest Schema (`ADRCatalogManifest`)
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "ADRCatalogManifest",
  "type": "object",
  "required": [
    "catalog_id",
    "total_adrs",
    "records",
    "updated_at_utc"
  ],
  "properties": {
    "catalog_id": { "type": "string", "pattern": "^adr-catalog$" },
    "total_adrs": { "type": "integer", "minimum": 1 },
    "records": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["adr_number", "title", "status", "file_path", "decided_at_utc"],
        "properties": {
          "adr_number": { "type": "string", "pattern": "^ADR-[0-9]{3,}$" },
          "title": { "type": "string" },
          "status": { "type": "string", "enum": ["PROPOSED", "ACCEPTED", "REJECTED", "DEPRECATED", "SUPERSEDED"] },
          "file_path": { "type": "string" },
          "superseded_by": { "type": ["string", "null"] },
          "decided_at_utc": { "type": "string", "format": "date-time" }
        },
        "additionalProperties": false
      },
      "minItems": 1
    },
    "updated_at_utc": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}
```

### 4.2. ADR Defect Report Schema (`ADRDefectReport`)
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "ADRDefectReport",
  "type": "object",
  "required": ["defect_id", "violation_code", "adr_number", "error_message", "timestamp_utc"],
  "properties": {
    "defect_id": { "type": "string", "format": "uuid" },
    "violation_code": {
      "type": "string",
      "enum": [
        "ADR_NUMBERING_COLLISION",
        "INVALID_NYGARD_STRUCTURE",
        "ILLEGAL_STATUS_TRANSITION",
        "MISSING_SUPERSEDED_LINK",
        "NON_ASCII_CONTENT_DETECTED"
      ]
    },
    "adr_number": { "type": "string" },
    "error_message": { "type": "string" },
    "timestamp_utc": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}
```

---

## 5. Formal Execution Algorithm

### Step 1: Ingest Decision Content & Allocate Monotonic Number
1. Scan `docs/adr/` directory to discover existing ADRs.
2. Find maximum existing number `N` (e.g. `ADR-002` -> `N = 2`).
3. Allocate next number: `N + 1` formatted as `ADR-003`.

### Step 2: Render Nygard ADR Template
1. Populate template structure:
   ```markdown
   # ADR-003: [Title]

   ## Status
   ACCEPTED

   ## Context
   [Context describing the architectural problem, options considered, and tradeoffs]

   ## Decision
   [Clear statement of the architectural decision adopted]

   ## Consequences
   [Positive, negative, and neutral consequences of this decision]
   ```
2. Verify all five sections are present with substantive content.

### Step 3: Handle Superseded Relationships (if applicable)
1. IF current decision supersedes an older record `ADR-XXX`:
   - Update `ADR-XXX` status to `SUPERSEDED`.
   - Add markdown link: `Superseded by [ADR-003](ADR-003.md)`.
   - In `ADR-003`, add reference: `Supersedes [ADR-XXX](ADR-XXX.md)`.

### Step 4: Validate File Typography & Syntax
1. Scan document: assert 100% characters are valid 7-bit ASCII.
2. Replace curly quotes, em-dashes, or unicode bullets with standard ASCII equivalents.

### Step 5: Canonical Persistence & Index Catalog Update
1. Save markdown document to `docs/adr/ADR-003-title-slug.md`.
2. Rebuild catalog table in `docs/adr/README.md`.
3. Construct `ADRCatalogManifest`.

### Step 6: Blackboard Publication
1. Write manifest to Blackboard (`agent-memory`) tagged `["architecture", "adr-catalog", "status:updated"]`.
2. Emit terminal telemetry marker.

---

## 6. Concrete Telemetry & Defect Codes

### 6.1. Telemetry Log Markers
- `=== ADR CATALOGER INITIATED ===`
- `[ADR_NUMBER_ALLOCATED] Assigned number: [adr_number]`
- `[ADR_NYGARD_PASS] Michael Nygard structure verified for [adr_number]`
- `[ADR_CATALOG_UPDATED] docs/adr/README.md synchronized with [count] records`
- `=== ADR CATALOGER COMPLETED: [adr_number] Status: [status] ===`

### 6.2. Defect Codes
- `ADR_NUMBERING_COLLISION`: Assigned ADR number collides with an existing file.
- `INVALID_NYGARD_STRUCTURE`: Document missing one of the 5 mandatory sections.
- `ILLEGAL_STATUS_TRANSITION`: Unrecognized or invalid lifecycle status.
- `MISSING_SUPERSEDED_LINK`: Superseded ADR lacks hyperlink to replacement.
- `NON_ASCII_CONTENT_DETECTED`: File contains non-ASCII characters or curly typography.

---

## 7. Few-Shot Operational Walkthroughs

### 7.1. Scenario 1: Authoring ADR-003 for Telemetry Gateway
**Title**: Server-Sent Events over HTTP/2 for Agent Telemetry.
**Trace**:
1. Scan finds `ADR-001` (System Architecture) and `ADR-002` (Read-Only MCP Access).
2. Allocates `ADR-003`.
3. Renders Nygard template with Status: `ACCEPTED`.
4. Validates 7-bit ASCII: 0 errors.
5. Writes `docs/adr/ADR-003-sse-telemetry-gateway.md`.
6. Updates `docs/adr/README.md` catalog table.
7. Verdict: `PASS`. Emits `=== ADR CATALOGER COMPLETED: ADR-003 Status: ACCEPTED ===`.

### 7.2. Scenario 2: Superseding an Older Decision
**Action**: Authoring `ADR-004` replacing `ADR-001` message broker selection.
**Trace**:
1. Allocates `ADR-004`.
2. Marks `ADR-004` as `ACCEPTED (Supersedes ADR-001)`.
3. Opens `ADR-001` and transitions Status to `SUPERSEDED by [ADR-004](ADR-004.md)`.
4. Updates catalog manifest with relationship mapping.
5. Invariant 4 satisfied. Manifest published to Blackboard.