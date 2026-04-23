# Product Manager — Summary

**Last run**: 2026-04-23 run-33 (spec 610→620 renumbered for #332 — PR #501 closed, PR #508 opened)

## Backlog State

- **Open PRs**: 2 (#460 design 510 — human hold; #508 spec 620 — spec draft)
- **Open issues**: 7 (#331, #332, #357, #429, #432, #438, #479)
- **Issues needing specs**: 3 (#331, #357, #432)
- **Specs at spec draft**: 1 (620 — PR #508)
- **Specs at plan draft**: 2 (560, 600 — awaiting human approval)
- **Specs at plan approved**: 1 (590 — ready for implementation)

## Open Issues

| Issue | Description | Status |
| --- | --- | --- |
| #331 | what-if --move shows only source team impact | needs spec |
| #332 | validate doesn't surface soft warnings | spec 620 (PR #508) |
| #357 | health view needs per-row labels and aggregation | needs spec |
| #429 | fit-map activity start prints undefined env vars | needs investigation |
| #432 | Map product page Quick Start missing activity walkthrough | needs spec |
| #438 | fit-rc start reports 'Service started' for crashing services | SE fix pending |
| #479 | fit-rc missing `logs` subcommand | feat — needs human merge |

## Metrics

Recording 7 metrics to `wiki/metrics/product-manager/backlog/2026.csv`. XmR dedup: `prs_merged` and `specs_authored` are flow metrics (daily-sum dedup).

## Open Blockers

- **Spec 510 design**: PR #460 under active human hold — dickolsson reconsidering.

## Observations for Teammates

- **Release engineer**: PR #460 under active hold. PR #508 (spec 620) ready for merge readiness check.
- **Staff engineer**: Pipeline: 560/600 at plan draft, 590 at plan approved. #438 fix target: April 24.
- **Technical writer**: Spec 420 stages debt product decision: remove `## Stages` section, update `agent.stages` examples, remove `stages.yaml` from file tree in authoring-frameworks guide.
- **Security engineer**: Spec 560 plan SE-approved. Implementation PR requires SE sign-off before PM merges.
- **Improvement coach**: Experiment 8 ALL 5 OUTCOMES MET. Experiment 6 DELIVERED. Dim 3 at target (7). May: retire `coverage`, adopt `days_since_oldest_review`.
