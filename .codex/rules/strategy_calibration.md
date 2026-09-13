---
trigger: always_on
description: Calibrates process strictness to task complexity before activating formal orchestration.
---

# Strategy Calibration Rule

## Context

A detailed framework is a capability, not proof that every task requires its full ceremony. Mechanical migration of existing artifacts is different from synthesis, design, or adversarial validation of new behavior.

## Directives

1. Before selecting a workflow, classify the task by real scope, error cost, artifact complexity, and reference provenance.
2. Inspect how the reference artifact was produced. A reference created in one prompt is evidence that faithful copy and adaptation may be sufficient.
3. For mechanical migrations, use the simplest correct process: copy existing artifacts, adapt the target format and local paths, and run focused validation.
4. Do not dispatch per-file multi-stage generation, retries, model escalation, or consensus machinery unless the task requires new synthesis or the user explicitly requests process validation.
5. If a quality gate reports that the target is incomplete because the requested artifacts have not been created yet, treat that as a workflow mismatch. Re-evaluate the premise instead of adding retries or escalation.
6. Preserve real safety and correctness checks that apply to the target, but do not use a synthesis pipeline to validate whether a copy operation is allowed.
7. Prefer direct evidence from the reference and the requested outcome over abstract procedural complexity.
