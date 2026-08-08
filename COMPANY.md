# Psychopathe — Advanced Technology & Research

## Mission

Psychopathe is an advanced technology and research division dedicated to pushing the
boundaries of what is technically possible. We design new architectures, build
AI-native systems, and conduct fundamental research that lays the groundwork for the
next generation of computing, generative AI, and intelligent infrastructure.

## Core Philosophy

Our philosophy rests on a few convictions that guide every project:

- **Architecture before implementation.** We believe the highest-leverage work happens
  at the design layer. Getting the system architecture right makes everything else
  faster, safer, and more durable.
- **Convergence across disciplines.** The most interesting breakthroughs happen at the
  seams between fields — where AI research meets hardware, where generative models meet
  systems engineering. We deliberately build a division where these disciplines collide.
- **Agents that learn and adapt.** We treat AI agents as first-class execution units.
  Rather than hand-coding every behavior, we build agents that control real tools,
  spawn sub-agents, and improve through persistent learning loops.
- **Out-of-the-box problem solving.** When a technical problem resists brute force, we
  re-frame the constraints and change the execution angle instead of pushing harder
  against the same wall.
- **Research as a first-class deliverable.** Not every effort must ship a product.
  Fundamental research and experimental technology are valued as strategic assets.

## Division Design

The division is organized as a two-tier structure: a **selection layer** that decides
what research to pursue, and six **execution departments** that carry it out.

### Layer 0 — Research Intelligence (The Selection Layer)

- **Charter:** `research_intelligence/`
- **Role:** Determines **what research should be performed**. It does not perform the
  research itself; it evaluates opportunity, sets priorities, and steers strategy.
- **Pillars:** Opportunity · Priorities · Strategy
- **Why it exists:** Without a selection mechanism, Psychopathe becomes a collection of
  interesting technologies instead of an invention machine. Every department starting at
  once produces a decay funnel of 100 ideas → 50 prototypes → 20 unfinished
  repositories → 5 benchmarks → 0 major breakthroughs. Research Intelligence breaks that
  funnel by deciding what deserves effort before effort is spent.

### Layer 1 — Execution Departments

The six departments, each with a distinct charter:

1. **AI Research** (`departments/01_ai_research/`) — New architectures, LLMs, multimodal
   systems, AI agents, and training methodology.
2. **Computer Systems** (`departments/02_computer_systems/`) — New operating systems,
   AI-native compute, memory systems, distributed systems, and software.
3. **Hardware & Computing** (`departments/03_hardware_and_computing/`) — AI accelerators,
   custom silicon, edge devices, and robotics hardware.
4. **Generative AI** (`departments/04_generative_ai/`) — Image, video, 3D, audio/voice,
   and simulation.
5. **AI Infrastructure** (`departments/05_ai_infrastructure/`) — Model serving, inference,
   data infrastructure, orchestration, and developer tools.
6. **Research & Future Tech** (`departments/06_research_and_future_tech/`) — Experimental
   technology, new algorithms, HCI, robotics, and fundamental research.

## Operational Model

The division operates with a **hybrid human + agent workforce**. Specialized agent units
and researchers execute alongside human engineers. Profiles for personnel live in
`employees/`, and each department holds a structured charter describing its mandate,
key focus areas, and standing initiatives.

For the machine-readable description of the division, see
`config/company_manifest.json`.

## Closed-Loop Research Model

The division runs as a closed loop rather than a one-shot portfolio:

```
RESEARCH INTELLIGENCE
       │
  Opportunity · Priorities · Strategy
       │
       ▼
   Departments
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

Research Intelligence sets the agenda, the departments and agents execute, and results
flow back into the selection layer to redirect the next cycle.

## Ultimate Ambition

If developed far enough, Psychopathe becomes an AI-native R&D organization capable of
autonomously identifying technological problems, generating alternative approaches,
designing experiments, building prototypes, evaluating results, retaining institutional
knowledge, and continuously redirecting its research toward promising opportunities.
That is considerably more ambitious than "a company that uses AI agents."
