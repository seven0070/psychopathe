# Evaluation Layer

Independent evaluation is critical. A research agent must **never** self-certify its own
success.

## The Rule

```
Research Agent
      ↓
Implementation
      ↓
Independent Evaluator
      ↓
Benchmark
      ↓
Evidence
      ↓
Research Intelligence
```

## Independence & Anonymization

The evaluator should **ideally not know which agent produced the solution**. This
reduces self-confirmation and hallucinated breakthroughs. Evaluation and execution are
separate concerns in separate layers.

## Components

- `evaluation/evaluator.md` — the independent evaluator's role and anonymized procedure.
- `evaluation/reproducibility.md` — how results are reproduced and reported.
- `evaluation/benchmarks/` — benchmark definitions used for evaluation.

## What Counts as Evidence

- Benchmark results with defined protocols
- Reproduction rates ("reproduced 7/10 times")
- Logs and metrics captured from the run
- Independent evaluation notes from the Research Council's Evaluator and Skeptic

Claims with only agent self-reporting and no independent evidence are marked as
unverified and not promoted.
