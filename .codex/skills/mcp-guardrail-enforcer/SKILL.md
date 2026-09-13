---
name: mcp-guardrail-enforcer
description: Enforces strict read-only query policies and environment-only credential boundaries on Model Context Protocol (MCP) server configurations and database adapters per ADR-002.
---

# MCP Guardrail Enforcer (mcp-guardrail-enforcer)

## 1. Domain Problem & Scope

### 1.1. Context & Security Violation Modes
AI agents equipped with database MCP tools or external API adapters risk executing destructive operations (e.g. `DROP TABLE`, `DELETE FROM`, `UPDATE`) or leaking hardcoded credentials if access boundaries are unmonitored. This leads to:
1. **Accidental Data Loss**: An agent executing a speculative SQL write in production or staging.
2. **Credential Leaks**: Storing plaintext database passwords or API keys in configuration manifests (`mcp-servers.json`).
3. **Privilege Escalation**: Tools configured with excessive write permissions violating the principle of least privilege.

### 1.2. Scope & Behavioral Boundaries
The `mcp-guardrail-enforcer` skill enforces ADR-002 database guardrails:
- Scans MCP server manifests (`mcp/mcp-servers.json` or environment files).
- Asserts that all database MCP tools (MySQL, SQLite, PostgreSQL) run with strict read-only permissions.
- Verifies that all connection credentials originate exclusively from environment variables (`${MYSQL_USER}`, `${MYSQL_PASSWORD}`).
- Inspects query ASTs or statement patterns to block write keywords (`INSERT`, `UPDATE`, `DELETE`, `DROP`, `ALTER`, `TRUNCATE`).
- Emits security audit clearances or blocks execution pipelines upon violation.

---

## 2. Triggering Conditions & Classification

### 2.1. Positive Triggers
- Security review phase executed by `security`.
- Static scanning of MCP server configuration files.
- Pre-deployment audit of database adapters.
- Explicit keywords: "MCP guardrails", "read-only database", "ADR-002", "credential inspection", "least privilege".

### 2.2. Negative Triggers
- Executing authorized database schema migrations (delegated to `db-migration-executor`).
- Scanning npm dependencies for CVEs (delegated to `cve-dependency-auditor`).
- Writing application business logic (delegated to `developer`).

---

## 3. Invariants & Non-Negotiable Rules

1. **READ_ONLY_ENFORCEMENT = MANDATORY**: Database MCP connections must reject all data modification queries (`INSERT`, `UPDATE`, `DELETE`, `DROP`, `ALTER`, `TRUNCATE`, `GRANT`).
2. **ZERO_PLAINTEXT_CREDENTIALS = MANDATORY**: MCP configuration files must not contain hardcoded passwords, secret keys, or plaintext connection strings.
3. **ENVIRONMENT_VARIABLE_INTERPOLATION = MANDATORY**: All credentials must use variable substitution syntax (e.g. `${ENV_VAR}`).
4. **FAIL_CLOSED_POLICY = MANDATORY**: If a tool configuration cannot be parsed or verified, the guardrail fails closed (`verdict: FAIL`).

---

## 4. Rigid Data Contracts & Schemas

### 4.1. Guardrail Audit Report Schema
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "MCPGuardrailReport",
  "type": "object",
  "required": ["verdict", "scanned_servers", "violations"],
  "properties": {
    "verdict": { "type": "string", "enum": ["PASS", "FAIL"] },
    "scanned_servers": {
      "type": "array",
      "items": { "type": "string" }
    },
    "violations": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["server_name", "rule_id", "severity", "description"],
        "properties": {
          "server_name": { "type": "string" },
          "rule_id": { "type": "string", "enum": ["HARDCODED_SECRET", "MUTATION_QUERY_PERMITTED", "UNENCRYPTED_TRANSPORT"] },
          "severity": { "type": "string", "enum": ["CRITICAL", "HIGH", "MEDIUM"] },
          "description": { "type": "string" }
        }
      }
    }
  },
  "additionalProperties": false
}
```

---

## 5. Execution Algorithm

1. **Ingest Manifests**: Locate and parse `mcp-servers.json` and adapter configurations.
2. **Credential Inspection**: Scan values for plaintext passwords, tokens, or private keys.
3. **Permission Check**: Verify that flags (e.g. `--read-only`, `readOnly: true`) are present on all database servers.
4. **Statement Pattern Audit**: Inspect any embedded SQL queries for mutation keywords.
5. **Evaluate Verdict**: If violations count is 0, emit `verdict = "PASS"`; else `verdict = "FAIL"`.
6. **Persist Hand-off**: Write report to `agent-memory` tagged `["security-audit", "adr:ADR-002", "verdict:<PASS|FAIL>"]`.
