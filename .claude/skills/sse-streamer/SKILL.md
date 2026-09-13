---
name: sse-streamer
description: Implements Server-Sent Events (SSE) via HTTP/2 streaming endpoints, connection life-cycle management, auto-reconnect backplanes, and structured agent event broadcasting for live UI telemetry.
---

# SSE Streamer (sse-streamer)

## 1. Domain Problem & Scope

### 1.1. Context & Streaming Failure Modes
Real-time telemetry for multi-agent workflows requires delivering agent reasoning turns (Thoughts, Actions, Observations), run logs, and ticket status changes to the frontend dashboard with sub-50ms latency. Without robust SSE engineering:
1. **Connection Exhaustion**: High-frequency agent logs leak client connections or socket descriptors, causing backend crashes.
2. **Buffer Bloat & Memory Leaks**: Retaining undelivered event frames in memory during slow client reads leads to V8 heap exhaustion.
3. **Dropped Messages on Reconnect**: Transient network drops cause clients to lose event sequences without backpressure or replay buffers.

### 1.2. Scope & Behavioral Boundaries
The `sse-streamer` skill standardizes the implementation of Server-Sent Events over HTTP/2:
- Configures proper HTTP headers (`Content-Type: text/event-stream`, `Cache-Control: no-cache`, `Connection: keep-alive`).
- Implements client connection registry with unique subscriber IDs and heartbeat ping-pongs.
- Enforces HTTP/2 multiplexing for concurrent agent telemetry channels.
- Emits structured event frames complying with W3C SSE specifications (`id`, `event`, `data`, `retry`).
- Handles graceful client disconnects (`req.on('close')`) with automatic resource cleanup.

---

## 2. Triggering Conditions & Classification

### 2.1. Positive Triggers
- Implementing real-time log, turn, and state streaming endpoints by `developer`.
- Connecting the Neumorphic Dashboard ([`artifacts/dashboard`](file:///home/sr/Projects/Workspace/multi-agents-orchestrator/artifacts/dashboard)) to backend agent events.
- Building the telemetry event gateway (selected in `ESC-902`).
- Explicit keywords: "SSE", "Server-Sent Events", "HTTP/2 streaming", "live telemetry", "event stream".

### 2.2. Negative Triggers
- Bi-directional full-duplex binary communication requiring WebSockets.
- File uploads or static asset serving.
- Relational database schema migrations (delegated to `db-migration-executor`).

---

## 3. Invariants & Non-Negotiable Rules

1. **PROPER_HEADERS_MANDATORY = MANDATORY**: Every SSE response stream must emit `text/event-stream`, `no-cache`, and `keep-alive` before writing event frames.
2. **ZERO_SOCKET_LEAKS = MANDATORY**: When a client terminates or aborts a request, the connection handler must unregister the client and release all event listeners immediately.
3. **STRUCTURED_FRAMING = MANDATORY**: All emitted data frames must be valid JSON objects preceded by `data: ` and terminated by double newlines (`\n\n`).
4. **HEARTBEAT_KEEPALIVE = MANDATORY**: An empty comment heartbeat (`: ping\n\n`) must be sent at least every 15 seconds to prevent intermediate proxy timeouts.
5. **BOUNDED_EVENT_BUFFER = MANDATORY**: Per-subscriber replay buffers must be capped at 100 recent messages to prevent unbounded heap growth.

---

## 4. Rigid Data Contracts & Schemas

### 4.1. SSE Telemetry Frame Schema
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "SSETelemetryFrame",
  "type": "object",
  "required": ["id", "event", "data", "timestamp"],
  "properties": {
    "id": { "type": "string" },
    "event": {
      "type": "string",
      "enum": ["turn", "log", "ticket_update", "pipeline_update", "heartbeat"]
    },
    "data": {
      "type": "object",
      "required": ["ticket_id", "role"],
      "properties": {
        "ticket_id": { "type": "string" },
        "role": { "type": "string" },
        "turn_type": { "type": "string", "enum": ["Thought", "Action", "Observation"] },
        "content": { "type": "string" },
        "status": { "type": "string" }
      },
      "additionalProperties": true
    },
    "timestamp": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}
```

---

## 5. Execution Algorithm

1. **Route Setup**: Define GET `/api/v1/stream` endpoint on HTTP/2 Express/Fastify server.
2. **Header Emission**: Write `200 OK` with `text/event-stream` and cache headers.
3. **Register Subscriber**: Assign subscriber ID, add connection to active client set.
4. **Attach Abort Listener**: Listen for `close` and `error` events to trigger automatic unsubscription.
5. **Heartbeat Timer**: Schedule interval to emit `: ping\n\n` every 15 seconds.
6. **Event Dispatch**: On receiving agent event from internal event bus, serialize to JSON and write `id`, `event`, and `data` lines.
7. **Flushing**: Flush write buffer to enforce immediate frame delivery.
