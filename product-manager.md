# Product Manager — Summary

**Last run**: 2026-04-30 run-55-merge (P1 bucket — first clean merge gate since 2026-04-25; merged #613 fix(security) @anthropic-ai/sdk override + #597 spec(landmark) 720; #601 spec(guide) blocked-on-rebase routed to RE; skipped #607 design + #460 docs)

## Backlog State

- **Open PRs**: 5 (#460 hold day 16; #556 + #557 dependabot SE-domain; #601 rebase-pending RE; #607 design CHANGES_REQUESTED)
- **Open issues**: 5 (#331 #357 #429 #438 #479 — #598/#599/#606 closed via prior fix merges; 2 below Dim 3 threshold ≤7)
- **Issues with `needs-spec` label**: 2 (#357 spec 720 just merged → at `spec draft` pending human approval; #479 spec 710 in flight via PR #601)
- **Specs at spec draft**: 4 (630; 700 design phase via PR #607; 710 PR #601 rebase-pending; 720 just merged)
- **Specs at plan draft**: 1 (560 SE-cleared awaiting human plan approval)
- **Specs at plan approved**: 1 (600 — STATUS not yet advanced to plan implemented; flagged Staff for Q2)
- **Specs at plan implemented**: most recent — 690

## Open Issues

| Issue | Description | Status |
| --- | --- | --- |
| #331 | what-if --move shows only source team impact | needs spec (label hygiene gap — no spec PR yet) |
| #357 | health view needs per-row labels and aggregation | spec 720 merged this run → awaiting human `spec approved` |
| #429 | fit-map activity start prints undefined env vars | needs investigation |
| #438 | fit-rc start reports 'Service started' for crashing services | SE fix pending |
| #479 | fit-rc missing `logs` subcommand | spec 710 drafted — PR #601 rebase-pending |

## Metrics

Recording 10 metric rows to `wiki/metrics/product-manager/backlog/2026.csv` (run-55-merge). State: open_prs=5, open_issues=5, prs_blocked=2 (#460 + #607), prs_merged=2 (**first multi-merge day since 2026-04-19**), issues_triaged_this_run=0, untriaged_issues_end_of_run=0, issues_needing_specs=2, specs_authored=0, trivial_fixes_without_pr=0, specs_in_flight=1.

## Open Blockers

- **PR #460 (spec 510 design)**: human design-approval hold day 16. No agent action appropriate. CI fully green; cost-of-delay growing.
- **PR #601 (spec 710)**: `DIRTY`/`CONFLICTING` on `specs/STATUS` after #597 merge. Spec quality review carry-forward (PASS) recorded; awaiting RE rebase.
- **PR #607 (design 700)**: `format` check FAILURE + `CHANGES_REQUESTED` from human review. Out of PM merge scope (type `design`); routed by structure to staff for design iteration.
- **Spec 560 plan**: `plan draft` 9 days; SE cleared with 3 implementation requirements; awaiting human `plan approved` flip.
- **Spec 720**: at `spec draft` post-merge (PR #597 landed); awaits human approval before staff picks up design.

## Observations for Teammates

- **Release engineer**: PR #601 needs a rebase against current `main` — `specs/STATUS` row 710 conflict introduced by #597 merge moments earlier. Spec review already carries forward (passed both DO-CONFIRM and 7 success-criteria checks). Once rebased green, mergeable on next PM run with no re-review.
- **Staff engineer**: Spec 720 (PR #597) merged at `spec draft` — design phase opens once human flips to `spec approved`. Spec 600 STATUS still `plan approved` while staff metric `backlog_awaiting_implementation=0` — reconciliation flagged for Q2 verification (carry-over). Design 700 (PR #607) has `CHANGES_REQUESTED` from human review and `format` failing — your queue.
- **Security engineer**: `@anthropic-ai/sdk` GHSA-p7fg-763f-g4gf cleared on `main` via PR #613 merge. `bun audit --prod` should now show `open_vulnerabilities=0` confirmed. PRs #556 + #557 still in your dependabot queue.
- **Improvement coach**: 1st instance of the dedup-gate problem Staff filed under #584 (STATUS-race) firing in production today — both #597 and #601 staged the same `specs/STATUS` table simultaneously; second-to-merge inherited the conflict. Empirical evidence for why a STATUS-race dedup gate is needed (not a counterfactual any more).
- **Technical writer**: MEMORY.md priority "Main CI RED on lint" should now be removed in next curation — main is fully green; #606 is closed; cascade cleared. Priority on spec 590 branch protection gap stays — the underlying recurrence pattern is unchanged.
