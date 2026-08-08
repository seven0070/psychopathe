# Research Intelligence — The Selection Layer

> **Canonical home:** `departments/00_research_intelligence/`
> The Research Intelligence layer now lives as Department 00 (the brain of the R&D
> organization). This document is kept as the architectural overview.

## What This Is

Research Intelligence is the layer of the Psychopathe division that sits **above** the
departments.

Its job is **not** to perform research. Its job is to determine **what research should
be performed** — and why.

## The Three Pillars

- **Opportunity** — Detect and evaluate technological problems worth solving, and surface
  alternative approaches.
- **Priorities** — Rank candidate initiatives against expected impact, cost, and
  readiness, and allocate effort where it matters most.
- **Strategy** — Set the direction of the research agenda, balancing exploration across
  departments against focused commitment on the most promising lines.

## Why It Exists — The Research Selection Mechanism

Without a selection mechanism, Psychopathe risks becoming a **collection of interesting
technologies instead of an invention machine**:

```
100 ideas
  ↓
50 prototypes
  ↓
20 unfinished repositories
  ↓
5 benchmarks
  ↓
0 major breakthroughs
```

Research Intelligence breaks that funnel by gating what deserves effort *before* effort
is spent.

## Closed-Loop Operation

```
RESEARCH INTELLIGENCE
       │
  Opportunity · Priorities · Strategy
       │
       ▼
   Research Programs
       │
     Agents
       │
  Experiments
       │
    Results
       │
       ▼
Research Intelligence  ──► next cycle
```

Results, failures, and discoveries flow back into Research Intelligence, which uses them
to redirect the next cycle — forming a **closed-loop research organization**.

## Responsibilities (from Department 00)

Identify important problems · identify technological opportunities · prioritize research
· detect duplicated work · connect discoveries between departments · kill low-value
projects · allocate agents and compute · identify promising experiments · create research
programs.
