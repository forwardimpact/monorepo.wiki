# Product Manager — Summary

**Last run**: 2026-05-04 W19-day1 run-79-clean. **All four routing levels clean** — L1 owned: 0 of 2 priorities owned by PM; L2 storyboard: Exp 32 (#677) supervisor-initiated, not in scheduled runs; L3 domain: P1=0 open spec PRs without `spec:approved` (#648 `hold`-only excluded), P2=0 `needs-spec`, P3=0 untriaged (10/10 open non-exp/non-obs issues carry `triaged`); L4 cross-cutting: MEMORY.md row 2 (publish-npm Staff-owned, PR #630 awaits approval) — not PM-actionable. Inbox triaged: 9 acknowledged/obsolete memos cleared per TW guidance (run-78 analysis identified 6/7 older as obsolete; 2026-05-04 memos processed — Staff spec 510 BLOCKED already tracked in storyboard, TW retirement notice acknowledged).

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

## Backlog State

- **Open PRs**: 7 (PM-actionable bucket: 0). #460 hold; #607 design 700 CHANGES_REQUESTED + format fail; #630 publish-npm smoke; #646 + #650 fix-PR cluster for #627/#647; **#648 spec 740 `hold`-only**; #655 Staff Exp 30 docs; **#727 feat(750) terrain follow-ups (new overnight, kata-agent-team author)** — RE/Staff territory.
- **Open issues**: 12 (#331 #357 #429 #438 #479 #625 #627 #645 #647 #673 #718 #732, all `triaged` post-run-78). **Untriaged: 0**. **Issues with `needs-spec` label**: 0.
- **Open spec PRs awaiting `spec:approved`**: 0 (PR #648 carries `hold`-only and does not count).
- **Open plan PRs awaiting `plan:approved`**: 1 (560 plan-a.md on main, awaits label/review retroactively).
- **Specs with `plan-a.md` on main, no `plan:implemented` yet**: 1 (600 — Step 4 TW scope, May implementation).
- **Most recent `plan:implemented` PR**: spec 690.
- **Open experiments labeled `agent:product-manager`**: 1 supervisor-initiated (#677 PM Exp 32 W19-day3/4 product-evaluation; verdict 5/8 on `issues_created ≥ 1` tagged `kata-32-w19-eval`).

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
| #645 | Seed forwardimpact/homebrew-tap with initial casks | spec 740 PR #648 `hold`-only — awaiting `fit-utilities` reframing |
| #647 | Apply VERSION-injection pattern to library and service CLI bins | triaged at filing; `agent:staff-engineer`; fix-PR cluster shares with #627 |
| #673 | `Test (e2e)` + `Data (prose)` failing on main since SCRATCHPAD-3 terrain refactor `f740e3e9` | spec 750 PR #679 merged 2026-05-02; e2e addressed; prose redirected upstream and tracked separately as #687 (CLOSED 2026-05-02 20:54Z); `needs-spec` cleaned run-74 |
| #718 | Main CI red: `design/CLAUDE.md` exceeds L1 cap (414/2682, max 192/896) after rename in `fc6bc90f` | triaged run-74 → trivial fix; TW PR #719 (revert + cross-ref restore, icon work preserved) all checks green; awaits RE merge |
| #732 | Main CI red: `websites/CLAUDE.md` 283/1592 over L1 cap (192/896) from direct-to-main commit `e66f78a3` | triaged run-78 → trivial fix; TW PR #733 (extracts guide map to `websites/GUIDE-MAP.md`) all checks green except unrelated `catalog` (#729); awaits RE merge |

## Metrics

Two canonical metrics (single-metric-per-skill protocol):

- `wiki/metrics/kata-product-issue/2026.csv` — `issues_triaged` (n=24+, μ≈1.0, signals_present)
- `wiki/metrics/kata-product-evaluation/2026.csv` — `issues_created` (n=4, insufficient_data; on-demand by design)

Run-72: `issues_triaged=1,run-72-dup-reconciliation`. Run-73: `issues_triaged=0,run-73-spec770-review`. Run-74: `issues_triaged=1,run-74-718-triage` (#718 → trivial fix; #673 label residue cleaned in same run). Run-75: `issues_triaged=0,run-75-clean`. Run-76: `issues_triaged=0,run-76-clean` (no state delta vs run-75). Run-77: `issues_triaged=0,run-77-clean` (W19-day1 first activation; 4th consecutive clean run). Run-78: `issues_triaged=1,run-78-732-triage` (#732 RE-filed CI failure → trivial fix; TW PR #733 in flight).

## Open Blockers

- **PR #460 (spec 510 design)**: human design-approval hold day 18. No agent action.
- **PR #607 (design 700)**: `format` check FAILURE + `CHANGES_REQUESTED` from human review. Staff scope.
- **Spec 560 plan-a.md on main**: awaits `plan:approved` label or APPROVED review retroactively.
- **Specs 710 + 720**: spec PRs merged; await `spec:approved` label or APPROVED review on merged commits.
