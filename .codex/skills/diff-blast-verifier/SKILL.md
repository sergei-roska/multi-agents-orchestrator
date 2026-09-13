---
name: diff-blast-verifier
description: Inspects git diffs against the Architect's Blast-Radius Matrix, enforcing that code mutations strictly touch only allowed write paths and blocking unauthorized cross-module file modifications.
---

# Diff Blast Verifier (diff-blast-verifier)

## 1. Domain Problem & Scope

### 1.1. Context & Scope Creep Failure Modes
When an autonomous developer agent implements a task, it frequently touches adjacent files outside its assigned boundary (e.g. modifying shared utilities, editing configuration files, or updating unrelated tests). This causes:
1. **Merge Conflicts**: Parallel developer streams collide on shared files, corrupting git history.
2. **Blast-Radius Expansion**: A localized defect cascades into unaffected system components.
3. **Broken Invariants**: Unreviewed modifications bypass architectural isolation rules.

### 1.2. Scope & Behavioral Boundaries
The `diff-blast-verifier` skill provides deterministic verification of git diffs:
- Parses unified git diffs (`git diff --name-only` or patch files).
- Extracts every modified, added, renamed, or deleted file path.
- Evaluates the touched paths against the Architect's Blast-Radius Matrix (`allowed_write_files`, `read_only_files`, `forbidden_files`).
- Emits immediate `verdict:FAIL` if any file outside the allowed write surface is touched.
- Computes line-level mutation statistics to detect suspicious refactoring bloat.

---

## 2. Triggering Conditions & Classification

### 2.1. Positive Triggers
- Code review phase executed by `reviewer`.
- Pre-commit or pre-merge validation of Developer git patches.
- Auditing pull requests before initiating parallel quality gates.
- Explicit keywords: "blast radius verification", "verify diff", "check modified files", "enforce write surface".

### 2.2. Negative Triggers
- Generating the initial Blast-Radius Matrix (delegated to `blast-radius-analyzer`).
- Writing application code (delegated to `developer`).
- Running dynamic behavior tests (delegated to `gherkin-scenario-runner`).

---

## 3. Invariants & Non-Negotiable Rules

1. **ZERO_FORBIDDEN_FILES = MANDATORY**: Any touched file present in `forbidden_files` triggers an immediate blocking `verdict:FAIL`.
2. **STRICT_SUBSET_RULE = MANDATORY**: The set of touched files must be a strict subset of `allowed_write_files` (`touched_files <= allowed_write_files`).
3. **NO_DELETION_OF_SHARED_MODULES = MANDATORY**: Deletion of shared configuration files or shared libraries is strictly prohibited unless explicitly authorized in the ticket manifest.
4. **DETERMINISTIC_REPORTING = MANDATORY**: Any rejection must enumerate the exact unauthorized file paths with line-level diff references.

---

## 4. Rigid Data Contracts & Schemas

### 4.1. Diff Verification Result Schema
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "DiffVerificationResult",
  "type": "object",
  "required": ["ticket_id", "verdict", "touched_files", "unauthorized_files", "mutation_stats"],
  "properties": {
    "ticket_id": { "type": "string" },
    "verdict": { "type": "string", "enum": ["PASS", "FAIL"] },
    "touched_files": {
      "type": "array",
      "items": { "type": "string" }
    },
    "unauthorized_files": {
      "type": "array",
      "items": { "type": "string" }
    },
    "mutation_stats": {
      "type": "object",
      "required": ["files_changed", "insertions", "deletions"],
      "properties": {
        "files_changed": { "type": "integer" },
        "insertions": { "type": "integer" },
        "deletions": { "type": "integer" }
      }
    },
    "violation_details": { "type": ["string", "null"] }
  },
  "additionalProperties": false
}
```

---

## 5. Execution Algorithm

1. **Ingest Inputs**: Load the Developer git diff patch and the Architect's Blast-Radius Matrix from Blackboard.
2. **Extract Paths**: Run path parser on diff headers (`diff --git a/... b/...`) to extract distinct target file paths.
3. **Set Comparison**:
   - Compute `unauthorized = touched_files - allowed_write_files`.
   - Compute `forbidden_violations = touched_files & forbidden_files`.
4. **Evaluate Verdict**:
   - IF `len(unauthorized) > 0` OR `len(forbidden_violations) > 0`: set `verdict = "FAIL"`.
   - ELSE: set `verdict = "PASS"`.
5. **Format Report**: Construct Diff Verification Result JSON.
6. **Persist Hand-off**: Write result to `agent-memory` tagged `["audit", "role:reviewer", "verdict:<PASS|FAIL>"]`.
