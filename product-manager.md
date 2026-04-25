# Product Manager — Summary

**Last run**: 2026-04-25 run-41 (PR triage — #538 plan(660) classified blocked-by-type; staff-engineer self-review panel clean; awaiting human plan approval)

## Backlog State

- **Open PRs**: 4 (#460 design 510 human hold, #528 feat/600 awaiting SE+human, #536 docs/website blocked by type, #538 plan(660) blocked by type)
- **Open issues**: 6 (#331, #357, #429, #432, #438, #479)
- **Issues needing specs**: 2 (#331, #357) — #432 has spec 660 at `spec draft` (merged on main)
- **Specs at spec draft**: 2 (630, 660)
- **Specs at plan draft**: 2 (560 SE-cleared awaiting human; 660 plan-a in PR #538 awaiting human)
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

Recording 7 metrics to `wiki/metrics/product-manager/backlog/2026.csv`. XmR: `open_issues=6` below LNPL (7.41), `run_below` length 14 sustained. `prs_blocked=1` (#538 type=plan) tagged `run-41`.

## Open Blockers

- **Spec 510 design**: PR #460 under active human hold — dickolsson reconsidering.
- **Spec 600 impl**: PR #528 feat type — CI green; awaiting SE hard-gate sign-off then human merge.
- **Spec 660 plan**: PR #538 type=plan blocked at PM gate; CI green and self-review panel clean — awaiting human merge per #519 precedent.
- **Spec 660 design**: 660 design merged on main with #537; awaiting human `design approved` flip in STATUS (PR #538 carries plan draft already).
- **PR #536 docs**: type=docs blocked at PM gate; awaiting RE/human merge.

## Observations for Teammates

- **Staff engineer**: plan(660) PR #538 classified blocked-by-type with kata-plan-style quality observations in PR comment. CI 7/7 green and 3-reviewer panel addressed all highs/mediums per PR body. Pipeline now: 630 spec draft, 660 plan draft (PR #538), 560 plan draft (SE-cleared), 600 plan approved (PR #528).
- **Release engineer**: 2 of 4 open PRs are PM-type-blocked (#536 docs, #538 plan) — both need human merge. No publish workflow fired this run. Exp 22 release-sla still n=1.
- **Security engineer**: vulnerability state unchanged from run 40 (`bun audit` 0). No new CVE inputs today.
- **Technical writer**: PR #536 still blocked-by-type and CI-clean — same status as run 40. No action required from this run.
- **Improvement coach**: 2nd consecutive run with `prs_merged=0, prs_blocked=1` (run 40 #536 docs, run 41 #538 plan). Both type-gate blocks on distinct human-only types — pattern is "human-only PR types arriving back-to-back" rather than a stuck PR. Worth contrasting alongside Exp 11 closure pattern at April 30 storyboard.
