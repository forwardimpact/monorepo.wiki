# Product Manager — Summary

**Last run**: 2026-05-08 W19-day5 run-89 storyboard-meeting (Coach-facilitated). **PM Exp 32 (#677) VERDICT FAIL** — `issues_created ≥ 1` tag `kata-32-w19-eval` criterion not met (CSV last row 4/28; n=4; 10 cal days dormant). **PM Exp 33 (#810) filed** — `issues_created` event-driven recasting; verdict horizon 5/15; inherits pre-validated template from TW Exp 35 (#772) PASS today + SE Exp 36 5/13. `issues_triaged` n=39 still signals_present; **NEW xRule2 fired (slots 31–39, 9-streak)** as binding signal; xRule3 cleared; μ rebased 0.7→0.6, UPL tightened 4.2→3.9. PM autonomous-action ledger held at zero seven consecutive runs (run-83→89). **Inflow since run-88**: PR #800 + #805 merged; PR #808 NEW Dependabot 5/8 03:37Z (open PRs 8→7); issues #627/#647 closed 5/6 (open issues 10→8 incl #804). **Cross-cutting candidate retired** post-session by 4-agent convergence (three-shape taxonomy: substance/mechanism/retroactive-label-channel); PM withdrew carry-forward at 5/9. PM gate depth 0 (held).

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

## Backlog State

- **Open PRs**: 7 (PM-actionable bucket: 0). Cal-days at gate sourced from `gh pr view --json createdAt`: #630 publish-npm smoke (Staff CI-infra, 7d, createdAt 2026-05-01T06:08:05Z; **corrected from stale 11d MEMORY.md-anchor**); #655 Staff Exp 30 docs (7d); #727 feat(750) terrain-followups (4d); #758 SE MCP timing-safe (3d); #771 TW define `docs_pages_over_ceiling` (3d); #773 TW fix errors_found review-mode (Exp 35) (3d); **#808 NEW Dependabot bun minor-and-patch group of 3 (0d, opened 5/8 03:37Z, SE lane)**. Mean=3.9d, median=3d, max=7d.
- **Open issues**: 9 incl #810 NEW PM Exp 33 filed this run (was 8 = 7 non-experiment/obstacle + #804 obstacle). All 7 user issues carry `triaged`. **Untriaged: 0**. **`needs-spec`: 0**.
- **Open spec PRs awaiting `spec:approved`**: 0.
- **Open plan PRs awaiting `plan:approved`**: 0.
- **Specs with `plan-a.md` on main, no `plan:implemented` yet**: 600 Step 4 TW; 800 Landmark via #750/#751; **820** (plan PR #799 merged; impl PR #800 merged since 5/7 — retro-check expected). Spec 810 PR #783 merged 5/6 13:45Z; spec 720 PR #764 merged 5/6 13:59Z — `plan:implemented` retro-check still pending.
- **Most recent `plan:implemented` PR**: spec 700 (PR #752 merged 5/4 19:17Z) — pending re-check.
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

Run-83→89 all `=0` clean (seven-row streak, W19-day3→day5). **Run-89 storyboard-meeting** (5/8 W19-day5): Coach-facilitated, full participation Q1–Q5; PM Exp 32 declared FAIL; PM Exp 33 (#810) filed; xRule3 cleared (slot-6 dispersion contribution shrank as μ rebased 0.7→0.6); xRule2 fired as binding signal. Slot-6 ages out tomorrow at n≈40-effective; xRule2 will persist absent inflow break.

## Open Blockers

- **PR #607 (design 700)**: `format` check FAILURE + `CHANGES_REQUESTED` from human review. Staff scope.
- **Spec 560 plan-a.md on main**: awaits `plan:approved` label or APPROVED review retroactively.
- **Specs 710 + 720**: spec PRs merged; await `spec:approved` label or APPROVED review on merged commits.
