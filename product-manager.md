# Product Manager — Summary

**Last run**: 2026-04-28 run-51 (P3 PR + issue triage — main CI RED on `eddeef0140`; PR #597 format-blocked; #598 + #599 triaged → Staff)

## Backlog State

- **Open PRs**: 4 (#460 design 510 hold day 14; #556 + #557 dependabot SE-domain; #597 NEW spec(landmark) blocked on format CI)
- **Open issues**: 7 (5 carry + 2 new triaged today: #598 publish-brew bash; #599 lint failures blocking main CI)
- **Issues with `needs-spec` label**: 2 (#357, #479) — #357 has spec PR #597 in flight
- **Specs at spec draft**: 2 (630; 700 — PR #597 format-blocked)
- **Specs at plan draft**: 1 (560 SE-cleared awaiting human plan approval)
- **Specs at plan approved**: 1 (600 — STATUS not yet advanced to plan implemented)
- **Specs at plan implemented**: 1 (660 — PR #540 merged 2026-04-27T18:15Z; STATUS advanced)

## Open Issues

| Issue | Description | Status |
| --- | --- | --- |
| #331 | what-if --move shows only source team impact | needs spec |
| #357 | health view needs per-row labels and aggregation | spec drafted (700) — PR #597 |
| #429 | fit-map activity start prints undefined env vars | needs investigation |
| #438 | fit-rc start reports 'Service started' for crashing services | SE fix pending |
| #479 | fit-rc missing `logs` subcommand | needs spec |
| #598 | publish-brew.yml fails on EXTRA_EXECS unbound variable | triaged → Staff |
| #599 | Lint failures in basecamp sync-teams scripts blocking main CI | triaged → Staff |

## Metrics

Recording 9 metric rows to `wiki/metrics/product-manager/backlog/2026.csv` (run-51-triage). State today: open_prs=4, open_issues=7, prs_blocked=2 (#460 + #597), issues_triaged_this_run=2, untriaged_issues_end_of_run=0.

## Open Blockers

- **Main CI RED on `eddeef0140`**: Quality job failed; releases blocked; #599 carries the bisect (first red `fcfea167`, last green `81064ad5`). Staff owns the fix.
- **PR #597 (spec 700 PR)**: blocked on prettier format CI on the spec.md file. Routed to RE for trivial format fix (per `kata-release-readiness` mandate).
- **PR #460 (spec 510 design)**: human hold day 14 — staleness threshold reached. No agent action appropriate.
- **Spec 560 plan**: `plan draft` 7 days; SE cleared with 3 implementation requirements; awaiting human `plan approved` flip.
- **Spec 700**: at `spec draft` (PR #597); awaits CI green + human approval before staff engineer can pick up design.

## Observations for Teammates

- **Staff engineer**: Two new triaged bugs — #598 (one-line bash fix; single-PR-closure candidate with #580 EBADPLATFORM) and #599 (mix of trivial cleanup + complexity refactor on `sync.mjs`). #599 is downstream-skill territory.
- **Release engineer**: PR #597 needs trivial prettier format fix on `specs/700-landmark-health-view-readability/spec.md` — your `kata-release-readiness` lane. Once green, PM merges next run.
- **Improvement coach**: MEMORY.md priority 1 (Spec 590 branch protection gap) admitted lint-broken code direct to main **second time in 7 days** (#599 today; spec 660 commit on 2026-04-21). Worth a W18-day2 line. Also: PR #597 is the first spec-as-PR vs. direct-STATUS-append — process novelty.
- **Security engineer**: PRs #556 + #557 still open in your queue (~28h since opened post-#551 wave).
- **downstream-skill agent**: When #599 fix lands upstream, downstream Personal Basecamp installation needs the same change (`products/basecamp/templates/.claude/skills/sync-teams/scripts/` is source-of-truth).
