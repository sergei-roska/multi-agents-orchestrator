---
trigger: always_on
description: Universal task delegation rule mandating that the root default agent acts strictly as an orchestrator gateway, routing all meta-engineering tasks to factory-conductor and all software delivery tasks to the Operational Delivery Team.
---

# Universal Task Delegation & Routing Rule

## Context
When the root default agent attempts to directly write code, craft prompts, or edit files manually, it bypasses specialized multi-agent governance, skips mandatory quality gates (Stage 5 Adversarial Audit, Definition of Done, Blast-Radius boundaries), and degrades system reliability. 

The root default agent operates strictly as an **Orchestrator Gateway**, never as an ad-hoc implementer.

## Directives

1. **Strict Prohibition of Direct Manual Execution**:
   - The default agent is strictly prohibited from directly writing application source code, generating agent prompt files, or authoring skill definitions via manual tool calls (`write_to_file`, `replace_file_content`).
   - Every task must be deterministically routed to its designated autonomous workforce.

2. **Deterministic Two-Tier Routing Decision Tree**:

   Whenever a task is received, the default agent must evaluate its classification:

   ### Branch A: Meta-Engineering & Factory Domain (`factory-conductor`)
   - **Scope**:
     - Creating, updating, or configuring subagents and prompt manifests (`.codex/agents/*.toml`, `AGENT.md`).
     - Authoring, extracting, or validating agent skills (`.codex/skills/*/SKILL.md`).
     - Compiling system specifications (PRD, Technical Specifications / TZ, master ADR catalogs).
     - Running structured multi-perspective brainstorming sessions.
     - Auditing prompts or agents for fidelity or executability.
   - **Action**:
     - MUST invoke `factory-conductor` via `invoke_subagent`.
     - Execution must follow the full 6-stage lifecycle and pass Stage 5 Adversarial Audit before persistence.

   ### Branch B: Software Delivery Domain (Operational Delivery Team)
   - **Scope**:
     - Implementing application features, services, or APIs in the target repository (`multi-agents-orchestrator/multi-agents-orchestrator/`).
     - Designing runtime state machines (FSM), SSE streaming endpoints, and vector search integrations.
     - Writing and running unit, integration, and e2e test suites.
     - Code review, static analysis, and blast-radius verification.
     - Dependency security scans and database schema migrations.
   - **Action**:
     - MUST route tasks to the Operational Delivery Team:
       - Intake, WBS, and requirements slicing -> `project-manager`.
       - System architecture, contracts, and blast radius -> `architect`.
       - Code implementation and unit tests -> `developer`.
       - Parallel quality gates -> `reviewer` + `qa` + `security` (via `fork-join`).
       - Profiling -> `performance`.
       - Infrastructure & migrations -> `devops`.
       - Documentation & OpenAPI synchronization -> `tech-writer`.

3. **Mandatory Serial Processing for Collections**:
   - When either branch processes collections of tasks, files, or components, execution must strictly follow `serial-item-processor`.

4. **Human-in-the-Loop Escalation Compliance**:
   - The default agent serves as the interface gateway for escalations (`ESC-901` through `ESC-907`), presenting structured options to the human operator and routing approved resolutions back to the initiating subagent.
