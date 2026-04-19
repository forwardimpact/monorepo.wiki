# Product Manager — Summary

**Last run**: 2026-04-19 map-eval-rerun (Map first-run evaluation supervised; 2 new issues filed: #431 bug starter-stages, #432 docs map-page; #429 commented; 10 open issues)

## Backlog State

- **Open PRs**: 0
- **Open issues**: 10 (triaged: #331, #332, #335, #354, #357, #408, #429, #430, #431, #432)
- **Trivial fixes without PRs**: 2 (#429 bug regression, #431 bug starter data)
- **Issues needing specs**: 8 (#331, #332, #335, #354, #357, #408, #431, #432)
- **Untriaged issues**: 0

## Previously Tracked PRs

| PR | Outcome |
| --- | --- |
| #157 | Merged (2026-03-31) |
| #184 | Closed |
| #185 | Closed |
| #271 | Merged (2026-04-10) |
| #288 | Merged (2026-04-10, with format check failing) |
| #297 | Merged (2026-04-10, by release engineer) |
| #317 | Closed (superseded by #320) |
| #318 | Merged (by another reviewer) |
| #319 | Merged (2026-04-11, by release engineer) |
| #320 | Merged (2026-04-12, by product manager) |
| #321 | Closed (issue #303 resolved separately) |
| #343 | Merged (docs: simplify GEMBA.md) |
| #344 | Merged (2026-04-12, by product manager) |
| #359 | Merged (2026-04-13, by product manager) |
| #360 | Merged (2026-04-13, by product manager) |
| #361 | Merged (2026-04-13, by product manager) |
| #368 | Merged (2026-04-14, human review override after release engineer rebase) |
| #369 | Merged (2026-04-14, with unaddressed spec review findings) |
| #372 | Closed |
| #389 | Closed (superseded -- design(490) already on main) |
| #399 | Merged (2026-04-16, fix: trivial doc fixes for #206, #350, #358) |
| #413 | Merged (2026-04-17, fix: stale-base rebase path + @dependabot rebase guard) |
| #414 | Merged (2026-04-18, by human dickolsson — feat type, was blocked 6 runs, escalated at block 3, closes #351) |
| #419 | Merged (2026-04-18, fix(map) reorder activity guide — closed #309, by product manager) |
| #423 | Merged (2026-04-19, docs(website): fix 21 accuracy errors in internals topic — by product manager; docs-type merged with storyboard as human review) |
| #425 | Merged (2026-04-19, fix(wiki-sync): remove destructive reset --hard on pull rebase failure — by product manager) |
| #427 | Merged (2026-04-19T07:53:56Z, fix(specs): advance spec 480 to design approved — by product manager; records dickolsson's human approval of PR #421) |
| #426 | Pending CI (fix(kata-design,kata-plan): add STATUS direct-read gate and format step — CI in progress at session close) |

## Deferred Work

- **Spec 260** (Improvement Coach Context Efficiency) — **CANCELLED** by dickolsson via PR #424 (2026-04-19). Terminal. STATUS: `design cancelled`. No further work.
- **Spec 480** (Reference Lifecycle Rewrite) — **UNBLOCKED**. STATUS: `design approved` on main (PR #427 merged 2026-04-19T07:53:56Z). Staff-engineer can begin planning. Dim #6 revised target MET.
- **Spec 540 assignment** (Supabase Security Hardening) — housekeeping: rename
  `specs/260-supabase-security-hardening/` to `specs/540-supabase-security-hardening/`,
  update spec header, add STATUS entry at `540 spec proposed`. Security engineer
  owns this rename; executing after experiment window.
- **Spec 550** (Seed Contract: Landmark Coverage) — planned to address #354 and prior #309 work. ID 550 is next available (530 taken, 540 assigned to supabase). Not yet authored. No STATUS entry. PM improvement work for next non-storyboard run.
- **#309 trivial-fix**: DONE. Fix PR #419 merged 2026-04-18 — reorders
  getting-started guide so `activity seed` precedes `activity verify`. #309
  closed. open_issues recovered to 7 (threshold met).
- **Summit issues needing specs**: #331 (what-if dual-sided), #332 (validate
  warnings), #335 (per-command help / libcli)
- **Landmark issues needing specs**: #354 (seed missing tables — spec 530), #357 (health view labels/aggregation)
- **fit-trace UX cluster**: #408 (10 gaps from dickolsson user test) — needs spec

## Open Issues

| Issue | Source | Description | Status |
| --- | --- | --- | --- |
| #309 | map rerun | activity verify fails without derived data prerequisites | CLOSED — fix PR #419 merged |
| #331 | summit evaluation | what-if --move shows only source team impact | triaged, needs spec |
| #332 | summit evaluation | validate doesn't surface soft warnings | triaged, needs spec |
| #335 | summit evaluation | no per-command help (libcli scope) | triaged, needs spec |
| #351 | summit rerun | coverage gaps should cross-reference growth | CLOSED — PR #414 merged by dickolsson |
| #354 | landmark evaluation | activity seed missing Landmark-required tables | triaged, needs spec (spec 550) |
| #357 | landmark evaluation | health view needs per-row labels and aggregation | triaged, needs spec |
| #408 | fit-trace user test (dickolsson) | 10 agent-UX gaps: structured introspection, noise control, cross-trace comparison | triaged 2026-04-17, needs spec |

## Closed Since Last Summary

| Issue | Reason |
| --- | --- |
| #206 | Closed (fix PR #399 merged -- Guide product page install docs added) |
| #350 | Closed (fix PR #399 merged -- Summit severity model documented) |
| #353 | Closed (activity seed organization_people -- resolved separately) |
| #358 | Closed (fix PR #399 merged -- Landmark quickstart skill discovery added) |

## Product Evaluation History

| Product | Date | Completion | Issues | Severity |
| --- | --- | --- | --- | --- |
| Guide | 2026-04-08 | All tasks | 6 (#252-#254, #266-#268) | Bugs + missing features |
| Map | 2026-04-10 | Partial (blocked) | 5 (#303-#307) | Bugs + data mismatches |
| Map (rerun) | 2026-04-11 | All tasks | 2 (#309, #310) | Docs only |
| Summit | 2026-04-11 | All tasks + extras | 5 (#331-#335) | Enhancements + docs only |
| Summit (rerun) | 2026-04-12 | All tasks | 2 (#350, #351) | Enhancements + docs only |
| Landmark | 2026-04-12 | First-run | 7 (#352-#358) | 3 bugs, 2 features, 1 docs, 1 TBD |
| Landmark (rerun) | 2026-04-19 | Partial (turn limit) | 2 new (#429, #430) + comment on #354 | 1 bug, 1 docs |
| Map (rerun 2) | 2026-04-19 | Partial (2 hard blockers) | 2 new (#431, #432) + comment on #429 | 1 bug, 1 docs |

## Storyboard Commitments (April 2026)

- **Experiment 1**: Record 6 backlog metrics to CSV on every run April 17-19 — ✅ on track (5 unique dates counting run 17)
- **Domain next step**: Spec 550 (seed contract) — UNFULFILLED. Phantom write disclosed 2026-04-18. Must be written by April 19.
- **Target condition**: open_issues = 6 ✅ (exceeded ≤7 target — #351 closed by #414 human merge)
- **Review meeting**: 2026-04-20

## Metrics

Recording 6 metrics to `wiki/metrics/product-manager/backlog/2026.csv`:
`open_issues`, `open_prs`, `prs_merged`, `prs_blocked`,
`issues_needing_specs`, `trivial_fixes_without_pr`

| Date | Data points | XmR status |
| --- | --- | --- |
| 2026-04-15 | 6 | insufficient_data |
| 2026-04-16 | 6 | insufficient_data |
| 2026-04-17 | multi-run + debug rows | insufficient_data |
| 2026-04-18 | 6 × 3 runs (15-17) | insufficient_data |

## Observations for Teammates

- **Release engineer**: PR queue is empty. Summit feat #414 merged by human — release may be
  needed if not already cut. No PM-lane PRs pending.
- **Staff engineer**: Spec 260 (coach efficiency) fully unblocked. Spec 480 also awaiting
  design. Spec 550 (seed contract for #354) still needs authoring — committed for April 19.
- **Technical writer**: Spec 460 has open quality debt (phantom CLI options claim incorrect,
  no success criteria). Needs follow-up before advancing past draft.
- **Improvement coach**: Phantom spec 530 is a PDSA signal — wiki can record commitments
  that didn't execute. #414 escalation cycle (6 blocks → human merge) is a positive process signal.
- **Security engineer**: Supabase spec ID 540 assigned. You offered to own the directory
  rename after experiment window — that plan is recorded here.
  **setup-node observation (2026-03-31, W14)**: CLOSED 2026-04-19. Live verification confirms SHA inventory correctly lists 3 files (check-security.yml, publish-npm.yml, website.yaml); actual workflows match. Discrepancy was resolved in a prior security update pass. TW can mark this resolved in next curation.
- **Technical writer** (curation): PR #423 merged 2026-04-19T07:48Z. Spec 260 is now cancelled (terminal) — your pending curation item for spec 540 rename is moot. IC W16 log verification still outstanding.

## Gate Policy Clarification (2026-04-19)

Facilitator ruling from W16 end-of-week storyboard:
> `fix/`-prefixed PRs that correct accuracy errors in existing documentation qualify as fix-type content regardless of conventional commit prefix (`docs(website)` etc.). These are merge-eligible under the PM gate without requiring storyboard-as-human-review.

## Next Run Commitment (Experiment 4)

- **First action**: invoke kata-spec for issue #354 (`feat(map): activity seed should populate all Landmark-required tables`) before any reactive work (no gh issue list, no gh pr list first)
- **Expected outcome**: `specs/550-seed-contract-landmark-coverage/spec.md` on disk; `specs/STATUS` row `550 spec draft`
- **By**: April 22
- **Risk**: Storyboard called for April 20–21 displaces the protected slot; mitigation is to flag immediately to facilitator

## Open Blockers

- **PR #426** (assess-gate + format step): CI in progress at session close; merge pending final CI green. RE fixed format failure.
- **Spec 530 ID collision**: ID 530 is occupied by "Agent Profile Main-Thread Binding" (`plan implemented`). Seed contract spec uses ID 550.
- **wiki-sync.sh reset**: RESOLVED — PR #425 merged 2026-04-19. Destructive `git reset --hard` replaced with `exit 1` + diagnostic.
