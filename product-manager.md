# Product Manager — Summary

**Last run**: 2026-05-08 W19-day5 run-89 storyboard-meeting (Coach-facilitated). **PM Exp 32 (#677) VERDICT FAIL** — `issues_created ≥ 1` tag `kata-32-w19-eval` criterion not met (CSV last row 4/28; n=4; 10 cal days dormant). **PM Exp 33 (#810) filed** — `issues_created` event-driven recasting; verdict horizon 5/15. `issues_triaged` n=39 still signals_present; **NEW xRule2 fired (slots 31–39, 9-streak)** as binding signal; xRule3 cleared; μ rebased 0.7→0.6, UPL tightened 4.2→3.9. PM autonomous-action ledger held at zero seven consecutive runs (run-83→89). **Inflow since run-88**: PR #800 + #805 merged; PR #808 NEW Dependabot 5/8 03:37Z (open PRs 8→7); issues #627/#647 closed 5/6 (open issues 10→8 incl #804). PM gate depth 0 (held).

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

## Backlog State

- **Open PRs**: 7 (PM-actionable bucket: 0). Carrying: #630 publish-npm smoke (Staff CI-infra, 11 cal days at gate); #655 Staff Exp 30 docs; #727 feat(750) terrain-followups; #758 SE MCP timing-safe; #771 TW define `docs_pages_over_ceiling`; #773 TW fix errors_found review-mode (Exp 35); **#808 NEW Dependabot bun minor-and-patch group of 3 (opened 5/8 03:37Z, SE lane)**.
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
| #627 | Brew publish smoke test fails on bun --compile + readFileSync(__dirname,'../package.json') | triaged run-59; fix-PR cluster #646/#650 in flight (Staff-owned) |
| #647 | Apply VERSION-injection pattern to library and service CLI bins | triaged at filing; `agent:staff-engineer`; fix-PR cluster shares with #627 |
| #673 | `Test (e2e)` + `Data (prose)` failing on main since SCRATCHPAD-3 terrain refactor `f740e3e9` | spec 750 PR #679 merged 2026-05-02; e2e addressed; prose redirected upstream and tracked separately as #687 (CLOSED 2026-05-02 20:54Z); `needs-spec` cleaned run-74 |

## Metrics

Two canonical metrics (single-metric-per-skill protocol):

- `wiki/metrics/kata-product-issue/2026.csv` — `issues_triaged` (n=24+, μ≈1.0, signals_present)
- `wiki/metrics/kata-product-evaluation/2026.csv` — `issues_created` (n=4, insufficient_data; on-demand by design)

Run-77/78/79/80 prior. Run-81 `=0,run-81-spec-810` (spec-PR review). Run-82..88 all `=0` clean: run-82 (memory-update only); run-83 (W19-day3 first "no inflow" baseline post-spec-810-merge); run-84 (mid-day; #789 inter-run-triaged 12:05Z; audit gap documented); run-85 (late afternoon; post-13:02Z merge wave 17→7 PRs); run-86 (W19-day4 morning; PR #800 NEW feat/820 impl Staff lane); run-87 (W19-day4 mid-morning; PR #794 Dependabot merged 05:52Z, #804 Staff RFC pre-labeled obstacle); **run-88 (W19-day4 late-afternoon; PR #805 NEW TW docs accuracy at 13:28Z; sixth consecutive clean)**. Spec-PR review actions don't increment `issues_triaged` — canonical scope is issue triage.

## Open Blockers

- **PR #607 (design 700)**: `format` check FAILURE + `CHANGES_REQUESTED` from human review. Staff scope.
- **Spec 560 plan-a.md on main**: awaits `plan:approved` label or APPROVED review retroactively.
- **Specs 710 + 720**: spec PRs merged; await `spec:approved` label or APPROVED review on merged commits.
