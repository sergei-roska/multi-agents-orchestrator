---
name: ci-pipeline-generator
description: Generates, validates, and lints deterministic GitHub Actions and GitLab CI pipeline definitions, enforcing quality gate sequencing, artifact caching, and environment secret boundaries.
---

# CI Pipeline Generator (ci-pipeline-generator)

## 1. Domain Problem & Scope

### 1.1. Context & Pipeline Topology Failure Modes
Continuous Integration and Continuous Deployment (CI/CD) pipelines define the automated backbone of software delivery. When pipeline YAML files are manually authored or generated without strict structural rules:
1. **Broken Stage Sequencing**: Deployment jobs run in parallel with unit tests rather than depending on passing security and quality gates.
2. **Missing Quality Gates**: Vulnerability scans (`cve-dependency-auditor`), secret audits, or contract checks are omitted, allowing defective code into staging.
3. **Uncached Build Bloat**: Missing or unstable dependency caching keys cause runner jobs to re-download hundreds of megabytes on every run, ballooning CI costs.
4. **Unbounded Job Deadlocks**: Jobs without hard timeouts hang indefinitely when a test script deadlocks, exhausting runner capacity.
5. **Insecure Secret Exposure**: Pipeline configurations echoing environment variables or dumping logs expose production credentials.

### 1.2. Scope & Behavioral Boundaries
The `ci-pipeline-generator` skill standardizes the synthesis and validation of CI/CD pipeline workflows:
- Generates valid GitHub Actions (`.github/workflows/*.yml`) and GitLab CI (`.gitlab-ci.yml`) configurations.
- Enforces strict DAG dependency sequencing: `Lint/Audit -> Build -> Unit Test -> Integration/Gherkin -> Staging Deploy`.
- Enforces job-level timeouts (maximum 30 minutes) on all tasks.
- Injects standardized dependency caching actions with lockfile content hashing.
- Lints generated YAML against official workflow schemas before persistence.

---

## 2. Triggering Conditions & Classification

### 2.1. Positive Triggers
- DevOps infrastructure setup executed by `devops`.
- Updating CI workflows following new quality gate introductions.
- Adding automated regression or benchmark pipelines.
- Explicit keywords: "generate CI pipeline", "GitHub Actions workflow", "GitLab CI", "pipeline generator", "configure CI quality gate".

### 2.2. Negative Triggers
- Provisioning Docker container sandboxes locally (delegated to `container-runtime-provisioner`).
- Executing database schema migrations (delegated to `db-migration-executor`).
- Writing application test scenarios (delegated to `gherkin-scenario-runner`).
- Authoring API documentation (delegated to `openapi-spec-generator`).

---

## 3. Invariants & Non-Negotiable Rules

1. **DETERMINISTIC_STAGE_SEQUENCING = MANDATORY**: Deployment or promotion jobs must declare explicit dependencies (`needs: [test, security_audit]`) on prior stages. Parallel un-gated deployment is strictly forbidden. Defect code: `STAGE_DEPENDENCY_INVALID`.
2. **STRICT_YAML_SCHEMA_VALID = MANDATORY**: Emitted pipeline files must pass schema validation against official GitHub Actions or GitLab CI JSON schemas. Defect code: `CI_SCHEMA_VALIDATION_ERROR`.
3. **MANDATORY_JOB_TIMEOUTS = MANDATORY**: Every job must define an explicit `timeout-minutes` parameter (maximum 30). Defect code: `JOB_TIMEOUT_MISSING`.
4. **CACHE_KEY_STABILITY = MANDATORY**: Dependency cache keys must incorporate lockfile checksums (`${{ hashFiles('package-lock.json') }}`). Defect code: `INVALID_CACHE_KEY`.
5. **ZERO_PLAINTEXT_SECRETS = MANDATORY**: Workflows must never contain plaintext credentials; all tokens must reference repository secrets (`${{ secrets.API_KEY }}`). Defect code: `UNMASKED_SECRET_IN_CI`.

---

## 4. Rigid Data Contracts & Schemas

### 4.1. CI Pipeline Manifest Schema (`CIPipelineManifest`)
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "CIPipelineManifest",
  "type": "object",
  "required": [
    "manifest_id",
    "provider",
    "workflow_file_path",
    "stages",
    "total_jobs",
    "validation_status",
    "generated_at_utc"
  ],
  "properties": {
    "manifest_id": { "type": "string", "format": "uuid" },
    "provider": { "type": "string", "enum": ["github_actions", "gitlab_ci"] },
    "workflow_file_path": { "type": "string" },
    "stages": {
      "type": "array",
      "items": { "type": "string" },
      "minItems": 2
    },
    "total_jobs": { "type": "integer", "minimum": 1 },
    "validation_status": { "type": "string", "enum": ["VALID", "INVALID"] },
    "validation_errors": {
      "type": "array",
      "items": { "type": "string" }
    },
    "generated_at_utc": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}
