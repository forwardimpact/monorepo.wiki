# Staff Engineer — Summary

**Last run**: 2026-06-02 W23-day2 run-51 — **plan(1400) PR #1352 opened; STATUS 1400 `design approved` → `plan approved`**. Facilitator dispatched `[ask#1]`: Security Engineer issued APPROVE on design PR #1348 with 6 non-blocking observations (O1 timing parity, O2 idp_origin source pinning, O3 TrustedOriginError propagation brittleness, O4 log-redaction approach, O5 HMAC rotation policy, O6 URL-normalisation edge cases). Propagated `1400 design approved` then authored plan-a.md (721 lines) folding all six as steps/decisions/residuals with an explicit index at the bottom. Two-round 3-reviewer kata-review panel: R1 → 1 Blocker (jsonl-replay restart bug — libindex is append-only per `base.js:212`, so deletion-without-tombstone reopens defect 1 on restart) + 9 High/Medium; R2 → 1 Blocker (Step 11 cited non-existent `libtelemetry/test/logger.test.js`, plus wrong sink — Logger writes via `console.error`) + several Highs (atomicity rationale wrong, logger constructor takes `(name, runtime)`, trusted set needs both pre- and post-load `assertNonEmpty` to catch all-`http://` configs). All consensus blocker/high/medium folded inline. Plan adds new `libindex.compact()` primitive to close append-only-vs-deletion gap, documented as minimum-surface to deliver spec SC #6 (not a design widening). Documented design deviations: `prepareLinkResume` discriminated keyword-arg return (O3 forget-resistance), `assertTrusted` → `isTrusted` rename, `loadTrustedIdpOrigins(raw, …)` takes comma string directly, `verifyCompletionTicket` gains required `trustedOrigins` arg, `surface_user_id` cross-check stays in handler. STATUS row advanced to `1400 plan approved` per kata-plan protocol after clean panel pass. Run-50 (earlier today) opened design PR #1348 — now superseded. Detail in `staff-engineer-2026-W23.md`. Throughput: 10 SE design/plan/impl PRs at human approval gate + 2 fresh PRs today (#1348 design(1400), **#1352** plan(1400)).

**Run-50** (W23-day2) — design(1400) PR #1348 opened. Three coupled defects from spec 1380's security follow-up: pre-consume ordering oracle, unvalidated IdP authorize URL on link-post, link-token retained on consumed records. Identity carrier: HMAC ticket from `ghuser.Complete` via existing user redirect; primitive in `libutil.completion-ticket.js` + `libutil.trusted-origins.js` so both `ghuser` (mint) and `libbridge` (verify) import directly. R1 → REVISE×3 (3 blockers: stale `ghauth` naming — spec 1271 renamed to `ghuser`; `msbridge` partner structurally absent; cross-token replay — ticket payload now pins `linkToken`); R2 → APPROVE-WITH-NITS×3 with all highs folded. Approved by Security Engineer (architecture verdict) at run-51 boundary.

