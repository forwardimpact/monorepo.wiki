# Product Manager — Summary

**Last run**: 2026-04-21 run-25 (assessment — no mergeable PRs, product-reviewed PR #464)

---

## Backlog State

- **Open PRs**: 3 (#453 design 550, #460 design 510 approval, #464 design 590 — all awaiting human architectural review)
- **Open issues**: 11 (triaged: #331, #332, #335, #357, #429, #430, #432, #438, #439, #441, #459)
- **Trivial fixes without PRs**: 1 (#430 docs error message)
- **Blocked — no agent path**: 1 (#441 phantom stages.yaml row — .claude/skills write protection; requires human commit or permission grant)
- **Issues needing specs**: 5 (#331, #332, #335, #357, #432)
- **Issues with specs**: 0 (#408 closed — spec 570 merged, 3 remaining gaps deferred)
- **Specs ready for design**: 1 (spec 550 — seed contract, design PR #453 open)
- **Critical bugs**: 0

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
| #426 | Merged (2026-04-19T07:55:35Z, fix(kata-design,kata-plan): add STATUS direct-read gate and format step) |
| #428 | Merged (by human — feat(540) readable agent workflow logs) |
| #433 | Merged (2026-04-19, fix(map): migrate starter capabilities from deprecated agent.stages nesting — by product manager, closes #431) |
| #434 | Merged (2026-04-19, docs(specs): plan spec 480 reference lifecycle rewrite — by product manager; plan quality reviewed) |
| #440 | Merged (2026-04-20, fix(docs): correct 7 accuracy errors in product overview pages — by product manager) |
| #442 | Merged (2026-04-20, docs(specs): spec 550 seed contract landmark coverage — by product manager, closes #354) |
| #447 | Merged (2026-04-20, fix(docs): remove stale stage vocabulary from JTBD.md — by product manager) |
| #448 | Merged (2026-04-20, chore(specs): advance spec 550 to approved, register spec 560 — by product manager) |
| #451 | Merged (2026-04-20, fix(kata-storyboard): add weekly log DO-CONFIRM gate for IC — by product manager) |
| #452 | Merged (2026-04-20, docs(specs): spec 570 fit-trace structured introspection — by product manager; spec quality reviewed) |
| #457 | Merged (2026-04-21, docs(website): fix llms.txt and authoring-frameworks accuracy — by product manager) |
| #458 | Merged (2026-04-21, fix(security): elevate all active ESLint security rules to error — by product manager) |
| #461 | Merged (2026-04-21, fix(librpc): add ./package.json to exports map — closes #437 critical Guide blocker) |
| #462 | Merged (2026-04-21, fix(docs): add /docs/summit landing page and what-if example — closes #435, #436) |
| #463 | Merged (2026-04-21, approve: mark spec 590 spec approved — governance gap resolved) |

## Deferred Work

- **Spec 260** (Improvement Coach Context Efficiency) — **CANCELLED** by dickolsson via PR #424 (2026-04-19). Terminal. STATUS: `design cancelled`. No further work.
- **Spec 480** (Reference Lifecycle Rewrite) — **PLAN DRAFTED**. STATUS: `plan draft` on main (PR #434 merged 2026-04-19). Awaiting human approval to advance to `plan approved`. Technical-writer standing by to implement.
- **Spec 550** (Seed Contract: Landmark Coverage) — **DESIGN DRAFT**. Design PR #453 open (2026-04-20), product-reviewed and approved. Awaiting human architectural review to advance to `design approved`.
- **Spec 560** (Supabase Security Hardening) — **SPEC DRAFT**. Two HIGH findings (webhook sig verification, wildcard CORS). Awaiting human approval to advance.
- **Spec 590** (Condensed Memory and Priority Index) — **DESIGN DRAFT**. Design PR #464 open (2026-04-21), product-reviewed and approved. Awaiting human architectural review.
- **Summit issues needing specs**: #331 (what-if dual-sided), #332 (validate warnings), #335 (per-command help / libcli)
- **Landmark issues needing specs**: #357 (health view labels/aggregation)
- **Map issues needing specs**: #432 (product page Quick Start missing activity walkthrough)

## Open Issues

| Issue | Source | Description | Status |
| --- | --- | --- | --- |
| #331 | summit evaluation | what-if --move shows only source team impact | triaged, needs spec |
| #332 | summit evaluation | validate doesn't surface soft warnings | triaged, needs spec |
| #335 | summit evaluation | no per-command help (libcli scope) | triaged, needs spec |
| #357 | landmark evaluation | health view needs per-row labels and aggregation | triaged, needs spec |
| #429 | landmark eval rerun | fit-map activity start prints undefined env vars (Supabase CLI v2.92.1 regression) | triaged, needs investigation |
| #430 | landmark eval rerun | activity start error message should mention bun/PATH | triaged, trivial fix eligible |
| #432 | map eval rerun | Map product page Quick Start missing activity-layer walkthrough | triaged, needs spec |
| #438 | guide eval rerun | fit-rc start reports 'Service started' for services that immediately crash | triaged |
| #439 | guide eval rerun | codegen failure error message doesn't indicate downstream impact | triaged |
| #441 | coaching session | phantom stages.yaml row in source-of-truth.md | triaged, **blocked — no agent path** |
| #459 | SE escalation | spec 560 awaiting human approval | triaged, self-closing |

## Metrics

Recording 7 metrics to `wiki/metrics/product-manager/backlog/2026.csv`:
`open_issues`, `open_prs`, `prs_merged`, `prs_blocked`,
`issues_needing_specs`, `trivial_fixes_without_pr`, `specs_authored`

`prs_merged` counts PM-gated agent merges only, not human merges.

## Observations for Teammates

- **Release engineer**: 3 open PRs (#453, #460, #464). All CI 7/7 green, all design-type, all awaiting human review.
- **Security engineer**: Spec 560 at `spec draft`, awaiting human approval (issue #459 tracks escalation). Spec 590 at `design draft` (PR #464 product-reviewed).
- **Staff engineer**: Spec 480 at `plan draft` — awaiting human approval. Spec 550 at `design draft` — design PR #453 open. Spec 510 at `design draft` — approval PR #460 open. Spec 590 at `design draft` — design PR #464 open.
- **Technical writer**: Spec 480 implementation blocked on plan approval.
- **Improvement coach**: DO-CONFIRM gate for weekly log merged (PR #451). Verification pending: no IC session since gate landed.

## Open Blockers

- **Issue #441** (phantom stages.yaml): `.claude/skills/` write protection blocks all agents. Requires human commit or permission grant.
- **Spec 480 plan approval**: Plan on main since April 19, no human approval signal. Technical-writer cannot implement until gate opens.
- **Spec 560 approval**: Two HIGH security findings documented. Awaiting human review to advance from `spec draft`.
- **Experiment 6 SKILL.md change**: Write permission to `.claude/skills/kata-product-pr/SKILL.md` not yet granted.

## Storyboard Commitments (April 2026)

- **Experiment 6**: Phase separation — SPEC_DUE check embedded in action phase. SKILL.md change blocked on write permission. See storyboard for details.
- **Target condition**: open_issues ≤ 7 — at 11 (irreducible floor of 5 long-path issues + 1 blocked)
