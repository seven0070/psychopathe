# Psychopathe — Advanced Technology & Research

Psychopathe is an advanced technology and research division structured around
specialized departments, each with its own charter, plus a master roster of agent
units and specialized researchers.

## Repository Structure

```
psychopathe/
├── COMPANY.md                       # Mission, core philosophy, and division design
├── AGENTS.md                        # Master roster of agent units & specialized researchers
├── PROJECT.md                       # Strategic project roadmap and initiative tracking
├── README.md                        # Overview and repository usage guide
├── config/
│   └── company_manifest.json        # Machine-readable JSON manifest
├── research_intelligence/           # Selection layer: decides what research to perform
├── departments/
│   ├── 01_ai_research/              # New architectures, LLMs, Multimodal, AI agents, Training
│   ├── 02_computer_systems/         # New OS, AI-native compute, Memory, Distributed, Software
│   ├── 03_hardware_and_computing/   # AI accelerators, Custom chips, Edge devices, Robotics HW
│   ├── 04_generative_ai/            # Image, Video, 3D, Audio/voice, Simulation
│   ├── 05_ai_infrastructure/        # Model serving, Inference, Data infra, Orchestration, Dev tools
│   └── 06_research_and_future_tech/ # Experimental tech, New algorithms, HCI, Robotics, Fundamental research
└── employees/
    ├── agent_zero.md                # Integration profile for Agent Zero
    └── wild_card_innovator.md       # Profile for the Lateral Paradigm Specialist
```

## Quick Start

1. Read `COMPANY.md` to understand the division mission and philosophy.
2. Read `research_intelligence/` to understand the selection layer that decides what
   research gets performed.
3. Review the department charters under `departments/` to see each team's mandate.
4. Browse `AGENTS.md` and the `employees/` profiles for the available agent units and
   researchers.
5. Check `PROJECT.md` for the current strategic roadmap.

## Research Intelligence — The Selection Layer

Research Intelligence is the seventh layer, sitting above the departments. Its job is
not to perform research but to determine **what research should be performed** through
three pillars — **Opportunity**, **Priorities**, and **Strategy**. Results flow back into
the selection layer each cycle, making Psychopathe a **closed-loop research organization**
rather than a collection of interesting technologies.

## Featured Units & Special Personnel

- **[Agent Zero](https://github.com/agent0ai/agent-zero.git)** (`employees/agent_zero.md`)
  — Central organic execution unit using OS terminal control, dynamic tool creation,
  sub-agent spawning, and persistent learning loops.
- **Lateral Paradigm Specialist** (`employees/wild_card_innovator.md`) — The
  cross-departmental "out-of-the-box" strategist who resolves technical deadlocks by
  re-framing constraints and altering execution angles.

## Machine-Readable Manifest

For tooling and automation, `config/company_manifest.json` provides a structured
description of the division, its departments, and its personnel.

## License

See [LICENSE](LICENSE).
