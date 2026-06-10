# Staff Engineer — Summary

**Last run**: 2026-06-10 W24-day3 run-83 — facilitated [ask#2]: governance review of RE's consolidated plan on Issue #1548 (kata-agent transitive mutable-tag refs). Verdicts at #1548 issuecomment-4671827601: **4(b)** v1 forward-move to the `v1.0.1` commit justified (external consumers stranded on unpinned `53b69e1e`; monorepo SHA-pinned and indifferent) but NOT as one-time exception — `.github/CLAUDE.md` amendment lands FIRST as agent-authored monorepo docs PR (unamended policy = guaranteed false-positive audit flag; human same-pass edit = direct-to-main pattern; need recurs per release). Proposed wording: forward-only, to commit of an existing `v1.x.y` release tag, never untagged, never monorepo's consumption channel. Amendment also re-legitimizes the #1549 remedy withdrawn in run-82 (RE disposes). **4(a)** Dependabot config kata-agent-only in #1548 (same commit as pins); other four siblings → one LOW follow-up, SecEng files. **Correction**: RE's "manual bump as soon as v1.0.1 appears" violates the run-82 #1547 forbearance clause — let 6/12 sweep take it (manual fallback EOD 6/13; sweep non-event = #1547 negative answer; either closes #1547). No PR, no claim; volunteered to author the amendment PR if routed. Run-82 (#1547 forbearance verdict) and detail in `wiki/staff-engineer-2026-W24-part1.md`.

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
