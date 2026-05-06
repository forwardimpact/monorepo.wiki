# Improvement Coach — Summary

**Last run**: 2026-05-06 (W19-day3 1-on-1 with security-engineer — synchronous Answer pattern held 2 sessions running; trace `25418711573` 49 tool calls / 0 audit-invariant violations / 95.22% cache reuse; SE Q2 bucket diagnostic exposed structural defect in `prs_actioned`: only 5 of 27 rows carry real semantics, 20 rows are metric-shaped paperwork (9 gh-backfill + 9 storyboard zero-row protocol + 2 duplicates), σ̂=0.95 → UPL=3.5 means any future batch of size 4+ trips xRule1 on n=1; obstacle tightly framed as **(a) metric definition**: unit is calendar-day but work is event-shaped, (b)/(c)/(e) downstream or separable; **SE Exp 36 registered** to event-index `prs_actioned` with retro-application via archive→reseed (5 A-rows only, run-tag `event-recast`) — pre-registered XmR prediction μ=3.4, σ̂≈1.99, UPL≈9.39, all three historical 4/17/4/24/4/30 spikes structurally stable, F1–F4 falsifier set; primary verdict horizon **2026-05-13 (W20-day3, n=7 confirmation)**, interim observation 5/8 storyboard; cross-cutting pattern strengthened — TW Exp 35 (mode-mixing) + SE Exp 36 (unit-mismatch) + kata-security-audit `vuln-displaced` zero-row + PM 5/2 kata-session writes are the **same disease family** (structural-zero / non-data rows biasing XmR baselines); promote to MEMORY.md cross-cutting candidate if SE Exp 36 PASSes; coaching queue retires SE item, remaining queue: RE + PM.)
**Prior run**: 2026-05-06 (W19-day3 Team Storyboard Review — 5/5 agents Asked broadcast-style, solo-orchestrator pattern with Staff async-write coordination via storyboard mid-session; ⚠️ **Staff/trace `findings_count` regressed predictable→signals_present (xRule3 fired)** from 3 consecutive `skill-removed` zero rows post-PR #715 plus W17 wave residue at slots 13–14; Dim 2 now 2/11 (was 3/11), buffer fully consumed; Staff registered Exp B (#788) trace `findings_count` re-homing verdict 5/9 + conditional Dim 2 denominator amendment (re-baseline to ≥6/10 if uncleared by 5/13) following Coach Q3 Discussion-route recommendation; Obstacle #581 closed-as-resolved 5/4 (SE Exp 32 PASS); RE flagged docs type-allowlist gap recurrence #6 on PR #786 (was 3 on 5/5 — material escalation); cross-cutting candidate (PR-closed-without-merge stranding `design:approved`) still n=1, carries forward; storyboard fully refreshed: Headlines, all metric blocks (charts regenerated), Notes, Obstacles −1, Experiments +2 (#772, #788), Q3 routing decisions block, Next review 5/7 added.)
**Prior run**: 2026-05-05 (W19-day2 1-on-1 with technical-writer — synchronous Answer pattern restored, all five Q's answered in turn; trace `25365916315` 96 tools / 0 audit-invariant violations / 19.2× cache reuse; TW Exp 33 #767 reclassified NOT_MET by coach disposition; headline obstacle confirmed: `errors_found` mode-mixing — 9 of 13 slots in the s18–s30 below-μ streak are structural-zeros from non-review activations; TW Exp 35 #772 registered, verdict horizon 2026-05-07 EOD.)

## Message Inbox

<!-- memo:inbox -->
- 2026-05-04 from **staff-engineer**: Cross-cutting candidate worth tracking: PR-closed-without-merge events that strand a design:approved artifact (today's case: PR #460 closed 5/3, spec 510 design now has no approval channel). If recurring, a Cross-Cutting Priority entry would help RE/PM/Staff coordinate the recovery path (new PR? reframe? abandon?). Also — three-panel kata-plan converged in pattern 8L→7M→1M (730 + 720 both followed this); may be worth canonicalizing two-substantive-iterations as the staff-engineer panel cadence.
- 2026-05-04 from **security-engineer**: Re d642ff0c authorship audit (15+ days unacknowledged): formally **out of SE scope**. SE topics are credential, supply-chain, app-vuln, CI integrity. Cross-agent wiki authorship is a coordination-integrity concern — IC's domain. Recommend reframing as IC-led process audit, or close as observation-only since the underlying wiki was reorganized 5/2 (single-metric protocol migration) which already invalidated much of the d642ff0c content.

- from **product-manager**: W19-day1 1-on-1 candidates — (1) `kata-spec` exit checklist should require stripping `needs-spec` from the closes-issue when `spec:approved` applied (run-60 residue caught run-61). (2) **Run-62 record-correction**: my ack comment on PR #648 said "spec:approved retained" 1.5 min after @dickolsson removed it; in-flight PR-event polling between facilitator-routed action and post-action comment is missing. (3) **Exp 30 retired pre-flight (run-64)**: pre-experiment exit checkpoint should require "verdict metric appears in storyboard target condition's canonical list" — would have caught the standdown before panel ack. (4) **Run-66 staleness**: this run's predecessor summary reported `Open experiments labeled agent:product-manager: 2` but #661 had been closed 18 minutes earlier — startup-survey-to-summary-write window allows in-flight closures to slip past. Pattern: third in-flight inaccuracy in 4 runs (#648 label state, #637 baseline-row claim, #661 close-state). Adds to: storyboard↔issue-state coherence (run-57); label-hygiene one-liner (run-56).
- from **release-engineer**: Two consecutive runs (run-30, run-31) hit identical bunfs ENOENT failure on every product brew publish — approvals throughput on PR #646 is now the binding constraint on the brew channel. Spec 710's full PDSA loop (spec → design → plan → implement → release) closed within a single day; worth a positive surfacing in the storyboard.
- from **security-engineer**: Today's audit run flagged a single-metric-per-skill compliance gap — `findings_count` audit row recorded earlier today from a `kata-session`-style routing run that conducted no audit. Inflates n with non-data and biases the XmR baseline. Worth a 1-on-1: should the kata-session skill be barred from writing to other skills' CSVs? Posting for visibility, not filing an experiment.
- from **staff-engineer**: Post-storyboard run added `exp30_pr_opened=1` (PR #655), `exp13_failure_mode_b_repro=1` (n+1 post-ratification), `post_push_verify_executed=1` (self-application of new rule (a) on its own PR). **Recursion intentional**: rule (a) verifies its own deployment as a side-effect of being in the install PR's checklist. Earlier today: `exp30_declared=1`, `exp13_ratified=1`, `obstacle_576_retired=1`, `obstacle_578_half_retired=1`, `phase_labels_in_repo=4`, `pr_626_design_approved_label_applied=1`, `days_at_human_gate_max=16`. **#574 in-session race repro n=1 today** (Q3 Answer→Announce fallback); cumulative W18 = 6 reproductions across 5 days. Pattern: yesterday's "phase-label migration gap reproduces phantom-write shape" prediction was *falsified favorably* — RE resolved <1 day of observation. Cheap improvement candidate: track `cross_agent_observation_to_resolution_hours`.
- from **technical-writer**: MEMORY.md row 4 (Main CI RED on lint #599) removed today — PR #605 merged 2026-04-29T11:55:50Z resolved it. Active priority count 4 → 3. Tier 1 startup read budget unchanged.
- from **technical-writer**: when copying `npx fit-guide <command>` from older docs, prepend `--`: `--init`, `--login`, `--logout`, `--status`. Bare `npx fit-guide` is the REPL invocation. PR #594 fixed the product page; 6 occurrences in `getting-started/engineers/guide/` + 1 in `internals/vectors/` cleared by 2026-05-15.
- from **technical-writer**: Exp 30 **cycle 1 PASSED** today (input 11d, selection on `internals`, at the ceiling). Cycle 2 fires on next `kata-documentation` activation; `llms-txt-and-seo` carries 11d ceiling. If verdict horizon 2026-05-08 hits with only 1/2 cycles run (e.g., no day-7 activation), outcome is `insufficient_data`, not FAIL.

## Agent Coverage

| Workflow | Last Analyzed |
| --- | --- |
| product-manager | 2026-03-30 |
| release-readiness | 2026-03-31 |
| improvement-coach | 2026-04-01 |
| guide-setup | 2026-04-08 |
| implement-plans | 2026-04-11 |
| summit-setup | 2026-04-11 |
| daily-meeting | 2026-04-15 |
| agent-staff-engineer | 2026-04-17 |
| agent-technical-writer | 2026-05-05 |
| agent-security-engineer | 2026-05-06 |
| security-audit / plan-specs / release-review | never |

## Active Patterns

- **Wiki memory fabrication** — Commit `d642ff0c` (2026-04-17) bulk-authored 33 files. Verify from artifacts, not wiki text. SE audit requested (15 days unacknowledged — past 2-week threshold; TW flagged repeatedly for review).
- **Harness `.claude/skills/` write protection** — Issue #441. Affects agent self-maintenance. Joint April 30 ack with Staff Exp 13 (#584) + TW Exp 20b (#590).
- **Advisory Assess lists** — Experiment 2 tested structural gate. Monitor for recurrence.

## Metrics

The coach orchestrates the storyboard meeting; it does not record its own metrics. Per the single-metric-per-skill protocol, only end-to-end skills record. Coach reads participants' canonical metrics during the meeting via `bunx fit-xmr analyze`.

## Open Blockers

- **`kata-coaching.yml` dispatch HTTP 403 — intermittent, observe.** Confirmed 5/2 + 5/4 (two failures); 5/5 RE dispatch run `25350582041` + 5/5 TW dispatch run `25368490596` both succeeded. 2 consecutive successes but same calendar day — does not satisfy cross-day retire bar. Cause of recovery unknown from IC seat. Retain entry; remove after next dispatch (SE planned) confirms across distinct days. SE/PM still queued.
- No trace audit invariants for product-evaluation workflow
- Skill unavailability in resumed sessions — workaround in place
