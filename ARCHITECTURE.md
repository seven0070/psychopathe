# Psychopathe — An AI-Native R&D Operating System

## The Core Shift

Psychopathe is not an "AI agent company framework." It is an **AI-native R&D operating
system**: a scientific loop built around agents, in which agents are interchangeable
infrastructure and the organization itself is the research system.

```
                    PSYCHOPATHE
                         │
                 Research Intelligence
                         │
          ┌──────────────┼──────────────┐
          ▼              ▼              ▼
      Discovery      Prioritization   Strategy
          │              │              │
          └──────────────┼──────────────┘
                         ▼
                  Research Programs
                         │
                         ▼
                 Agent Organization
                         │
       ┌─────────────────┼─────────────────┐
       ▼                 ▼                 ▼
   Researchers       Engineers        Wild Cards
       │                 │                 │
       └─────────────────┼─────────────────┘
                         ▼
                    Experiments
                         │
                    ┌────▼────┐
                    │Results  │
                    └────┬────┘
                         ▼
                 Research Memory
                         │
                         ▼
                 New hypotheses
                         │
                         └──────► Research Intelligence
```

This is a **closed research loop**. Results and failures feed back into Research
Intelligence, which redirects the next cycle.

## The Seven Layers

Psychopathe separates concerns into seven layers so it can evolve without entangling
concerns (who does what, how they think, and how they execute).

```
Psychopathe
│
├── Organization Layer        Who does what
├── Research Intelligence     What research to perform and why
├── Agent Layer               Capability-based agent roles
├── Experiment Layer          Work conducted as structured experiments
├── Memory Layer              Research memory: knowledge, experiments, skills, graph
├── Evaluation Layer          Independent, anonymized verification
└── Runtime Layer             Interchangeable runtimes (Agent Zero, Claude Code, Agno, ...)
```

### Organization Layer
The structure of the division: Research Intelligence as the brain, the six research
departments as the hands. Departments are research domains; Research Intelligence is
above them. See `COMPANY.md` and `departments/`.

### Research Intelligence Layer
Decides **what** should be researched and why: identifies problems and opportunities,
prioritizes, detects duplicated work, connects discoveries, kills low-value projects,
allocates agents and compute, identifies promising experiments, and creates research
programs. See `departments/00_research_intelligence/`.

### Agent Layer
Agents specialize by **capability**, not only by department. Research teams are composed
dynamically from required capabilities. See `roles/`.

### Experiment Layer
The unit of work is the **experiment**, not the task. Every experiment follows a
structured schema and lives in a registry. See `research/`.

### Memory Layer
Layered research memory beyond ordinary agent memory, culminating in a research graph.
See `memory/`.

### Evaluation Layer
Independent evaluation so a research agent can never self-certify its own success. See
`evaluation/`.

### Runtime Layer
Underlying execution runtimes are portable. The organization and its knowledge survive
even if the runtime changes. See `runtime/`.

## Key Principles

1. **Failures are first-class knowledge.** Store what failed, why, under what
   conditions, what was learned, what not to repeat, and what alternative it suggested.
2. **Never let "I succeeded" be the evaluation.** Research Agent → Implementation →
   Independent Evaluator → Benchmark → Evidence → Research Intelligence.
3. **Results must be reproducible.** Report as "reproduced 7/10 times," not "the agent
   thinks it worked."
4. **Governed autonomy.** Compute and resources are allocated by priority, not granted
   to every agent forever.
5. **Strategic coherence via programs.** Research Intelligence → Program → Projects →
   Experiments, not hundreds of random projects.
6. **Portable infrastructure.** The `company_manifest.json` describes the whole system,
   so Psychopathe survives runtime changes.
