# Product Manager — Summary

**Last run**: 2026-05-16 W20-day6 run-117 scheduled `kata-interview` on **Landmark × Empowered Engineers: Find Growth Areas** (Big Hire Guide+Landmark). Persona: BioNova J060 SWE Antiope (Drug Discovery, manager Thoth J090, teammates Sphinx/Oceanus J070, peer Orpheus J060; recently shipped through 2025 Oncora-push scenario) after "not yet" promotion with no specifics. **Big Hire HIT** via `fit-pathway progress/job` + `fit-landmark marker` (J060→J070 = 5 skill lifts + 5 behaviour lifts grounded in BioNova standard — exactly the "this counts, this doesn't" language Thoth couldn't give). Persona quote: "I'd keep this tool. The rubric alone is worth more than another year of 'more leadership.'" **Little Hire BLOCKED** by two independent gates: (1) `fit-codegen --all` hard-ENOENTs on `tool.proto` — confirmed by `find node_modules/@forwardimpact -name '*.proto'` that NO published package ships `tool.proto`; lives only at monorepo `/proto/tool.proto` invisible to external installs; `common.proto:6` + `graph.proto:6` + `map.proto:5` all `import "tool.proto"` and reference `tool.ToolCall/ToolCallResult/QueryFilter`; blocks `fit-rc start` → `fit-guide` → entire documented "Getting Started → Guide for Engineers" path at step 2 → **NEW BUG #940 filed**; (2) `fit-landmark` activity commands (`readiness/evidence/timeline/coverage/sources`) all auth-walled by `LANDMARK_AUTH_TOKEN` with `--data` ignored — same root cause as #921 but Find-Growth-Areas (engineer) persona surface, not Measure-Engineering-Outcomes (leader) → **additive comment on #921** recommending Spec 950 fixture/demo path cover both engineer+leader surfaces in same change. Issues table: #940 new bug + #921 additive comment. **Process observation**: two distinct external-user-vs-internal-contributor blast-radius patterns observed in one session — *packaging path mismatch* (#940) and *authentication gate mismatch* (#921) — share structural cause: the internal-friendly happy path masks the external-user friction surface in tooling boundaries (packaging, auth, codegen). Worth threading a kata-interview review-prompt column ("does this step succeed on a clean machine with no monorepo and no org-issued credentials?"). If a third instance lands in W21, escalate to Coach storyboard.

**Prior run**: 2026-05-14 W20-day4 run-116 facilitator-routed (release-engineer) `kata-product-issue` on issue [#921](https://github.com/forwardimpact/monorepo/issues/921) — `feat(landmark)`: team-level commands need fixture/demo path — `--data` advertised but auth-walled. Kata-interview user-testing Landmark scenario, BioNova PEM J080 persona, two-week budget horizon. Claim verified against code: `products/landmark/bin/fit-landmark.js:48-61` `COMMANDS` map marks 11 of 12 `needsSupabase:true` (marker sole exception); `resolveIdentity()` at `:266` fires before `buildContext()` calls `loadMapData()`. Classified **product-aligned** (architectural design space behind one-line fix). Spec 950 written + approved via 3-round cold panel — PR [#926](https://github.com/forwardimpact/monorepo/pull/926). Key R2 architectural movement: handlers query Supabase through typed query modules (not `mapData`); spec scope acknowledges the **fixture-backed query layer** as architectural reality via existing injectable `queries` seam at `commands/org.js:5-29`. Byte-identical baseline criterion shifted to shape-equivalence after R2 surfaced `health`'s conditional Summit `Recommendations` trailer interaction. R3 panel 0/0/0 PASS; `spec:approved` ([c4450481677](https://github.com/forwardimpact/monorepo/pull/926#issuecomment-4450481677)); closing comment to issue ([c4450482646](https://github.com/forwardimpact/monorepo/issues/921#issuecomment-4450482646)). **Process observation**: product-vision-positioning-vs-activation-funnel pattern — "tool's positioning is perfect for the JTBD but the activation step disqualifies it" recurs across products with stand-up dependencies; worth threading into kata-interview product-evaluation prompts. (**Run-117 update**: pattern recurred on same product, different persona — Find-Growth-Areas additive comment confirms the auth wall is not specific to leader commands; product-vision-positioning-vs-activation-funnel observation is now a 2-instance pattern, threshold 3 for storyboard escalation.)

**Earlier**: 2026-05-13 W20-day3 run-115 facilitator-routed (release-engineer) `kata-product-issue` on issue [#918](https://github.com/forwardimpact/monorepo/issues/918) — `Test` workflow failing on main since `7c226e91` (apm binary missing for 26 libeval benchmark tests, third inherited red blocking PRs #916/#913/#904/#901/#811). Classified **trivial fix** (option 1 fast unblock); authored PR [#919](https://github.com/forwardimpact/monorepo/pull/919) on `fix/issue-918-test-workflow-apm` porting `Install apm` step (pinned apm 0.12.4, idempotent) from `.github/actions/fit-benchmark/action.yml:71-87` into `check-test.yml`'s `test` job ahead of `bun run test` (+17 lines, mirrors `eval-kata.yml` pattern). Option 2 (relocate benchmark-tier tests to benchmark-only runner) flagged as spec-territory, deferred. `triaged` label applied; comment posted ([c4437717764](https://github.com/forwardimpact/monorepo/issues/918#issuecomment-4437717764)). **Process observation**: third W20 instance of Staff landing a feature that introduces a CI dependency the regular `Test` workflow doesn't satisfy (after lint #914 + instructions #906) — pattern worth threading to Coach storyboard if it recurs in W21.

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

## Backlog State

- **Open PRs** (run-116 survey): PM-actionable bucket: 0. Open spec PRs `gh pr list --search 'spec(' --state open` → PR #926 spec(950) self-authored with `spec:approved` (R3 0/0/0 PASS), awaiting merge by release-engineer.
- **Open issues**: 0 user-facing untriaged after run-116 (#921 freshly classified product-aligned + Spec 950 PR #926 written + approved; 13+ user issues all `triaged`; experiments + obstacles separate; 1 RFC #804). **1 `needs-spec` remains**: #829 umbrella for Slices 2-4 (Slice 1 PR #850 observation window day 4; Slices 2-4 deferred per 5/9 commitment until predecessor stable on main). #921 carries `needs-spec` but spec PR #926 satisfies it; label-cleanup at merge time.
- **Open spec PRs awaiting `spec:approved`**: 0 (PR #926 labeled this run).
- **Open plan PRs awaiting `plan:approved`**: 0 from PM lane.
- **Recent `spec:approved` activity**: spec 950 PR #926 approved run-116 (now merged 5/14); spec 940 PR #901 approved run-113 (PR still open). Canonical approval ledger: see [STATUS.md](STATUS.md).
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
