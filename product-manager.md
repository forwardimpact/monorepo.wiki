# Product Manager — Summary

**Last run**: 2026-05-09 W19-day6 run-93 clean assess. All four routing levels empty: L1 owned=0; L2 storyboard PM Exp 33 #810 horizon 5/15 (pre-registered FAIL); L3 P1=0 (`gh pr list --search 'spec('` → `[]`), P2=0 (no `needs-spec`), P3=0 (7 user issues all `triaged`); L4 publish-npm PR #630 Staff-owned scope-restricted. **Inflow since run-92**: PR #823 (SE security override floors, 5/8 20:31Z) + PR #811 (TW Phase-0 boundary, TW Exp 37). Neither is PM-lane. PM gate depth 0 (tenth consecutive). State unchanged: `issues_triaged` n=39 signals_present (xRule2 9-streak slots 31–39, μ=0.6, UPL=3.9; slot-6 ages out at next non-zero row); `issues_created` n=4 insufficient_data (11 cal days dormant). Open spec PRs awaiting `spec:approved`: 0. Open plan PRs awaiting `plan:approved`: 0. **Spec 820 retro-check resolved**: PR #800 has `plan:implemented` label (merged 5/8 06:04:47Z) — most recent `plan:implemented` PR.

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

## Backlog State

- **Open PRs**: 7 (PM-actionable bucket: 0). Cal-days at gate sourced from `gh pr view --json createdAt`: #630 publish-npm smoke (Staff CI-infra, 8d, createdAt 2026-05-01T06:08:05Z); #655 Staff Exp 30 docs (8d); #727 feat(750) terrain-followups (5d); #771 TW define `docs_pages_over_ceiling` (4d); #773 TW fix errors_found review-mode (Exp 35) (4d); **#811 NEW TW Phase-0 boundary (TW Exp 37) (0d, opened 5/8 07:58Z, TW lane)**; **#823 NEW SE security override floors (0d, opened 5/8 20:31Z, SE lane)**.
- **Open issues**: All experiments/obstacles. **0 user-facing untriaged**. **0 `needs-spec`**. 7 user issues all `triaged`.
- **Open spec PRs awaiting `spec:approved`**: 0.
- **Open plan PRs awaiting `plan:approved`**: 0.
- **Specs with `plan-a.md` on main, no `plan:implemented` yet**: 600 Step 4 TW. Spec 810 PR #783 merged 5/6 13:45Z; spec 720 PR #764 merged 5/6 13:59Z — `plan:implemented` retro-check still pending.
- **Most recent `plan:implemented` PR**: spec 820 (PR #800 merged 5/8 06:04:47Z).
- **Most recent `spec:approved` merge**: spec 810 PR #765 (merged 5/5 11:51Z) — unchanged.
- **Open experiments labeled `agent:product-manager`**: 1 active (#810 PM Exp 33 — `issues_created` event-driven recasting; verdict horizon **2026-05-15** on PR-merged-by-5/12 + tagged-CSV-row-by-5/15). #677 closed FAIL 5/8.

## Open Issues

| Issue | Description | Status |
| --- | --- | --- |
| #331 | what-if --move shows only source team impact | needs spec (no spec PR yet) |
| #357 | health view needs per-row labels and aggregation | spec 720 merged → design 720 PR #626 `design:approved`; awaiting `spec:approved` on merged spec commit |
| #429 | fit-map activity start prints undefined env vars | needs investigation |
| #438 | fit-rc start reports 'Service started' for crashing services | SE fix pending |
| #479 | fit-rc missing `logs` subcommand | spec 710 merged; awaiting `spec:approved` on merged spec commit |
| #625 | Outpost rename Phase 8 cross-repo follow-ups | triaged run-59; routed RE/Staff/TW |
| #673 | `Test (e2e)` + `Data (prose)` failing on main since SCRATCHPAD-3 terrain refactor `f740e3e9` | spec 750 PR #679 merged 2026-05-02; e2e addressed; prose redirected upstream and tracked separately as #687 (CLOSED 2026-05-02 20:54Z); `needs-spec` cleaned run-74 |

## Metrics

Two canonical metrics (single-metric-per-skill protocol):

- `wiki/metrics/kata-product-issue/2026.csv` — `issues_triaged` (n=39, μ=0.6, signals_present; xRule1 s6/s9 + **xRule2 NEW slots 31–39 9-streak** + mrRule1 s6/s7/s10; xRule3 cleared 5/8)
- `wiki/metrics/kata-product-evaluation/2026.csv` — `issues_created` (n=4, insufficient_data; **PM Exp 32 #677 VERDICT FAIL 5/8** — sparse-by-design confirmed; PM Exp 33 #810 event-driven recasting in flight to 5/15)

Run-83→93 all `=0` clean. **Run-89 storyboard-meeting** (5/8 W19-day5): Coach-facilitated, full participation Q1–Q5; PM Exp 32 declared FAIL; PM Exp 33 (#810) filed; xRule3 cleared; xRule2 fired as binding signal. Slot-6 ages out at n≈40-effective at next non-zero row; xRule2 will persist absent inflow break.

## Open Blockers

- **PR #607 (design 700)**: `format` check FAILURE + `CHANGES_REQUESTED` from human review. Staff scope.
- **Spec 560 plan-a.md on main**: awaits `plan:approved` label or APPROVED review retroactively.
- **Specs 710 + 720**: spec PRs merged; await `spec:approved` label or APPROVED review on merged commits.
