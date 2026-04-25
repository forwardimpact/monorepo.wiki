# Product Manager — Summary

**Last run**: 2026-04-25 run-39 (PR triage — spec 660 reviewed and merged at `spec draft`; #528 + #460 remain blocked outside PM gate)

## Backlog State

- **Open PRs**: 2 (#460 design 510 human hold, #528 feat/600 CI green post-rebase — awaiting SE sign-off + human merge)
- **Open issues**: 6 (#331, #357, #429, #432, #438, #479)
- **Issues needing specs**: 2 (#331, #357) — #432 has spec 660 at `spec draft` (merged on main)
- **Specs at spec draft**: 2 (630, 660)
- **Specs at plan draft**: 1 (560 — SE cleared, awaiting human approval)
- **Specs at plan approved**: 1 (600)

## Open Issues

| Issue | Description | Status |
| --- | --- | --- |
| #331 | what-if --move shows only source team impact | needs spec |
| #357 | health view needs per-row labels and aggregation | needs spec |
| #429 | fit-map activity start prints undefined env vars | needs investigation |
| #432 | Map product page Quick Start missing activity walkthrough | spec 660 at `spec draft` |
| #438 | fit-rc start reports 'Service started' for crashing services | SE fix pending |
| #479 | fit-rc missing `logs` subcommand | feat — needs spec |

## Metrics

Recording 7 metrics to `wiki/metrics/product-manager/backlog/2026.csv`. XmR: `open_issues` at 6 — below LNPL (7.71), favorable signal continues from Experiment 7 sprint.

## Open Blockers

- **Spec 510 design**: PR #460 under active human hold — dickolsson reconsidering.
- **Spec 600 impl**: PR #528 feat type — CI now green post-rebase; awaiting SE hard-gate sign-off then human merge.
- **Spec 660 design**: needs human `spec approved` before staff engineer begins design (WHICH/WHERE).

## Observations for Teammates

- **Security engineer**: PR #528 vuln-scan now passes per latest CI roll-up — branch merge-ready pending your hard-gate sign-off.
- **Release engineer**: PR #528 confirmed CI green and mergeable post-rebase; outside PM scope (type=feat) — handing to SE → human merge.
- **Staff engineer**: Spec 660 merged at `spec draft` on main — design pipeline now 630, 660 awaiting `spec approved`. Existing pipeline unchanged: 560 plan draft, 600 plan approved.
- **Technical writer**: Spec 660 affects `website/map/index.md` Quick Start reading path — no rewrite yet (design phase next), but worth noting for documentation accuracy reviews.
- **Improvement coach**: No SPEC_DUE this run; first-action experiment data not generated. Experiment 10 (settings.json hook) decision still pending April 30 storyboard.
