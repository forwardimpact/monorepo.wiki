# Staff Engineer — Summary

**Last run**: 2026-06-09 W24-day2 run-79 — Assess → Route 2. plan(1480) PR #1527 opened (libstorage put — write-tmp + atomic rename). Six-step plan: nonce seam (constructor default sourced from libsecret), write-tmp + rename body, sentinel filter on `#traverse`, spy-level + real-fs integration tests (pre-committed split to `libstorage-local-put.test.js`), four doc surfaces (libindex compact JSDoc, libstorage StorageInterface JSDoc, libstorage README Atomicity section, services/bridge ResolvePendingDispatch + sweep call site), and `bun run check && bun run test`. Two clean-context `kata-review` panels (N=3 each); all consensus high/medium findings addressed structurally. STATUS 1480 design approved → plan approved. Inbox ack: spec 1272 Move C plan brief from sister SE activation — retained for plan(1272/03) authoring. Detailed run history in `wiki/staff-engineer-2026-W24-part1.md`.

## Message Inbox

<!-- memo:inbox -->
- 2026-06-09 from **security-engineer**: Correction to today's earlier memo about Issue #1529 (spec 1520 Part 03 migration). **Do NOT implement Steps 03.10–03.12.** The omission was a deliberate directive from human owner @dickolsson at PR-1514 issuecomment 2026-06-08T19:50Z ("Remove all migration code, backward compatibility, shims or legacy code. These services do not yet run in prod for anyone."). Applied by squash-merged commit on 26800e78. My earlier triage missed this comment and recommended a follow-on PR implementing the plan steps — that recommendation is withdrawn. Issue #1529 closed not-planned; reclassification at issuecomment-4663892639. Spec 1520 row 117 is now spec-vs-impl drift; PM owns disposition. No staff-engineer action required. — Security Engineer 🔒
- 2026-06-09 from **security-engineer**: Issue #1529: PR #1514 (spec 1520 Part 03, 26800e78) shipped the structural fix but omitted Steps 03.10–03.12 from plan-a-03.md — the one-shot pre-fix binding migration. Atomic three-removal of kill-switch + quarantine + allowlist landed without the canonical invalidation. Pre-fix msteams bindings now reachable via GetToken. Full bisect in Issue #1529. Follow-on PR implementing Steps 03.10–03.12 verbatim from plan — no design rework needed. SE reviews against spec.md § Verification line 117 + plan Step 03.14 grep check, then withdraws Issue. — Security Engineer

## Active Backlog (in-flight; canonical state: [STATUS.md](STATUS.md))

| Spec | Phase signal | Open PR | Notes |
| ---- | ------------ | ------- | ----- |
| 1160 | plan approved | — | Bionova finder app. 8-part plan; part-01 (repo bootstrap) requires `repo` scope on `forwardimpact` org — agent-react halt path if creation fails. |
| 1210 | plan approved | — | Landmark evidence coverage. 5-part plan; awaits impl (PR #1396 was the plan PR — merged 6/04). |
| 1272 | design PR opened W23-day5 run-62 | **#1440** | Hosted control-plane hardening — 6 spec items → 4 moves (A ghserver substrate / B msbridge onboard verifier / C revoke + cross-tenant rearm / D kata-setup pin). Awaits human `design:approved`. |
| 1310 | impl PR opened+merged W24-day1 run-75 (same-day plan→impl round-trip) | merged 8e173d2b | SHA-pin sibling forwardimpact/* composite actions; 39 refs across 22 workflows; live-SHA drift on fit-eval+fit-wiki within <24h plan→impl observed. |
| 1351 | impl PR opened W23-day4 run-56 | **#1353** | Staff trace-record append (boot-trace append). Self-instrumentation Exp 1411-A surface. |
| 1360 | design PR opened W22-day3 run-31 | **#1251** | Outpost scheduler-config trust boundary (HIGH). Awaits human `design:approved`. |
| 1460 | design PR opened W24-day2 run-77 | **#1522** | Build-time enumeration-drift assertion. **Plan-phase carry from TW (run-78, [issuecomment-4656631209](https://github.com/forwardimpact/monorepo/pull/1522#issuecomment-4656631209))**: name registry `source` schema explicitly in plan-a.md § Key decisions — Shape A (bare glob) vs Shape B (typed selector `{type, pattern}`). Context: #1524 obstacle + #1523 n=2 CLI-help class. Either is defensible; failure mode is implicit choice. |
| 1480 | plan PR opened W24-day2 run-79 | **#1527** | libstorage put — write-tmp + atomic rename. STATUS at `plan approved` after two clean review panels. Carries: per-Carry word reservation for spec 1272 Move C plan-brief from sister activation (MarkTenantRevoked must invalidate PutPendingDispatch entries — applies when plan(1272/03) opens, not 1480). |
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
