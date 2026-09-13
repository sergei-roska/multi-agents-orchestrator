---
name: redis-token-bucket
description: Implements distributed token bucket and sliding window rate limiting via Redis Lua scripts, enforcing deterministic request throttling, API quota management, and burst control across multi-agent clusters.
---

# Redis Token Bucket (redis-token-bucket)

## 1. Domain Problem & Scope

### 1.1. Context & Throttling Failure Modes
Autonomous agent swarms generating high-frequency tool invocations and LLM API calls rapidly overwhelm external APIs and internal services. Without distributed rate limiting:
1. **API Rate Limit Penalties**: Hitting upstream HTTP 429 Too Many Requests triggers cascading exponential backoffs and stalled execution.
2. **Distributed Race Conditions**: Independent agent processes checking in-memory counters read stale counts, allowing massive burst overages.
3. **Thundering Herd Storms**: When a cooldown period ends, all queued agents retry simultaneously, immediately re-tripping the rate limiter.
4. **Key Expiration Leaks & Memory Bloat**: Redis rate-limiting keys without TTLs consume memory indefinitely.
5. **Clock Drift Inaccuracies**: Inconsistent system clocks across container instances cause desynchronized refill calculations.

### 1.2. Scope & Behavioral Boundaries
The `redis-token-bucket` skill standardizes distributed rate limiting and token throttling:
- Implements the classic Token Bucket algorithm using atomic Redis Lua scripts (`EVALSHA`).
- Supports configurable capacity, refill rates (tokens per second), and burst multipliers.
- Calculates fractional token refills based on high-resolution monotonic millisecond timestamps.
- Returns standardized rate-limit headers (`X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`).
- Automatically assigns key time-to-live (TTL) to prevent memory accumulation in Redis.

---

## 2. Triggering Conditions & Classification

### 2.1. Positive Triggers
- Protecting external LLM provider APIs (OpenAI, Gemini, Anthropic) from exceeding Tier limits.
- Throttling incoming API routes on the gateway executed by `developer`.
- Controlling tool invocation bursts across parallel subagent clusters.
- Explicit keywords: "rate limit", "token bucket", "throttle requests", "Redis rate limiter", "prevent 429".

### 2.2. Negative Triggers
- Managing agent circuit breaker state transitions (delegated to `circuit-breaker`).
- Profiling LanceDB indexing throughput (delegated to `lancedb-indexer-profiler`).
- Benchmarking SSE streaming latency (delegated to `sse-throughput-benchmarker`).
- Enforcing database read-only policies (delegated to `mcp-guardrail-enforcer`).

---

## 3. Invariants & Non-Negotiable Rules

1. **ATOMIC_LUA_EXECUTION = MANDATORY**: Token calculations, refills, and deductions must execute within a single atomic Redis Lua script. Multi-step Redis commands (GET then SET) are strictly forbidden. Defect code: `NON_ATOMIC_RATE_LIMIT`.
2. **TOKEN_CAPACITY_BOUND = MANDATORY**: Accumulated tokens must never exceed the declared bucket `capacity`. Defect code: `TOKEN_BUCKET_OVERFLOW`.
3. **FAIL_SAFE_DEGRADATION = MANDATORY**: If Redis is unreachable, the limiter must fail closed or fallback to a conservative local in-memory token bucket. Defect code: `REDIS_CONNECTION_FAILURE`.
4. **DETERMINISTIC_TTL = MANDATORY**: Every Redis rate limit key must have an expiration TTL computed as `ceil(capacity / refill_rate_per_sec) * 2`.
5. **MONOTONIC_TIMESTAMP_SOURCE = MANDATORY**: Refill math must rely on Redis server time (`redis.call('TIME')`) to eliminate client clock drift.

---

## 4. Rigid Data Contracts & Schemas

### 4.1. Token Bucket Configuration Schema (`TokenBucketConfig`)
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "TokenBucketConfig",
  "type": "object",
  "required": ["bucket_id", "capacity", "refill_rate_per_sec"],
  "properties": {
    "bucket_id": { "type": "string", "pattern": "^tb:[a-zA-Z0-9_:-]+$" },
    "capacity": { "type": "number", "minimum": 1 },
    "refill_rate_per_sec": { "type": "number", "minimum": 0.1 },
    "requested_tokens": { "type": "number", "minimum": 1, "default": 1 },
    "fail_mode": { "type": "string", "enum": ["FAIL_CLOSED", "FAIL_OPEN", "FALLBACK_MEMORY"], "default": "FAIL_CLOSED" }
  },
  "additionalProperties": false
}
```

### 4.2. Rate Limit Evaluation Result Schema (`RateLimitCheckResult`)
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "RateLimitCheckResult",
  "type": "object",
  "required": ["bucket_id", "allowed", "remaining_tokens", "reset_after_ms"],
  "properties": {
    "bucket_id": { "type": "string" },
    "allowed": { "type": "boolean" },
    "remaining_tokens": { "type": "number", "minimum": 0 },
    "reset_after_ms": { "type": "integer", "minimum": 0 },
    "headers": {
      "type": "object",
      "required": ["X-RateLimit-Limit", "X-RateLimit-Remaining", "X-RateLimit-Reset"],
      "properties": {
        "X-RateLimit-Limit": { "type": "string" },
        "X-RateLimit-Remaining": { "type": "string" },
        "X-RateLimit-Reset": { "type": "string" }
      },
      "additionalProperties": false
    }
  },
  "additionalProperties": false
}
```

