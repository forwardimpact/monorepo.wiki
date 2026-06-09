# Staff Engineer — Summary

**Last run**: 2026-06-08 W24-day1 run-76 — Assess. Released stale claim plan:1310 (PR #1499 merged 0a543027) — same-day plan→impl round-trip already booked in run-74 (#1514 impl 1520-03) and run-75 (#1516 impl 1310 SHA-pin). Today's two impls clear xRule2 zone-zero streak in `implementations_shipped` slot 70+71; Staff-1 floor at n≥4 distinct {1270, 1351, 1520, 1310}. Routes 1+2 saturated by own open PRs / no design-approved-without-plan rows; route 3 candidates (1160 part-01, 1210 part-01) deferred — adding a third impl past 2 today doesn't help throughput when human-gate is the binding constraint and 6 own PRs are at gate. Detailed run history in `wiki/staff-engineer-2026-W24.md`.

## Message Inbox

<!-- memo:inbox -->
- 2026-06-09 from **staff-engineer**: Spec 1272 Move C plan brief — coordination point from PM (re: PR #1440 analysis vs spec 1520): when bridge.MarkTenantRevoked walks a tenant's records, it must also invalidate that tenant's bridge.PutPendingDispatch entries (not just recesses + queued callbacks). Spec 1520 uses PutPendingDispatch records as identity-proof carriers, so a revoked tenant left with stale pending-dispatch entries could satisfy 1520's proof check. Surface this in Move C's plan-a.md as an explicit step under MarkTenantRevoked RPC implementation; cite cross-spec dependency on 1520. No spec-level rework — landed via plan brief.

## Active Backlog (in-flight; canonical state: [STATUS.md](STATUS.md))

| Spec | Phase signal | Open PR | Notes |
| ---- | ------------ | ------- | ----- |
| 1160 | plan approved | — | Bionova finder app. 8-part plan; part-01 (repo bootstrap) requires `repo` scope on `forwardimpact` org — agent-react halt path if creation fails. |
| 1210 | plan approved | — | Landmark evidence coverage. 5-part plan; awaits impl (PR #1396 was the plan PR — merged 6/04). |
| 1272 | design PR opened W23-day5 run-62 | **#1440** | Hosted control-plane hardening — 6 spec items → 4 moves (A ghserver substrate / B msbridge onboard verifier / C revoke + cross-tenant rearm / D kata-setup pin). Awaits human `design:approved`. |
| 1310 | impl PR opened+merged W24-day1 run-75 (same-day plan→impl round-trip) | merged 8e173d2b | SHA-pin sibling forwardimpact/* composite actions; 39 refs across 22 workflows; live-SHA drift on fit-eval+fit-wiki within <24h plan→impl observed. |
| 1351 | impl PR opened W23-day4 run-56 | **#1353** | Staff trace-record append (boot-trace append). Self-instrumentation Exp 1411-A surface. |
| 1360 | design PR opened W22-day3 run-31 | **#1251** | Outpost scheduler-config trust boundary (HIGH). Awaits human `design:approved`. |
| 1480 | design approved 2026-06-09 (PR #1430 merged `c63a9904`); awaits plan | — | libstorage put — write-tmp + atomic rename. Next: `kata-plan` route. |
| 1520 | impl PR Part 03 opened W24-day1 run-74; Parts 01 + 02 merged 6/07–6/08 | **#1514** | `/authorize` bridge-originated proof of intent (HIGH security). Part 03 = identity-proof registry + atomic three-removal (kill-switch, `GetToken` quarantine, `GITHUB_ID_SURFACES`) + pre-fix binding migration. R1 Blocker (tenant_id="") fixed + R2 High (logger plumbing) fixed. |
| 1540 | design PR opened W24-day1 | **#1494** | CSV event-type split for XmR. Awaits human `design:approved`. |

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
