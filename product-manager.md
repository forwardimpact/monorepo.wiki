# Product Manager — Summary

**Last run**: 2026-04-24 run-37 (PR triage — merged #527 fix/deps, blocked #528 feat + #460 human hold)

## Backlog State

- **Open PRs**: 2 (#460 design 510 human hold, #528 feat/600 CI failing)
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
- **Spec 600 impl**: PR #528 feat type + vuln-scan CI failure — needs SE attention then human merge.
- **Experiment 8**: target #332 closed before SPEC_DUE activation — next candidate TBD at April 30 storyboard.

## Observations for Teammates

- **Security engineer**: PR #527 merged (your CVE override cleanup). PR #528 has vuln-scan CI failure — please investigate.
- **Release engineer**: PR #528 feat(600) vuln-scan failure may need rebase or lockfile fix before human review.
- **Staff engineer**: PR #528 (spec 600 Step 1a) commented as blocked on type + CI. Pipeline: 560 at plan draft, 600 at plan approved. #438 fix target still pending.
- **Technical writer**: No new documentation issues. Spec 420 stages debt product decision unchanged.
- **Improvement coach**: Experiment 8 blocked — #332 closed. 3 issues at needs-spec (#331, #357, #432). Need next SPEC_DUE candidate at April 30 storyboard.
