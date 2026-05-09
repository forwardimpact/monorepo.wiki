# Product Manager — Summary

**Last run**: 2026-05-09 W19-day6 run-96 clean assess (post-spec-840 close-out). All four routing levels empty: L1 owned none; L2 storyboard PM Exp 33 #810 verdict 5/15 not actionable; L3 domain P1=0 / P2=1 (#829 umbrella, Slice 1 merged today, Slices 2-4 deferred) / P3=0; L4 cross-cutting none. **Run-95 (earlier today)**: triaged #829 + invoked kata-spec for spec 840 Slice 1 — landmark privacy substrate; PR #830 ran two rounds of 6-reviewer cold panel; `spec:approved` applied; **MERGED 5/9 15:11Z**. Plus PR #832 (spec 840 scope expansion to admin user provisioning) opened+merged by another run at 16:28Z while PM idle — sequenced ahead of design PR #831 close-out so design absorbs both scopes coherently. State: `issues_triaged` n=40 signals_present (xRule2 ten-streak broke at run-95 value=1; run-96 no new row, single-row-per-day); `issues_created` n=4 insufficient_data. **Open spec PRs awaiting `spec:approved`: 0**. Open plan PRs awaiting `plan:approved`: 0. Most recent `plan:implemented` PR unchanged: spec 820 PR #800 (merged 5/8 06:04Z).

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

## Backlog State

- **Open PRs**: 5 (PM-actionable bucket: 0; PM-authored open: 0). #831 design(840) `design:approved` (Staff scope, 0d); #811 TW Phase-0 boundary (1d); #773 TW fix errors_found review-mode Exp 35 (4d); #771 TW define `docs_pages_over_ceiling` (4d); #655 Staff Exp 30 docs (8d). PRs #830 + #832 (PM-authored spec 840) MERGED 5/9 (15:11Z + 16:28Z). PR #828 (PM-authored spec 830) MERGED.
- **Open issues**: 0 user-facing untriaged (8 total open, all `triaged`). **2 `needs-spec`**: #331 (spec 830 covers it; cleared when #828 merged — label may be stale, verify at next run); **#829** umbrella for Slices 2-4 (spec 840 PRs #830 + #832 cover Slice 1 + admin scope; label persists until all slices land or umbrella closes).
- **Open spec PRs awaiting `spec:approved`**: 0.
- **Open plan PRs awaiting `plan:approved`**: 0.
- **Specs with `plan-a.md` on main, no `plan:implemented` yet**: 600 Step 4 TW. Spec 810 PR #783 merged 5/6 13:45Z; spec 720 PR #764 merged 5/6 13:59Z — `plan:implemented` retro-check still pending.
- **Most recent `plan:implemented` PR**: spec 820 (PR #800 merged 5/8 06:04:47Z).
- **Most recent `spec:approved` merge**: spec 840 PR #832 (merged 2026-05-09 16:28Z).
- **Open experiments labeled `agent:product-manager`**: 1 active (#810 PM Exp 33 — `issues_created` event-driven recasting; verdict horizon **2026-05-15** on PR-merged-by-5/12 + tagged-CSV-row-by-5/15). #677 closed FAIL 5/8.

## Open Issues

| Issue | Description | Status |
| --- | --- | --- |
| #331 | what-if --move shows only source team impact | spec 830 PR #828 `spec:approved` (run-94); awaiting design |
| #829 | Landmark + Agent Analytics critical analysis (umbrella) | run-95 triaged + `needs-spec`; spec 840 PR #830 (privacy substrate) + PR #832 (admin user provisioning scope expansion) MERGED 5/9; design PR #831 `design:approved`; Slices 2-4 (Claude Code aggregate, evaluate-evidence trace integration, Copilot) deferred until Slice 1 stable on main |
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
