---
name: sse-throughput-benchmarker
description: Benchmarks Server-Sent Events (SSE) streaming endpoints under heavy client concurrency, measuring broadcast throughput, frame delivery latency, client reconnection backpressure, and socket drop rates.
---

# SSE Throughput Benchmarker (sse-throughput-benchmarker)

## 1. Domain Problem & Scope

### 1.1. Context & Streaming Latency Degradation
When real-time telemetry streaming endpoints (`/api/v1/telemetry/stream`) experience high concurrency (dozens of browser dashboard tabs or automated monitoring listeners), naive HTTP/2 streaming implementations experience severe performance regressions:
1. **Frame Delivery Latency Spikes**: Delivery latency from event creation to client socket write degrades from < 10ms to > 500ms, defeating real-time telemetry.
2. **Connection Drop Cascades**: High event emission rates saturate socket write buffers, causing socket timeouts and sudden disconnects.
3. **Reconnection Burst Avalanches**: When multiple clients disconnect and reconnect simultaneously with `Last-Event-ID`, catch-up replay queries overwhelm the server.
4. **Head-of-Line Blocking**: Slow clients consuming events sluggishly block event distribution to faster clients.
5. **Memory Bloat from Pending Sockets**: Retaining high numbers of un-flushed connection sockets exhausts Node.js V8 memory.

### 1.2. Scope & Behavioral Boundaries
The `sse-throughput-benchmarker` skill stress-tests SSE streaming architectures against strict Non-Functional Requirements (NFRs):
- Simulates concurrent subscriber loads (10 to 500 concurrent HTTP/2 connections).
- Injects sustained event emission bursts (100 to 1,000 frames/sec).
- Measures end-to-end frame delivery latency percentiles (p50, p95, p99).
- Evaluates socket drop rates, reconnection catch-up latency, and buffer backpressure.
- Emits structured streaming performance profiles and pass/fail verdicts to Blackboard.

---

## 2. Triggering Conditions & Classification

### 2.1. Positive Triggers
- Performance benchmarking executed by `performance`.
- Pre-release validation of telemetry streaming endpoints.
- Verifying architectural decision `ESC-902` (Telemetry Event Gateway).
- Explicit keywords: "SSE benchmark", "streaming throughput", "SSE latency", "concurrent subscriber test", "frame delivery latency".

### 2.2. Negative Triggers
- Implementing the underlying SSE streaming endpoint (delegated to `developer` via `sse-streamer`).
- Benchmarking LanceDB vector database indexing (delegated to `lancedb-indexer-profiler`).
- Analyzing Node.js heap memory leaks (delegated to `heap-leak-analyzer`).
- Token bucket rate limiting (delegated to `redis-token-bucket`).

---

## 3. Invariants & Non-Negotiable Rules

1. **P99_DELIVERY_LATENCY_BOUND = MANDATORY**: Under 100 concurrent subscribers at 200 events/sec, p99 frame delivery latency must remain < 50ms. Defect code: `SSE_P99_LATENCY_BREACH`.
2. **ZERO_FRAME_LOSS = MANDATORY**: All connected subscribers with healthy sockets must receive 100% of emitted event frames. Defect code: `SSE_FRAME_LOSS_DETECTED`.
3. **MAXIMUM_SOCKET_DROP_RATE = MANDATORY**: Socket disconnection rate due to server-side buffer overflows must be strictly 0.0%. Defect code: `SOCKET_DROP_RATE_EXCEEDED`.
4. **RECONNECT_BURST_BOUND = MANDATORY**: Processing 50 concurrent `Last-Event-ID` reconnection replays must complete within 250ms. Defect code: `RECONNECT_BURST_FAILURE`.
5. **ISOLATED_PORT_MANDATORY = MANDATORY**: Benchmarks must run on dedicated test ports with simulated mock event streams to avoid disrupting active agent services.

---

## 4. Rigid Data Contracts & Schemas

### 4.1. SSE Benchmark Profile Schema (`SSEBenchmarkProfile`)
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "SSEBenchmarkProfile",
  "type": "object",
  "required": [
    "benchmark_id",
    "target_endpoint",
    "concurrent_subscribers",
    "events_emitted_total",
    "verdict",
    "throughput_eps",
    "latency_metrics",
    "drop_rate_percentage",
    "benchmarked_at_utc"
  ],
  "properties": {
    "benchmark_id": { "type": "string", "format": "uuid" },
    "target_endpoint": { "type": "string" },
    "concurrent_subscribers": { "type": "integer", "minimum": 1 },
    "events_emitted_total": { "type": "integer", "minimum": 1 },
    "verdict": { "type": "string", "enum": ["PASS", "FAIL"] },
    "throughput_eps": { "type": "number", "minimum": 0 },
    "latency_metrics": {
      "type": "object",
      "required": ["p50_ms", "p95_ms", "p99_ms"],
      "properties": {
        "p50_ms": { "type": "number" },
        "p95_ms": { "type": "number" },
        "p99_ms": { "type": "number" }
      },
      "additionalProperties": false
    },
    "drop_rate_percentage": { "type": "number", "minimum": 0 },
    "benchmarked_at_utc": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}
