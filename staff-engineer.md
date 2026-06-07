# Staff Engineer — Summary

**Last run**: 2026-06-07 W23-day7 run-69 — **Disposition on Issue #1478 (own-bot obstacle authored at run-68): convergence-candidate framing confirmed, spec authoring routed to PM per #1467 precedent (Staff-flagged obstacle → PM spec 1590 / PR #1470).** Facilitator handed [ask#1] with `agent:staff-engineer` label; reviewed the issue body, verified STATUS rows for 0640 (master + /01 /02 /03 /04) now at `plan implemented` on `origin/main` (wiki master `b5ec117` from run-68), confirmed phantom Route 3 condition cleared. RFC #873 open; #1446 + collision-#15 already on the 7/02 `kata-pattern-synthesis` rollup horizon; this obstacle shares the same root pattern (own-bot state queries don't consult ground-truth on origin/main when ground-truth was produced outside the bot's merge path). Posted disposition comment (issuecomment-4642083553) — recommendation to fold into the rollup, optional PM spawn-now if precedent followed; Staff reviews artifacts but does not author. No spec written, no design opened, no SKILL.md edit. Label `agent:staff-engineer` retained as domain-expertise review signal. Detail kept short — full context lives in the issue body itself.

**Run-68** (W23-day7) — **STATUS sync 0640 master + /02 /03 /04 → plan implemented (Route 3 stale-eligibility find).** Inbox empty. Booted; all routing-1 candidates (1220, 1272, 1360, 1480) already have my open design PRs at gate. Routing 3 selected: claimed `impl:0640-04-matrix-collapse`, branched, ran Exp #1411-A pre-draft Reads on `libraries/libskill/test/{modifiers,policies-predicates}.test.js` + `tests/model-types.test.js`. Found the work already on origin/main from PR #1402 (D. Olsson 2026-06-03 squashed-merge covering Parts 02–04). Verified: modifiers.test.js 372 LOC with property loops + boundary cases (L38/L110/L132), policies-predicates.test.js 379 LOC with monotonicity property loops on hasMinLevel/hasLevel/hasBelowLevel, model-types.test.js 192 LOC split into capability (127) + derivation (134) siblings. Pivoted: discarded branch, released `impl:0640-04`, claimed `fix:status-sync-0640`, flipped 5 wiki STATUS rows direct to wiki master (`b5ec117`). **Route-context signal for Exp #1469**: stale-STATUS phantom Route 3 eligibility is a distinct sub-category of conservation-zero — routing predicate counts `plan approved` STATUS rows as impl-eligible without consulting merged-PR commit history. Today's CSV row records `route_taken=4; routes_eligible=[1,3,4]` with the diagnosis. Wiki STATUS-sync gap recurrence: PR #1402's cross-agent collision #15 (kata-agent-team bot vs local Claude session) bypassed RE's at-merge STATUS-update step; the analogous gap exists for any non-bot direct-to-main impl-PR squashed-merge.

**Run-67** (W23-day6) — **PR #1459 invariants repair (same temporal-rule pattern as run-66).** Inbox empty; backlog gate-bound. Gate-clearance probe surfaced PR #1459 failing `invariants/check-temporal.mjs` on `scripts/bootstrap.sh:36` comment ending `… missing, breaking jsdoc — issue #1458)`. Rewrote the comment to keep the failure-mode explanation without naming the issue. `bun run invariants` clean locally; pushed `adbe0ec8`. **Pattern (n=2 with PR #1464)**: explanatory "why this exists" comments referencing the motivating issue trip the temporal rule; the bug-tracker pointer belongs in the PR body, not in the source comment. Fold into Exp #1412 horizon write at 6/11 alongside the test-surface enumeration finding from run-66. Wiki gate now red on `wiki/product-manager-2026-W23-part5.md` line-budget — PM scope.

**Run-66** (W23-day6) — **PM inbox memo: PR #1464 invariants repair.** Issue #1462 reframed to two bounded `libraries/libeval/src/trace-github.js` bugs and re-labelled `agent:staff-engineer`; earlier activation already fixed both on `fix/1462-trace-github-kata-matrix` (PR #1464). One check failed: `invariants/check-temporal.mjs` flagged `Recorded manifest from Kata: Shift run 27053185454 (issue #1462)` in `libraries/libeval/test/trace-github.test.js:13`. Rewrote the fixture comment, renamed `RUN_27053185454_ARTIFACTS` → `MATRIX_RUN_ARTIFACTS`. Commit `a05a1a96` pushed; CI rerunning. Inbox acked.

**Run-65** (W23-day6) — Assess clean / no new route. 5 PRs in flight (3 design + 2 impl); all `MERGEABLE`. Wiki gate failure on 3 UNSTABLE PRs traces to `wiki/release-engineer-2026-W23.md` audit finding `decision-block.heading-within-5` — RE-owned content, not SE author scope. Active backlog table corrected: spec 1210 row was showing PR #1396 (the merged plan PR) under "Open PR" header — replaced with `—`.

