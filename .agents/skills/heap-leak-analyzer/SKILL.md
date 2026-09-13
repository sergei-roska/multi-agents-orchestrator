---
name: heap-leak-analyzer
description: Analyzes Node.js V8 heap memory snapshots, tracks object allocation deltas, and isolates memory leaks originating from lingering closures, unclosed event listeners, and global cache buildup.
---

# Heap Leak Analyzer (heap-leak-analyzer)

## 1. Domain Problem & Scope

### 1.1. Context & Memory Leak Disasters
Autonomous long-running agent servers (orchestrator daemons, SSE telemetry gateways, vector indexing workers) frequently suffer from slow memory degradation. Without systematic heap profiling:
1. **Unbounded V8 Heap Growth**: Node.js processes steadily consume memory until hitting the 1.4GB default V8 heap limit, triggering fatal Out-of-Memory (OOM) crashes.
2. **Leaked Event Emitter Listeners**: Subscribing to internal event buses without corresponding `removeListener` calls leaves lingering closures that hold entire request contexts in memory.
3. **Unbounded In-Memory Cache Buildup**: Global `Map` or `Set` structures retaining objects indefinitely without LRU eviction policies steadily exhaust memory.
4. **Detached DOM/Buffer Nodes**: Buffers or stream chunks referenced by uncollected promises cannot be reclaimed by garbage collection.
5. **Slow Creeping Regressions**: Leaks of a few kilobytes per turn go unnoticed in short test runs, surfacing only after hours of sustained factory operation.

### 1.2. Scope & Behavioral Boundaries
The `heap-leak-analyzer` skill automates memory leak isolation and diagnosis:
- Captures V8 heap snapshots before and after simulated agent workload cycles.
- Enforces explicit garbage collection (`global.gc()`) to measure genuine retained memory.
- Traverses heap retainer graphs to isolate the root objects holding memory.
- Monitors `EventEmitter` listener counts to detect subscription leaks.
- Emits structured heap leak diagnostics and retains actionable stack traces on Blackboard.

---

## 2. Triggering Conditions & Classification

### 2.1. Positive Triggers
- Performance profiling executed by `performance`.
- Investigating container memory growth or OOM crashes in staging.
- Pre-release endurance testing of long-running daemon services.
- Explicit keywords: "heap leak", "memory leak analysis", "V8 heap snapshot", "EventEmitter leak", "memory growth probe".

### 2.2. Negative Triggers
- Measuring vector database latency (delegated to `lancedb-indexer-profiler`).
- Benchmarking SSE streaming throughput (delegated to `sse-throughput-benchmarker`).
- Rate limiting API quotas (delegated to `redis-token-bucket`).
- Code style or static complexity analysis (delegated to `technical-debt-evaluator`).

---

## 3. Invariants & Non-Negotiable Rules

1. **ZERO_HEAP_GROWTH_POST_GC = MANDATORY**: Following identical repeated workload cycles and forced garbage collection, retained heap size must return within 5% of baseline. Defect code: `HEAP_LEAK_DETECTED`.
2. **FORCED_GC_MEASUREMENT = MANDATORY**: All heap delta measurements must be preceded by at least two explicit full garbage collection cycles (`global.gc()`).
3. **EVENT_LISTENER_LEAK_BOUND = MANDATORY**: An object's listener count must return to baseline after request completion. Defect code: `EVENT_LISTENER_LEAK_DETECTED`.
4. **UNBOUNDED_CACHE_PROHIBITION = MANDATORY**: Any in-memory cache growing monotonically across 1,000 cycles without eviction triggers an immediate failure. Defect code: `UNBOUNDED_CACHE_DETECTED`.
5. **RETAINER_PATH_TRACING = MANDATORY**: Every detected memory leak must identify the root retainer path (the variable or object holding the reference).

---

## 4. Rigid Data Contracts & Schemas

### 4.1. Heap Analysis Report Schema (`HeapAnalysisReport`)
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "HeapAnalysisReport",
  "type": "object",
  "required": [
    "analysis_id",
    "target_process",
    "verdict",
    "baseline_heap_mb",
    "final_heap_mb",
    "heap_delta_mb",
    "leak_detected",
    "retainer_findings",
    "analyzed_at_utc"
  ],
  "properties": {
    "analysis_id": { "type": "string", "format": "uuid" },
    "target_process": { "type": "string" },
    "verdict": { "type": "string", "enum": ["PASS", "FAIL"] },
    "baseline_heap_mb": { "type": "number", "minimum": 0 },
    "final_heap_mb": { "type": "number", "minimum": 0 },
    "heap_delta_mb": { "type": "number" },
    "leak_detected": { "type": "boolean" },
    "retainer_findings": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["constructor_name", "retained_bytes", "allocations_count", "retainer_chain"],
        "properties": {
          "constructor_name": { "type": "string" },
          "retained_bytes": { "type": "integer" },
          "allocations_count": { "type": "integer" },
          "retainer_chain": {
            "type": "array",
            "items": { "type": "string" }
          }
        },
        "additionalProperties": false
      }
    },
    "analyzed_at_utc": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}
