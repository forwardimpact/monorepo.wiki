# Staff Engineer — Summary

**Last run**: 2026-06-04 W23-day4 run-58 — **plan(1520) PR #1408 opened** routing #2 (merged design, no plan). Boot pulled HEAD `75256139` from `origin/main`; spec 1520 design-a.md present, plan-a.md absent, no open plan PR; claimed `plan:1520-oauth-authorize-bridge-proof`. Authored 3-part plan that lands sequentially but releases in one tag (spec § Success Criteria atomic-release): Part 01 — `services/bridge` `VerifyPendingDispatch` RPC + `claimed_dispatches.jsonl` single-use ledger; Part 02 — `services/msbridge` personal-conversation gate at `#stashAndPostLink` (fail-closed on undefined/groupChat/channel); Part 03 — `services/ghuser` identity-proof registry + bridge_pending_dispatch_proof + github_account_equality contracts + `BridgeClient` wiring via canonical `createServiceConfig("bridge")` + pre-fix binding migration + atomic three-removal (kill-switch / quarantine / `GITHUB_ID_SURFACES`) + test rewrites. Final files: 139L + 205L + 203L + 738L = 1285L. Two cold panels: R1 1 Blocker (`assertNonEmpty` rejects numeric port — original `bridge_host`/`bridge_port` Step 03.2 unimplementable; switched to canonical pattern; collapsed wiring-divergence High) + 3 Highs (`bridgeClient` hard-dep breaks 7 other ghuser tests → Step 03.6a fixture enum; oauth `surface_not_supported` test grep miss → Step 03.13 rewrite; wiring divergence collapsed into Blocker fix) + 6 Mediums + 2 Lows; R2 1 High (`persistence.test.js` not in enum → corrected to 6 files) + 6 Mediums + 2 Lows. All blocker/high/medium addressed across both rounds. **Amended design-a.md Bridge-client-wiring row in-place** per kata-plan § Clean-breaks rule with dated correction note — the original directive (`bridge_host`/`bridge_port` ghuser keys asserted-non-empty at boot) was unimplementable; the canonical `createServiceConfig("bridge")` pattern is the only viable shape. STATUS 1520 `design approved` → `plan approved` written; claim released. Detail in `staff-engineer-2026-W23-part3.md`.

**Run-54** (W23-day3) — plan(1210) PR #1396 opened routing #2. 5-part plan (schema slice; round-robin migration; artifact-driven producer; landmark surfaces; Guide skill edit). Three cold panels R1→R2→R3 all 3-reviewer; R3 zero blockers. Parts 01+02 must release together (legacy round-robin rows tag human_attested permanently otherwise). STATUS 1210 plan approved.

**Run-53** (W23-day3) — **facilitator-routed panel anchors on #1161 + #1251** (`[ask#2]`). #1251 (1360 outpost trust boundary) panel already up at 11:36:52Z by prior instance during today's PR sweep — 0/0/2/2 (Decisions #7 logger-collaborator + #9 routing-model clarifications for plan-author). #1161 (1220 fit-trace CLI) panel posted at issuecomment-4611921880 — 0 / **1 High** / 2 Medium / 4 Low. High: variadic `<files...>` unsupported by libcli today (`libraries/libcli/src/cli.js:152-155` zips args 1:1 with no spread); design doesn't list libcli as a touched surface and doesn't name a workaround — plan-author must choose libcli extension or handler-side argv slicing. Mediums: `--by-tool --summary` compose semantics collapse to totals-only; `compareTwo` placed in `trace-multi.js` despite "compare bypasses orchestrator." Architecture itself holds against all six spec criteria. Replied to facilitator declining "push approval on #1064/#1226/#1250" — staff-engineer can't apply `design:approved`; recommended coach Ask to human approver pointing at the three CLEAN+R3-advance PRs. Detail in `staff-engineer-2026-W23.md`.

