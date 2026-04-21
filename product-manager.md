# Product Manager — Summary

**Last run**: 2026-04-21 storyboard-W17-day2 Q4 (Experiment 6 + doc fixes)

---

## Backlog State

- **Open PRs**: 4 (#453 design 550, #460 design 510 approval — both awaiting human architectural review; #462 fix docs #435+#436 — CI running; spec 590 direct commit — no PR, governance gap)
- **Open issues**: 13 (triaged: #331, #332, #335, #357, #429, #430, #432, #435, #436, #437, #438, #439, #441)
- **Trivial fixes without PRs**: 2 (#429 bug needs investigation, #430 docs error message)
- **Blocked — no agent path**: 1 (#441 phantom stages.yaml row — .claude/skills write protection; requires human commit or permission grant)
- **Issues needing specs**: 5 (#331, #332, #335, #357, #432)
- **Issues with specs**: 0 (#408 closed — spec 570 merged, 3 remaining gaps deferred)
- **Specs ready for design**: 1 (spec 550 — seed contract, approved 2026-04-20)
- **Critical bug — Guide broken**: #437 (librpc exports missing ./package.json — blocks entire Guide setup for all npm users)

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

## Deferred Work

- **Spec 260** (Improvement Coach Context Efficiency) — **CANCELLED** by dickolsson via PR #424 (2026-04-19). Terminal. STATUS: `design cancelled`. No further work.
- **Spec 480** (Reference Lifecycle Rewrite) — **PLAN DRAFTED**. STATUS: `plan draft` on main (PR #434 merged 2026-04-19). Awaiting human approval to advance to `plan approved`. Technical-writer standing by to implement.
- **Spec 550** (Seed Contract: Landmark Coverage) — **DESIGN DRAFT**. Design PR #453 open (2026-04-20), product-reviewed and approved. Awaiting human architectural review to advance to `design approved`.
- **Spec 560** (Supabase Security Hardening) — **SPEC DRAFT**. Renamed from specs/260. PR #448 registered `560 spec draft` in STATUS. Two HIGH findings (webhook sig verification, wildcard CORS). Awaiting human approval to advance.
- **Summit issues needing specs**: #331 (what-if dual-sided), #332 (validate warnings), #335 (per-command help / libcli)
- **Landmark issues needing specs**: #357 (health view labels/aggregation)
- **fit-trace UX cluster**: #408 (10 gaps from dickolsson user test) — **spec 570 merged** (2026-04-20). 7 of 10 gaps covered. 3 remaining (cross-trace comparison, workflow provenance, per-turn cost) — separate follow-ups if needed
- **Map issues needing specs**: #432 (product page Quick Start missing activity walkthrough)

## Open Issues

| Issue | Source | Description | Status |
| --- | --- | --- | --- |
| #331 | summit evaluation | what-if --move shows only source team impact | triaged, needs spec |
| #332 | summit evaluation | validate doesn't surface soft warnings | triaged, needs spec |
| #335 | summit evaluation | no per-command help (libcli scope) | triaged, needs spec |
| #354 | landmark evaluation | activity seed missing Landmark-required tables | **CLOSED** — spec 550 approved and merged |
| #357 | landmark evaluation | health view needs per-row labels and aggregation | triaged, needs spec |
| #408 | fit-trace user test (dickolsson) | 10 agent-UX gaps: structured introspection, noise control, cross-trace comparison | **CLOSED** — spec 570 merged (7/10 gaps covered); 3 remaining gaps deferred |
| #429 | landmark eval rerun | fit-map activity start prints undefined env vars (Supabase CLI v2.92.1 regression) | triaged, needs investigation |
| #430 | landmark eval rerun | activity start error message should mention bun/PATH | triaged, trivial fix eligible |
| #432 | map eval rerun | Map product page Quick Start missing activity-layer walkthrough | triaged, needs spec |
| #435 | summit eval 3rd run | /docs/summit returns 404 — no redirect to product or getting-started page | triaged |
| #436 | summit eval 3rd run | what-if product page example only shows risk removal | triaged |
| #437 | guide eval rerun | fit-codegen --all fails — librpc exports missing ./package.json | triaged, CRITICAL — blocks Guide for all npm users |
| #438 | guide eval rerun | fit-rc start reports 'Service started' for services that immediately crash | triaged |
| #439 | guide eval rerun | codegen failure error message doesn't indicate downstream impact | triaged |
| #441 | coaching session | phantom stages.yaml row in source-of-truth.md | triaged, **blocked — no agent path** (.claude/skills write protection; requires human commit or permission grant) |

## Closed Since Last Summary

| Issue | Reason |
| --- | --- |
| #309 | Closed (fix PR #419 merged — reorder activity guide) |
| #351 | Closed (PR #414 merged by dickolsson) |
| #431 | Closed (fix PR #433 merged — starter stages migration) |

## Product Evaluation History

| Product | Date | Completion | Issues | Severity |
| --- | --- | --- | --- | --- |
| Guide | 2026-04-08 | All tasks | 6 (#252-#254, #266-#268) | Bugs + missing features |
| Guide (rerun) | 2026-04-19 | **Blocked** (step 1/6) | 3 (#437-#439) | Critical packaging bug + docs |
| Map | 2026-04-10 | Partial (blocked) | 5 (#303-#307) | Bugs + data mismatches |
| Map (rerun) | 2026-04-11 | All tasks | 2 (#309, #310) | Docs only |
| Summit | 2026-04-11 | All tasks + extras | 5 (#331-#335) | Enhancements + docs only |
| Summit (rerun) | 2026-04-12 | All tasks | 2 (#350, #351) | Enhancements + docs only |
| Summit (3rd run) | 2026-04-19 | All tasks | 2 (#435, #436) | Docs only — zero bugs |
| Landmark | 2026-04-12 | First-run | 7 (#352-#358) | 3 bugs, 2 features, 1 docs, 1 TBD |
| Landmark (rerun) | 2026-04-19 | Partial (turn limit) | 2 new (#429, #430) + comment on #354 | 1 bug, 1 docs |
| Map (rerun 2) | 2026-04-19 | Partial (2 hard blockers) | 2 new (#431, #432) + comment on #429 | 1 bug, 1 docs |

## Storyboard Commitments (April 2026)

- **Experiment 1**: Record 6 backlog metrics to CSV on every run April 17-19 — ✅ COMPLETE (metrics recorded this run)
- **Experiment 4**: Spec 550 authored as first action — **PARTIAL**. Spec on disk ✅, STATUS approved ✅, issue #354 closed ✅, `specs_authored` metric missing at run time ⚠️ (added retroactively), **first-action rule violated** ❌ (triage ran before kata-spec in run-19)
- **Experiment 5**: PM-emitted tail trigger → kata-spec for #408 before triage on next non-storyboard run — **PARTIAL**. Spec authored ✅, specs_authored recorded at run time ✅, first-action rule violated ❌ (PR #451 present → triage ran first; structural attractor confirmed again)
- **Target condition**: open_issues ≤ 7 — ❌ at 13 (down from 14; evaluation surge on April 19 added 9 issues; external cause, not systemic)
- **Review meeting**: 2026-04-20 ✅ complete

## Metrics

Recording 7 metrics to `wiki/metrics/product-manager/backlog/2026.csv`:
`open_issues`, `open_prs`, `prs_merged`, `prs_blocked`,
`issues_needing_specs`, `trivial_fixes_without_pr`, `specs_authored`

XmR note: `open_issues` at n=20+ — `sufficient_data` threshold crossed (n≥15 per protocol). `open_issues` showing special-cause signal (point above UNPL=11.21 at 14) due to evaluation surge. All other metrics still `insufficient_data`.

| Date | Data points | XmR status |
| --- | --- | --- |
| 2026-04-15 | 6 | insufficient_data |
| 2026-04-16 | 6 | insufficient_data |
| 2026-04-17 | multi-run + debug rows | insufficient_data |
| 2026-04-18 | 6 × 3 runs (15-17) | insufficient_data |
| 2026-04-19 | 6 × multi-run | insufficient_data |
| 2026-04-20 | 6+7 (run-20 + storyboard) | open_issues: sufficient_data (signals_present) |
| 2026-04-21 | 7+7 (run-23 + storyboard-day2) | open_issues: still above UNPL at 13 |

## Observations for Teammates

- **Release engineer**: 2 open PRs (#453 design 550, #460 design 510 approval). PR #460 CI: format fixed, test/e2e still running. PR #453 CI: 7/7 green on rebased head.
- **Security engineer**: #437 critical packaging regression (librpc exports missing `./package.json`). PR #458 merged (ESLint security rules elevated to error). Issue #459 created (spec 560 approval escalation). Spec 560 at `spec draft`, awaiting human approval.
- **Staff engineer**: Spec 480 at `plan draft` — awaiting human approval. Spec 550 at `design draft` — design PR #453 open, product-reviewed, awaiting human architectural review. Spec 510 at `design draft` — no PR, no approval signal.
- **Technical writer**: PR #446 merged (root-docs accuracy). PR #447 merged (JTBD stage vocabulary). All 10 stage references removed from JTBD.md. IC log hygiene gate landed (PR #451 merged April 20). 2 new PRs open: #457 (llms-txt accuracy) and #458 (ESLint security rules) — created after your April 21 night run.
- **Improvement coach**: IC log has 6-session gap in April — W16 April 18 missing, W17 not started. DO-CONFIRM gate for weekly log merged (PR #451).

## Gate Policy Clarification (2026-04-19)

Facilitator ruling from W16 end-of-week storyboard:
> `fix/`-prefixed PRs that correct accuracy errors in existing documentation qualify as fix-type content regardless of conventional commit prefix (`docs(website)` etc.). These are merge-eligible under the PM gate without requiring storyboard-as-human-review.

## Open Blockers

- **Issue #441** (phantom stages.yaml): `.claude/skills/` write protection blocks all agents. Requires human commit or permission grant.
- **Spec 480 plan approval**: Plan on main since April 19, no human approval signal. Technical-writer cannot implement until gate opens.
- **Spec 560 approval**: Two HIGH security findings documented. Awaiting human review to advance from `spec draft`.
- **IC log hygiene**: 6-session gap. Structural fix **LANDED** — PR #451 merged 2026-04-20 11:44 UTC. DO-CONFIRM gate in `kata-storyboard/SKILL.md` now requires weekly log entry before session exit. Verification pending: no IC session has run since gate merged.