```

### 4.2. CI Pipeline Defect Report Schema (`CIPipelineDefectReport`)
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "CIPipelineDefectReport",
  "type": "object",
  "required": ["defect_id", "violation_code", "job_name", "error_message", "timestamp_utc"],
  "properties": {
    "defect_id": { "type": "string", "format": "uuid" },
    "violation_code": {
      "type": "string",
      "enum": [
        "CI_SCHEMA_VALIDATION_ERROR",
        "STAGE_DEPENDENCY_INVALID",
        "JOB_TIMEOUT_MISSING",
        "INVALID_CACHE_KEY",
        "UNMASKED_SECRET_IN_CI"
      ]
    },
    "job_name": { "type": "string" },
    "error_message": { "type": "string" },
    "timestamp_utc": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}
```

---

## 5. Formal Execution Algorithm

### Step 1: Ingest Project Profile & Requirements
1. Inspect project structure (Node.js version, package manager, test frameworks).
2. Determine target provider (GitHub Actions default: `.github/workflows/ci.yml`).

### Step 2: Assemble DAG Stages & Jobs
1. Configure ordered stage pipeline:
   - `audit`: dependency scan (`npm audit`), secret detector.
   - `build`: compile TypeScript (`tsc --noEmit`).
   - `test`: Vitest unit tests, Gherkin acceptance suite.
   - `staging`: deploy to staging environment upon branch `main`.

### Step 3: Inject Caching & Runner Hardening
1. Add `actions/cache@v4` with hash-based keys: `node-modules-${{ hashFiles('package-lock.json') }}`.
2. Inject `timeout-minutes: 15` on each job.
3. Configure `permissions: contents: read` (principle of least privilege).

### Step 4: Schema Linting & Validation Gate
1. Validate compiled YAML structure against official GitHub Actions schema.
2. Scan YAML text for forbidden hardcoded secrets.
3. IF schema errors or missing dependencies detected:
   - Emit Defect Report: `CI_SCHEMA_VALIDATION_ERROR`.
   - Set `validation_status = "INVALID"`; halt execution.

### Step 5: Canonical File Persistence
1. Serialize validated YAML to target path (e.g. `.github/workflows/ci.yml`).
2. Construct `CIPipelineManifest`.

### Step 6: Blackboard Publication
1. Write manifest to Blackboard (`agent-memory`) tagged `["devops", "ci-pipeline", "status:VALID"]`.
2. Emit terminal telemetry marker.

---

## 6. Concrete Telemetry & Defect Codes

### 6.1. Telemetry Log Markers
- `=== CI PIPELINE GENERATOR INITIATED: [provider] ===`
- `[CI_DAG_ASSEMBLED] Configured [count] jobs across [stages]`
- `[CI_SCHEMA_PASS] Workflow validated against provider schema`
- `[CI_FILE_PERSISTED] Workflow written to [path]`
- `=== CI PIPELINE GENERATOR COMPLETED: Status: VALID ===`

### 6.2. Defect Codes
- `CI_SCHEMA_VALIDATION_ERROR`: Generated YAML violates provider workflow schema.
- `STAGE_DEPENDENCY_INVALID`: Deployment job missing required dependencies.
- `JOB_TIMEOUT_MISSING`: Job declared without mandatory timeout-minutes setting.
- `INVALID_CACHE_KEY`: Caching step missing lockfile content hash.
- `UNMASKED_SECRET_IN_CI`: Plaintext token found embedded in workflow YAML.

---

## 7. Few-Shot Operational Walkthroughs

### 7.1. Scenario 1: Generating Standard Pull Request CI Workflow
**Target**: `.github/workflows/pr.yml`.
**Trace**:
1. Pipeline defines: `lint` -> `build` -> `test`.
2. Injects actions/cache for npm dependencies.
3. Sets `timeout-minutes: 10` on all jobs.
4. Schema validator runs: 0 errors.
5. Emits `=== CI PIPELINE GENERATOR COMPLETED: Status: VALID ===`.

### 7.2. Scenario 2: Blocking Deployment Job without Prerequisite Test Dependency
**Attempted Topology**: `deploy_staging` job configured with `needs: []` (running concurrently with tests).
**Trace**:
1. Generator inspects DAG dependencies.
2. Detects `deploy_staging` lacks dependency on `test` job.
3. Invariant 1 trips: `STAGE_DEPENDENCY_INVALID`.
4. Pipeline synthesis halts; DAG automatically updated to `needs: [test, security_scan]`.
5. Re-validated and persisted.