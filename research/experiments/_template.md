# Experiment Template

Copy this template for each new experiment. The machine-readable form follows
`research/schemas/experiment.schema.json`. Experiments — not tasks — are the unit of
work.

```yaml
experiment:
  id: EXP-0001

hypothesis:
  statement: <falsifiable claim>

problem:
  <the problem under investigation>

approach:
  <how this experiment tests the hypothesis>

baseline:
  <baseline against which results are compared>

variables:
  <controlled, independent, dependent variables>

expected_result:
  <what a supporting or falsifying outcome looks like>

actual_result:
  <what actually happened>

metrics:
  <measured metrics and values>

conclusion:
  <interpretation of the result>

failure_reason:
  <if it failed, why (see failure schema)>

next_experiment:
  <id of the follow-up experiment, if any>
```

## Reproduction & Evaluation

- Route the result through `evaluation/` (independent, anonymized).
- Record reproduction attempts in the result (`research/schemas/result.schema.json`).
- Log any instructive failure in `research/failures/`.
