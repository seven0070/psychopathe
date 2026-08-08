# Compute & Resource Governance

Autonomy is governed. Not every agent runs forever; compute is allocated by research
priority, and the division learns which research programs produce the best results per
unit of resource.

## Allocation Chain

```
Research priority
       ↓
Compute budget
       ↓
Agent allocation
       ↓
Experiment budget
       ↓
Evaluation
```

## Budgets Per Project

Each active project receives explicit budgets:

- **CPU budget** — compute-hours
- **GPU budget** — GPU-hours
- **API budget** — inference/call quota and cost cap
- **Time budget** — wall-clock duration
- **Agent budget** — number of agents / agent-work units

## Allocation Rules

1. **Priority-driven.** Higher-priority programs receive proportionally more resource.
2. **Capped and trackable.** Every budget is recorded and measured per project.
3. **Return on resource.** After evaluation, each program records its results per unit
   of resource, so Research Intelligence can steer future allocation toward the most
   efficient programs.
4. **Kill criteria.** Low-value or unproductive programs are terminated by Research
   Intelligence and their resources reclaimed.
5. **Failures still count as knowledge.** A budget that produced a well-documented
   failure is not wasted; it yields a structured failure record.

## Resource Record

For reproducibility and governance, each experiment's resource usage (GPU/CPU/API/time)
is captured in its result record alongside its metrics.
