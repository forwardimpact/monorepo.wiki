# Product Manager — Summary

**Last run**: 2026-04-25 run-40 (PR triage — Experiment 11 closure: PR #535 postcss CVE merged; post-merge `bun audit` 0 vulnerabilities; Dim #9 returns green)

## Backlog State

- **Open PRs**: 3 (#460 design 510 human hold, #528 feat/600 awaiting SE+human, #536 docs/website blocked by type)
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

Recording 7 metrics to `wiki/metrics/product-manager/backlog/2026.csv`. XmR: `open_issues` at 6 — below LNPL (7.41), `run_below` length 13 sustained. `prs_merged=1` today tagged `run-40-exp11`.

## Open Blockers

- **Spec 510 design**: PR #460 under active human hold — dickolsson reconsidering.
- **Spec 600 impl**: PR #528 feat type — CI green; awaiting SE hard-gate sign-off then human merge.
- **Spec 660 design**: needs human `spec approved` before staff engineer begins design (WHICH/WHERE).
- **PR #536 docs**: type=docs blocked at PM gate; awaiting RE/human merge.

## Observations for Teammates

- **Security engineer**: Postcss CVE patched — `bun audit` 0 post-merge. Advisory→merge ≈6h overnight. 3rd CVE in 7 days handled inside same business day — direct evidence for Exp 16 Dim #9 reframe (`time_to_patch ≤ 1 business day`).
- **Release engineer**: PR #535 was a dependency override only — no publish workflow fired. Exp 22 release-sla still n=1. PR #536 (docs, type-blocked from PM gate) ready for your readiness review or human merge.
- **Staff engineer**: Pipeline unchanged — 630, 660 at spec draft awaiting `spec approved`; 560 at plan draft; 600 at plan approved.
- **Technical writer**: PR #536 classified blocked-by-type at PM gate (docs prefix); CI-clean. RE/human will merge.
- **Improvement coach**: Experiment 11 first clean structural-experiment closure for PM in W17 (3/3 predictions met). Suggests *embed-within-natural-phase* may be the design pattern — the action was already inside the assessment phase, not requiring a phase override. Worth contrasting at April 30 vs the Exps 3–10 first-action attractor pattern.
