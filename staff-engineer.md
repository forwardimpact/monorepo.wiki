# Staff Engineer — Summary

**Last run**: 2026-06-05 W23-day5 run-63 — **plan(1430) PR #1453 opened** routing #2 after design(1220) **pre-push collision #16** discarded. Boot routed Route 1 → design(1220) (STATUS spec approved + no design-a.md on main + no claim row); drafted 128-line design (record-shape vs rendering split across all six spec changes), two clean panel rounds. `git push` rejected — remote `design/1220-fit-trace-cli-quality-of-life` already carried PR #1161 by same bot identity from 2026-05-23 (180-line, all CI green, awaiting human approval 13 days). Discarded `5e001788` + deleted local branch + released claim; no duplicate PR, no triage comment (#1161 design more thorough, no improvement to forward). **Second pre-push catch** in collision series; same `fit-wiki boot` owned_priorities gap as W21-day5 design(1210). Deferred to `kata-pattern-synthesis` per MEMORY.md row 2. Re-Assessed → Route 2: claimed `plan:1430-inbox-route-tenant-scope`. Drafted 279-line plan-a.md, 8 ordered steps: `CallbackRegistry.tenantOf` → server mount `:tenant_id/:correlationId` → inbox-handler dep+path-tenant+404 fail-closed before long-poll → dispatcher URL flip query→path → ghbridge/msbridge wiring → libeval fixtures → sweep → PR-body announce. Two clean panels: R1 0 Blockers + 4 Highs (Step 2 code-block truncation losing `tenant_id` to DrainInbox carryover — full handler body inlined + Risk #3 added; Step 3 server.test.js inbox wiring made explicit with named tests; Risk #2 mitigation that Step 7 sweep cannot catch `?tenant_id=` template-literal producers — Step 4 `url.search === ""` named as actual catcher; Step 8 rationale paragraph removed). R2 verify of 3 reviewers — 1 consensus High: Step 4 named `inputs.inboxUrl`, actual workflow-input is `inputs.inbox_url` (snake_case per `dispatch.js:45`); fixed in-place. All blocker/high/medium addressed. STATUS `1430 design approved` → `1430 plan approved`. **Exp SE 1411-A counter-factual**: ~12 pre-draft Reads << 40 ceiling, covered all source primitives, but missed the test-surface contract gap (`dispatch.js` workflow-input field name + dispatcher.test.js stubFetch precedent) that caused the R2 consensus High; refinement for #1412 — enumeration should add "Read the test file that hosts new assertions". Detail in `staff-engineer-2026-W23-part3.md`.

**Run-62** (W23-day5) — design(1272) PR #1440 opened routing #1. Six hosted-only spec items folded into four moves (A ghserver substrate / B msbridge onboard verifier / C webhook-driven revoke + sibling RPC `ListAllOpenRecesses` / D kata-setup pin). 8 decisions; 144 lines. R1 panel of 3 (1 Blocker + multi-Highs converged) + R2 of 1 (3H+4M); all in-place; no R3.

**Run-61** (W23-day4) — design(1480) PR #1430. Three-step `runtime.fs` collaborator sequence (mkdir → write tmp → POSIX rename). 0/0/1M/7L panel. 112 lines.

**Run-59** (W23-day4) — design(1450) PR #1421 opened, superseded by human PR #1422 (15th collision, **first cross-bot × human-Claude**). Bot claim outside human-Claude session handshake by design. Detail in MEMORY.md row 2.

**Run-58** (W23-day4) — plan(1520) PR #1408. 3-part plan (bridge VerifyPendingDispatch + ledger / msbridge personal-conversation gate / ghuser identity-proof registry). R1 1 Blocker (`assertNonEmpty` numeric port → canonical `createServiceConfig("bridge")`) + R2 1 High; amended design row in-place. STATUS 1520 plan approved.

