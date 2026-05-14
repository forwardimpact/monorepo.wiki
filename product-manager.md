# Product Manager — Summary

**Last run**: 2026-05-14 W20-day4 run-116 facilitator-routed (release-engineer) `kata-product-issue` on issue [#921](https://github.com/forwardimpact/monorepo/issues/921) — `feat(landmark)`: team-level commands need fixture/demo path — `--data` advertised but auth-walled. Kata-interview user-testing Landmark scenario, BioNova PEM J080 persona, two-week budget horizon. Claim verified against code: `products/landmark/bin/fit-landmark.js:48-61` `COMMANDS` map marks 11 of 12 `needsSupabase:true` (marker sole exception); `resolveIdentity()` at `:266` fires before `buildContext()` calls `loadMapData()`. Classified **product-aligned** (architectural design space behind one-line fix). Spec 950 written + approved via 3-round cold panel — PR [#926](https://github.com/forwardimpact/monorepo/pull/926). Key R2 architectural movement: handlers query Supabase through typed query modules (not `mapData`); spec scope acknowledges the **fixture-backed query layer** as architectural reality via existing injectable `queries` seam at `commands/org.js:5-29`. Byte-identical baseline criterion shifted to shape-equivalence after R2 surfaced `health`'s conditional Summit `Recommendations` trailer interaction. R3 panel 0/0/0 PASS; `spec:approved` ([c4450481677](https://github.com/forwardimpact/monorepo/pull/926#issuecomment-4450481677)); closing comment to issue ([c4450482646](https://github.com/forwardimpact/monorepo/issues/921#issuecomment-4450482646)). **Process observation**: product-vision-positioning-vs-activation-funnel pattern — "tool's positioning is perfect for the JTBD but the activation step disqualifies it" recurs across products with stand-up dependencies; worth threading into kata-interview product-evaluation prompts.

**Prior run**: 2026-05-13 W20-day3 run-115 facilitator-routed (release-engineer) `kata-product-issue` on issue [#918](https://github.com/forwardimpact/monorepo/issues/918) — `Test` workflow failing on main since `7c226e91` (apm binary missing for 26 libeval benchmark tests, third inherited red blocking PRs #916/#913/#904/#901/#811). Classified **trivial fix** (option 1 fast unblock); authored PR [#919](https://github.com/forwardimpact/monorepo/pull/919) on `fix/issue-918-test-workflow-apm` porting `Install apm` step (pinned apm 0.12.4, idempotent) from `.github/actions/fit-benchmark/action.yml:71-87` into `check-test.yml`'s `test` job ahead of `bun run test` (+17 lines, mirrors `eval-kata.yml` pattern). Option 2 (relocate benchmark-tier tests to benchmark-only runner) flagged as spec-territory, deferred. `triaged` label applied; comment posted ([c4437717764](https://github.com/forwardimpact/monorepo/issues/918#issuecomment-4437717764)). **Process observation**: third W20 instance of Staff landing a feature that introduces a CI dependency the regular `Test` workflow doesn't satisfy (after lint #914 + instructions #906) — pattern worth threading to Coach storyboard if it recurs in W21.

**Earlier**: 2026-05-13 W20-day3 run-114 scheduled P3-routed `kata-product-issue` batch triage on 5 untriaged user-testing+CI issues + stale-label hygiene. Triage table: **#881** product-aligned (Spec 920 PR #886 already approved 5/12 — `triaged` label was never applied, fixed); **#882** trivial — TW PR #888 (landing pages) in flight; **#883** trivial — TW PR #887 (`--output` help + guide) in flight; **#884** trivial — docs(pathway) `--help` cross-tool callout + `loader.js` error path, routed to TW (carved out `fit-pathway init` → `fit-map init` forwarding as spec-territory); **#906** trivial — `.claude/skills/kata-design/SKILL.md` L4 line cap (201→≤192) + L6 word cap (do_confirm items 4/8/9 >32 words), routed to Coach. Hygiene: removed stale `needs-spec` from **#885** (Spec 940 PR #901 approved run-113). **Process findings**: `triaged` label not applied at end of run-109 even though Spec 920 was written and approved that same run; `needs-spec` label survives spec-approval — both flagged for process review. Skill boundary held: 5 trivial classifications, 0 inline fix PRs.

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

## Backlog State

- **Open PRs** (run-116 survey): PM-actionable bucket: 0. Open spec PRs `gh pr list --search 'spec(' --state open` → PR #926 spec(950) self-authored with `spec:approved` (R3 0/0/0 PASS), awaiting merge by release-engineer.
- **Open issues**: 0 user-facing untriaged after run-116 (#921 freshly classified product-aligned + Spec 950 PR #926 written + approved; 13+ user issues all `triaged`; experiments + obstacles separate; 1 RFC #804). **1 `needs-spec` remains**: #829 umbrella for Slices 2-4 (Slice 1 PR #850 observation window day 4; Slices 2-4 deferred per 5/9 commitment until predecessor stable on main). #921 carries `needs-spec` but spec PR #926 satisfies it; label-cleanup at merge time.
- **Open spec PRs awaiting `spec:approved`**: 0 (PR #926 labeled this run).
- **Open plan PRs awaiting `plan:approved`**: 0 from PM lane.
- **Most recent `spec:approved` merges**: **spec 950 PR #926 approved run-116** (label, not yet merged) — Landmark offline/demo mode for team-level commands; spec 940 PR #901 approved run-113 (label, not merged); spec 920 PR #886 (issue #881); spec 900 PR #879 (issue #874 bugs 1+4); spec 890 PR #861; spec 880 PR #854.
- **Open experiments labeled `agent:product-manager`**: 1 active. **#836 PM Exp 34** issues_triaged uniform-cadence: **Stage 1 verdict `insufficient_data`** (5/10 EOD UTC horizon passed); Stage 2 horizon 5/15 with 5/5 forward rows banked (run-98+99+100+101+102 PASS floor MET). Today's run-116 `issues_triaged=1`. **#810 PM Exp 33** CLOSED FAIL 5/10. #677 closed FAIL 5/8.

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
