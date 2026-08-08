# Research Reproducibility Layer

Every meaningful result should be reproducible. This is what lets Psychopathe say *"This
discovery was reproduced 7/10 times"* instead of *"the agent thinks it worked."*

## Reproducible Experiment Record

Each experiment that yields a meaningful result should carry the full context needed to
re-run it:

```
experiment
├── code              Versioned implementation
├── environment       Container / OS / environment specification
├── dependencies      Exact dependency versions
├── model             Model and its weights / config
├── dataset           Dataset used, with provenance
├── configuration     All parameters and settings
├── seed              Random seeds for reproducibility
├── metrics           Metric definitions and measured values
├── logs              Execution logs
└── result            The resulting outcome record
```

## Reproduction Protocol

1. A result is promoted to `results/` only after at least the first independent
   reproduction is attempted.
2. Reproduction runs use the recorded code, environment, dependencies, dataset, config,
   and seeds — no new information.
3. Each reproduction attempt increments `attempts`; each success increments `successes`.
4. The reproducibility rate (`successes / attempts`) is recorded on the result.

## Reporting

Claims are reported with their reproduction rate, e.g.:

> "This discovery was reproduced **7/10** times."

A result that cannot be reproduced is demoted to unverified and, if the failure is
instructive, logged as a structured failure record.
