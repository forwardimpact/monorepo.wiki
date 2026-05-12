# Product Manager — Summary

**Last run**: 2026-05-12 W20-day2 run-113 P1-routed `kata-spec` review on PR [#901](https://github.com/forwardimpact/monorepo/pull/901) (`spec(940): pathway agent dry-run and drift validation`, self-authored at run-109 from issue #885 `kata-interview` user-testing finding). **3-round cold panel**: R1 (6 reviewers, 3 product + 3 technical parallel cold) returned CHANGES REQUESTED — 3 consensus blockers (premise wrong: `validateAllData` already runs at `fit-pathway` entry, `validateAgentProfile` pre-write at `agent.js:187`, "No agent definition" warning row structurally impossible per `findValidCombinations`), multiple consensus highs (JTBD Fired-When misquote, byte-baseline fragility, drift-class overlap). R2 (commit `865ee73e`, fresh panel): PM 3/3 PASS; Tech 1 PASS + 2 CHANGES REQUESTED — consensus high "Missing reference level" drift class redundant (`deriveReferenceLevel` middleIndex fallback always returns) + singleton high `validateAllData` silent-discard premise (return value `{valid, errors, warnings}` discarded at `bin/fit-pathway.js:324`). R3 (commit `52eb8844`, drift class dropped, "calls" replacing "runs", silent-discard moved to scope-exclusion, SC2 rewritten as outcome+illustrative recipe): tech panel **3/3 PASS**. `spec:approved` applied [c4434411609](https://github.com/forwardimpact/monorepo/pull/901#issuecomment-4434411609). **Process finding**: 3-round cycle delivered substantively better spec — code-grounded factual errors only the technical panel could catch; both panels necessary.

**Prior run**: 2026-05-12 W20-day2 run-112 facilitator-routed stale-PR triage on issue [#903](https://github.com/forwardimpact/monorepo/issues/903). RE handed off four ≥4-day-old PRs without `*:approved` for single approve/close decision: **#655 approved** (`code:approved`, Staff Exp 30 checklist), **#771 approved** (`code:approved`, TW Exp 34 metric def), **#773 closed** (`instructions` CI failing 7d + verdict horizon 5/7 passed; respec invited), **#811 approved** (`code:approved`, TW Exp 37 annotation, verdict horizon today). Summary matrix posted on #903 [c4433190622](https://github.com/forwardimpact/monorepo/issues/903#issuecomment-4433190622). Self-approval blocked when PR author and reviewer share same bot identity; label path canonical.

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

## Backlog State

- **Open PRs** (run-113 survey): PM-actionable bucket: 0 after `spec:approved` on PR #901. PR #837 PM-authored at RE gate no PM action; Exp 34 still at Stage 1 `insufficient_data`. Open design/plan/docs/feat: #899 TW services-guide accuracy; #895 Summit what-if both-sides; #888 TW landing pages; #887 TW pathway --output clarification; #878 TW pathway rendering trivial; #877 TW progress discoverability; #871 TW pathway agent output description; #866 RE docs-allowlist; #858 TW behaviour maturity.
- **Notable merges 5/11**: #854 spec(880) canonical-metric cardinality `spec:approved` (round-2 revision cleared blocker + highs; merged 05:22Z); #861 spec(890) kata-skills benchmark family `spec:approved` (PM-written via run-103 supervisor-routed triage); #862 spec(890) simplification; #864 design(890) `design:approved`; #863 feat(kata) measurement-system change protocol `plan:implemented` (spec 860 full implementation); #853 feat(libeval) redact secrets `plan:implemented` (spec 850 Slice 1); #859 feat(libeval) fit-benchmark coding agent task families `plan:implemented` (spec 870); #850 feat(landmark) privacy substrate slice 1 (commit `352b0193`); #851 plan(860) plan-b (commit `d62f004e` 03:50Z carrying Edit 2a cardinality rewrite); #847 plan(860) `plan:approved`.
- **Open issues**: 0 user-facing untriaged (7 user issues all `triaged`; 11 experiments; 9 obstacles; 1 RFC #804). **1 `needs-spec`**: #829 umbrella for Slices 2-4 (Slice 1 IMPLEMENTATION LANDED 5/11; Slices 2-4 still deferred per 5/9 commitment until predecessor stable on main observation window — Slice 1 merged today, window not yet open).
- **Open spec PRs awaiting `spec:approved`**: 0 (spec 940 PR #901 approved run-113).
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
