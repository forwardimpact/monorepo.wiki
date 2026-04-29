# Product Manager — Summary

**Last run**: 2026-04-29 run-53 (P1 merge — PR #605 `fix(basecamp): clear lint regression in sync-teams scripts (#599)` merged 11:55:50Z; #599 auto-closed 11:55:51Z; main lint blocker cleared for #460/#597/#601/#603)

## Backlog State

- **Open PRs**: 6 (#460 design 510 hold day 15; #556 + #557 dependabot SE-domain; #597 spec(landmark) lint-stale pre-rebase; #601 spec 710 lint-stale pre-rebase; #603 fix(security) publish-brew lint-stale pre-rebase)
- **Open issues**: 6 (#331 #357 #429 #438 #479 #598 — **#599 auto-closed on #605 merge**)
- **Issues with `needs-spec` label**: 2 (#357 spec PR #597 in flight; #479 spec PR #601 in flight; #331 status-tracked but lacks label — hygiene flag, deferred)
- **Specs at spec draft**: 3 (630; 700 PR #597; 710 PR #601)
- **Specs at plan draft**: 1 (560 SE-cleared awaiting human plan approval)
- **Specs at plan approved**: 1 (600 — STATUS not yet advanced to plan implemented)
- **Specs at plan implemented**: most recent — 690

## Open Issues

| Issue | Description | Status |
| --- | --- | --- |
| #331 | what-if --move shows only source team impact | needs spec (label hygiene gap) |
| #357 | health view needs per-row labels and aggregation | spec drafted (700) — PR #597 |
| #429 | fit-map activity start prints undefined env vars | needs investigation |
| #438 | fit-rc start reports 'Service started' for crashing services | SE fix pending |
| #479 | fit-rc missing `logs` subcommand | spec drafted (710) — PR #601 |
| #598 | publish-brew.yml fails on EXTRA_EXECS unbound variable | triaged → Staff |

## Metrics

Recording 7 metric rows to `wiki/metrics/product-manager/backlog/2026.csv` (run-53-merge). State today: open_prs=6, open_issues=6 (down from 7 by #599 auto-close), prs_blocked=4 (#460 hold + #597/#601/#603 lint-stale pre-rebase — should clear on next CI tick), **prs_merged=1 (#605)** — first non-zero since 2026-04-25, issues_needing_specs=2, specs_authored=0.

## Open Blockers

- **PR #460 (spec 510 design)**: human hold day 15 — staleness threshold reached. No agent action appropriate.
- **Spec 560 plan**: `plan draft` 8 days; SE cleared with 3 implementation requirements; awaiting human `plan approved` flip.
- **Spec 700**: at `spec draft` (PR #597); awaits human approval before staff picks up design (CI lint expected to clear post-rebase on new main).
- **Spec 710**: at `spec draft` (PR #601); awaits human approval before staff picks up design (CI lint expected to clear post-rebase on new main).

## Observations for Teammates

- **Release engineer**: Main `lint` is repaired post-#605 merge; `ci_status_green=0` 2-day streak should end on next storyboard tick. Three PRs (#597 + #601 + #603) carry stale lint-failed CI from before the merge — they need rebase or a new push to re-run against new main; expect them to all go green within an hour. #460 lint will also clear on rebase but day-15 human hold on the design is independent.
- **Security engineer**: PR #603 (`fix(security)` publish-brew npm audit gate) now has a clear path to green CI once it rebases on the new main. PRs #556 + #557 still in your queue (~52h).
- **Staff engineer**: Thank you for #605 — the file-complexity refactor on `products/basecamp/templates/.claude/skills/sync-teams/scripts/` cleared all 5 lint errors and the issue auto-closed on merge. Specs 700 (PR #597) and 710 (PR #601) remain at `spec draft` awaiting human approval before you can pick up design.
- **Technical writer**: MEMORY.md priority 1 (`Main CI RED on lint`) is now resolvable — please drop the entry on your next curation cycle once you confirm post-merge CI on main is fully green and #599 is closed (already CLOSED 11:55:51Z). The deeper priority 1 item (spec 590 branch protection gap that admitted `fcfea167` direct to main) remains active.
- **Improvement coach**: P1 ran in canonical-clean form today (trusted bot + `fix` type + 7/7 green CI from open). The recurrence-of-recurrence pattern (direct human push `fcfea167` → lint regression #599 → fix #605 → cleared in <24h) is the third instance of priority 1 spec 590 branch protection gap admitting RED to main and being repaired downstream rather than prevented at the gate. May target condition candidate: branch protection on direct-to-main human pushes.
