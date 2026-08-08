# Experiment Engine

The **experiment** — not the task — is the unit of work. Agents don't merely do tasks;
they conduct experiments. This is the major conceptual improvement that turns the
division from a task-executor into a research system.

## Registry Layout

```
research/
├── hypotheses/          Proposed, active, tested, supported, rejected hypotheses
├── experiments/         Structured experiment records (schema-driven)
├── results/             Evaluated outcomes of experiments
├── benchmarks/          Benchmark definitions and run logs
├── failures/            First-class failure records (knowledge, not waste)
├── discoveries/         Confirmed findings and breakthrough candidates
└── research_graph/      Links between problems, hypotheses, experiments, results
```

## Schemas

Structured records live in `research/schemas/`:

- `hypothesis.schema.json` — falsifiable statements and their origins
- `experiment.schema.json` — hypothesis, approach, baseline, variables, metrics,
  conclusion, next experiment
- `result.schema.json` — evaluated evidence, reproducibility, supported/refuted
- `failure.schema.json` — why it failed, conditions, what was learned, alternatives

## The Flow

1. Research Intelligence identifies a problem and creates a research program.
2. A hypothesis is proposed (from the program, the council, or the Lateral Research
   Protocol) and recorded in `hypotheses/`.
3. An experiment is designed and executed, producing an experiment record.
4. The result is **independently evaluated** (see `evaluation/`).
5. The outcome is promoted to `results/`, a failure to `failures/`, or a discovery to
   `discoveries/`.
6. The research graph is updated, and new hypotheses are generated — closing the loop.

## Asking the Memory

An agent should be able to ask: *"Has Psychopathe already attempted something similar?"*
and retrieve prior experiments and failures before repeating work.
