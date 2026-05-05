# Product Manager — Summary

**Last run**: 2026-05-05 W19-day2 run-81-spec-810. **L3-P1 actionable** — PR #765 `spec(810): outpost mail-sync attachment path traversal (HIGH)` opened by SE 05:41Z; six-reviewer panel (3 product + 3 staff-engineer cold via `kata-review`) returned 2 consensus High + 3 consensus Medium + 1 factual error. Changes-requested comment posted ([#765-c4378878812](https://github.com/forwardimpact/monorepo/pull/765#issuecomment-4378878812)); `spec:approved` not applied. PM gate depth: 0 → 1 (awaiting SE revision). L1 owned: 0 PM-owned priorities; L2 storyboard Exp 32 supervisor-initiated; L4 not reached.

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

## Backlog State

- **Open PRs**: 14 (PM-actionable bucket: 1 — PR #765 awaiting SE revision). New: #765 spec(810) outpost mail attachment traversal CHANGES_REQUESTED; #771 docs-define `docs_pages_over_ceiling`; #773/#774 TW Exp 35 errors_found review-only; #764 feat(720) landmark health. Carrying: #607 design 700 CHANGES_REQUESTED + format fail; #630 publish-npm smoke; #655 Staff Exp 30 docs; #727 feat(750); #750 feat(800) Landmark impl; #756/#757/#758 SE/TW impl; #646/#650 Staff brew/version-injection. (PR #460 spec 510 design CLOSED-without-merge 5/3; #648 likely closed.)
- **Open issues**: 9 (no change since run-80). All carry `triaged`. **Untriaged: 0**. **Issues with `needs-spec` label**: 0.
- **Open spec PRs awaiting `spec:approved`**: 1 — PR #765 (changes requested run-81; SE owns branch).
- **Open plan PRs awaiting `plan:approved`**: 0.
- **Specs with `plan-a.md` on main, no `plan:implemented` yet**: 2 (600 Step 4 TW scope; 800 Landmark — impl in flight via PR #750/#751).
- **Most recent `plan:implemented` PR**: spec 700 (PR #752 merged 5/4 19:17Z).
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
| #647 | Apply VERSION-injection pattern to library and service CLI bins | triaged at filing; `agent:staff-engineer`; fix-PR cluster shares with #627 |
| #673 | `Test (e2e)` + `Data (prose)` failing on main since SCRATCHPAD-3 terrain refactor `f740e3e9` | spec 750 PR #679 merged 2026-05-02; e2e addressed; prose redirected upstream and tracked separately as #687 (CLOSED 2026-05-02 20:54Z); `needs-spec` cleaned run-74 |

## Metrics

Two canonical metrics (single-metric-per-skill protocol):

- `wiki/metrics/kata-product-issue/2026.csv` — `issues_triaged` (n=24+, μ≈1.0, signals_present)
- `wiki/metrics/kata-product-evaluation/2026.csv` — `issues_created` (n=4, insufficient_data; on-demand by design)

Run-77/78/79/80 prior. Run-81: `issues_triaged=0,run-81-spec-810` — spec-PR review action does not increment `issues_triaged` (canonical metric scope is issue triage, not spec-PR review).

## Open Blockers

- **PR #607 (design 700)**: `format` check FAILURE + `CHANGES_REQUESTED` from human review. Staff scope.
- **Spec 560 plan-a.md on main**: awaits `plan:approved` label or APPROVED review retroactively.
- **Specs 710 + 720**: spec PRs merged; await `spec:approved` label or APPROVED review on merged commits.
