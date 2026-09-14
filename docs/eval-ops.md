# Evaluation and Self-Optimization Runtime

This repository now includes one operational loop for the `.agents`, `.claude`, and `.codex` packs.

## Evals

Use `--dry-run` only for deterministic harness validation. A live run requires a Python executor
callable in `module:function` form. The callable receives one eval case and returns text or a JSON
object.

```bash
python3 scripts/evals_runner.py --runs 3 --executor my_evals:execute
```

The runner discovers `evals.json` files in all three catalogs, calculates unbiased Pass@k, checks
per-case and overall regressions, and writes `eval_reports/junit.xml` and
`eval_reports/summary.json`.

## Telemetry

`telemetry.DAGTracer` writes completed spans to JSONL and propagates a W3C `traceparent` through
Blackboard dispatch payloads. Configure optional HTTP exporters with:

- `OTEL_EXPORTER_OTLP_ENDPOINT`
- `LANGFUSE_HOST`, `LANGFUSE_PUBLIC_KEY`, and `LANGFUSE_SECRET_KEY`
- `PHOENIX_COLLECTOR_ENDPOINT`

Generate a latency and error heatmap with:

```bash
python3 scripts/telemetry_report.py --telemetry-dir telemetry_logs
```

## Prompt optimization

The optimizer checkpoints the target prompt before mutation and rolls it back if the candidate
fails evals or the regression gate. Supply live G-Eval and proposal adapters as `module:function`:

```bash
python3 scripts/prompt_optimizer.py \
  --target-prompt .agents/agents/eval-ops-optimizer.md \
  --judge my_eval_ops:judge \
  --proposer my_eval_ops:propose \
  --executor my_evals:execute
```

For native DSPy optimization, install `requirements-eval-ops.txt` and add `--use-dspy`. DSPy must
be configured with a language model before the command is run. Without `--use-dspy`, the local
deterministic proposal logic remains available for offline operation.
