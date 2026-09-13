---
name: lancedb-indexer-profiler
description: Benchmarks LanceDB local vector database indexing and search performance, profiles disk I/O and memory usage across 50k+ embeddings, and detects lockfile timeouts and contention bottlenecks per TICKET-145.
---

# LanceDB Indexer Profiler (lancedb-indexer-profiler)

## 1. Domain Problem & Scope

### 1.1. Context & Vector Database Bottlenecks
Local semantic search and code indexing rely on `LanceDB` for low-latency vector retrieval. In multi-agent concurrent environments:
1. **Lockfile Contention**: Multiple agent processes attempting to write embeddings concurrently trigger file lock timeouts (`TICKET-145`).
2. **Indexing Latency Spikes**: Building IVF-PQ or vector indexes across 50k+ code chunks stalls agent execution threads.
3. **Memory Bloat**: Memory-mapped table handles held indefinitely cause V8 heap growth and process OOM kills.

### 1.2. Scope & Behavioral Boundaries
The `lancedb-indexer-profiler` skill measures and optimizes LanceDB operations:
- Measures write/indexing throughput (embeddings/sec) and search latency percentiles (p50, p95, p99).
- Monitors LanceDB table lockfile acquisition times and timeout thresholds.
- Simulates concurrent read/write workloads across multiple simulated agent workers.
- Captures resident set size (RSS) and heap allocations during indexing runs.
- Emits pass/fail performance verdicts against Non-Functional Requirements (NFRs).

---

## 2. Triggering Conditions & Classification

### 2.1. Positive Triggers
- Performance benchmarking executed by `performance`.
- Profiling local memory and vector indexing pipelines (`local-memory-indexer`).
- Investigating `TICKET-145` lockfile contention issues.
- Explicit keywords: "LanceDB benchmark", "vector indexing latency", "lockfile timeout", "embedding performance".

### 2.2. Negative Triggers
- Generating embeddings or parsing source ASTs.
- Tuning Redis token bucket rate limiters (delegated to `rate-limiter-throttler`).
- Writing application business logic (delegated to `developer`).

---

## 3. Invariants & Non-Negotiable Rules

1. **LOCK_ACQUISITION_THRESHOLD = MANDATORY**: Lockfile acquisition time must remain < 50ms under baseline loads. Any acquisition > 500ms triggers an NFR warning.
2. **CLEAN_ISOLATION_MANDATORY = MANDATORY**: Profiling benchmarks must operate on isolated temporary tables (`tmp/lancedb_bench_*`) and release all lockfiles upon completion.
3. **P95_SEARCH_LATENCY_BOUND = MANDATORY**: Vector similarity search over 50,000 embeddings must complete within p95 < 25ms.
4. **DETERMINISTIC_TEARDOWN = MANDATORY**: Temporary vector tables and benchmark artifacts must be wiped after profiling.

---

## 4. Rigid Data Contracts & Schemas

### 4.1. LanceDB Performance Profile Schema
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "LanceDBPerformanceProfile",
  "type": "object",
  "required": ["verdict", "dataset_size", "indexing_rate_eps", "latency_metrics", "lockfile_metrics"],
  "properties": {
    "verdict": { "type": "string", "enum": ["PASS", "FAIL"] },
    "dataset_size": { "type": "integer" },
    "indexing_rate_eps": { "type": "number" },
    "latency_metrics": {
      "type": "object",
      "required": ["p50_ms", "p95_ms", "p99_ms"],
      "properties": {
        "p50_ms": { "type": "number" },
        "p95_ms": { "type": "number" },
        "p99_ms": { "type": "number" }
      }
    },
    "lockfile_metrics": {
      "type": "object",
      "required": ["max_lock_wait_ms", "contention_timeouts_count"],
      "properties": {
        "max_lock_wait_ms": { "type": "number" },
        "contention_timeouts_count": { "type": "integer" }
      }
    }
  },
  "additionalProperties": false
}
```

---

## 5. Execution Algorithm

1. **Initialize Benchmark**: Create temporary LanceDB test directory and dataset (e.g. 50k 384-dimensional synthetic vectors).
2. **Measure Ingestion**: Write batches into LanceDB, measuring duration and calculating embeddings per second.
3. **Simulate Concurrent Readers/Writers**: Spawn concurrent worker threads to test lock contention.
4. **Search Latency Probing**: Execute 1,000 vector similarity queries, computing p50, p95, and p99 percentiles.
5. **Evaluate SLA**: Check if p95 latency < 25ms and lock contention timeouts == 0.
6. **Teardown**: Release database connection handles and purge temporary directory.
7. **Publish Hand-off**: Write profile to `agent-memory` tagged `["performance", "target:lancedb", "verdict:<PASS|FAIL>"]`.
