---
name: container-runtime-provisioner
description: Provisions, configures, and health-checks sandboxed Docker container runtimes for isolated multi-agent test execution, service dependencies, and database containers per ESC-901 governance.
---

# Container Runtime Provisioner (container-runtime-provisioner)

## 1. Domain Problem & Scope

### 1.1. Context & Runtime Contamination Modes
Autonomous agents executing tests, migrations, and builds directly on the host operating system risk polluting system environments, conflicting on network ports, and leaving lingering background processes. Without structured container provisioning:
1. **Dirty Host Test Contamination**: Tests mutating local filesystems or system databases leave dirty states that cause subsequent test runs to fail.
2. **Network Port Collisions**: Parallel agent test runs attempting to bind to standard ports (`5432`, `6379`, `3000`) collide and abort abruptly.
3. **Lingering Zombie Containers**: Containers spawned during aborted test runs remain active in the background, exhausting host memory and file descriptors.
4. **Unconstrained Resource Hogging**: A runaway agent process inside an unconstrained container consumes 100% of host CPU and memory, freezing the orchestrator.
5. **Privilege Escalation Risks**: Running containers as root gives prompt-injected agents full read/write access to mounted host directories.

### 1.2. Scope & Behavioral Boundaries
The `container-runtime-provisioner` skill automates safe, isolated container lifecycle management:
- Provisions ephemeral Docker containers for test databases (PostgreSQL, Redis, MySQL) and sandboxed runners.
- Dynamically negotiates and maps free ephemeral host ports to prevent collisions.
- Enforces strict memory and CPU quotas (`--memory 1g`, `--cpus 2.0`).
- Polls readiness health checks before handing container pointers to executing agents.
- Guarantees deterministic teardown (`docker rm -f`) upon workflow completion or timeout.

---

## 2. Triggering Conditions & Classification

### 2.1. Positive Triggers
- Infrastructure provisioning executed by `devops`.
- Spinning up test database sandboxes for `gherkin-scenario-runner` or `concurrency-race-tester`.
- Creating isolated environments for database migration rehearsals (`db-migration-executor`).
- Explicit keywords: "provision container", "docker sandbox", "spin up test database", "ephemeral container", "container healthcheck".

### 2.2. Negative Triggers
- Executing database schema migrations inside an already provisioned container (delegated to `db-migration-executor`).
- Authoring CI pipeline definition files (delegated to `ci-pipeline-generator`).
- Auditing container image vulnerabilities (delegated to `cve-dependency-auditor`).
- Writing application business logic (delegated to `developer`).

---

## 3. Invariants & Non-Negotiable Rules

1. **CONTAINER_ISOLATION_MANDATORY = MANDATORY**: All background services for testing must run inside isolated containers. Direct host execution of external dependencies is prohibited. Defect code: `UNISOLATED_HOST_EXECUTION`.
2. **RESOURCE_QUOTA_BOUND = MANDATORY**: Every provisioned container must specify strict memory (maximum 2GB) and CPU (maximum 2 cores) limits. Defect code: `RESOURCE_QUOTA_BREACH`.
3. **EPHEMERAL_LIFECYCLE_MANDATORY = MANDATORY**: Containers must be destroyed immediately upon task completion. Lingering containers are reaped as defects. Defect code: `ZOMBIE_CONTAINER_LEAK`.
4. **HEALTHCHECK_READINESS_GATING = MANDATORY**: A container must not be handed to callers until its readiness probe returns HTTP 200 or successful database ping within 30 seconds. Defect code: `HEALTHCHECK_TIMEOUT_EXCEEDED`.
5. **NON_ROOT_EXECUTION = MANDATORY**: Container processes must execute under non-privileged user accounts (`USER node` or `--user 1000:1000`). Defect code: `ROOT_PRIVILEGE_FORBIDDEN`.

---

## 4. Rigid Data Contracts & Schemas

### 4.1. Container Runtime Manifest Schema (`ContainerRuntimeManifest`)
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "ContainerRuntimeManifest",
  "type": "object",
  "required": [
    "provision_id",
    "container_id",
    "image",
    "mapped_ports",
    "status",
    "memory_limit_mb",
    "cpu_limit",
    "provisioned_at_utc"
  ],
  "properties": {
    "provision_id": { "type": "string", "format": "uuid" },
    "container_id": { "type": "string" },
    "image": { "type": "string" },
    "mapped_ports": {
      "type": "object",
      "additionalProperties": { "type": "integer" }
    },
    "status": { "type": "string", "enum": ["RUNNING", "HEALTHY", "STOPPED", "DESTROYED"] },
    "memory_limit_mb": { "type": "integer", "maximum": 2048 },
    "cpu_limit": { "type": "number", "maximum": 2.0 },
    "provisioned_at_utc": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}
