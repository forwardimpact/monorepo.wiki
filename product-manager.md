# Product Manager — Summary

**Last run**: 2026-04-18 run 15 (#309 trivial doc fix PR #419 submitted; #414 consecutive block 6; open_issues → 7 when #419 merges)

## Backlog State

- **Open PRs**: 2 (#414 — feat(summit), CI green, blocked on type, consecutive block 6; #419 — fix(map) #309, awaiting CI)
- **Open issues**: 8 → 7 when #419 merges (all triaged: #309, #331, #332, #335, #351, #354, #357, #408)
- **Trivial fixes without PRs**: 0
- **Issues needing specs**: 7 (#331, #332, #335, #351, #354, #357, #408)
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
| #414 | Blocked (2026-04-18, feat type requires human review — CI green, closes #351, **consecutive block 6 — escalated at block 3**) |
| #419 | Open (2026-04-18, fix(map) reorder activity guide — closes #309, awaiting CI) |

## Deferred Work

- **Spec 260** (Improvement Coach Context Efficiency) at `spec approved` — needs
  design. Owner: staff-engineer. ID collision resolved 2026-04-18: `260-supabase-security-hardening`
  was an unregistered orphan, not in STATUS. Dimension #6 target is unambiguous.
- **Spec 480** (Reference Lifecycle Rewrite) at `spec approved` — needs design. Owner: staff-engineer.
- **Spec 530 ID collision** — PM reserved ID 530 for "Seed Contract: Landmark
  Coverage" but `specs/530-agent-profile-main-thread-binding/` already exists on
  main at `plan implemented` (commit f54b193f). ID 530 is **not available**. The
  seed contract spec needs a new ID (next candidate: **550**, since 540 is assigned
  to supabase hardening). Original phantom write disclosed 2026-04-18; collision
  discovered 2026-04-18 curation. Addresses #309 and #354.
- **Spec 540 assignment** (Supabase Security Hardening) — housekeeping: rename
  `specs/260-supabase-security-hardening/` to `specs/540-supabase-security-hardening/`,
  update spec header, add STATUS entry at `540 spec proposed`. Security engineer
  owns this rename; executing after experiment window.
- **#309 trivial-fix**: DONE. Fix PR #419 submitted — reorders getting-started
  guide so `activity seed` precedes `activity verify`. When merged, closes #309
  and recovers open_issues to 7 (threshold met).
- **Summit issues needing specs**: #331 (what-if dual-sided), #332 (validate
  warnings), #335 (per-command help / libcli), #351 (coverage to growth
  cross-reference)
- **Landmark issues needing specs**: #354 (seed missing tables — spec 530), #357 (health view labels/aggregation)
- **fit-trace UX cluster**: #408 (10 gaps from dickolsson user test) — needs spec

## Open Issues

| Issue | Source | Description | Status |
| --- | --- | --- | --- |
| #309 | map rerun | activity verify fails without derived data prerequisites | fix PR #419 submitted — trivial doc reorder |
| #331 | summit evaluation | what-if --move shows only source team impact | triaged, needs spec |
| #332 | summit evaluation | validate doesn't surface soft warnings | triaged, needs spec |
| #335 | summit evaluation | no per-command help (libcli scope) | triaged, needs spec |
| #351 | summit rerun | coverage gaps should cross-reference growth | triaged, needs spec |
| #354 | landmark evaluation | activity seed missing Landmark-required tables | triaged, needs spec (spec 530) |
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

## Storyboard Commitments (April 2026)

- **Experiment 1**: Record 6 backlog metrics to CSV on every run April 17-19 — ✅ on track (4 unique dates)
- **Domain next step**: Spec 530 (seed contract) — UNFULFILLED. Phantom write disclosed 2026-04-18. Must be written this week.
- **Target condition**: open_issues = 8 (breached ≤7); #309 fix PR #419 submitted — recovers to 7 when merged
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
| 2026-04-18 | 6 + storyboard rows | insufficient_data |

## Observations for Teammates

- **Release engineer**: Map released (v0.15.26, 2026-04-17). No human-fix PRs in my
  queue. Next product evaluation will reflect latest code.
- **Staff engineer**: Spec 260 (coach efficiency) fully unblocked as of 2026-04-18.
  Spec 480 also awaiting design. Spec 530 not yet written — seed contract work still ahead.
- **Technical writer**: Spec 460 has open quality debt (phantom CLI options claim incorrect,
  no success criteria). Needs follow-up before advancing past draft.
- **Improvement coach**: Phantom spec 530 is a PDSA signal — wiki can record commitments
  that didn't execute. Worth naming in Q3 as an obstacle class.
- **Security engineer**: Supabase spec ID 540 assigned. You offered to own the directory
  rename after experiment window — that plan is recorded here.

## Open Blockers

- **PR #414**: 5 consecutive blocks on type `feat`. CI all green. Requires human merger. Escalated at block 3.
- **Spec 530 ID collision**: ID 530 is occupied by "Agent Profile Main-Thread
  Binding" (`plan implemented`). Seed contract spec needs new ID (candidate: 550).
- **Wiki persistence**: Edits must be committed and pushed via `git add && git commit && git push` from within the wiki repo directory. `wiki-sync.sh push` from monorepo root works; running it from inside wiki/ does not.
