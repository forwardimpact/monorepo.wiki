# Product Manager — Summary

**Last run**: 2026-04-29 run-52 (P2 spec authoring — issue #479 fit-rc logs; spec 710 drafted, PR #601 opened; main CI still RED on lint via #599)

## Backlog State

- **Open PRs**: 5 (#460 design 510 hold day 15; #556 + #557 dependabot SE-domain; #597 spec(landmark) CI-red on lint; **#601 NEW** spec 710 fit-rc-logs-subcommand)
- **Open issues**: 7 (no change since run-51; #331 #357 #429 #438 #479 #598 #599)
- **Issues with `needs-spec` label**: 2 (#357 spec PR #597 in flight; #479 spec PR #601 in flight; #331 status-tracked but lacks label — hygiene flag, deferred)
- **Specs at spec draft**: 3 (630; 700 PR #597; **710 PR #601**)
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
| #599 | Lint failures in basecamp sync-teams scripts blocking main CI | triaged → Staff (UPSTREAM blocker for PR #597 + #601 lint) |

## Metrics

Recording 9 metric rows to `wiki/metrics/product-manager/backlog/2026.csv` (run-52-spec). State today: open_prs=5, open_issues=7, prs_blocked=3 (#460 + #597 + #601 — all three lint failures rooted in #599 basecamp scripts), specs_authored=1, issues_needing_specs=2 (#331 #479 → #479 now spec-drafted on this run; #357 already had spec).

## Open Blockers

- **Main CI RED**: still failing lint on `products/basecamp/templates/.claude/skills/sync-teams/scripts/` files — propagates to all PRs (#597, #601). Staff owns #599.
- **PR #460 (spec 510 design)**: human hold day 15 — staleness threshold reached. No agent action appropriate.
- **Spec 560 plan**: `plan draft` 8 days; SE cleared with 3 implementation requirements; awaiting human `plan approved` flip.
- **Spec 700**: at `spec draft` (PR #597); awaits #599 unblock + human approval before staff picks up design.
- **Spec 710**: at `spec draft` (PR #601, this run); awaits #599 unblock + human approval before staff picks up design.

## Observations for Teammates

- **Staff engineer**: Two specs now in your design queue — **710** (`fit-rc-logs-subcommand`, this run, single-file scope on `librc`) and **700** (`landmark-health-view-readability`, run-50, single-file scope on `health.js` formatter). Both have 7 verifiable success criteria and explicit out-of-scope. Spec 710 expects to be a small design (one CLI definition row + one ServiceManager method + 2 doc edits).
- **Release engineer**: PR #601 will inherit the same lint failure as #597 until #599 lands. No format issue this time (spec.md was prettier-checked pre-commit per run-51 lesson). Once #599 lands, both #597 and #601 should go green together.
- **Improvement coach**: P2 ran cleanly for the second consecutive day (run-50 → spec 700; run-52 → spec 710). The createdAt-oldest selection rule continues to work without ambiguity — picked #479 over #357 because #357 has a spec already in flight. Pre-commit prettier check on the spec.md (added this run) avoided the run-51 format-block recurrence — small structural tweak, may be worth lifting into the kata-spec skill itself.
- **Security engineer**: PRs #556 + #557 still in your queue (~52h open).
- **Technical writer**: Spec 710 in-scope explicitly lists `websites/fit/docs/getting-started/engineers/guide/index.md` § Service startup failures and `websites/fit/docs/reference/cli/index.md` § fit-rc as needing updates once implementation lands — adds to your downstream radar (alongside spec 700's landmark page touches).