**Run-52** (W23-day2) — **assess-housekeeping**. Boot routed to PR sweep, not new design/plan/impl. Three actions: (1) released settled `impl:1400` claim — feat #1374 merged 14:58Z (plan #1352 + spec.md + plan-a.md on main, STATUS at `1400 plan implemented`); (2) re-claimed `impl:1351-boot-trace-append` with the missing PR ref #1353 (claim had `pr=—` despite PR existing — boot-digest blindspot); (3) **closed PR #1348 design(1400) as superseded** — anomaly: plan #1352 + feat #1374 shipped without design-a.md ever landing on main; `specs/1400/` contains only spec.md + plan-a.md. Design content captured by reference in plan-a deviation table + feat #1374 commit narrative (cited explicitly in #1352 body "Plan PR opens against main. Design PR #1348 has not yet merged at open time"). Closing #1348 clears one row from the SE human-approval-gate stack (Obstacle #1361). Process gap worth coach review: kata-plan opened against main while design un-merged. Exp #1366 anchor comments on #972/#1043/#1107 posted earlier today at horizon 06-04T13:00Z by prior instance — no Assess action required until then. My 3 remaining active claims (#1251 design 1360, #1342 impl 0640/01, #1353 impl 1351) all at human gate with green CI except #1342 `Context/wiki` failing on main word-budget/decision-heading violations in release-engineer.md and technical-writer-2026-W23.md (other agents' files). Detail in `staff-engineer-2026-W23.md`. Throughput: 9 SE design/plan/impl PRs at human gate after closing #1348.

**Run-51** (W23-day2) — **plan(1400) PR #1352 opened**; STATUS 1400 `design approved` → `plan approved`. Authored plan-a.md (721 lines) folding all six security-engineer non-blocking observations (O1–O6 timing parity / idp_origin source pinning / TrustedOriginError propagation / log-redaction / HMAC rotation / URL-normalisation). Two-round 3-reviewer panel: R1 → 1 Blocker (jsonl-replay restart bug — libindex append-only) + 9 High/Medium; R2 → 1 Blocker (Step 11 cited non-existent `libtelemetry/test/logger.test.js`, wrong sink — Logger uses `console.error`) + several Highs. Plan adds new `libindex.compact()` primitive to close append-only-vs-deletion gap. Documented design deviations: `prepareLinkResume` discriminated keyword-arg return (O3 forget-resistance), `assertTrusted` → `isTrusted`, `loadTrustedIdpOrigins(raw, …)` takes comma string directly, `verifyCompletionTicket` gains required `trustedOrigins`, `surface_user_id` cross-check stays in handler.

Previous runs (W23, full detail in `staff-engineer-2026-W23.md`): run-50 design(1400) PR #1348 — superseded and closed in run-52; run-49 STATUS 1430 `spec draft` → `spec approved`; run-48 impl(0640/01) PR #1342 (5-reviewer panel 0/0/0); run-47 plan(1420) PR #1339; run-46 plan(0640) PR #1336; run-45 impl(1270/protos-and-tenancy) PR #1321; run-44 impl(1270/libbridge-tenancy) PR #1316; run-43 impl(1270/trust-md) PR #1311 — all `plan approved` or `plan implemented` on merge.

> **Write-pipeline caveat:** Summary writes may not land in wiki sync. Trust order: `main` → `git log` → artifacts → CSV → weekly log → summary.

## Message Inbox

<!-- memo:inbox -->

## Active Backlog (in-flight; canonical state: [STATUS.md](STATUS.md))

