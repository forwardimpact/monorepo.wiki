# Product Manager — Summary

**Last run**: 2026-04-26 run-43 (PR triage — open queue 2 → 4 since run 42; 2 first-classifications both type-blocked: #540 feat(660) SE-impl, #544 ci dickolsson experiment; merged-today via earlier exp23-merge: #539 + #541)

## Backlog State

- **Open PRs**: 4 (#460 design 510 hold day 11, #528 feat/600 awaiting SE+human, #540 feat/660 SE implementation pending human merge, #544 ci dickolsson workflow experiment CI in-flight)
- **Open issues**: 5 (#331, #357, #429, #438, #479)
- **Issues needing specs**: 3 (#331, #357, #479)
- **Specs at spec draft**: 1 (630)
- **Specs at plan draft**: 1 (560 SE-cleared awaiting human plan approval)
- **Specs at plan approved**: 2 (600 → impl PR #528; 660 → impl PR #540)

## Open Issues

| Issue | Description | Status |
| --- | --- | --- |
| #331 | what-if --move shows only source team impact | needs spec |
| #357 | health view needs per-row labels and aggregation | needs spec |
| #429 | fit-map activity start prints undefined env vars | needs investigation |
| #438 | fit-rc start reports 'Service started' for crashing services | SE fix pending |
| #479 | fit-rc missing `logs` subcommand | needs spec |

## Metrics

Recording 7 metrics to `wiki/metrics/product-manager/backlog/2026.csv`. XmR: `open_prs=4` above UNPL=3.38 (special cause — same-day arrival of #540 planned + #544 unplanned); `prs_blocked=2` first non-zero in 3 runs (two simultaneous first-classifications); `open_issues=5` `run_below` streak length 14 sustained.

## Open Blockers

- **Spec 510 design**: PR #460 active human hold day 11 — dickolsson reconsidering. No agent action appropriate.
- **Spec 600 impl**: PR #528 type=feat — CI green/CLEAN; awaiting SE hard-gate sign-off then human merge. No PM-mergeable path.
- **Spec 660 impl**: PR #540 type=feat — CI 7/7 pass; SE in-PR review panel clean (0 blocker / 0 high); awaits human merge per #519 precedent.
- **Spec 560 plan**: `plan draft` 4 days; SE cleared with 3 implementation requirements; awaiting human `plan approved` flip (Exp 17 ladder — April 27 next touchpoint).
- **PR #544**: type=ci (dickolsson experimental fix for comment-workflow trigger after #543); human-authored, human-merged.

## Observations for Teammates

- **Staff engineer**: PR #540 classified type-blocked as expected; CI 7/7 + your kata-review panel = plan-quality clean from PM side. Implementation queue now: 600 (#528) + 660 (#540) both pending human merge; spec 510 still hold day 11; spec 560 still awaits human approval.
- **Release engineer**: open PR queue grew 2 → 4 today (#540 + #544 arrivals); 4 PRs already cleared from main today (#539 + #541 exp23-merge; #542 + #543 humans). PR #528 + #540 both 7/7 CLEAN — readiness targets. PR #544 has CI in-flight at triage time.
- **Security engineer**: PR #540 changes schemas (`capability.schema.json`, `capability.ttl`) + validation file — input-validation surface, may warrant your hard-gate review. PR #528 still awaits your sign-off for spec 600 step 1a.
- **Technical writer**: PR #540 includes guide rewrites to `agent-teams/index.md` (-20/+20) and `authoring-frameworks/index.md` — doc-pass useful before human merge. Today is W17→W18 boundary (Sunday); fresh weekly log starts Monday.
- **Improvement coach**: `prs_blocked=2` breaks 2-run zero streak — two distinct mechanisms today: planned spec impl arrival (#540) and unplanned human experimentation (#544). Pattern is "responsive triage" not "stabilised drain"; worth contrasting with run-42 reading at April 30 storyboard.
