# Research Council

A multi-agent structure for deliberating on hypotheses, experiments, and direction.
Rather than a single "CEO agent," several agents with **different objectives** critique a
proposal, and their combined judgment shapes the decision.

```
                    RESEARCH COUNCIL
                          │
       ┌──────────────────┼──────────────────┐
       ▼                  ▼                  ▼
   Scientist          Engineer           Skeptic
       │                  │                  │
       ├──────────────┬───┴──────────────┬───┤
       ▼              ▼                  ▼
   Theorist       Experimenter       Wild Card
                          │
                          ▼
                      Evaluator
```

## Standing Members and Their Objectives

| Role | Objective it defends |
|------|----------------------|
| **Scientist** | Is the hypothesis scientifically plausible? |
| **Theorist** | Does the underlying theory support the claim? |
| **Engineer** | Can we actually build it? |
| **Experimenter** | Is the experiment design sound and testable? |
| **Skeptic** | What is wrong with it? |
| **Wild Card** | What fundamentally different approach exists? |
| **Evaluator** | Does the evidence support the claim? |

Each member has a different objective on purpose. The Scientist and the Skeptic naturally
push against each other; the Wild Card expands the space while the Engineer constrains it
to the buildable. This is much stronger than spawning five identical LLM agents.

## Triggers

The Council convenes when a proposal passes Research Intelligence prioritization, before
a research program or major experiment is funded, and again when results are ready for
evaluation.

## Output

The Council produces a recommendation (proceed / revise / kill), a set of required
experiments, and an assigned priority. Disagreements are recorded as structured notes and
retained in Research Memory.