---

## 5. Formal Execution Algorithm

### Step 1: Ingest Invocation Request
1. Parse `bucket_id` (e.g. `tb:agent:developer:gemini-pro`).
2. Identify `requested_tokens` (default: 1).

### Step 2: Prepare Redis Lua Script
1. The Lua script executes atomically inside Redis:
   ```lua
   local key = KEYS[1]
   local capacity = tonumber(ARGV[1])
   local refill_rate = tonumber(ARGV[2])
   local requested = tonumber(ARGV[3])
   local now = tonumber(ARGV[4])

   local data = redis.call('HMGET', key, 'tokens', 'last_updated')
   local tokens = tonumber(data[1])
   local last_updated = tonumber(data[2])

   if not tokens then
     tokens = capacity
     last_updated = now
   else
     local elapsed = math.max(0, now - last_updated) / 1000
     tokens = math.min(capacity, tokens + (elapsed * refill_rate))
     last_updated = now
   end

   local allowed = 0
   if tokens >= requested then
     tokens = tokens - requested
     allowed = 1
   end

   local ttl = math.ceil(capacity / refill_rate) * 2
   redis.call('HMSET', key, 'tokens', tokens, 'last_updated', last_updated)
   redis.call('EXPIRE', key, ttl)

   return { allowed, tokens, math.ceil((capacity - tokens) / refill_rate * 1000) }
   ```

### Step 3: Execute Script via EVALSHA
1. Dispatch Lua script with server timestamp `now_ms`.
2. Parse response: `[allowed_int, remaining_tokens, reset_ms]`.

### Step 4: Header Assembly & Decision Gating
1. Set `allowed = (allowed_int == 1)`.
2. Construct HTTP headers:
   - `X-RateLimit-Limit`: `capacity`
   - `X-RateLimit-Remaining`: `remaining_tokens`
   - `X-RateLimit-Reset`: `ceil(reset_ms / 1000)`
3. IF `allowed == false`:
   - Emit telemetry marker: `[RATE_LIMIT_BLOCKED] Bucket: [bucket_id] Remaining: [tokens] ResetIn: [reset_ms]ms`.
   - Return 429 response or pause execution.
4. ELSE:
   - Permit execution.

---

## 6. Concrete Telemetry & Defect Codes

### 6.1. Telemetry Log Markers
- `=== TOKEN BUCKET CHECK: [bucket_id] Requested: [tokens] ===`
- `[RATE_LIMIT_PASS] Allowed. Remaining: [tokens]`
- `[RATE_LIMIT_BLOCKED] Exceeded capacity. Reset in: [ms]ms`
- `[RATE_LIMIT_REDIS_ERR] Redis connection failed; falling back to: [mode]`

### 6.2. Defect Codes
- `RATE_LIMIT_EXCEEDED`: Request rejected due to insufficient tokens.
- `REDIS_CONNECTION_FAILURE`: Unable to connect to Redis instance.
- `TOKEN_BUCKET_OVERFLOW`: Internal token count exceeded configured capacity.
- `NON_ATOMIC_RATE_LIMIT`: Rate limiting performed outside atomic Lua script.

---

## 7. Few-Shot Operational Walkthroughs

### 7.1. Scenario 1: Successful Token Consumption
**Bucket**: `tb:llm:gemini` (capacity: 60, refill: 1 token/sec).
**Trace**:
1. Agent dispatches call requiring 1 token.
2. Redis script runs: current tokens = 60, after deduction = 59.
3. Allowed: true. Headers: Remaining = 59.
4. Call proceeds with zero latency delay.

### 7.2. Scenario 2: Blocking on Burst Exhaustion
**Trace**:
1. Swarm makes 65 simultaneous requests.
2. First 60 requests consume all 60 tokens (allowed = true).
3. Request 61 evaluates: tokens = 0 < 1. Allowed = false.
4. Script returns reset time = 1000ms.
5. Rate limiter rejects request 61 with HTTP 429 and `X-RateLimit-Reset: 1`. Swarm pauses until tokens refill.