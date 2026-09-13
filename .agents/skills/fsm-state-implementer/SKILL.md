---
name: fsm-state-implementer
description: Implements deterministic Finite State Machines (FSM) in TypeScript with strict transition tables, explicit state guards, atomic entry/exit actions, and illegal transition rejection.
---

# FSM State Implementer (fsm-state-implementer)

## 1. Domain Problem & Scope

### 1.1. Context & State Explosion Failure Modes
Complex asynchronous workflows in multi-agent environments (such as task lifecycles, connection management, or payment pipelines) often rely on ad-hoc boolean flags (`isLoading`, `isFailed`, `canRetry`). When implemented naively:
1. **Impossible State Combinations**: Simultaneous flags (e.g. `isLoading: true` and `isFailed: true`) create undefined, buggy application behaviors.
2. **Illegal State Transitions**: An entity transitions directly from `INITIAL` to `COMPLETED` bypassing validation guards and business invariants.
3. **Orphaned Partial Side Effects**: An action halfway through a transition fails without rolling back the entity's state, corrupting system consistency.
4. **Silent Event Swallowing**: Events fired during unhandled states are ignored without telemetry or error signaling.
5. **Race Condition Collisions**: Concurrent events arrive while an asynchronous state action is running, causing interleaved mutations.

### 1.2. Scope & Behavioral Boundaries
The `fsm-state-implementer` skill standardizes the authoring and execution of deterministic Finite State Machines:
- Encodes state machines with exhaustive transition tables and discriminating TypeScript union types.
- Enforces explicit guard predicates that must evaluate to `true` before transitions are permitted.
- Executes atomic `onExit` and `onEntry` action hooks with error containment.
- Strictly rejects any undeclared or illegal transitions with structured defect reports.
- Emits real-time state change events to internal event buses and SSE telemetry streams.

---

## 2. Triggering Conditions & Classification

### 2.1. Positive Triggers
- Implementing multi-stage workflow lifecycles executed by `developer`.
- Refactoring complex conditional branches (`switch`/`if-else` cascades) into state machines.
- Implementing connection lifecycles (e.g., SSE reconnect loops, WebSocket handshakes).
- Explicit keywords: "implement FSM", "state machine", "transition table", "state lifecycle", "FSM guards".

### 2.2. Negative Triggers
- Distributed consensus or multi-agent voting (delegated to `raft-quorum-consensus`).
- Multi-service distributed transactional rollbacks (delegated to `saga-transaction-manager`).
- Defining abstract interface contracts without implementation (delegated to `freeze-contract`).
- Rate limiting or token throttling (delegated to `redis-token-bucket`).

---

## 3. Invariants & Non-Negotiable Rules

1. **EXHAUSTIVE_TRANSITION_TABLE = MANDATORY**: The transition table must explicitly map all permitted `(CurrentState, Event) -> NextState` combinations. Any unmapped combination triggers an immediate illegal transition defect. Defect code: `ILLEGAL_TRANSITION_ATTEMPTED`.
2. **GUARD_PREDICATE_EVALUATION = MANDATORY**: If a transition defines a guard condition, it must evaluate synchronously or asynchronously to a strict boolean before state change. Defect code: `GUARD_EVALUATION_FAILED`.
3. **ATOMIC_STATE_MUTATION = MANDATORY**: State variables must transition atomically only after `onExit` succeeds and before `onEntry` begins.
4. **ZERO_SILENT_DROPS = MANDATORY**: All state transitions and rejected transition attempts must emit structured log telemetry.
5. **DETERMINISTIC_INITIAL_STATE = MANDATORY**: The FSM must declare a single, non-ambiguous initial state upon instantiation.
6. **DISCRIMINATED_UNION_TYPES = MANDATORY**: States and events must be typed as TypeScript string literal discriminated unions.

---

## 4. Rigid Data Contracts & Schemas

### 4.1. FSM Definition Schema (`FSMDefinitionSchema`)
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "FSMDefinitionSchema",
  "type": "object",
  "required": ["fsm_id", "initial_state", "states", "events", "transitions"],
  "properties": {
    "fsm_id": { "type": "string", "pattern": "^fsm-[a-zA-Z0-9_-]+$" },
    "initial_state": { "type": "string" },
    "states": {
      "type": "array",
      "items": { "type": "string" },
      "minItems": 2
    },
    "events": {
      "type": "array",
      "items": { "type": "string" },
      "minItems": 1
    },
    "transitions": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["from", "event", "to"],
        "properties": {
          "from": { "type": "string" },
          "event": { "type": "string" },
          "to": { "type": "string" },
          "guard": { "type": ["string", "null"] },
          "action": { "type": ["string", "null"] }
        },
        "additionalProperties": false
      },
      "minItems": 1
    }
  },
  "additionalProperties": false
}
```

### 4.2. FSM Transition Defect Report Schema (`FSMTransitionDefectReport`)
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "FSMTransitionDefectReport",
  "type": "object",
  "required": ["defect_id", "fsm_id", "current_state", "attempted_event", "violation_code", "error_message", "timestamp_utc"],
  "properties": {
    "defect_id": { "type": "string", "format": "uuid" },
    "fsm_id": { "type": "string" },
    "current_state": { "type": "string" },
    "attempted_event": { "type": "string" },
    "violation_code": {
      "type": "string",
      "enum": [
        "ILLEGAL_TRANSITION_ATTEMPTED",
        "GUARD_EVALUATION_FAILED",
        "ACTION_EXECUTION_ERROR",
        "UNDEFINED_EVENT_TRIGGERED"
      ]
    },
    "error_message": { "type": "string" },
    "timestamp_utc": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}
```

