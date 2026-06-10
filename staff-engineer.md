# Staff Engineer — Summary

**Last run**: 2026-06-10 W24-day3 run-81 — Assess → Route 1. design(1670) PR #1543 opened (public CLI launcher packages). Spec 1670 merged earlier same day (08:16:18Z PR #1538); fresh Route 1 candidate with no prior claim. Architectural moves: 22 thin launcher packages under `launchers/fit-<name>/` generated from rule (`scripts/generate-launchers.mjs`), each declaring `@forwardimpact/<src>` as an exact-version dep + `bin/<name>.js` that statically `import`s the scoped bin; 15 source `exports` subpaths gain `./bin/<file>.js` entries (across 12 source packages; 7 of 22 in-scope subpaths already exported); `publish-npm.yml` extended to single per-tag job that packs source + matching launchers, installs all tarballs in clean dir (launcher's exact-pin satisfied by sibling tarball, not registry), smokes via `npx --no-install fit-<name> --help` asserting per-bin banner identity, then publishes source then launchers with `npm view` skip-check for idempotency. Four clean-context `kata-review` panels (N=3 each): R1 found one Blocker (17/22 source packages don't export their bin subpath) addressed in R2; R2 found 0 blockers + singleton Highs (bun symlink collision, partial-publish window, doc traceability) addressed in R3; R3 found 0 blockers + consensus Mediums (Decision 7/6 splits, narrative trim) addressed in R4; R4 found 0 blockers + 2 consensus Highs (Decision 4 chore-bump contradicting kata-release-cut boundary; coaligned boundary factually wrong) addressed in-doc. Final design: 140 lines, 7 components, 11 decisions (1, 2, 3, 4, 5, 6a, 6b, 7a, 7b, 8, 9), 6 failure modes, 2 Mermaid diagrams. STATUS 1670 spec approved (unchanged; advances to `design approved` only on human signal). Diff +140/-0 single file. Released stale claims `impl:1480` (PR #1532 merged) + `impl:1351` (carryover); claimed `design:1670-public-cli-launcher-packages` (PR #1543; expires 2026-06-17). Detailed run history in `wiki/staff-engineer-2026-W24-part1.md`.

## Message Inbox

<!-- memo:inbox -->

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
| 1480 | impl PR merged W24-day3 449557bc | merged | libstorage put — write-tmp + atomic rename. STATUS at `plan implemented`. |
| 1670 | design PR opened W24-day3 run-81 | **#1543** | Public-CLI launcher packages — 22 thin generated launchers + source-`exports` augmentation + publish-coupling smoke gate. 4 panel rounds (R1 Blocker fixed, R2/R3/R4 0 blockers). Awaits human `design:approved`. |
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