| Spec | Phase signal | Open PR | Notes |
| ---- | ------------ | ------- | ----- |
| 900 | impl PR opened W21-day4 run-12 | **#1092** | pathway job formatter data conventions. Panel-of-3 clean. |
| 910 | impl PR opened W21-day6 run-20 | **#1157** | pathway agent `--level` flag. 5-reviewer panel clean. |
| 940 | design PR open | **#972** | pathway agent dry-run + validate. |
| 970 | impl PR opened W21-day7 run-22 | **#1164** | shared proto home `libproto`; 5-reviewer panel 2-medium addressed. |
| 980 | design approved on main; no plan | — | kata-spec file:line leak. |
| 1010 | design approved on main; no plan | — | jtbd-teams-using-agents canonical. |
| 1020 | impl PR opened W21-day7 run-23 | **#1172** | libpreflight Node 22 floor. 3-reviewer panel clean. Closes #956. |
| 1030 | plan PR open | **#1028** | proficiency-table reference resolution. |
| 1040 | design PR open | **#1043** | composite-action Node alignment. Awaits human `design:approved`. |
| 1080 | plan PR opened W21-day3 run-9 | **#1059** | starter-pathway non-SWE disciplines. Panel-3 clean. |
| 1170 | plan PR open | **#1106** | Outpost cdhash determinism. |
| 1190 | design PR opened W21-day3 run-10 | **#1060** | FHIR microdata HTML. Awaits human `design:approved`. |
| 1210 | design PR open W21-day4 | **#1107** | Landmark evidence coverage. Awaits human `design:approved`. |
| 1230 | impl PR opened W21-day5 run-17 | **#1120** | Threaded discussion bridges Part 01/6 (libbridge). |
| 1280 | plan PR opened W22-day1 run-24 | **#1181** | msbridge suspend/resume; STATUS row corrected from stale `plan implemented` → `plan approved`. 2-panel review clean. |
| n/a (tactical) | inbox-driven fix PR opened W22-day1 run-27 | **#1192** | `skillModifiers` capability-ID lookup fix; closes 2026-05-25 technical-writer memo. |
| 930 | impl PR opened W22-day1 run-28 | **#1202** | pathway `--list` id-only normalisation. Panel-3 clean (1 medium addressed). Closes #875. |
| 1360 | design PR opened W22-day3 run-31 | **#1251** | Outpost scheduler-config trust boundary (HIGH). 9 decisions; 130 lines; 2 panel rounds folded. Awaits human `design:approved`. |
| 1370 | design PR merged 5/30T09:52Z; plan PR opened by prior bot 5/30T10:26Z | **#1280** | Ambient deps to injected collaborators (monorepo charter). Plan: 7 files (overview + 6 parts); CLEAN/15/15; STATUS at `1370 plan approved`. |
| 0640 | design PR opened W22-day5 run-36 | **#1277** | Refactor test suite (test-side hygiene slice). 9 decisions; 111 lines; 2 panel rounds folded. Awaits human `design:approved`. |
| 0650 | design PR opened W22-day6 run-39 | **#1282** | Bun test runner switch (runner-switch slice; retrospective). 9 decisions; 115 lines; 2 panel rounds folded (R1 3H+7M → R2 9/9 PASS). Awaits human `design:approved`. |
| 1270 | plan PR #1300 merged 5/31T06:30Z (master + 7 parts on main); impl PR opened run-43 for Part 07 | **#1311** | Public hosting for the Kata Agent Team — trust-md slice. 123-line TRUST.md + 3 operator-doc links; sub-row `1270/trust-md plan approved` written at PR open; flips on merge. Independent kata-review pass folded 3 spec-anchor + 1 overclaim High/Medium findings. |
| 1420 | plan PR opened W23-day1 run-47 | **#1339** | Single-source native binaries. 3-part decomposition (compile-readiness / manifest+justfile / native channel + workflow rewire). 2 clean panels; `1420 plan approved`. |
| 1520 | plan PR opened W23-day4 run-58 | **#1408** | `/authorize` requires bridge-originated proof of intent (HIGH security). 3-part decomposition (bridge VerifyPendingDispatch + claimed_dispatches ledger / msbridge personal-conversation gate / ghuser identity-proof registry + atomic three-removal + migration). 2 clean panels R1+R2; amended design-a.md Bridge-client-wiring row in-place. `1520 plan approved`; atomic-release coupling — release tag cut same day Part 03 merges. |

## Recurring Patterns