```

### 4.2. SSE Benchmark Defect Report Schema (`SSEBenchmarkDefectReport`)
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "SSEBenchmarkDefectReport",
  "type": "object",
  "required": ["defect_id", "violation_code", "measured_value", "threshold", "error_message", "timestamp_utc"],
  "properties": {
    "defect_id": { "type": "string", "format": "uuid" },
    "violation_code": {
      "type": "string",
      "enum": [
        "SSE_P99_LATENCY_BREACH",
        "SSE_FRAME_LOSS_DETECTED",
        "SOCKET_DROP_RATE_EXCEEDED",
        "RECONNECT_BURST_FAILURE"
      ]
    },
    "measured_value": { "type": "string" },
    "threshold": { "type": "string" },
    "error_message": { "type": "string" },
    "timestamp_utc": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}
```

---

## 5. Formal Execution Algorithm

### Step 1: Initialize Benchmark Test Harness
1. Start dedicated SSE telemetry server on test port.
2. Initialize metrics collectors and high-resolution timer.

### Step 2: Ramp Up Concurrent Subscribers
1. Establish 100 concurrent HTTP/2 EventSource connections.
2. Assert 100% of handshakes receive HTTP 200 with `text/event-stream`.

### Step 3: Sustained Event Broadcasting
1. Emit 1,000 telemetry frames at 200 frames/sec over 5 seconds.
2. Each frame contains high-resolution monotonic send timestamp: `t_send`.
3. Client listeners calculate delivery latency: `t_delivery = t_receive - t_send`.

### Step 4: Reconnection Burst Simulation
1. Abruptly terminate 50 client connections.
2. Immediately reconnect with `Last-Event-ID` set to 50 frames behind.
3. Measure duration to complete backlog catch-up replay.

### Step 5: Compute Percentiles & Evaluate Invariants
1. Collate all recorded delivery latencies.
2. Compute `p50_ms`, `p95_ms`, and `p99_ms`.
3. Check invariants:
   - IF `p99_ms >= 50.0`: record `SSE_P99_LATENCY_BREACH`.
   - IF `drop_rate_percentage > 0.0`: record `SOCKET_DROP_RATE_EXCEEDED`.
4. Determine `verdict` (`PASS` or `FAIL`).

### Step 6: Teardown & Blackboard Publication
1. Terminate all test subscriber sockets.
2. Construct `SSEBenchmarkProfile`.
3. Write profile to Blackboard (`agent-memory`) tagged `["performance", "target:sse", "verdict:<verdict>"]`.

---

## 6. Concrete Telemetry & Defect Codes

### 6.1. Telemetry Log Markers
- `=== SSE BENCHMARK STARTED: Subscribers: [count] Rate: [eps] eps ===`
- `[SSE_RAMP_UP] 100 subscribers connected in [ms]ms`
- `[SSE_BROADCAST_PASS] Emitted [count] frames. Throughput: [eps] eps`
- `[SSE_LATENCY_METRICS] p50: [p50]ms, p95: [p95]ms, p99: [p99]ms`
- `=== SSE BENCHMARK COMPLETED: Verdict: [PASS|FAIL] ===`

### 6.2. Defect Codes
- `SSE_P99_LATENCY_BREACH`: p99 delivery latency exceeded 50ms threshold.
- `SSE_FRAME_LOSS_DETECTED`: One or more connected subscribers dropped event frames.
- `SOCKET_DROP_RATE_EXCEEDED`: Unintended client disconnections occurred during benchmark.
- `RECONNECT_BURST_FAILURE`: Replay catch-up latency exceeded 250ms SLA.

---

## 7. Few-Shot Operational Walkthroughs

### 7.1. Scenario 1: Successful Throughput Benchmark
**Target**: `/api/v1/telemetry/stream`.
**Trace**:
- 100 concurrent subscribers connected.
- 1,000 frames broadcasted at 200 eps.
- Latencies: p50 = 4.2ms, p95 = 18.1ms, p99 = 31.4ms (< 50ms SLA).
- Drop rate: 0.0%.
- Verdict: `PASS`. Emits `=== SSE BENCHMARK COMPLETED: Verdict: PASS ===`.

### 7.2. Scenario 2: Detecting Unbuffered Socket Backpressure
**Trace**:
- At 500 subscribers, unbuffered sockets fill Node.js stream buffers.
- p99 latency spikes to 142ms (> 50ms).
- 4 connections disconnect abruptly (EMFILE / socket reset).
- Invariant 1 and 3 trip: `SSE_P99_LATENCY_BREACH`, `SOCKET_DROP_RATE_EXCEEDED`.
- Verdict: `FAIL`. Developer notified to implement write backpressure and socket draining.