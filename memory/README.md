# Research Memory

Psychopathe does not rely on ordinary agent memory alone. Research Memory is a layered
institutional store, culminating in a **research graph** — potentially one of
Psychopathe's most valuable assets.

```
                    RESEARCH MEMORY
                          │
       ┌──────────────────┼──────────────────┐
       ▼                  ▼                  ▼
   Knowledge          Experiments         Skills
   Memory              Memory            Memory
       │                  │                  │
       ▼                  ▼                  ▼
   Papers / facts     Results / logs    Procedures
       │                  │                  │
       └──────────────────┼──────────────────┘
                          ▼
                    Research Graph
```

## Layers

- **Knowledge Memory** (`memory/knowledge_memory/`) — papers, facts, external knowledge,
  retained institutional knowledge.
- **Experiments Memory** (`memory/experiments_memory/`) — results and logs from every
  experiment, including failures.
- **Skills Memory** (`memory/skills_memory/`) — procedures, capabilities, and proven
  techniques an agent can reuse.
- **Research Graph** (`memory/research_graph/`) — the connective structure linking
  problems, hypotheses, experiments, results, discoveries, and new hypotheses.

## The Research Graph

The graph connects:

```
Problem
  ↓
Hypothesis
  ↓
Experiment
  ↓
Result
  ↓
Discovery
  ↓
New hypothesis
```

Every edge is traceable: any discovery can be followed back to the experiment and
hypothesis that produced it, and forward to the hypotheses it spawned.

## Why It Matters

- **Prevents duplicated work** — "Has this been attempted?" is answered structurally.
- **Enables cross-department discovery** — a result in one domain is linked to an
  opportunity in another.
- **Retains institutional knowledge** — knowledge survives even as runtimes and agents
  change.
- **Feeds the loop** — new hypotheses are generated from the graph and returned to
  Research Intelligence.
