---
name: db-migration-executor
description: Executes controlled, reversible database schema migrations with automated pre-migration snapshots, dry-run validations, read-lock timeout bounds, and human-in-the-loop approval per ESC-901.
---

# Database Migration Executor (db-migration-executor)

## 1. Domain Problem & Scope

### 1.1. Context & Migration Disaster Modes
Schema migrations modifying relational database tables in staging or production carry high risk:
1. **Prolonged Table Locks**: Altering large tables with exclusive locks causes API timeouts and service downtime.
2. **Irreversible Migrations**: Migration scripts without validated `down` rollback functions risk permanent data loss if interrupted.
3. **Unapproved Production Modifications**: Automated pipelines applying destructive schema changes without human verification.

### 1.2. Scope & Behavioral Boundaries
The `db-migration-executor` skill standardizes safe database schema updates:
- Enforces mandatory operator sign-off via `ESC-901` before non-dry-run execution.
- Verifies companion rollback (`down`) migration scripts before running `up` migrations.
- Generates pre-migration database snapshots/backups.
- Implements strict execution timeout bounds (e.g. max 5 minutes) and read-lock monitoring.
- Executes dry-run migrations in isolated staging containers before touching live data.

---

## 2. Triggering Conditions & Classification

### 2.1. Positive Triggers
- Applying database schema updates executed by `devops`.
- Running staging database migrations (`npm run db:migrate -- --env=staging` per `ESC-901`).
- Preparing production database upgrade scripts.
- Explicit keywords: "db migration", "schema migration", "execute migration", "db:migrate", "ESC-901 approval".

### 2.2. Negative Triggers
- Writing application SQL queries or repository code (delegated to `developer`).
- Auditing database permissions for read-only mode (delegated to `mcp-guardrail-enforcer`).
- In-memory database mock setup for unit tests.

---

## 3. Invariants & Non-Negotiable Rules

1. **OPERATOR_APPROVAL_MANDATORY = MANDATORY**: Non-dry-run migrations must never execute without verified operator approval (`ESC-901`).
2. **REVERSIBLE_MIGRATIONS_ONLY = MANDATORY**: Every migration script must have an executable, tested rollback (`down`) procedure.
3. **PRE_MIGRATION_SNAPSHOT = MANDATORY**: A verified database snapshot must be completed prior to executing any schema change.
4. **FAIL_SAFE_TIMEOUT = MANDATORY**: Migration commands must be wrapped in a hard timeout (default 300s) to prevent indefinite table locks.

---

## 4. Rigid Data Contracts & Schemas

### 4.1. Migration Execution Manifest Schema
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "MigrationExecutionManifest",
  "type": "object",
  "required": ["migration_id", "target_env", "dry_run", "approval_token", "snapshot_verified", "status"],
  "properties": {
    "migration_id": { "type": "string" },
    "target_env": { "type": "string", "enum": ["development", "staging", "production"] },
    "dry_run": { "type": "boolean" },
    "approval_token": { "type": "string" },
    "snapshot_verified": { "type": "boolean" },
    "status": { "type": "string", "enum": ["PENDING_APPROVAL", "EXECUTING", "SUCCESS", "FAILED", "ROLLED_BACK"] },
    "tables_altered": {
      "type": "array",
      "items": { "type": "string" }
    },
    "duration_seconds": { "type": "number" }
  },
  "additionalProperties": false
}
```

---

## 5. Execution Algorithm

1. **Dry-Run Validation**: Execute `npm run db:migrate -- --dry-run=true` against a local test database.
2. **Verify Rollback Script**: Execute `npm run db:rollback -- --dry-run=true` to verify reverse migration logic.
3. **Trigger ESC-901**: If target environment is staging or production, raise `ESC-901` escalation to request operator approval.
4. **Create Snapshot**: Upon receiving approval, execute database snapshot backup.
5. **Execute Migration**: Run migration command with active timeout supervisor (max 300s).
6. **Health Check**: Run post-migration database connection probe and integrity assertions.
7. **Publish Hand-off**: Write migration result to `agent-memory` tagged `["devops", "db:migrate", "status:<SUCCESS|FAILED>"]`.
