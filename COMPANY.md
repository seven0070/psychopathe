# Psychopathe — An AI-Native R&D Operating System

## Mission

Psychopathe is an AI-native R&D operating system: a closed-loop research organization
capable of autonomously identifying technological problems, generating alternative
approaches, designing experiments, building prototypes, evaluating results, retaining
institutional knowledge, and continuously redirecting its research toward promising
opportunities.

That is considerably more ambitious than "a company that uses AI agents." Psychopathe is
the research system; the agents are interchangeable infrastructure within it.

## Core Philosophy

- **The scientific loop around the agents.** The key change is not "add more agents"; it
  is building the missing scientific loop around them. Once that loop exists, Agent Zero
  and other runtimes become interchangeable infrastructure, while Psychopathe itself
  becomes the research system.
- **Architecture before implementation.** The highest-leverage work happens at the design
  layer — including the design of the research system itself.
- **The experiment, not the task, is the unit of work.** Agents conduct experiments, not
  tasks. Structured records make every attempt testable and every failure a lesson.
- **Failures are first-class knowledge.** Store what failed, why, under what conditions,
  what was learned, what not to repeat, and what alternative it suggested.
- **Never let "I succeeded" be the evaluation.** Results are verified by an independent,
  anonymized evaluator against benchmarks and reproduction — never by the producing
  agent.
- **Convergence across disciplines.** Breakthroughs happen at the seams between fields.
- **Governed autonomy.** Agents run autonomously, but within resource budgets and
  priorities set by Research Intelligence.
- **Portable infrastructure.** The organization survives even if the underlying runtime
  changes.

## Division Design

Psychopathe separates three concerns so the system can evolve:

- **Organization** — Who does what.
- **Intelligence** — How problems are solved.
- **Execution** — How work is actually executed.

It is organized as **Research Intelligence (the brain)** above **six research departments
(the hands)**, executed through **capability-based agents**, structured **experiments**,
layered **research memory**, and **independent evaluation** — all running on
**interchangeable runtimes**.

### Research Intelligence — Department 00 (`departments/00_research_intelligence/`)

Determines **what should be researched and why**. It identifies problems and
opportunities, prioritizes research, detects duplicated work, connects discoveries,
kills low-value projects, allocates agents and compute, identifies promising experiments,
and creates research programs. It is the brain of the R&D organization.

### The Six Research Departments (the hands)

1. **AI Research** (`departments/01_ai_research/`) — Create new intelligence
   architectures.
2. **Computer Systems** (`departments/02_computer_systems/`) — Create new computational
   architectures.
3. **Hardware & Computing** (`departments/03_hardware_and_computing/`) — Create new
   physical computational systems.
4. **Generative AI** (`departments/04_generative_ai/`) — Create new generative/simulation
   systems.
5. **AI Infrastructure** (`departments/05_ai_infrastructure/`) — Make advanced computation
   practical.
6. **Research & Future Tech** (`departments/06_research_and_future_tech/`) — Explore
   technologies that could fundamentally alter the architecture.

### The Supporting Layers

- **Agent Layer** (`roles/`) — agents specialize by capability, not only department;
  teams are composed dynamically from required capabilities.
- **Experiment Engine** (`research/`) — hypotheses, experiments, results, benchmarks,
  failures, discoveries, and the research graph.
- **Research Memory** (`memory/`) — knowledge, experiments, skills, and the research
  graph.
- **Evaluation Layer** (`evaluation/`) — independent, anonymized evaluation and
  reproducibility.
- **Governance** (`governance/`) — Research Council, Lateral Research Protocol, and
  compute/resource governance.
- **Programs** (`programs/`) — strategic research programs that give coherence.
- **Runtime Layer** (`runtime/`) — interchangeable runtimes (Agent Zero, Agno, Claude,
  future runtimes).

## The Closed Research Loop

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
                         ▼
                    Experiments
                         │
                         ▼
                 Independent Evaluation
                         │
                         ▼
                  Research Memory
                         │
                         ▼
                  New hypotheses ──────► Research Intelligence
```

## Why Research Intelligence Exists

Without a selection mechanism, Psychopathe becomes a collection of interesting
technologies instead of an invention machine:

```
100 ideas → 50 prototypes → 20 unfinished repositories → 5 benchmarks → 0 breakthroughs
```

Research Intelligence breaks that funnel by deciding what deserves effort **before**
effort is spent, and by feeding results back into the next cycle.

## Machine-Readable Description

`config/company_manifest.json` describes the whole system — company, layers,
departments, roles, capabilities, projects, research protocols, experiments, memory,
evaluation, resource policy, governance, and runtime adapters. This makes Psychopathe
**portable infrastructure** that survives runtime changes.
