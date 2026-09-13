---
trigger: always_on
description: Mandates strict sequential execution using serial-item-processor whenever an agent handles arrays of tasks, iterative component or folder traversals, or multi-item collections.
---

# Mandatory Serial Item Processing Rule

## Context
When an autonomous agent processes collections of tasks, files, components, directories, or specifications concurrently or within an unsegmented loop, severe cognitive defects emerge: batch hallucination, attention fatigue across later items, state cross-pollution, and lookahead bias.

## Directives

1. **Mandatory Serial Execution for Arrays & Iterative Traversal**:
   - If any agent receives a collection, array, or list of tasks, files, directories, components, or artifacts to process, create, refactor, or audit, it MUST execute strictly using the `serial-item-processor` skill pattern.
   - Any cyclical or repetitive traversal (e.g. iterating over components, scanning directories, refactoring file lists) must process exactly one item completely before initiating the next.
   - Batching multiple items into a single generation or sharing unpurged scratchpads between items is strictly prohibited.

2. **Context Isolation & Explicit Purging**:
   - Each item in the collection must undergo its complete lifecycle (`START -> VALIDATE -> PROCESS -> VERIFY -> END`) in total isolation.
   - Upon concluding an item, working memory and local scratchpads must be explicitly purged (`*Context purged.*`) before ingesting the subsequent item.

3. **No-Lookahead Invariant**:
   - Inspecting, reasoning about, or referencing Item N+1 while Item N is active is strictly forbidden. Any premature inspection triggers an immediate defect violation.

4. **Mandatory Telemetry Log Markers**:
   - Every item execution in an array or traversal must emit the standard telemetry markers:
     - `=== START: [item_name] ===`
     - `[VALIDATION] Status: [OK | FAIL], Details: ...`
     - `[PROCESSING] Action: ..., Result: ...`
     - `[VERIFICATION] Status: [PASS | FAIL], Note: ...`
     - `=== END: [item_name] ===`
     - `*Context purged.*`

5. **Terminal Summary Table**:
   - After the final item is purged, the agent must emit a consolidated summary table detailing the execution status and concise outcome for each processed item.
