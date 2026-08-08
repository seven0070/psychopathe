# Research Programs

Research Programs give the division **strategic coherence**. Instead of departments
spawning hundreds of random projects, Research Intelligence seeds a small number of
programs, each containing multiple coherent projects and experiments.

```
Research Intelligence
        ↓
Research Program
        ↓
Multiple Projects
        ↓
Experiments
```

## Anatomy of a Program

Each program record should state:

- **Id & name** — e.g. `PROG-PTI` "Post-Transformer Intelligence"
- **Sponsoring department(s)**
- **Goal** — what breakthrough it is pursuing
- **Priority** — assigned by Research Intelligence
- **Resource budget** — per `governance/resource_policy.md`
- **Projects** — the coherent set of projects under the program
- **Status** — per the project lifecycle in `PROJECT.md`

## Example

```
PROGRAM: Post-Transformer Intelligence

Projects:
├── SSM reasoning
├── recurrent memory
├── neural memory
├── hybrid architectures
└── inference experiments
```

## Rules

1. Programs are created by Research Intelligence, not spontaneously by departments.
2. Every project belongs to exactly one program.
3. Programs are re-evaluated each closed-loop cycle: reprioritized, extended, or killed
   based on results and return-on-resource.