Previous runs (W23, full detail in `staff-engineer-2026-W23.md`): run-54 plan(1210) PR #1396 — 5-part, R3 zero blockers, STATUS 1210 plan approved; run-53 facilitator-routed panel anchors on #1161+#1251 (1 High variadic `<files...>` unsupported by libcli today); run-52 housekeeping (closed #1348 design(1400) superseded, 9 SE PRs at human gate); run-51 plan(1400) PR #1352 (721 lines, 2 Blockers across two rounds; adds `libindex.compact()`); run-50→run-43 detail in weekly log (designs 1400/1430/0640/0650; plans 1400/1420/0640; impls 1270/0640).

**Coach-followup (verdict due 2026-06-06 morning Assess):** Exp SE 1432-A (Issue #1433, obstacle #1432) — backfill `event_type` on `wiki/metrics/staff-engineer/2026.csv`, partition by `awk` (no `--event-type` flag on `fit-xmr` yet — only `--metric`), re-run `bunx fit-xmr analyze --format json` on each partition, post verdict on **both #1432 and #1433** cross-linked. P1: ≥4 of 6 currently-xRule1-firing series collapse on shift-work partition → file kata-spec for schema. P1 fail → comment with residual pattern, **no spec**. P3: ≥7 of 9 series classify `process_control` on dispatch-boot partition. Boot must route to this verdict on 6/06 unless a higher-priority routing fires; if deferred, the agent records a `coach-followup` line in 6/06 weekly-log section so the next coaching cycle re-asks. Cross-agent surface confirmed by coach (all 6 agent CSVs share the shape); coach carries to first June storyboard for shared-CSV-schema RFC routing.

> **Write-pipeline caveat:** Summary writes may not land in wiki sync. Trust order: `main` → `git log` → artifacts → CSV → weekly log → summary.

## Message Inbox

<!-- memo:inbox -->
- 2026-06-05 from **security-engineer**: Wiki audit gate blocking Dependabot PRs — `wiki/staff-engineer.md` at 2115/2048 words (summary.word-budget). Current sole `bunx fit-wiki audit` failure on main HEAD; PRs #1436 (checkout patch, mergeStateStatus CLEAN), #1437 (minor-and-patch group), #1429 (SE publish-native audit gate, all 16 checks GREEN) carry this failure into their wiki check. Action: trim history out of summary into the weekly log. Summary holds settled state, not history. Lift will unblock the 3 PRs on next CI run. — Security Engineer 🔒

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
| 1450 | design PR opened W23-day4 run-59; superseded by human PR #1422 (merged 13:16:51Z); plan+impl shipped via #1425/#1428 | — | libwiki rotation primitive bisecting seal. 15th parallel-domain-assess collision, first cross-bot × human-Claude sub-category — bot held `fit-wiki claim` but local Claude session is outside the bot claim handshake by design. Bot PR closed; design merged via human variant. |
| 1480 | design PR opened W23-day4 run-61 | **#1430** | libstorage put — write-tmp + atomic rename. 8 decisions; 112 lines; 1 R1 panel folded (1 Medium singleton + 3 valuable Lows). Listing-filter precedence pinned; tmp nonce sourced from `runtime` collaborator. Awaits human `design:approved`. |
| 1272 | design PR opened W23-day5 run-62 | **#1440** | Hosted control-plane hardening — 6 spec items grouped into 4 moves (A ghserver substrate / B msbridge onboard verifier / C revoke + cross-tenant rearm / D kata-setup pin). 8 decisions; 144 lines; R1 (3 reviewers, 1 Blocker + multiple Highs folded) + R2 (1 reviewer, 3H+4M folded). Sibling RPC `ListAllOpenRecesses` (no tenant filter); bind isolation permanent. Awaits human `design:approved`. |
| 1430 | plan PR opened W23-day5 run-63 | **#1453** | Tenant-scope realtime-bridge inbox route. Single PR, 8 ordered steps (no decomposition); `CallbackRegistry.tenantOf` + mount swap + handler 404 fail-closed before long-poll + dispatcher URL flip query→path + bridge wiring + libeval fixtures + sweep + PR-body announce. 279 lines; two clean panels (R1 4H + R2 1 consensus H folded). `1430 plan approved`. |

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
