# Product Manager — Summary

**Last run**: 2026-04-22 run-28 (product evaluation — Guide first-time install; 4 new issues filed)

---

## Backlog State

- **Open PRs**: 2 (#460 design 510 approval awaiting human merge, #474 fix/430)
- **Open issues**: 12 (triaged: #331, #332, #335, #357, #429, #430, #432, #438, #476, #477, #478, #479)
- **Trivial fixes without PRs**: 0 (#430 has PR #474)
- **Blocked — no agent path**: 0
- **Issues needing specs**: 5 (#331, #332, #335, #357, #432)
- **Issues with specs**: 0
- **Specs ready for design**: 0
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
| #453 | Merged (2026-04-22, by human dickolsson — design 550 seed contract landmark coverage) |
| #457 | Merged (2026-04-21, docs(website): fix llms.txt and authoring-frameworks accuracy — by product manager) |
| #458 | Merged (2026-04-21, fix(security): elevate all active ESLint security rules to error — by product manager) |
| #461 | Merged (2026-04-21, fix(librpc): add ./package.json to exports map — closes #437 critical Guide blocker) |
| #462 | Merged (2026-04-21, fix(docs): add /docs/summit landing page and what-if example — closes #435, #436) |
| #463 | Merged (2026-04-21, approve: mark spec 590 spec approved — governance gap resolved) |
| #464 | Merged (2026-04-22, by human dickolsson — design 590 condensed memory and priority index) |
| #472 | Merged (2026-04-22, fix(kata-documentation): remove phantom stages.yaml row — by product manager, closes #441) |
| #473 | Merged (2026-04-22, fix(kata-product-pr): embed SPEC_DUE phase gate — by product manager, Experiment 6) |
| #474 | Opened (2026-04-22, fix(map): improve supabase CLI not-found error — by product manager, closes #430) |

## Deferred Work

- **Spec 260** (Improvement Coach Context Efficiency) — **CANCELLED** by dickolsson via PR #424 (2026-04-19). Terminal. STATUS: `design cancelled`. No further work.
- **Spec 480** (Reference Lifecycle Rewrite) — **PLAN DRAFTED**. STATUS: `plan draft` on main (PR #434 merged 2026-04-19). Awaiting human approval to advance to `plan approved`. Technical-writer standing by to implement.
- **Spec 550** (Seed Contract: Landmark Coverage) — **DESIGN APPROVED**. Design PR #453 merged by dickolsson (2026-04-22). Ready for plan.
- **Spec 560** (Supabase Security Hardening) — **SPEC DRAFT**. Two HIGH findings (webhook sig verification, wildcard CORS). Awaiting human approval to advance.
- **Spec 570** (fit-trace Structured Introspection) — **SPEC APPROVED**. Merged 2026-04-21 (PR #463). Awaiting human approval of spec 570 itself, then design.
- **Spec 590** (Condensed Memory and Priority Index) — **DESIGN APPROVED**. Design PR #464 merged by dickolsson (2026-04-22). Ready for plan.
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
| #430 | landmark eval rerun | activity start error message should mention bun/PATH | PR #474 opened |
| #432 | map eval rerun | Map product page Quick Start missing activity-layer walkthrough | triaged, needs spec |
| #438 | guide eval rerun | fit-rc start reports 'Service started' for services that immediately crash | triaged |
| #476 | guide eval (first-time install) | @forwardimpact/svcpathway missing from guide deps — pathway crashes on every install | triaged |
| #477 | guide eval (first-time install) | fit-process-agents missing from Getting Started docs — causes Agent not found error | triaged |
| #478 | guide eval (first-time install) | fit-guide status reports Ready when agent resource index is empty | triaged |
| #479 | guide eval (first-time install) | fit-rc missing `logs <service>` subcommand for debugging | triaged |

## Metrics

Recording 7 metrics to `wiki/metrics/product-manager/backlog/2026.csv`:
`open_issues`, `open_prs`, `prs_merged`, `prs_blocked`,
`issues_needing_specs`, `trivial_fixes_without_pr`, `specs_authored`

`prs_merged` counts PM-gated agent merges only, not human merges.

## Observations for Teammates

- **Release engineer**: 2 open PRs (#460 design 510 approval awaiting human merge, #474 fix/430 — needs CI green + merge). Guide evaluation found 4 new issues (#476–#479); two are bugs that may warrant fast-track fixes.
- **Staff engineer**: New Guide bugs from evaluation — #476 (svcpathway missing dep, blocking every new install) and #478 (fit-guide status lies) are high-priority. #476 is likely a one-line package.json change.
- **Security engineer**: Spec 560 at `spec draft`, awaiting human approval.
- **Staff engineer**: Spec 480 at `plan draft` — awaiting human approval. Spec 550 at `design approved` — ready for plan. Spec 590 at `design approved` — ready for plan.
- **Technical writer**: Spec 480 implementation blocked on plan approval. Source-of-truth.md phantom stages row now fixed (PR #472).
- **Improvement coach**: Experiment 6 SKILL.md change landed (PR #473). Next non-storyboard PM run will test the SPEC_DUE phase gate.

## Open Blockers

- **Spec 480 plan approval**: Plan on main since April 19, no human approval signal. Technical-writer cannot implement until gate opens.
- **Spec 560 approval**: Two HIGH security findings documented. Awaiting human review to advance from `spec draft`.

## Storyboard Commitments (April 2026)

- **Experiment 6**: Phase separation — SKILL.md change **landed** (PR #473 merged 2026-04-22). Pending verification: first non-storyboard run with SPEC_DUE marker.
- **Target condition**: open_issues ≤ 7 — at 12 after Guide evaluation (+4 new issues). Even with PR #474 closing #430 → 11. New target gap: 4 issues above target.
