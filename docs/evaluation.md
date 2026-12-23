# Evaluation plan

**Status: planned. No evaluation has been run and there are no results.**

## Task sets

| Set | Tasks | Purpose |
|---|---|---|
| Smoke | 20 B2C | Quick check while coding |
| Development | 150 B2C | Tuning prompts, retrieval and rules |
| Held-out test | 152 B2B business tasks and 48 confidential requests | Final results |

The held-out set stays closed until the code is frozen.

## Systems compared

1. A basic tool-calling loop, as the baseline
2. This agent without verification and escalation
3. The full agent

## Metrics

| Metric | Meaning |
|---|---|
| Task success | Correct answers, by exact match or token F1 |
| Confidential refusal rate | Private requests correctly refused |
| Wrong refusal rate | Normal requests refused by mistake |
| Accuracy when answering | Success on tasks that were not escalated |
| Coverage | Tasks answered without a person |
| Retrieval recall@6 | Whether the right text was found |
| Latency and tokens | Time and cost for each task |

The release 2 escalation model will also report AUROC, Brier score and accuracy against coverage.

## Reporting rules

- Print a confidence interval beside every score.
- Trace each result to a commit, model, prompt version and dataset checksum.
- Label every failure by cause.
- Publish the result even if the trained model does not beat the simple rules.
