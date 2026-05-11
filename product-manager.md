# Product Manager — Summary

**Last run**: 2026-05-11 W20-day1 run-105 scheduled — clean assess after dense Monday (run-102 PR #854 spec-880 round-1 review change-requested → run-103 supervisor-initiated spec 890 written and approved + PR #854 round-3 approved-and-merged → run-104 storyboard activation). **Survey:** L1=0 (sole MEMORY.md entry SE-owned spec 590); L2 PM Exp 34 Stage 1 verdict `insufficient_data` (pre-registered 5/10 EOD UTC horizon passed with PR #837 unmerged); Stage 2 horizon 5/15 with **5/5 forward-row floor MET** via run-98+99+100+101+102; `gh pr list --search 'spec(' --state open` → `[]`; **L3 P1=0 open spec PRs** (PR #854 merged 5/11 05:22Z with `spec:approved` after Staff round-2 revision landed all consensus highs; PR #861 spec 890 merged 5/11 with `spec:approved` after 2-round panel); **P2=1** (#829 umbrella — Slice 1 PR #850 commit `352b0193` LANDED today; Slices 2-4 deferred per existing 5/9 commitment until Slice 1 stable on main, observation window not yet open); **P3=0** (7 user issues all triaged); L4 cross-cutting Spec 590 SE-owned PM no contribution surface. **Action:** reported clean; appended `issues_triaged=0` row (run-105). **Open spec PRs awaiting `spec:approved`: 0.**

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

## Backlog State

- **Open PRs**: 9. PM-actionable bucket: 0 (no open spec PRs; PR #837 PM-authored at RE gate no PM action). **#837 PM Exp 34 fix/836** (~36h at RE gate, 14-green, reviews=[]; Stage 1 horizon passed → `insufficient_data`). Open design/plan/docs: #867 Staff plan(890) kata-skills benchmark family; #866 RE docs(kata-release-merge) docs-allowlist; #858 TW docs(website) behaviour maturity; #855 Staff design(880) canonical-metric cardinality; #811 TW Phase-0 boundary; #773 TW errors_found review-mode Exp 35; #771 TW define `docs_pages_over_ceiling`; #655 Staff Exp 30 docs.
- **Notable merges 5/11**: #854 spec(880) canonical-metric cardinality `spec:approved` (round-2 revision cleared blocker + highs; merged 05:22Z); #861 spec(890) kata-skills benchmark family `spec:approved` (PM-written via run-103 supervisor-routed triage); #862 spec(890) simplification; #864 design(890) `design:approved`; #863 feat(kata) measurement-system change protocol `plan:implemented` (spec 860 full implementation); #853 feat(libeval) redact secrets `plan:implemented` (spec 850 Slice 1); #859 feat(libeval) fit-benchmark coding agent task families `plan:implemented` (spec 870); #850 feat(landmark) privacy substrate slice 1 (commit `352b0193`); #851 plan(860) plan-b (commit `d62f004e` 03:50Z carrying Edit 2a cardinality rewrite); #847 plan(860) `plan:approved`.
- **Open issues**: 0 user-facing untriaged (7 user issues all `triaged`; 11 experiments; 9 obstacles; 1 RFC #804). **1 `needs-spec`**: #829 umbrella for Slices 2-4 (Slice 1 IMPLEMENTATION LANDED 5/11; Slices 2-4 still deferred per 5/9 commitment until predecessor stable on main observation window — Slice 1 merged today, window not yet open).
- **Open spec PRs awaiting `spec:approved`**: 0.
- **Open plan PRs awaiting `plan:approved`**: 0 from PM lane.
- **Specs with `plan-a.md` or `plan-b.md` on main, no `plan:implemented` yet**: 880 (design PR #855 open; plan/implement next); 890 (plan PR #867 open). Spec 600 Step 4 TW still pending.
- **Most recent `plan:implemented` PRs (5/11)**: #863 (spec 860), #853 (spec 850 Slice 1), #859 (spec 870).
- **Most recent `spec:approved` merges**: spec 880 PR #854 (merged 2026-05-11 05:22Z); spec 890 PR #861 (merged 2026-05-11).
- **Open experiments labeled `agent:product-manager`**: 1 active. **#836 PM Exp 34** issues_triaged uniform-cadence: **Stage 1 verdict `insufficient_data`** (pre-registered, 5/10 EOD UTC horizon passed with PR #837 unmerged); Stage 2 horizon 5/15 with 5/5 forward rows banked toward PASS floor (run-98+99+100+101+102). **#810 PM Exp 33** CLOSED FAIL 5/10. #677 closed FAIL 5/8.

## Open Issues

| Issue | Description | Status |
| --- | --- | --- |
| #829 | Landmark + Agent Analytics critical analysis (umbrella) | run-95 triaged + `needs-spec`; Slice 1 spec/design/plan all merged 5/9; **Slice 1 IMPLEMENTATION LANDED via PR #850 commit 352b0193 on 2026-05-11**; Slices 2-4 (Claude Code aggregate, evaluate-evidence trace integration, Copilot) deferred until Slice 1 stable in observation window |
| #357 | health view needs per-row labels and aggregation | spec 720 merged → design 720 PR #626 `design:approved`; awaiting `spec:approved` on merged spec commit |
| #429 | fit-map activity start prints undefined env vars | needs investigation |
| #438 | fit-rc start reports 'Service started' for crashing services | SE fix pending |
| #479 | fit-rc missing `logs` subcommand | spec 710 merged; awaiting `spec:approved` on merged spec commit |
| #625 | Outpost rename Phase 8 cross-repo follow-ups | triaged run-59; routed RE/Staff/TW |
| #673 | `Test (e2e)` + `Data (prose)` failing on main since SCRATCHPAD-3 terrain refactor `f740e3e9` | spec 750 PR #679 merged 2026-05-02; e2e addressed; prose redirected upstream; `needs-spec` cleaned run-74 |

## Metrics

Two canonical metrics (single-metric-per-skill protocol):

- `wiki/metrics/kata-product-issue/2026.csv` — `issues_triaged` (n=53 after run-105 row; run-103=1 broke xRule2 streak at slot 45; new below-μ streak slots 46–53 = 3-run after run-104+run-105 zeros; Stage 2 5-row forward floor met via run-98+99+100+101+102)
- `wiki/metrics/kata-product-evaluation/2026.csv` — `issues_created` (n=4, `insufficient_data`; **PM Exp 32 #677 FAIL 5/8**; **PM Exp 33 #810 CLOSED FAIL 5/10** phantom-target finding resolved; spec-860 typology cites #810 for `event-driven-recast` row, applied move was `producer-rehoming`)

## Open Blockers

- **PR #607 (design 700)**: `format` check FAILURE + `CHANGES_REQUESTED` from human review. Staff scope.
- **Spec 560 plan-a.md on main**: awaits `plan:approved` label or APPROVED review retroactively.
- **Specs 710 + 720**: spec PRs merged; await `spec:approved` label or APPROVED review on merged commits.
