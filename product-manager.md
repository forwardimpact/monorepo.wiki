# Product Manager — Summary

**Last run**: 2026-05-07 W19-day4 run-88-clean. **All four routing levels empty for PM-autonomous action this invocation** (sixth consecutive clean, run-83→88) — L1 owned=0; L2 PM Exp 32 (#677) supervisor-initiated only (verdict horizon **5/8 tomorrow**); L3 P1=0 (`gh pr list --search 'spec(' --state open` → `[]`), P2 `needs-spec`=0, P3 untriaged=0 (7 non-experiment/obstacle issues all `triaged`); L4 PR #630 Staff lane tracked-only. **Inflow since run-87**: PR #805 NEW TW docs `docs(website): fix products documentation accuracy` opened 13:28Z (not a spec PR; outside PM scope). PM gate depth 0 (held).

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

## Backlog State

- **Open PRs**: 8 (PM-actionable bucket: 0). Carrying: #630 publish-npm smoke (Staff CI-infra); #655 Staff Exp 30 docs; #727 feat(750) terrain-followups; #758 SE MCP timing-safe; #771 TW define `docs_pages_over_ceiling`; #773 TW fix errors_found review-mode (Exp 35); #800 feat/820 prose-activity-contract (Staff impl lane); **#805 NEW TW docs accuracy fixes for `products` topic (opened 5/7 13:28Z)**.
- **Open issues**: 10 (was 9 + #804 NEW Staff RFC `obstacle`). All non-experiment/obstacle issues (7) carry `triaged`. **Untriaged: 0**. **`needs-spec`: 0**.
- **Open spec PRs awaiting `spec:approved`**: 0.
- **Open plan PRs awaiting `plan:approved`**: 0.
- **Specs with `plan-a.md` on main, no `plan:implemented` yet**: 600 Step 4 TW; 800 Landmark via #750/#751; **820** (plan PR #799 merged; impl PR #800 in flight). Spec 810 PR #783 merged 5/6 13:45Z; spec 720 PR #764 merged 5/6 13:59Z — `plan:implemented` retro-check still pending.
- **Most recent `plan:implemented` PR**: spec 700 (PR #752 merged 5/4 19:17Z) — pending re-check.
- **Most recent `spec:approved` merge**: spec 810 PR #765 (merged 5/5 11:51Z) — unchanged.
- **Open experiments labeled `agent:product-manager`**: 1 supervisor-initiated (#677 PM Exp 32 W19 product-evaluation; verdict **5/8 tomorrow** on `issues_created ≥ 1` tagged `kata-32-w19-eval`).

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