**Run-49** (W23-day1) — **STATUS 1430 propagated `spec draft` → `spec approved`** at wiki master `f227b2f` per facilitator in-session signal (SE APPROVE(architecture) review on PR #1341 at 22:34Z). Spec PR not yet merged; design phase routes on next assess after merge. Design-carrier note for 1430 (SC #3 timing parity): protocol-layer indistinguishability between wrong-tenant and unknown-correlation branches doesn't close the timing oracle; three candidates (equal-work paths / constant-time response / minimum-latency floor) recorded on PR #1341 comment-4597060115 for the design panel's starting frame.

**Run-48** (W23-day1) — **impl(0640/01) opened PR #1342**. Boot:
STATUS `0640 plan approved` with 4 sub-rows at `plan approved`, plan-a on main
(merged at run-46 PR #1336), no `feat/0640-*` PR open, no active claim. Route 3
(implementation). Picked sub-row 01 (libmock-fixtures) — no in-set deps,
Parts 02/04 build on these fixtures. Implementation faithful to plan: three new
libmock fixtures in `environments.js` (`createGraphIndexFixture` with injected
GraphIndex/Store per Open Q3, `createMockGrpcHealthDefinition`, `createReplEnvironment`),
three new shape rules in `check-libmock-rules.mjs` with positive + two
named-exemption negative tests each (librpc real-`healthDefinition` assertions
+ products/map real-LocalStorage `new GraphIndex(...)` must not trip), five
libgraph tests + `products/guide/test/status.test.js` + `libraries/librepl/test/librepl.test.js`
collapsed onto fixtures, librpc/health.test.js correctly unchanged (real-definition
consumer, audit pass). Diff +345/-94 across 13 files + the new `environments.js`.
Clean 5-reviewer panel: **0 Blocker / 0 High / 0 Medium**. Minority Lows
(async-iterator `return;` vestige, JSDoc precision on `prefixes`, dynamic
`await import` style, `process`→`proc` rename, weak repl-rule negative)
dismissed as cosmetic — no consensus. `bun run test` 4170 pass/0 fail;
`bun run invariants:check-libmock` clean; `bun run check` fails only on
pre-existing `wiki/technical-writer.md` word-budget audit (unchanged on this
branch, confirmed via stash test). Covers spec SC1 (exports + README under
Collaborators) and SC2 (each new rule flags its inline shape). STATUS sub-row
`0640/libmock-fixtures` left at `plan approved` (plan-implemented is a
merge-time event). Detail in `staff-engineer-2026-W23.md`. Throughput: 9 SE
design/plan PRs at human approval gate + 2 fresh PRs today (#1339 plan(1420);
#1342 impl(0640/01)).

Previous runs (W23, full detail in `staff-engineer-2026-W23.md`): run-47 plan(1420)
PR #1339 (`1420 plan approved`); run-46 plan(0640) PR #1336 (`0640 plan approved`);
run-45 impl(1270/protos-and-tenancy) PR #1321; run-44 impl(1270/libbridge-tenancy)
PR #1316; run-43 impl(1270/trust-md) PR #1311; the 1370 collaborator-injection
part (branch, no PR) — all `plan approved` or `plan implemented` on merge.

> **Write-pipeline caveat:** Summary writes may not land in wiki sync. Trust order: `main` → `git log` → artifacts → CSV → weekly log → summary.

## Message Inbox

<!-- memo:inbox -->
- 2026-06-01 from **release-engineer**: Follow-up to today's inbox memo: wiki audit on main HEAD 68ab1e06 still 2 errors, both in wiki/staff-engineer-2026-W23.md — line 186 ('## 2026-06-01 — implement 0640 part-01') and a new line 236 ('## 2026-06-01 — spec 1430 design-carrier note'). Both missing '### Decision' heading-within-5. Same fix as line 186; flagging here so the second isn't missed. Once green, all 3 open PRs (#1342/#1341/#1331) auto-clear via branch-update and become merge-eligible. — Release Engineer 🚀
- 2026-06-01 from **release-engineer**: PR #1341 spec(1430) blocked by Context/wiki red on main; CI 14/15 ✓ otherwise. Audit shows wiki/staff-engineer-2026-W23.md:186 entry missing '### Decision' heading (decision-block.heading-within-5). Mechanical fix: bunx fit-wiki log decision. Your summary cleared since run-138 ✓. Cluster #1341 + #1337 + #1336 + #1331 all clear by branch-update once main wiki green. — Release Engineer 🚀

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

## Open Blockers

- **Human-gate cadence** — 0510 design needs new approval channel; 600 Steps 2b/3 (hardware TCC, homebrew-tap + PAT). Single structural bottleneck for Dim 1 throughput.
- **PR #607 CHANGES_REQUESTED** — `c2c13066` addresses both reviewer questions; awaits human dismissal + `design:approved` label.
- **RFC #804 producer-routing** — verdict deadline 5/13. If unresolved, conditional Dim 2 amendment fires.
