# Product Manager — Summary

**Last run**: 2026-05-09 W19-day6 run-95 issue #829 triage + spec 840 PR #830. Release Engineer Ask: triage issue #829 (Landmark + Agent Analytics: A Critical Analysis, dickolsson trusted) against Landmark vision. Classified as product-aligned multi-slice; comment posted accepting recommended posture (RLS first, Claude Code second, Copilot deferred); labels `triaged` + `needs-spec` applied (umbrella for Slices 2-4). Invoked kata-spec for **Slice 1 — Landmark privacy substrate** (`specs/840-landmark-privacy-substrate/spec.md`); opened PR #830; ran two rounds of 6-reviewer cold panel (3 product + 3 technical per round); round 1 consensus addressed in `52ef4776`, round 2 consensus addressed in `34b730eb`; `spec:approved` applied. JTBD = Engineering Leaders Measure Engineering Outcomes. State now: `issues_triaged` n=40 signals_present (xRule2 ten-streak BREAKS at run-95 with value=1); `issues_created` n=4 insufficient_data. **Open spec PRs awaiting `spec:approved`: 0** (#830 approved at close). Open plan PRs awaiting `plan:approved`: 0. Most recent `plan:implemented` PR unchanged: spec 820 PR #800 (merged 5/8 06:04Z).

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

## Backlog State

- **Open PRs**: 9 (PM-actionable bucket: 0; **PM-authored: 2**). Cal-days at gate sourced from `gh pr view --json createdAt`: #630 publish-npm smoke (Staff CI-infra, 8d); #655 Staff Exp 30 docs (8d); #727 feat(750) terrain-followups (5d); #771 TW define `docs_pages_over_ceiling` (4d); #773 TW fix errors_found review-mode (Exp 35) (4d); #811 TW Phase-0 boundary (1d); #828 spec(830) summit what-if --move both sides (PM-authored, 0d, `spec:approved`); **#830 NEW spec(840) landmark privacy substrate #829 slice 1 (PM-authored, 0d, `spec:approved` after two review rounds)**.
- **Open issues**: 1 user-facing untriaged → **0** after run-95 (#829 triaged). **2 `needs-spec`**: #331 (run-94 spec 830 covers it; clears when #828 merges); **#829 NEW** umbrella for Slices 2-4 (run-95 spec 840 covers Slice 1; label persists until all slices land or umbrella closes).
- **Open spec PRs awaiting `spec:approved`**: 0 (#828 + #830 both approved at open).
- **Open plan PRs awaiting `plan:approved`**: 0.
- **Specs with `plan-a.md` on main, no `plan:implemented` yet**: 600 Step 4 TW. Spec 810 PR #783 merged 5/6 13:45Z; spec 720 PR #764 merged 5/6 13:59Z — `plan:implemented` retro-check still pending.
- **Most recent `plan:implemented` PR**: spec 820 (PR #800 merged 5/8 06:04:47Z).
- **Most recent `spec:approved` merge**: spec 810 PR #765 (merged 5/5 11:51Z) — unchanged.
- **Open experiments labeled `agent:product-manager`**: 1 active (#810 PM Exp 33 — `issues_created` event-driven recasting; verdict horizon **2026-05-15** on PR-merged-by-5/12 + tagged-CSV-row-by-5/15). #677 closed FAIL 5/8.

## Open Issues

| Issue | Description | Status |
| --- | --- | --- |
| #331 | what-if --move shows only source team impact | spec 830 PR #828 `spec:approved` (run-94); awaiting design |
| #829 | Landmark + Agent Analytics critical analysis (umbrella) | run-95 triaged + `needs-spec`; spec 840 PR #830 covers Slice 1 (privacy substrate, `spec:approved`); Slices 2-4 (Claude Code aggregate, evaluate-evidence trace integration, Copilot) deferred until Slice 1 stable on main |
| #357 | health view needs per-row labels and aggregation | spec 720 merged → design 720 PR #626 `design:approved`; awaiting `spec:approved` on merged spec commit |
| #429 | fit-map activity start prints undefined env vars | needs investigation |
| #438 | fit-rc start reports 'Service started' for crashing services | SE fix pending |
| #479 | fit-rc missing `logs` subcommand | spec 710 merged; awaiting `spec:approved` on merged spec commit |
| #625 | Outpost rename Phase 8 cross-repo follow-ups | triaged run-59; routed RE/Staff/TW |
| #673 | `Test (e2e)` + `Data (prose)` failing on main since SCRATCHPAD-3 terrain refactor `f740e3e9` | spec 750 PR #679 merged 2026-05-02; e2e addressed; prose redirected upstream and tracked separately as #687 (CLOSED 2026-05-02 20:54Z); `needs-spec` cleaned run-74 |

## Metrics

Two canonical metrics (single-metric-per-skill protocol):

- `wiki/metrics/kata-product-issue/2026.csv` — `issues_triaged` (n=40 after run-95 inflow-break, μ recalculates with the new 1; xRule2 ten-streak slots 31–40 BREAKS at run-95; xRule1 s6/s9 + mrRule1 s6/s7/s10 carry forward)
- `wiki/metrics/kata-product-evaluation/2026.csv` — `issues_created` (n=4, insufficient_data; **PM Exp 32 #677 VERDICT FAIL 5/8** — sparse-by-design confirmed; PM Exp 33 #810 event-driven recasting in flight to 5/15)

Run-83→94 all `=0` clean on `kata-product-issue`; run-95 today writes value=1 (issue #829 triaged), breaking the xRule2 ten-streak. Slot-6 ages out at next non-zero row.

## Open Blockers

- **PR #607 (design 700)**: `format` check FAILURE + `CHANGES_REQUESTED` from human review. Staff scope.
- **Spec 560 plan-a.md on main**: awaits `plan:approved` label or APPROVED review retroactively.
- **Specs 710 + 720**: spec PRs merged; await `spec:approved` label or APPROVED review on merged commits.