```

### 4.2. Container Provisioning Defect Report Schema (`ContainerProvisioningDefectReport`)
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "ContainerProvisioningDefectReport",
  "type": "object",
  "required": ["defect_id", "violation_code", "image", "error_message", "timestamp_utc"],
  "properties": {
    "defect_id": { "type": "string", "format": "uuid" },
    "violation_code": {
      "type": "string",
      "enum": [
        "CONTAINER_SPAWN_FAILED",
        "HEALTHCHECK_TIMEOUT_EXCEEDED",
        "PORT_COLLISION_DETECTED",
        "RESOURCE_QUOTA_BREACH",
        "ZOMBIE_CONTAINER_LEAK",
        "ROOT_PRIVILEGE_FORBIDDEN"
      ]
    },
    "image": { "type": "string" },
    "error_message": { "type": "string" },
    "timestamp_utc": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}
```

---

## 5. Formal Execution Algorithm

### Step 1: Ingest Provisioning Request
1. Parse requested image (e.g. `redis:7-alpine`, `postgres:16-alpine`).
2. Discover free ephemeral host ports.

### Step 2: Enforce Resource Constraints & Security
1. Set `--memory 1024m` and `--cpus 1.5`.
2. Configure `--user 1001:1001` or read-only root filesystems where applicable.
3. Configure label `creator=multi-agents-orchestrator` for automated reaping.

### Step 3: Spawn Docker Container
1. Execute `docker run -d --name <unique_name> -p <host_port>:<container_port> ...`.
2. Capture spawned `container_id`.

### Step 4: Health Check Readiness Polling
1. Poll container health status every 500ms up to 30 seconds.
2. Execute connection probe:
   - Redis: `redis-cli -p <host_port> ping` == `PONG`.
   - Postgres: `pg_isready -p <host_port>` == `accepting connections`.
3. IF probe fails after 30 seconds:
   - Terminate container (`docker rm -f <container_id>`).
   - Emit Defect Report: `HEALTHCHECK_TIMEOUT_EXCEEDED`.

### Step 5: Manifest Generation & Blackboard Publication
1. Construct `ContainerRuntimeManifest`.
2. Persist manifest to Blackboard (`agent-memory`) tagged `["devops", "container-runtime", "status:HEALTHY"]`.
3. Provide connection URL to requesting subagent.

### Step 6: Guaranteed Teardown (Post-Task)
1. On workflow termination:
   - Execute `docker rm -f <container_id>`.
   - Verify container no longer appears in `docker ps`.
   - Update manifest status to `DESTROYED`.

---

## 6. Concrete Telemetry & Defect Codes

### 6.1. Telemetry Log Markers
- `=== CONTAINER PROVISIONER INITIATED: [image] ===`
- `[CONTAINER_SPAWNED] Container: [container_id] Ports: [mapped_ports]`
- `[CONTAINER_HEALTH_PASS] Readiness probe passed in [ms]ms`
- `=== CONTAINER PROVISIONER COMPLETED: Status: HEALTHY ===`
- `[CONTAINER_TEARDOWN] Container [container_id] destroyed`

### 6.2. Defect Codes
- `CONTAINER_SPAWN_FAILED`: Docker daemon failed to start container.
- `HEALTHCHECK_TIMEOUT_EXCEEDED`: Service inside container failed readiness probe within 30s.
- `PORT_COLLISION_DETECTED`: Requested port already in use on host.
- `RESOURCE_QUOTA_BREACH`: Container configuration exceeded maximum memory or CPU bounds.
- `ZOMBIE_CONTAINER_LEAK`: Container lingered post-workflow without being reaped.
- `ROOT_PRIVILEGE_FORBIDDEN`: Container attempted to execute as root.

---

## 7. Few-Shot Operational Walkthroughs

### 7.1. Scenario 1: Provisioning Ephemeral Redis Container
**Request**: Redis 7 sandbox for `redis-token-bucket` integration test.
**Trace**:
1. Negotiates free ephemeral host port: `32789 -> 6379`.
2. Spawns `redis:7-alpine` with `--memory 512m --cpus 1.0`.
3. Healthcheck polls: `redis-cli -p 32789 ping` returns `PONG` at 1.2s.
4. Manifest published to Blackboard.
5. Test executes. Post-test teardown deletes container.
6. Verdict: `HEALTHY`. Emits `=== CONTAINER PROVISIONER COMPLETED: Status: HEALTHY ===`.

### 7.2. Scenario 2: Catching Healthcheck Timeout on Bad Configuration
**Request**: PostgreSQL container with invalid password configuration.
**Trace**:
1. Container starts, but Postgres crashes in loop due to missing `POSTGRES_PASSWORD`.
2. Healthcheck polls `pg_isready` for 30 seconds. All attempts fail.
3. Invariant 4 trips: `HEALTHCHECK_TIMEOUT_EXCEEDED`.
4. Provisioner stops and removes failing container.
5. Emits Defect Report documenting crash logs for developer resolution.