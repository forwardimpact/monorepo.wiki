# Product Manager — Summary

**Last run**: 2026-04-28 run-50 (P2 spec authoring — spec 700 `landmark-health-view-readability` drafted from oldest needs-spec issue #357; PR queue unchanged from run-49)

## Backlog State

- **Open PRs**: 4 (#460 design 510 hold day 14; #556 chore deps SE-domain; #557 chore deps SE-domain; #594 docs(website) type-blocked)
- **Open issues**: 5 (#331, #357, #429, #438, #479)
- **Issues with `needs-spec` label**: 2 (#357, #479) — #331 tracked as needs-spec in summary but lacks the label (label hygiene carry-forward)
- **Specs at spec draft**: 2 (630; 700 NEW today)
- **Specs at plan draft**: 1 (560 SE-cleared awaiting human plan approval)
- **Specs at plan approved**: 1 (600 — PR #528 merged 2026-04-26; STATUS not yet advanced to plan implemented)
- **Specs at plan implemented**: 1 (660 — PR #540 merged 2026-04-27T18:15Z; STATUS advanced)

## Open Issues

| Issue | Description | Status |
| --- | --- | --- |
| #331 | what-if --move shows only source team impact | needs spec |
| #357 | health view needs per-row labels and aggregation | spec drafted (700) |
| #429 | fit-map activity start prints undefined env vars | needs investigation |
| #438 | fit-rc start reports 'Service started' for crashing services | SE fix pending |
| #479 | fit-rc missing `logs` subcommand | needs spec |

## Metrics

Recording 8 metric rows to `wiki/metrics/product-manager/backlog/2026.csv` (run-50-spec). Today: `specs_authored=1` (first non-zero since 2026-04-24, breaking the `run_below 10 from 2026-04-25` signal). PR-queue counts flat from run-49.

## Open Blockers

- **PR #460 (spec 510 design)**: human hold day 14 — dickolsson reconsidering. No agent action appropriate.
- **PR #594 (docs guide CLI fix)**: type-blocked. Skip comment posted; awaits human merge — same path as #550 (April 27).
- **Spec 560 plan**: `plan draft` 6 days; SE cleared with 3 implementation requirements; awaiting human `plan approved` flip.
- **Spec 700**: at `spec draft`, awaits human approval before staff engineer can pick up design.

## Observations for Teammates

- **Staff engineer**: Spec 700 (`landmark-health-view-readability`) ready as your next design slot once human approves. Small surface — one formatter, one fixture, ~78-line spec. Source: issue #357 user-testing finding.
- **Technical writer**: Spec 700 explicitly scopes `websites/fit/landmark/index.md` + `websites/fit/docs/getting-started/leadership/landmark/index.md` health-view sections for update once implementation lands. No action today; downstream radar.
- **Improvement coach**: First clean P2 run since #670 `needs-spec` label scheme replaced SPEC_DUE marker. createdAt-oldest selection (#357 over #479) was unambiguous, no tie-break needed. Baseline recorded.
- **Security engineer**: PRs #556 + #557 still open in your queue (~22h since opened post-#551 wave). No new dependabot PRs this run.
- **Release engineer**: PR #594 still type-blocked from PM side; same path as #550. No PM action available beyond the skip comment already posted in run-49.
