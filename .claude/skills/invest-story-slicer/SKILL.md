---
name: invest-story-slicer
description: Decomposes unstructured requirements and Jira issues into Independent, Negotiable, Valuable, Estimable, Small, and Testable user stories with strict Gherkin acceptance criteria and Definition of Ready validation.
---

# INVEST Story Slicer (invest-story-slicer)

## 1. Domain Problem & Scope

### 1.1. Context & Slicing Failure Modes
Unstructured feature requests or oversized Jira epics lead to ambiguity, misaligned implementation, and scope creep. Without systematic story slicing:
1. **Oversized Work Packages**: Epics spanning multiple roles cause massive blast radiuses and uncoordinated code mutations.
2. **Ambiguous Acceptance Criteria**: Vague requirements without deterministic test specifications create endless review loops.
3. **Hidden Dependencies**: Interdependent stories deadlock parallel developer streams.

### 1.2. Scope & Behavioral Boundaries
The `invest-story-slicer` skill enforces systematic decomposition of raw requirements into INVEST-compliant user stories:
- Slices requirements along vertical business-value slices, not horizontal technical layers.
- Enforces Gherkin format (Given/When/Then) for every acceptance criterion.
- Asserts that each story is assigned to exactly one primary operational role.
- Computes estimated story points and bounds the write surface for downstream architectural analysis.

---

## 2. Triggering Conditions & Classification

### 2.1. Positive Triggers
- Sprint intake triage by `project-manager`.
- Ingestion of unstructured user requests or raw Jira epics.
- Decomposing feature requests into atomic tickets on the Kanban board.
- Explicit keywords: "slice story", "INVEST criteria", "acceptance criteria", "Gherkin scenarios", "intake triage".

### 2.2. Negative Triggers
- Architectural contract definition (delegated to `freeze-contract`).
- Implementation of code or unit tests (delegated to `fsm-state-implementer`).
- Code review or diff verification (delegated to `diff-blast-verifier`).

---

## 3. Invariants & Non-Negotiable Rules

1. **INVEST_COMPLIANCE = MANDATORY**: Every sliced story must satisfy Independent, Negotiable, Valuable, Estimable, Small (<= 5 story points), and Testable criteria.
2. **GHERKIN_CRITERIA_MANDATORY = MANDATORY**: Every story must contain at least one Given/When/Then acceptance scenario.
3. **SINGLE_ROLE_OWNERSHIP = MANDATORY**: Each sliced story must map to exactly one primary operational role.
4. **NO_ESTIMATE_OVER_LIMIT = MANDATORY**: Any story estimated at > 5 story points must be recursively decomposed.
5. **ZERO_RAW_FLUFF = MANDATORY**: Strips conversational preamble, marketing adjectives, and subjective claims from the resulting story package.

---

## 4. Rigid Data Contracts & Schemas

### 4.1. Sliced Story Package Schema
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "InvestStoryPackage",
  "type": "object",
  "required": ["epic_id", "stories"],
  "properties": {
    "epic_id": { "type": "string" },
    "stories": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["story_id", "title", "assigned_role", "user_story", "acceptance_criteria", "story_points"],
        "properties": {
          "story_id": { "type": "string", "pattern": "^STORY-[0-9]+$" },
          "title": { "type": "string" },
          "assigned_role": { "type": "string" },
          "user_story": { "type": "string" },
          "acceptance_criteria": {
            "type": "array",
            "items": { "type": "string" },
            "minItems": 1
          },
          "story_points": { "type": "integer", "minimum": 1, "maximum": 5 }
        }
      },
      "minItems": 1
    }
  },
  "additionalProperties": false
}
```

---

## 5. Execution Algorithm

1. **Ingest Raw Input**: Parse input text, Jira ticket description, or operator prompt.
2. **Extract Business Goals**: Identify core business outcomes and end-user personas.
3. **Vertical Slicing**: Decompose goals into atomic units of value.
4. **Format User Stories**: Structure as "As a [role], I want [capability] so that [benefit]".
5. **Author Gherkin Acceptance Criteria**: Write Given/When/Then test scenarios for each story.
6. **Assign Primary Role**: Designate the single operational role responsible for execution.
7. **Estimate Effort**: Assign Fibonacci story points (1, 2, 3, or 5). If > 5, re-slice.
8. **Verify Package**: Validate final JSON artifact against schema.
