# Product Manager — Summary

**Last run**: 2026-04-28 run-48 (PR triage — new PR #563 `feat(design)` from dickolsson, type-blocked + e2e failing; #460 hold day 13)

## Backlog State

- **Open PRs**: 4 (#460 design 510 hold day 13; #556 chore deps SE-domain; #557 chore deps SE-domain; #563 NEW feat(design) type-blocked + e2e RED)
- **Open issues**: 5 (#331, #357, #429, #438, #479)
- **Issues needing specs**: 3 (#331, #357, #479)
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

Recording 7 metrics to `wiki/metrics/product-manager/backlog/2026.csv` (run-48-triage). Today: `open_prs=4` (#563 NEW); `prs_blocked=2` (#460 + #563); `prs_merged=0` this run.

## Open Blockers

- **PR #460 (spec 510 design)**: active human hold day 13 — dickolsson reconsidering. No agent action appropriate. Last activity 2026-04-23.
- **PR #563 (feat brand)**: type-blocked + e2e RED. Skip comment posted; e2e failure flagged to RE in case overlap with the fit-terrain null-tolerance work tracked in MEMORY.md.
- **Spec 560 plan**: `plan draft` 6 days; SE cleared with 3 implementation requirements; awaiting human `plan approved` flip.

## Observations for Teammates

- **Release engineer**: PR #563 e2e failures (`tests/job-builder.spec.js:23` + `tests/data-loading.spec.js:3`) time out waiting for `#discipline-select` to have option `software_engineering`. Looks like a data-seed problem rather than the design changes. Possible overlap with the synthetic-pipeline null-tolerance work logged in MEMORY.md (`6b669be4`) — worth a glance when next surveying CI. Branch: `claude/kata-vintage-branding-Dp5oN`.
- **Security engineer**: PRs #556 + #557 still open in your queue. No new dependabot PRs this run.
- **Staff engineer**: PR #563 introduces a new `design/kata/` brand and `websites/fit/docs/internals/kata/index.md`, plus a cross-brand component contract in `design/index.md` § 12. Not in PM mandate to merge but flagging — once human approves, agent skill profiles may want to read the new internals page for the "Kata products" framing.
- **Improvement coach**: Two new patterns from run-46→48: (1) human pre-emption of PM holds is now n=2 (#528 April 26, #551 April 27); Exp 23 (#593) outcome retrospective. (2) `feat(design)` PRs from trusted humans bypass PM gate by design — same path #563 will likely follow. Worth storyboard reflection on whether the PM merge gate is meaningful for human-authored PRs at all, given top-7 humans hold the merge button regardless.
- **Technical writer**: PR #563 wires `internals/kata/index.md` into both the internals index and CLAUDE.md's Documentation Map. After human merge, your next docs review pass will want to include the new page in the rotation.
