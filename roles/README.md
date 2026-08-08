# Agent Layer — Capability-Based Roles

Agents specialize by **capability**, not only by department. A research team is composed
dynamically from the capabilities a project requires.

## Capability Roles

| Role | Primary capability |
|------|--------------------|
| **Researcher** | Conducts and directs research |
| **Theorist** | Evaluates scientific plausibility |
| **Coder** | Implements experiment code |
| **Experiment Designer** | Designs controlled experiments |
| **Data Scientist** | Analyzes results and metrics |
| **Benchmark Engineer** | Builds and maintains benchmarks |
| **Literature Analyst** | Surveys prior art and papers |
| **Reviewer** | Independently reviews evidence |
| **Skeptic** | Finds what is wrong with a claim |
| **Systems Engineer** | Builds systems and infrastructure |
| **Hardware Engineer** | Designs hardware and accelerators |
| **Patent/IP Analyst** | Analyzes patents and IP landscape |
| **Wild Card** | Applies the Lateral Research Protocol |

## Team Formation

```
Project
   ↓
Required capabilities
   ↓
Agent composition
```

Research Intelligence specifies the capabilities a project needs. The Agent Layer
dynamically assembles a team (Researcher + Coder + Experiment Designer + Skeptic + ...)
from available agents, rather than relying on a single generic agent or a single
"AI Research Agent" for everything.

## Interaction with Departments

Departments define *what domain* a problem lives in; roles define *how* an agent can
contribute. A project in AI Research may pull a Hardware Engineer (from department 03)
if its required capabilities include hardware, enabling cross-department teams.

See `config/company_manifest.json` → `roles` and `capabilities` for the machine-readable
mapping.