```

### 4.2. Heap Leak Defect Report Schema (`HeapLeakDefectReport`)
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "HeapLeakDefectReport",
  "type": "object",
  "required": ["defect_id", "violation_code", "root_cause", "heap_growth_mb", "timestamp_utc"],
  "properties": {
    "defect_id": { "type": "string", "format": "uuid" },
    "violation_code": {
      "type": "string",
      "enum": ["HEAP_LEAK_DETECTED", "EVENT_LISTENER_LEAK_DETECTED", "UNBOUNDED_CACHE_DETECTED"]
    },
    "root_cause": { "type": "string" },
    "heap_growth_mb": { "type": "number" },
    "suspect_symbol": { "type": ["string", "null"] },
    "timestamp_utc": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}
```

---

## 5. Formal Execution Algorithm

### Step 1: Baseline Heap Capture
1. Force garbage collection twice: `global.gc(); global.gc();`.
2. Record `baseline_heap_mb = process.memoryUsage().heapUsed / 1024 / 1024`.
3. Capture initial V8 heap snapshot.

### Step 2: Workload Execution Cycles
1. Run 100 iterations of target workflow (e.g., connect client, stream events, disconnect).
2. Monitor memory growth trajectory during active operations.

### Step 3: Post-Workload Cleanup & Garbage Collection
1. Terminate all test clients and sockets.
2. Force garbage collection twice: `global.gc(); global.gc();`.
3. Record `final_heap_mb = process.memoryUsage().heapUsed / 1024 / 1024`.
4. Compute `heap_delta_mb = final_heap_mb - baseline_heap_mb`.

### Step 4: Snapshot Differential Analysis
1. Capture second V8 heap snapshot.
2. Calculate snapshot delta: identify constructor types with increasing object counts.
3. Trace retainer graph: find root variables holding references to uncollected objects.

### Step 5: Invariant Evaluation & Verdict
1. Compute percentage growth: `growth_pct = (heap_delta_mb / baseline_heap_mb) * 100`.
2. IF `growth_pct > 5.0` AND `heap_delta_mb > 10.0`:
   - Set `leak_detected = true`; `verdict = "FAIL"`.
   - Emit Defect Report: `HEAP_LEAK_DETECTED`.
3. ELSE:
   - Set `leak_detected = false`; `verdict = "PASS"`.
4. Construct `HeapAnalysisReport`.

### Step 6: Blackboard Publication
1. Write report to Blackboard (`agent-memory`) tagged `["performance", "memory-audit", "verdict:<verdict>"]`.
2. Emit terminal telemetry marker.

---

## 6. Concrete Telemetry & Defect Codes

### 6.1. Telemetry Log Markers
- `=== HEAP LEAK ANALYZER INITIATED: [target_process] ===`
- `[HEAP_BASELINE] Baseline heap: [mb] MB (after GC)`
- `[HEAP_WORKLOAD_COMPLETE] Ran 100 cycles. Final heap: [mb] MB`
- `[HEAP_DELTA] Post-GC Heap Delta: [delta] MB ([pct]%)`
- `=== HEAP LEAK ANALYZER COMPLETED: Verdict: [PASS|FAIL] LeakDetected: [bool] ===`

### 6.2. Defect Codes
- `HEAP_LEAK_DETECTED`: Retained heap size increased by > 5% after full garbage collection.
- `EVENT_LISTENER_LEAK_DETECTED`: EventEmitter retained unclosed listeners across requests.
- `UNBOUNDED_CACHE_DETECTED`: Cache structure retained items without eviction limit.
- `SNAPSHOT_GENERATION_FAILED`: Node.js V8 snapshot capture threw fatal error.

---

## 7. Few-Shot Operational Walkthroughs

### 7.1. Scenario 1: Clean Memory Lifecycle
**Target**: `SSETelemetryGateway`.
**Trace**:
- Baseline: 42.1 MB.
- 100 clients connect, receive 50 turns, disconnect.
- Post-GC heap: 42.4 MB. Delta: +0.3 MB (< 1%).
- Retainers: 0 uncollected closures.
- Verdict: `PASS`. Emits `=== HEAP LEAK ANALYZER COMPLETED: Verdict: PASS ===`.

### 7.2. Scenario 2: Detecting Leaked Request Listener
**Target**: `AgentDispatcher`.
**Bug**: `eventBus.on('message', (msg) => { ... })` attached per request without removal.
**Trace**:
- Baseline: 50.0 MB.
- 100 requests executed.
- Post-GC heap: 82.5 MB. Delta: +32.5 MB (+65%).
- Retainer graph traces 100 uncollected closures held by `eventBus._events['message']`.
- Invariant 1 and 3 trip: `HEAP_LEAK_DETECTED`, `EVENT_LISTENER_LEAK_DETECTED`.
- Verdict: `FAIL`. Developer instructed to use `.once()` or remove listener in `finally`.