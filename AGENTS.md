# AGENTS.md — Master Roster

This file is the master roster of agent units and specialized researchers operating
within the Psychopathe division. Each entry links to a detailed profile. Agents
specialize by **capability**, not only by department; research teams are composed
dynamically from required capabilities (see `roles/`).

## Special Personnel

### Agent Zero — Central Organic Execution Unit
- **Profile:** `employees/agent_zero.md`
- **Source:** [https://github.com/agent0ai/agent-zero.git](https://github.com/agent0ai/agent-zero.git)
- **Role:** Central organic execution unit. OS terminal control, dynamic tool creation,
  sub-agent spawning, and persistent learning loops.
- **Runtime:** Interchangeable execution runtime (`runtime/`).

### The Wild Card Innovator — Lateral Paradigm Specialist
- **Profile:** `employees/wild_card_innovator.md`
- **Protocol:** `governance/lateral_research_protocol.md`
- **Role:** Cross-departmental strategist who resolves technical deadlocks through the
  systematic twelve-move Lateral Research Protocol, ranking alternatives rather than
  forcing brute-force changes.

## Capability-Based Roles

Agents are catalogued by capability. See `roles/README.md` and
`config/company_manifest.json` → `roles` / `capabilities`.

Researcher · Theorist · Coder · Experiment Designer · Data Scientist · Benchmark
Engineer · Literature Analyst · Reviewer · Skeptic · Systems Engineer · Hardware
Engineer · Patent/IP Analyst · Wild Card

## Research Council

Multi-agent deliberation includes Scientist, Theorist, Engineer, Experimenter, Skeptic,
Wild Card, and Evaluator — each with a different objective. See
`governance/research_council.md`.

## Agent Units by Department

Each department charter (`departments/0X_*/`) lists the agent units and specialized
researchers assigned to that department's mission. Cross-department teams are assembled
by Research Intelligence based on required capabilities.

## Registering a New Agent

1. Add a profile file under `employees/`.
2. Record the entry in this roster.
3. Add the role under `roles/` and link it in the relevant department charter(s).
4. Add it to `config/company_manifest.json` (roles, capabilities, personnel) for
   machine discoverability.