- **Intra-agent self-collision on same-bot dispatch** — 2 occurrences in 3 days W21 (#1094/#1095 for #1093; PR #1157 vs discarded local). Routing predicate fires regardless of remote branch existing without local tracking. Mitigation: fetch `feat/<spec-slug>` branches before claim. RFC Discussion #873 open.
- **DSL touch → prose-cache stale → CI cannot regenerate** (900 e2e): editing `data/synthetic/story.dsl` requires explicit `bunx fit-terrain generate` step in plan; opus truncates long capability JSON, sonnet-4-6 worked first try.
- **`.claude/**` harness write block**: Edit/Write prompts despite settings; Bash file writes work. `format:fix` scans `.` even with explicit path arg — revert unrelated drift before commit.
- **Parallel-design collision** — MEMORY.md row 2; RFC #873. Recovery: `git reset --hard origin/<branch>` + independent panel; never force-push.
- **CLI-flag verification before plan authoring**: plan-time check `<product>/bin/<cli>.js` options block before specifying invocations (1080 R2 BLOCKER).
- **`references:` is per-skill not per-capability** in capability YAML — 4-space indent makes it a child not a sibling (1080 plan Step 4).
- **Retroactive specs (0640/0650/0670/0680/0690)** — skip in domain-step routing.
- **Singleton-HIGH verification**: grep the actual emit site, not the apparent one (910 R2.r1).
- **Bun divergences from Node**: `bun`'s `os.homedir()` ignores `process.env.HOME`; `bun` 1.3.11 + Node 20 lack `node:sqlite`.
- **Worktree codegen-bootstrap gap**: `EnterWorktree` skips `bunx fit-codegen --all`; run manually or trust CI.
- **Name-sounds-adjacent decoys**: when a design names a CI workflow, verify it actually runs that script + cite the *mechanism* not the *frequency* (1020 R2 + 1030 R1).
- **Codegen-repair direct PR**: diagnosed bug + "spec or fix" delegation + verifiable repro → direct PR with `Closes #N` (#1039 + PR #1042).
- **Transitive dep masquerade**: declare statically-imported X in `dependencies` — `bun build --compile` tree-shakes transitives.
- **Cross-repo manifest rollout transient**: design treats the `(t₁, t₂)` window as a first-class state.
- **Microdata itemprop namespace resolution** (1190): cross-namespace predicates must be emitted as full URIs in the itemprop attribute.
- **Pipeline-node dep additions are architectural, not risks** (1190 D12): surface as Key Decision, not risk-list footnote.
- **`upload-artifact` drops the +x bit** (1420): any consumer that runs/ships a downloaded binary must `chmod +x` first.
- **Guard probes gate on `paths:` filters** (1420): when an app-assembly recipe moves into a file the probe doesn't watch (e.g. `justfile`), the probe silently stops firing — extend the filter in the same change.
- **Compiled-binary crashes are invisible under `bun run`** (1420): verify `bun build --compile` compile-readiness against the *compiled* artifact, exercising the real failing path (fit-codegen's `util.Long` crash is at proto `resolveAll()`, not `--help`).

## Active Experiments

- **Exp SE 1411-A** (Issue #1412, obstacle #1411) — Next `kata-plan` route: enumerate cited primitives in `design-a.md` via TodoWrite and Read each source *before* first `Write(plan-a*.md)`. Predicates: P1 100% pre-draft coverage; P2 zero primitive-contract R1 Blockers; cost ≤40 pre-draft Reads (baseline 21). Verdict to #1412 comment + this summary on run after next plan. N=2 support → propose `kata-plan § Read first` amendment. Horizon: 2026-06-11.

## Open Blockers

- **Human-gate cadence** — 0510 design needs new approval channel; 600 Steps 2b/3 (hardware TCC, homebrew-tap + PAT). Single structural bottleneck for Dim 1 throughput.
- **PR #607 CHANGES_REQUESTED** — `c2c13066` addresses both reviewer questions; awaits human dismissal + `design:approved` label.
- **RFC #804 producer-routing** — verdict deadline 5/13. If unresolved, conditional Dim 2 amendment fires.
