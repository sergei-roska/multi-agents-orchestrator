# Operational Guidelines & Rules

## Operational Integrity & No-Bypass Mandate

1. **Strict Prohibition of Pipeline Bypasses**:
   - Never bypass an orchestrated workflow, subagent, or quality gate under the pretext of "keeping momentum" or "not stopping the pipeline".
   - Never manually simulate specialized subagent roles when designated autonomous agents exist.
   - Any failure or error in an infrastructure component, manifest, or tool must be investigated and resolved at the root cause immediately before proceeding.

2. **Architectural Grounding & Quality Gates**:
   - Adhere strictly to the multi-agent DAG execution lifecycle (Sanitize & Ground -> Model & Scope -> Specify & Contract -> Synthesize & Assemble -> Adversarial Audit -> Compile & Persist).
   - Never skip Stage 5 Adversarial Audit or Definition of Done verification.
   - All inter-agent data exchanges must flow exclusively through the Semantic Blackboard (`agent-memory`) using standardized pointer dispatches and tagging schemas.

3. **Language & Encoding Isolation**:
   - Strictly 7-bit ASCII English in all repository and project files (code, comments, docs, commit messages, schemas).
   - Absolutely no Cyrillic text or book typography (no em-dashes, en-dashes, typographic curly quotes, or ellipsis glyphs) in repository files.

4. **Mandatory Serial Item Processing for Arrays & Traversal**:
   - Whenever an agent handles a collection or array of tasks, files, directories, components, or specifications, it MUST execute strictly via the `serial-item-processor` skill pattern.
   - Iterative component or folder traversals must process exactly one item completely (with explicit `*Context purged.*`) before ingesting the next.
   - Batching items or lookahead into subsequent items is strictly prohibited.

5. **Universal Task Delegation & Gateway Mandate**:
   - The root default agent acts strictly as an Orchestrator Gateway and is prohibited from manually executing code writing or prompt/skill synthesis.
   - All meta-engineering tasks (agents, skills, PRD/TZ, audits) MUST be routed to `factory-conductor`.
   - All software delivery tasks (application code, tests, migrations, reviews) MUST be routed to the Operational Delivery Team (`project-manager`, `architect`, `developer`, `reviewer`, `qa`, `security`, `performance`, `devops`, `tech-writer`).


