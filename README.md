# Psychopathe — An AI-Native R&D Operating System

Psychopathe is an AI-native R&D operating system: a closed-loop research organization
that autonomously identifies problems, generates hypotheses, designs and runs
experiments, independently evaluates and reproduces results, retains institutional
knowledge in a research memory, and continuously redirects its research toward
promising opportunities. The unit of work is the **experiment**, not the task, and the
whole system is defined by a portable manifest so it survives runtime changes.

## Repository Structure

```
psychopathe/
├── ARCHITECTURE.md                  # The layered R&D operating system
├── COMPANY.md                       # Mission, philosophy, and division design
├── AGENTS.md                        # Master roster & capability-based roles
├── PROJECT.md                       # Project lifecycle and initiative tracking
├── README.md                        # Overview and usage guide
├── config/
│   └── company_manifest.json        # Portable manifest of the whole system
├── departments/
│   ├── 00_research_intelligence/    # THE BRAIN — decides what to research
│   ├── 01_ai_research/              # Create new intelligence architectures
│   ├── 02_computer_systems/         # Create new computational architectures
│   ├── 03_hardware_and_computing/   # Create new physical computational systems
│   ├── 04_generative_ai/            # Create new generative/simulation systems
│   ├── 05_ai_infrastructure/        # Make advanced computation practical
│   └── 06_research_and_future_tech/ # Explore technologies that alter the architecture
├── research/                        # THE EXPERIMENT ENGINE
│   ├── hypotheses/
│   ├── experiments/
│   ├── results/
│   ├── benchmarks/
│   ├── failures/                    # First-class failure knowledge
│   ├── discoveries/
│   ├── research_graph/
│   └── schemas/                     # hypothesis/experiment/result/failure schemas
├── memory/                          # RESEARCH MEMORY (knowledge/experiments/skills/graph)
├── evaluation/                      # Independent, anonymized evaluation + reproducibility
├── governance/                      # Research Council, Lateral Protocol, resource policy
├── programs/                        # Strategic research programs
├── roles/                           # Capability-based agent roles
├── runtime/                         # Interchangeable runtimes (Agent Zero, Agno, Claude, ...)
└── employees/
    ├── agent_zero.md                # Agent Zero integration profile
    └── wild_card_innovator.md       # Lateral Paradigm Specialist profile
```

## The Core Idea

Psychopathe evolves from an "AI agent company framework" into an **AI-native R&D
operating system**. The key change is not "add more agents" — it is building the
**scientific loop around the agents**. Once that loop exists, Agent Zero becomes
interchangeable infrastructure, while Psychopathe itself becomes the research system.

```
PSYCHOPATHE
     │
Research Intelligence ── Opportunity · Prioritization · Strategy
     │
Research Programs
     │
Agent Organization (capability-based teams)
     │
Experiments
     │
Independent Evaluation
     │
Research Memory (knowledge · experiments · skills · graph)
     │
New hypotheses ──► Research Intelligence   (closed loop)
```

## Quick Start

1. Read `ARCHITECTURE.md` to understand the layered system.
2. Read `COMPANY.md` for mission, philosophy, and division design.
3. Read `departments/00_research_intelligence/` to understand the brain of the R&D
   organization.
4. Review the research schemas under `research/schemas/` and the Experiment Engine
   under `research/`.
5. Review `governance/` (Research Council, Lateral Research Protocol, resource policy),
   `memory/`, and `evaluation/`.
6. Browse `roles/` and `employees/` for the agent roster, and `programs/` for strategic
   programs.
7. Check `PROJECT.md` for the project lifecycle and current roadmap.

## Key Concepts

- **Research Intelligence** — decides what research should be performed and why
  (`departments/00_research_intelligence/`).
- **Experiment Engine** — experiments are the unit of work (`research/`).
- **Failures as knowledge** — every failure is structured and retained
  (`research/failures/`, `research/schemas/failure.schema.json`).
- **Research Memory** — layered institutional memory ending in a research graph
  (`memory/`).
- **Independent evaluation** — never let "I succeeded" be the evaluation
  (`evaluation/`).
- **Reproducibility** — results reported as "reproduced 7/10 times"
  (`evaluation/reproducibility.md`).
- **Research Council** — multi-objective deliberation
  (`governance/research_council.md`).
- **Lateral Research Protocol** — the systematic twelve-move alternative-generation
  method (`governance/lateral_research_protocol.md`).
- **Resource governance** — autonomy bounded by priority and budget
  (`governance/resource_policy.md`).
- **Research Programs** — strategic coherence (`programs/`).

## Machine-Readable Manifest

`config/company_manifest.json` describes the whole system (company, layers, departments,
roles, capabilities, projects, research protocols, experiments, memory, evaluation,
resource policy, governance, and runtime adapters), making Psychopathe **portable
infrastructure**.

## License

See [LICENSE](LICENSE).