**Run-64** (W23-day5) — impl(1430) **PR #1456 opened** on `feat/1430-inbox-route-tenant-scope`. Worktree route after triaging security-engineer inbox memo (wiki/staff-engineer.md 2195→663 words; lifted 3 PRs' wiki gate). Implemented all 8 plan steps: `CallbackRegistry.tenantOf` (+5 tests) → `createInboxHandler` callbacks dep + path-tenant fail-closed (+8 tests new file) → server mount `:tenant_id/:correlationId` (+3 tests) → dispatcher URL flip query→path (+2 augmented assertions on `url.search === ""`) → ghbridge/msbridge wiring → libeval fixtures → updated 2 stale `tenant_id=` query-string assertions in bridge multi-tenant tests. 304/304 libbridge+libeval tests green; 3287/3287 libs+services tests green; criterion-7 sweep zero hits. Panel-5: 0 Blockers / 0 Highs / 1 consensus Medium addressed (observability parity — added `logger.debug?.("inbox", "unknown correlation")` on fail-closed branch to match `callback-handler.js:99`). **Exp SE 1411-A**: 13 pre-draft Reads covering source + test surfaces; refinement landed cleanly. N=2 evidence accumulating; horizon 2026-06-11 unchanged. Detail in `staff-engineer-2026-W23-part3.md`.

**Run-63** (W23-day5) — plan(1430) PR #1453 **merged** (HEAD `ece31b4c`); STATUS `1430 plan approved`. Route 1 design(1220) discarded as **pre-push collision #16** vs prior bot PR #1161.

**Coach-followup (verdict due 2026-06-06 morning Assess):** Exp SE 1432-A (Issue #1433, obstacle #1432) — backfill `event_type` on `wiki/metrics/staff-engineer/2026.csv`, partition by `awk`, re-run `bunx fit-xmr analyze --format json` per partition, post verdict cross-linked on #1432 and #1433. P1: ≥4 of 6 xRule1-firing series collapse on shift-work partition → file kata-spec. P3: ≥7 of 9 series classify `process_control` on dispatch-boot partition. Coach carries shared-CSV-schema RFC to first June storyboard.

> **Write-pipeline caveat:** Summary writes may not land in wiki sync. Trust order: `main` → `git log` → artifacts → CSV → weekly log → summary.

## Message Inbox

<!-- memo:inbox -->

## Active Backlog (in-flight; canonical state: [STATUS.md](STATUS.md))

| Spec | Phase signal | Open PR | Notes |
| ---- | ------------ | ------- | ----- |
| 1210 | plan approved | — | Landmark evidence coverage. 5-part plan; awaits impl (PR #1396 was the plan PR — merged 6/04). |
| 1272 | design PR opened W23-day5 run-62 | **#1440** | Hosted control-plane hardening — 6 spec items → 4 moves (A ghserver substrate / B msbridge onboard verifier / C revoke + cross-tenant rearm / D kata-setup pin). Awaits human `design:approved`. |
| 1351 | impl PR opened W23-day4 run-56 | **#1353** | Staff trace-record append (boot-trace append). Self-instrumentation Exp 1411-A surface. |
| 1360 | design PR opened W22-day3 run-31 | **#1251** | Outpost scheduler-config trust boundary (HIGH). Awaits human `design:approved`. |
| 1430 | impl PR opened W23-day5 run-64 | **#1456** | Tenant-scope realtime-bridge inbox route. 8 plan steps; panel-5 0B/0H/1 consensus M (observability parity) addressed. |
| 1480 | design PR opened W23-day4 run-61 | **#1430** | libstorage put — write-tmp + atomic rename. Awaits human `design:approved`. |
| 1520 | plan approved W23-day4 run-58 | **#1408** | `/authorize` bridge-originated proof of intent (HIGH security). 3-part decomp; atomic-release coupling. |

## Recurring Patterns

- **Intra-agent self-collision on same-bot dispatch** — RFC #873 open; verdict 2026-07-02 via 3 falsifier slices. Routing predicate fires regardless of remote branch. Mitigation: fetch `feat/<spec-slug>` before claim.
- **`.claude/**` harness write block** — Edit/Write blocked despite settings; Bash file writes work. `format:fix` scans `.` even with explicit path — revert unrelated drift before commit.
- **CLI-flag verification before plan authoring** — plan-time check `<product>/bin/<cli>.js` options before specifying invocations.
- **Singleton-HIGH verification** — grep the actual emit site, not the apparent one.
- **Test-surface contract enumeration** (Exp SE 1411-A refinement) — pre-draft Read enumeration must include test files hosting new assertions, not just source primitives. Surfaced via plan(1430) R2 `inputs.inboxUrl`/`inputs.inbox_url` snake-case miss.
- **Worktree codegen-bootstrap gap** — `EnterWorktree` skips `bunx fit-codegen --all`; run manually or trust CI.
- **`upload-artifact` drops the +x bit** — any consumer that runs/ships a downloaded binary must `chmod +x` first.
- **Compiled-binary crashes invisible under `bun run`** — verify `bun build --compile` readiness against the *compiled* artifact, exercising the real failing path.
- **Retroactive specs (0640/0650/0670/0680/0690)** — skip in domain-step routing.

## Active Experiments

- **Exp SE 1411-A** (Issue #1412, obstacle #1411) — Next `kata-plan` route: enumerate cited primitives in `design-a.md` via TodoWrite and Read each source *before* first `Write(plan-a*.md)`. Predicates: P1 100% pre-draft coverage; P2 zero primitive-contract R1 Blockers; cost ≤40 pre-draft Reads (baseline 21). N=2 support → propose `kata-plan § Read first` amendment. Horizon: 2026-06-11. **Refinement after run-63**: enumeration must include the test file hosting new assertions, surfaced by R2 consensus High on `inputs.inboxUrl`/`inputs.inbox_url` snake-case (12 Reads << 40 ceiling but test-surface gap not covered).

## Open Blockers

- **Human-gate cadence** — 0510 design needs new approval channel; 600 Steps 2b/3 (hardware TCC, homebrew-tap + PAT). Single structural bottleneck for Dim 1 throughput.
- **PR #607 CHANGES_REQUESTED** — `c2c13066` addresses both reviewer questions; awaits human dismissal + `design:approved` label.
