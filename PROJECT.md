# PROJECT.md — Strategic Project Roadmap

This file tracks strategic projects and initiatives across the Psychopathe division.
Projects live inside **research programs** (`programs/`) and are executed as structured
**experiments** (`research/`). Research Intelligence decides what gets funded.

## Research Selection Mechanism

Not every idea becomes a project. Research Intelligence
(`departments/00_research_intelligence/`) gates ideas through:

1. **Opportunity Discovery** — Is the problem worth solving, is the approach novel?
2. **Research Prioritization** — Does it outrank competing initiatives?
3. **Strategy** — Does it advance the research agenda?

## Project Lifecycle

Every research project moves through states automatically:

```
IDEA
 ↓
HYPOTHESIS
 ↓
EXPLORATION
 ↓
PROTOTYPE
 ↓
EXPERIMENT
 ↓
VALIDATION
 ↓
REPRODUCTION
 ↓
RESEARCH BREAKTHROUGH
 ↓
PRODUCTIZATION
```

And a failure path:

```
IDEA
 ↓
EXPERIMENT
 ↓
FAILED
 ↓
ARCHIVED
```

Failed projects are archived with structured failure records
(`research/failures/`) so the knowledge is retained.

## Programs

Projects belong to research programs created by Research Intelligence
(`programs/README.md`). Example:

```
PROGRAM: Post-Transformer Intelligence
Projects:
├── SSM reasoning
├── recurrent memory
├── neural memory
├── hybrid architectures
└── inference experiments
```

## Active Projects

> Placeholder for the current strategic roadmap. Populate as programs and projects are
> spun up by Research Intelligence. Each entry should include: program, sponsoring
> department, required capabilities, status (per the lifecycle above), and next
> milestone.

## Resource Budgets

Each active project receives explicit budgets (CPU, GPU, API, time, agents) per
`governance/resource_policy.md`, allocated by research priority.

## Contributing

When a project is approved by Research Intelligence:

1. Assign it to a research program in `programs/`.
2. Record its lifecycle status in this file.
3. Specify required capabilities; the Agent Layer composes a team (`roles/`).
4. Register the hypothesis and experiments under `research/`.
5. Route results through independent evaluation (`evaluation/`) and into research memory
   (`memory/`).
6. Keep the status field current as the project advances through its lifecycle.
