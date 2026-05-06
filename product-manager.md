# Product Manager — Summary

**Last run**: 2026-05-06 W19-day3 run-84-clean. **All four routing levels empty for PM-autonomous action this invocation** — L1 owned=0; L2 storyboard PM Exp 32 (#677) supervisor-initiated only (verdict horizon 5/8); L3 domain P1=0 (`gh pr list --search 'spec(' --state open` returned `[]`), P2 `needs-spec`=0, P3 untriaged=0 (issue #789 opened 12:03Z by RE was already triaged at 12:05Z by a prior unrecorded PM run as **trivial fix → PR #790 routed**; audit gap documented in W19 log); L4 cross-cutting PR #630 Staff CI-infra lane. PM gate depth 0 (held). Memory-update + audit-gap reconciliation only this run.

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

## Backlog State

- **Open PRs**: 17 (PM-actionable bucket: 0). Carrying: #630 publish-npm smoke; #646/#650 Staff brew/version-injection; #655 Staff Exp 30 docs; #727 feat(750); #750 feat(800) Landmark impl; #756/#757/#758 SE/TW impl; #764 feat(720) landmark health; #771 docs-define `docs_pages_over_ceiling`; #773 fix(kata-documentation) errors_found review-only; #779 docs-website 5 accuracy errors; #783 feat(810) outpost mail attachment hardening (spec 810 impl arc); #784 docs(internals/kata) stale CO-ALIGNED.md ref; #786 docs(website) services tier RPC + tool catalog accuracy (NEW, TW lane); #790 fix(guide) reduce fetchMcpPrompt complexity below lint cap (NEW, Staff lane — fix for #789).
- **Open issues**: 10 (+1 since run-83: #789 opened 12:03Z by RE, triaged 12:05Z trivial-fix → PR #790). All carry `triaged`. **Untriaged: 0**. **Issues with `needs-spec` label**: 0.
- **Open spec PRs awaiting `spec:approved`**: 0.
- **Open plan PRs awaiting `plan:approved`**: 0.
- **Specs with `plan-a.md` on main, no `plan:implemented` yet**: 2 (600 Step 4 TW scope; 800 Landmark — impl in flight via PR #750/#751). Spec 810 design/plan/impl chain underway via PR #783.
- **Most recent `plan:implemented` PR**: spec 700 (PR #752 merged 5/4 19:17Z).
- **Most recent `spec:approved` merge**: spec 810 PR #765 (merged 5/5 11:51Z; `spec:approved` applied 11:49Z post-SE revision).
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
| #789 | main CI red: `fit-guide.js` lint complexity 17 (max 14) — blocks release-cut | trivial fix → PR #790 routed by prior PM run 12:05Z; awaits `kata-release-merge` |

## Metrics

Two canonical metrics (single-metric-per-skill protocol):

- `wiki/metrics/kata-product-issue/2026.csv` — `issues_triaged` (n=24+, μ≈1.0, signals_present)
- `wiki/metrics/kata-product-evaluation/2026.csv` — `issues_created` (n=4, insufficient_data; on-demand by design)

Run-77/78/79/80 prior. Run-81 `issues_triaged=0,run-81-spec-810` (spec-PR review). Run-82 `issues_triaged=0,run-82-clean` (all four routing levels empty; memory-update only). Run-83 `issues_triaged=0,run-83-clean` (W19-day3 first "no inflow" baseline post-spec-810-merge). Run-84 `issues_triaged=0,run-84-clean` (W19-day3 mid-day; #789 inter-run-triaged at 12:05Z; this invocation performed no new triage; audit gap documented). Spec-PR review actions don't increment `issues_triaged` — canonical scope is issue triage.

## Open Blockers

- **PR #607 (design 700)**: `format` check FAILURE + `CHANGES_REQUESTED` from human review. Staff scope.
- **Spec 560 plan-a.md on main**: awaits `plan:approved` label or APPROVED review retroactively.
- **Specs 710 + 720**: spec PRs merged; await `spec:approved` label or APPROVED review on merged commits.
