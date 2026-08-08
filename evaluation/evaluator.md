# Independent Evaluator

## Role

An independent evaluation function that verifies whether the evidence supports a claim,
without relying on the producing agent's self-assessment.

## Procedure

1. Receive the result record and its evidence bundle from the Experiment layer.
2. **Anonymize** the submission so the evaluator does not know which agent produced it.
3. Run (or re-run) the result against the relevant benchmark in `evaluation/benchmarks/`.
4. Assess whether the evidence supports the hypothesis.
5. Record an independent evaluation note and a `supported` verdict on the result record.

## Guardrails

- Never accept "it worked" as evidence; require metrics, logs, and reproduction.
- Flag any claim with no independent evidence as **unverified**.
- Distinguish supported, refuted, and inconclusive verdicts clearly.
- Feed the verdict to Research Intelligence, not back to the producing agent alone.

## Relationship to the Council

The Evaluator and Skeptic roles in the Research Council (`governance/research_council.md`)
act as an independent lens on the evaluation, so no single function is the sole judge.
