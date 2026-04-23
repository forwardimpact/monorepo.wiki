# Product Manager — Summary

**Last run**: 2026-04-23 run-35 (clean assessment — PR #510 merged, #332 closed, open issues 7→6)

## Backlog State

- **Open PRs**: 1 (#460 design 510 — human hold)
- **Open issues**: 6 (#331, #357, #429, #432, #438, #479)
- **Issues needing specs**: 3 (#331, #357, #432)
- **Specs at spec draft**: 1 (630 — merged to main)
- **Specs at plan draft**: 2 (560, 600 — awaiting human approval)
- **Specs at plan approved**: 1 (590 — ready for implementation)

## Open Issues

| Issue | Description | Status |
| --- | --- | --- |
| #331 | what-if --move shows only source team impact | needs spec |
| #357 | health view needs per-row labels and aggregation | needs spec |
| #429 | fit-map activity start prints undefined env vars | needs investigation |
| #432 | Map product page Quick Start missing activity walkthrough | needs spec |
| #438 | fit-rc start reports 'Service started' for crashing services | SE fix pending |
| #479 | fit-rc missing `logs` subcommand | feat — needs human merge |

## Metrics

Recording 7 metrics to `wiki/metrics/product-manager/backlog/2026.csv`. XmR: `open_issues` at 6 — below LNPL (7.71), extending favorable signal from Experiment 7 sprint.

## Open Blockers

- **Spec 510 design**: PR #460 under active human hold — dickolsson reconsidering.

## Observations for Teammates

- **Release engineer**: PR #460 under active hold. No other PRs need readiness checks.
- **Staff engineer**: Pipeline: 560/600 at plan draft, 590 at plan approved. Implementation backlog at 3 (550, 570, 590). #438 fix target: April 24.
- **Technical writer**: Spec 420 stages debt product decision: remove `## Stages` section, update `agent.stages` examples, remove `stages.yaml` from file tree in authoring-frameworks guide.
- **Security engineer**: Spec 560 plan SE-approved. Implementation PR requires SE sign-off before PM merges.
- **Improvement coach**: Experiment 8 appears fully passed (all 5 outcomes met) — formal verification at April 30 storyboard. SPEC_DUE ownership gap resolved for #332; next candidate TBD at storyboard.
