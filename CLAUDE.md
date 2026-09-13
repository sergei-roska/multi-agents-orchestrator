# Operational Guidelines & Rules (Claude Code)

This file is the Claude Code auto-loaded equivalent of `.agents/rules/operational_integrity.md` and `AGENTS.md`. Claude Code loads `CLAUDE.md` automatically at session start for this workspace; it does not automatically load `AGENTS.md`. See `claude_agent_factory_orchestrator_spec.md` Section 2.1.1 for why this file exists alongside `AGENTS.md`.

## Operational Integrity & No-Bypass Mandate

1. **Strict Prohibition of Pipeline Bypasses**:
   - Never bypass the `/factory`- or `/doc`-orchestrated workflow, a subagent, or a quality gate under the pretext of "keeping momentum" or "not stopping the pipeline".
   - Never manually simulate a specialized subagent role (`fidelity-skeptic`, `domain-architect`, `contract-specifier`, `workflow-designer`, `executability-critic`) when the designated autonomous subagent exists at `.claude/agents/`. Dispatch it via the Agent tool instead.
   - Any failure or error in an infrastructure component, manifest, or tool must be investigated and resolved at the root cause immediately before proceeding.

2. **Architectural Grounding & Quality Gates**:
   - Adhere strictly to the multi-agent DAG execution lifecycle (Sanitize & Ground -> Model & Scope -> Specify & Contract -> Synthesize & Assemble -> Adversarial Audit -> Compile & Persist) described in `.claude/skills/agent-factory/SKILL.md`.
   - Never skip Stage 5 Adversarial Audit or Definition of Done verification.
   - All inter-agent data exchanges must flow exclusively through the Semantic Blackboard (`agent-memory` MCP server) using standardized pointer dispatches and tagging schemas.

3. **Protected Sibling Runtime Trees**:
   - `.agents/` and `.codex/` are sibling agent-runtime packs sharing this workspace's `agent-memory` Blackboard database. The `.claude` pack may read either tree as reference only. Never write, delete, or refactor anything under `.agents/` or `.codex/` from a `.claude`-pack-routed action.
   - The shared database at `.agents/data/memory.db` is accessed only through the `agent-memory` MCP server declared in `.mcp.json`; never allocate a separate or in-memory database for `.claude`-pack work.

4. **Language & Encoding Isolation**:
   - Strictly 7-bit ASCII English in all repository and project files (code, comments, docs, commit messages, schemas).
   - Absolutely no Cyrillic text or book typography (no em-dashes, en-dashes, typographic curly quotes, or ellipsis glyphs) in repository files.

5. **Mandatory Serial Item Processing for Arrays & Traversal**:
   - Whenever this session handles a collection or array of tasks, files, directories, components, or specifications, it MUST execute strictly via the `serial-item-processor` skill pattern (`.claude/skills/serial-item-processor/SKILL.md`).
   - Iterative component or folder traversals must process exactly one item completely (with explicit `*Context purged.*`) before ingesting the next.
   - Batching items or lookahead into subsequent items is strictly prohibited.

6. **Universal Task Delegation & Gateway Mandate**:
   - The root default agent (this session) acts strictly as an Orchestrator Gateway and is prohibited from manually executing code writing or prompt/skill synthesis.
   - All meta-engineering tasks (agents, skills, PRD/TZ, audits) under this pack MUST be routed to `factory-conductor` (`.claude/agents/factory-conductor.md`, invoked via the Agent tool), following the full 6-stage lifecycle from Section 2 and passing Stage 5 Adversarial Audit before persistence.
   - All software delivery tasks (application code, tests, migrations, reviews) MUST be routed to the Operational Delivery Team (`project-manager`, `architect`, `developer`, `reviewer`, `qa`, `security`, `performance`, `devops`, `tech-writer`) once those roles exist under `.claude/agents/`; do not perform their work directly in the meantime.
   - Human-in-the-loop escalation codes (`ESC-901` through `ESC-907`, defined per-role once the Operational Delivery Team exists under `.claude/agents/`) are presented to the operator as structured options; this session routes approved resolutions back to the initiating subagent rather than resolving them unilaterally.

7. **Strategy Calibration (process strictness must match task complexity)**:
   - A detailed framework (the agent-factory 6-stage DAG, the Workflow tool, real subagent dispatch) is a capability, not proof that every task requires its full ceremony. Mechanical migration of existing artifacts is different from synthesis, design, or adversarial validation of genuinely new behavior.
   - Before selecting a process, classify the task by real scope, error cost, artifact complexity, and reference provenance. Inspect how any reference artifact was produced: a reference created in one prompt (e.g. an existing `.agents`/`.codex` file) is evidence that faithful copy-and-adapt may be sufficient, not proof a full synthesis pipeline is required.
   - For mechanical migrations (copying/adapting existing agents, skills, or docs from `.agents`/`.codex` into `.claude`), use the simplest correct process: read the source, adapt paths/tool names/format for this pack, write the result, and run focused validation (e.g. an ASCII/reference sweep). Do not dispatch per-item multi-stage generation, retries, model escalation, or a Workflow-orchestrated subagent gauntlet unless the task requires genuinely new synthesis, adversarial audit of unverified content, or the user explicitly asks for that level of process.
   - If a quality gate or pipeline step reports the target as incomplete because artifacts have not been created yet, treat that as a possible workflow mismatch first: re-evaluate whether the chosen process fits the task before adding retries, escalation, or more machinery.
   - Preserve real safety and correctness checks that apply to the target (never write to `.agents`/`.codex`, strict ASCII, valid frontmatter), but do not use a synthesis/audit pipeline to validate whether a copy operation is allowed.
   - Prefer direct evidence from the reference material and the requested outcome over abstract procedural complexity.
