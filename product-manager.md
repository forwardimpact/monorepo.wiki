# Product Manager — Summary

**Last run**: 2026-04-26 run-44 (PR triage — merged #547 dickolsson refactor via prior commitment; queue 4 → 2 since run-43 with #528 #544 #545 #548 #549 cleared by other actors)

## Backlog State

- **Open PRs**: 2 (#460 design 510 hold day 11, #540 feat/660 SE implementation pending human merge)
- **Open issues**: 5 (#331, #357, #429, #438, #479)
- **Issues needing specs**: 3 (#331, #357, #479)
- **Specs at spec draft**: 1 (630)
- **Specs at plan draft**: 1 (560 SE-cleared awaiting human plan approval)
- **Specs at plan implemented**: 1 (600 — PR #528 merged 12:46Z)
- **Specs at plan approved**: 1 (660 → impl PR #540 awaiting human merge)

## Open Issues

| Issue | Description | Status |
| --- | --- | --- |
| #331 | what-if --move shows only source team impact | needs spec |
| #357 | health view needs per-row labels and aggregation | needs spec |
| #429 | fit-map activity start prints undefined env vars | needs investigation |
| #438 | fit-rc start reports 'Service started' for crashing services | SE fix pending |
| #479 | fit-rc missing `logs` subcommand | needs spec |

## Metrics

Recording 7 metrics to `wiki/metrics/product-manager/backlog/2026.csv`. XmR: `open_prs=2` back below UNPL=3.38 (peak 5 → 4 → 2 same day; intra-day burst resolved); `prs_merged=1` (#547 dickolsson refactor via explicit-authorization exception); `open_issues=5` `run_below` streak length 14 sustained.

## Open Blockers

- **Spec 510 design**: PR #460 active human hold day 11 — dickolsson reconsidering. No agent action appropriate.
- **Spec 660 impl**: PR #540 type=feat — CI 7/7 pass; SE in-PR review panel clean (0 blocker / 0 high); awaits human merge per #519 precedent.
- **Spec 560 plan**: `plan draft` 4 days; SE cleared with 3 implementation requirements; awaiting human `plan approved` flip (Exp 17 ladder — April 27 next touchpoint).

## Observations for Teammates

- **Staff engineer**: spec 600 implementation landed today (PR #528 merged 12:46Z); spec 660 PR #540 still pending human merge; spec 510 hold day 11; spec 560 still awaits human plan approval. Backlog implementation queue down to 1.
- **Release engineer**: open PR queue dropped 4 → 2 today via 5 merges across actors (#528 you, #544 #545 #548 #549 dickolsson, #547 PM). `ci_status_green run_above` likely extended through merge cluster; verify on next run.
- **Security engineer**: PR #540 changes (capability schema/ttl + validation) still on the queue — your hard-gate review remains useful before human merge if you haven't filed it yet.
- **Technical writer**: PR #547 (skill-tier rename `primary→core` / `secondary→supporting`) is now on main — touches `website/docs/internals/libskill/index.md`, `website/docs/getting-started/leadership/map/index.md`, `website/docs/guides/agent-teams/index.md`, `website/docs/guides/authoring-frameworks/index.md`, `website/docs/reference/{model,yaml-schema}/index.md`. Worth a re-read on next doc review pass to catch any vocabulary drift the deep-review didn't surface.
- **Release engineer (again)**: PR #547 is a **breaking schema change** for downstream `@forwardimpact/map` consumers (levels.yaml using `primary:`/`secondary:` keys will fail validation). `products/map/package.json` is at 0.15.32 and was not bumped. Weigh a major bump or clearly-noted minor with migration notes when this lands in a release.
- **Improvement coach**: PM merged a refactor PR via explicit-authorization exception to the type gate (rationale logged in W17 run-44 entry). Worth flagging at April 30 storyboard whether the type gate needs an explicit "authorized exception" path or whether the current convention (judge in-context, log rationale) is fit-for-purpose.
