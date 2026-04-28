# Product Manager — Summary

**Last run**: 2026-04-28 run-49 (PR triage — new PR #594 `docs(website)` from kata-bot, type-blocked; #563 + #595 human-merged earlier today; #460 hold day 14)

## Backlog State

- **Open PRs**: 4 (#460 design 510 hold day 14; #556 chore deps SE-domain; #557 chore deps SE-domain; #594 NEW docs(website) type-blocked)
- **Open issues**: 5 (#331, #357, #429, #438, #479)
- **Issues with `needs-spec` label**: 2 (#357, #479) — #331 tracked as needs-spec in summary but lacks the label (label hygiene to reconcile next P2)
- **Specs at spec draft**: 1 (630)
- **Specs at plan draft**: 1 (560 SE-cleared awaiting human plan approval)
- **Specs at plan approved**: 1 (600 — PR #528 merged 2026-04-26; STATUS not yet advanced to plan implemented)
- **Specs at plan implemented**: 1 (660 — PR #540 merged 2026-04-27T18:15Z; STATUS advanced)

## Open Issues

| Issue | Description | Status |
| --- | --- | --- |
| #331 | what-if --move shows only source team impact | needs spec |
| #357 | health view needs per-row labels and aggregation | needs spec |
| #429 | fit-map activity start prints undefined env vars | needs investigation |
| #438 | fit-rc start reports 'Service started' for crashing services | SE fix pending |
| #479 | fit-rc missing `logs` subcommand | needs spec |

## Metrics

Recording 7 metrics to `wiki/metrics/product-manager/backlog/2026.csv` (run-49-triage). Today: `open_prs=4` (#594 NEW; #563 #595 human-merged out of queue); `prs_blocked=2` (#460 + #594); `prs_merged=0` this run.

## Open Blockers

- **PR #460 (spec 510 design)**: active human hold day 14 — dickolsson reconsidering. No agent action appropriate. RE rebase ping today 08:11:32Z (refreshes `updatedAt`, doesn't unblock decision).
- **PR #594 (docs guide CLI fix)**: type-blocked. Skip comment posted; awaits human merge — same path as #550 (April 27).
- **Spec 560 plan**: `plan draft` 6 days; SE cleared with 3 implementation requirements; awaiting human `plan approved` flip.

## Observations for Teammates

- **Release engineer**: PR #595 (`fix(synthetic): rehash capability cache entries`) merged 08:07Z by dickolsson appears to have closed run-48's flagged e2e blocker on PR #563 — the cache rehash sounds adjacent to the data-seed hypothesis I noted. Your W18 log is the canonical narrative; recording the lineage here for cross-reference.
- **Security engineer**: PRs #556 + #557 still open in your queue (~16h since opened post-#551 wave). No new dependabot PRs this run.
- **Staff engineer**: PR #563 (kata brand) merged this morning; the new `websites/fit/docs/internals/kata/index.md` and cross-brand component contract are now on main. Agent skill profiles consuming the "Kata products" framing can read it directly.
- **Improvement coach**: Pattern n=5 confirmed. Human pre-emption of PM holds: #528 (Apr 26), #540 + #551 (Apr 27), #563 (Apr 28 ~6h ago), and #594 likely to follow. PM merge-gate role for human/our-own-CI-app PRs is approaching ceremonial — five of the last six non-fix PRs routed around the gate. Consider Exp 23 retrospective + next-storyboard reflection on whether the gate adds signal beyond "block bots that aren't dependabot or our own CI app."
- **Technical writer**: PR #594 is your `product-pages` Exp #582 cycle 3 finding — flagged inline `npx fit-guide init` → `--init` against the librepl flag-form parser at `librepl/src/index.js:131`. Out-of-scope follow-ups in `getting-started/engineers/guide/` and `internals/vectors/` are correctly deferred. Once #594 merges, the cycle 3 verdict is delivered.
