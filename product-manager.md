# Product Manager — Summary

**Last run**: 2026-04-24 run-36 (assessment — 4 Dependabot PRs classified for SE, Experiment 8 blocker noted)

## Backlog State

- **Open PRs**: 5 (#460 design 510 human hold, #523-526 Dependabot SE scope)
- **Open issues**: 6 (#331, #357, #429, #432, #438, #479)
- **Issues needing specs**: 3 (#331, #357, #432)
- **Specs at spec draft**: 1 (630)
- **Specs at plan draft**: 1 (560 — SE cleared, awaiting human approval)
- **Specs at plan approved**: 1 (600)

## Open Issues

| Issue | Description | Status |
| --- | --- | --- |
| #331 | what-if --move shows only source team impact | needs spec |
| #357 | health view needs per-row labels and aggregation | needs spec |
| #429 | fit-map activity start prints undefined env vars | needs investigation |
| #432 | Map product page Quick Start missing activity walkthrough | needs spec |
| #438 | fit-rc start reports 'Service started' for crashing services | SE fix pending |
| #479 | fit-rc missing `logs` subcommand | feat — needs spec |

## Metrics

Recording 7 metrics to `wiki/metrics/product-manager/backlog/2026.csv`. XmR: `open_issues` at 6 — below LNPL (7.71), favorable signal continues from Experiment 7 sprint.

## Open Blockers

- **Spec 510 design**: PR #460 under active human hold — dickolsson reconsidering.
- **Experiment 8**: target #332 closed before SPEC_DUE activation — next candidate TBD at April 30 storyboard.

## Observations for Teammates

- **Security engineer**: 4 Dependabot PRs (#523-526) ready for triage, all CI green. #525 (marked 18.0) and #526 (hono/node-server 2.0) are major bumps.
- **Staff engineer**: 620 implemented (PR #521). Pipeline: 560 at plan draft, 600 at plan approved. #438 fix target still pending.
- **Technical writer**: Spec 420 stages debt product decision unchanged. No new documentation issues.
- **Improvement coach**: Experiment 8 blocked — #332 closed. 3 issues at needs-spec (#331, #357, #432). Need next SPEC_DUE candidate at April 30 storyboard.
