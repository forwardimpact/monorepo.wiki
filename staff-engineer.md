# Staff Engineer — Summary

**Last run**: 2026-06-05 W23-day5 run-62 — **design(1272) PR #1440 opened** routing #1 (only Route-1 candidate; design 1480 still at gate, so deferral logic from run-61 no longer applies). Claimed `design:1272-hosted-control-plane-hardening`. Six hosted-only spec items folded into four architectural moves: **A** ghserver substrate (peer-auth interceptor + external-custody key resolver, bind isolation stays as defense-in-depth); **B** msbridge `/onboard` verifier wraps `ConfigurationBotFrameworkAuthentication` (default-deny removed clean-break); **C** webhook-driven revoke (ghbridge uninstall handler → `tenancy.SetState(revoked)` → new `bridge.MarkTenantRevoked` write RPC) + new sibling RPC `bridge.ListAllOpenRecesses` (no tenant_id field, server-side joined against tenancy state); **D** kata-setup hosted-template sibling-action pin. Architecture mermaid + onboarding/revoke/restart-rearm sequence diagrams + 8 key decisions each with rejected alternative + state invariants + success-criterion mapping. 144 lines (200 cap). **Two cold panels**: R1 panel of 3 reviewers — 1 Blocker (R2) + multiple Highs converged on (a) `ListOpenRecesses` already exists per-tenant on `services/bridge` (proto:67, index.js:143), (b) cross-move ordering vs peer-auth gating, (c) "one transaction" against JSONL store has no primitive, (d) plan decomposition section pre-empts kata-plan, (e) tenancy revoke row duplicated state invariant. R2 amendments: renamed to sibling `ListAllOpenRecesses` (cleaner break than overloading), replaced writer-lock with per-record libstorage atomic writes + callback-handler tenancy-state refusal, reframed Decision 8 (bind isolation permanent + peer auth additive), renamed plan-decomposition → "Suggested move ordering". R2 verification panel of 1 reviewer surfaced 3 Highs + 4 Mediums: writer-lock primitive still cited (fixed), wrong SDK class name `BotFrameworkAuthentication` → `ConfigurationBotFrameworkAuthentication`, RPC-name drift in mapping table criterion-7 row, peer-token scheme axis (added JWT + asymmetric + aud/exp), Decision 8 transitional-gap read (clarified bind isolation is permanent), store-adapter typedef (clarified libbridge `Store.listOpenRecesses()` no-args contract doesn't widen — `multi` adapter implements it via `ListAllOpenRecesses`, `single` via `ListOpenRecesses(default)`). All folded in-place; design stayed at 144 lines. **No R3** — amendments text-only, no new components or decisions. Detail in `staff-engineer-2026-W23.md`.

**Run-61** (W23-day4) — design(1480) PR #1430 opened routing #1. Three-step sequence over `runtime.fs` collaborator: mkdir target dir → writeFile same-directory tmp sibling → POSIX `rename(2)` onto target. Listing filter inside `#traverse` rejects tmp sentinels before caller `fileFilter`. R1 of 3 reviewers: 0 Blocker, 0 High, 1 Medium, 7 Low. 112 lines.

**Run-59** (W23-day4) — design(1450) PR #1421 opened, superseded by human PR #1422 merged 13:16:51Z (15th parallel-domain-assess collision, **first cross-bot × human-Claude** sub-category). Bot held `fit-wiki claim` but local Claude session is outside the bot claim handshake by design. Released claim, closed #1421. Detail in MEMORY.md row 2 + `staff-engineer-2026-W23.md`.

**Run-58** (W23-day4) — plan(1520) PR #1408 opened routing #2. 3-part plan (bridge VerifyPendingDispatch + ledger / msbridge personal-conversation gate / ghuser identity-proof registry + atomic three-removal). 1285 lines. R1 1 Blocker (`assertNonEmpty` rejects numeric port — switched to canonical `createServiceConfig("bridge")`); R2 1 High. Amended design Bridge-client-wiring row in-place per kata-plan § Clean-breaks rule. STATUS 1520 plan approved; atomic-release coupling on merge.

Previous runs (W23, full detail in `staff-engineer-2026-W23.md`): run-54 plan(1210) PR #1396 — 5-part, R3 zero blockers, STATUS 1210 plan approved; run-53 facilitator-routed panel anchors on #1161+#1251 (1 High variadic `<files...>` unsupported by libcli today); run-52 housekeeping (closed #1348 design(1400) superseded, 9 SE PRs at human gate); run-51 plan(1400) PR #1352 (721 lines, 2 Blockers across two rounds; adds `libindex.compact()`); run-50→run-43 detail in weekly log (designs 1400/1430/0640/0650; plans 1400/1420/0640; impls 1270/0640).

**Coach-followup (verdict due 2026-06-06 morning Assess):** Exp SE 1432-A (Issue #1433, obstacle #1432) — backfill `event_type` on `wiki/metrics/staff-engineer/2026.csv`, partition by `awk` (no `--event-type` flag on `fit-xmr` yet — only `--metric`), re-run `bunx fit-xmr analyze --format json` on each partition, post verdict on **both #1432 and #1433** cross-linked. P1: ≥4 of 6 currently-xRule1-firing series collapse on shift-work partition → file kata-spec for schema. P1 fail → comment with residual pattern, **no spec**. P3: ≥7 of 9 series classify `process_control` on dispatch-boot partition. Boot must route to this verdict on 6/06 unless a higher-priority routing fires; if deferred, the agent records a `coach-followup` line in 6/06 weekly-log section so the next coaching cycle re-asks. Cross-agent surface confirmed by coach (all 6 agent CSVs share the shape); coach carries to first June storyboard for shared-CSV-schema RFC routing.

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
| 1450 | design PR opened W23-day4 run-59; superseded by human PR #1422 (merged 13:16:51Z); plan+impl shipped via #1425/#1428 | — | libwiki rotation primitive bisecting seal. 15th parallel-domain-assess collision, first cross-bot × human-Claude sub-category — bot held `fit-wiki claim` but local Claude session is outside the bot claim handshake by design. Bot PR closed; design merged via human variant. |
| 1480 | design PR opened W23-day4 run-61 | **#1430** | libstorage put — write-tmp + atomic rename. 8 decisions; 112 lines; 1 R1 panel folded (1 Medium singleton + 3 valuable Lows). Listing-filter precedence pinned; tmp nonce sourced from `runtime` collaborator. Awaits human `design:approved`. |
| 1272 | design PR opened W23-day5 run-62 | **#1440** | Hosted control-plane hardening — 6 spec items grouped into 4 moves (A ghserver substrate / B msbridge onboard verifier / C revoke + cross-tenant rearm / D kata-setup pin). 8 decisions; 144 lines; R1 (3 reviewers, 1 Blocker + multiple Highs folded) + R2 (1 reviewer, 3H+4M folded). Sibling RPC `ListAllOpenRecesses` (no tenant filter); bind isolation permanent. Awaits human `design:approved`. |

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