---

## 5. Formal Execution Algorithm

### Step 1: Initialize FSM Instance
1. Set `current_state = initial_state`.
2. Attach event listeners and action dispatcher hooks.
3. Emit telemetry marker: `=== FSM INITIALIZED: [fsm_id] InitialState: [initial_state] ===`.

### Step 2: Ingest Transition Event
1. Receive incoming event trigger: `dispatch(event, payload)`.
2. Inspect transition table for matching entries where `from == current_state` AND `event == incoming_event`.
3. IF no matching transition found:
   - Emit Defect Report: `ILLEGAL_TRANSITION_ATTEMPTED`.
   - Throw `IllegalStateTransitionError`; reject event.

### Step 3: Guard Predicate Evaluation
1. IF matching transition specifies a `guard`:
   - Evaluate guard function: `guard_passed = await evaluateGuard(guard, payload)`.
   - IF `guard_passed == false`:
     - Emit Defect Report: `GUARD_EVALUATION_FAILED`.
     - Reject transition; remain in `current_state`.

### Step 4: Execute onExit Action
1. IF `current_state` defines `onExit`:
   - Execute `onExit` hook.
   - On error: abort transition; raise `ACTION_EXECUTION_ERROR`.

### Step 5: Atomic State Switch
1. Record `previous_state = current_state`.
2. Atomically update `current_state = target_state`.
3. Emit telemetry log marker: `[FSM_TRANSITION] [fsm_id]: [previous_state] -> [current_state] on [event]`.

### Step 6: Execute onEntry Action
1. IF `current_state` defines `onEntry`:
   - Execute `onEntry` hook with payload.
2. Publish state transition frame to SSE telemetry bus.

---

## 6. Concrete Telemetry & Defect Codes

### 6.1. Telemetry Log Markers
- `=== FSM INITIALIZED: [fsm_id] State: [initial_state] ===`
- `[FSM_EVENT_RECEIVED] Event: [event] CurrentState: [state]`
- `[FSM_GUARD_PASS] Guard [guard_name] passed for transition to [target]`
- `[FSM_TRANSITION] FSM: [fsm_id] [from] -> [to] Event: [event]`
- `[FSM_ILLEGAL_TRANSITION] Event [event] rejected in state [current_state]`

### 6.2. Defect Codes
- `ILLEGAL_TRANSITION_ATTEMPTED`: Event received for which no transition exists in the current state.
- `GUARD_EVALUATION_FAILED`: Guard condition evaluated to false; transition blocked.
- `ACTION_EXECUTION_ERROR`: Exception thrown during onEntry or onExit hook execution.
- `UNDEFINED_EVENT_TRIGGERED`: Dispatched event not recognized by FSM definition.

---

## 7. Few-Shot Operational Walkthroughs

### 7.1. Scenario 1: Ticket Lifecycle FSM Transition
**States**: `BACKLOG`, `IN_PROGRESS`, `UNDER_REVIEW`, `DONE`.
**Events**: `START_DEV`, `SUBMIT_PR`, `MERGE`.

**Execution Trace**:
1. Initial state: `BACKLOG`.
2. Event `START_DEV` received with payload `{ ticket_id: "T-101" }`.
3. Transition table maps `(BACKLOG, START_DEV) -> IN_PROGRESS`.
4. Guard `hasAssignedDeveloper` returns true.
5. Atomic switch: `BACKLOG -> IN_PROGRESS`.
6. Telemetry emitted: `[FSM_TRANSITION] fsm-ticket: BACKLOG -> IN_PROGRESS on START_DEV`.

### 7.2. Scenario 2: Rejecting Illegal Transition
**Current State**: `BACKLOG`.
**Incoming Event**: `MERGE`.
**Execution Trace**:
1. Event `MERGE` received.
2. Table lookup: no entry for `(BACKLOG, MERGE)`.
3. Invariant 1 trips: `ILLEGAL_TRANSITION_ATTEMPTED`.
4. State remains `BACKLOG`. Defect report emitted to Blackboard. Event rejected.