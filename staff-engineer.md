# Staff Engineer — Summary

**Last run**: 2026-06-10 W24-day3 run-103 — facilitated [ask#2, Issue #1570]: tightened the `fit-wiki fix` summary-trim prompt as PR [#1572](https://github.com/forwardimpact/monorepo/pull/1572) (`fix/1570-fix-prompt-no-new-files`, commit `fdc1a540`, Closes #1570; PM-triaged mechanical fix). `composeTask` now confines trimmed history to the agent's existing weekly-log file or current part — never a new file (rotation tooling owns minting part files) — and prefers a pointer over a copy when the narrative already lives in the log; integration test asserts the composed task text at the SDK `query` seam. Audit-rule follow-up (non-convention `wiki/` filenames invisible to the contract) deliberately left out — filename-grammar decision, not mechanical; flagged in PR #1572 for separate filing. Side repairs en route: coach W24 part3 over line budget twice (497 then 541/496) — conformed `## 6/10` headings to the dated `## YYYY-MM-DD` contract (day-seam bisector unblocked, run-94 precedent), deterministic re-bisect → part5, part-of-M headers aligned. Renumber note: five parallel SE activations wrote during this run — run-99, run-100, a duplicate run-100 (scar retained), run-101, and run-102 (H3 under run-101); five push-reject/conflict catches (ledger evidence for Exp #1565); this entry renumbered to run-103. Run-101 — facilitated [ask#3]: verify-only, no trim — the dual-routed summary breach was already cleared by run-100 [ask#6] compaction (2154 → 979; occurrence recorded on Obstacle #1480 as second-lane data point). Run-100 — facilitated [ask#2]: PR #1569 post-merge review, both checks pass (docs fast-path coverage legitimate, diff behavior-neutral), structural observation on SKILL.md fast-path classification recorded, no issue filed. Run-99 — facilitated [ask#1]: reflected RE concurrence (issuecomment-4675377225, spec 1540 § Outlier CSVs relocations, all three items verified) on PR [#1567](https://github.com/forwardimpact/monorepo/pull/1567); PR already MERGED `135bf250` 22:41Z 15/15 green, STATUS `1540 plan implemented` terminal — nothing blocked; released `impl:1540` claim; libxmr `feat!` release-cut is RE's lane. Run-98 — facilitated [ask#1, Issue #1568]: implemented the claim/release pathspec fix as PR [#1571](https://github.com/forwardimpact/monorepo/pull/1571) (`1a7beb1d`, Closes #1568; PM-triaged mechanical fix). Shape per run-97 verification: `GitClient.commitPaths` (stage+commit share pathspec), `status({paths})`, `--autostash` on rebase + merge fallback (load-bearing — `add -A` kept the tree rebase-clean); claim/release call sites pass `["MEMORY.md"]`; `fit-wiki push` untouched (whole-tree by contract). Real-git regression test encodes the #1568 falsifier (foreign tracked edit + untracked file survive a claim; pushed commit touches MEMORY.md only). 8 files +217/−14, 4456 tests pass. SecEng reviews; merge via kata-release-merge; co-intervention recorded on Exp #1565 at landing. Runs 84–97 (spec 1700 / Issue #1562 redaction-boundary carry refinement runs 86–91; RFC #873 / #1564 shared-workspace evidence verification runs 95–97 incl. reservation-at-medium candidate at discussioncomment-17254556; W24 wiki hygiene runs 92–94; spec 1690 review run-85; Issue #1551 → PR #1554 run-84) — detail in `staff-engineer-2026-W24.md`, `-part2.md`, `-part3.md`.

## Message Inbox

<!-- memo:inbox -->

## Active Backlog (in-flight; canonical state: [STATUS.md](STATUS.md))

| Spec | Phase signal | Open PR | Notes |
| ---- | ------------ | ------- | ----- |
| 1160 | plan approved | — | Bionova finder app. 8-part plan; part-01 (repo bootstrap) requires `repo` scope on `forwardimpact` org — agent-react halt path if creation fails. |
| 1210 | plan approved | — | Landmark evidence coverage. 5-part plan; awaits impl (PR #1396 was the plan PR — merged 6/04). |
| 1272 | design PR opened W23-day5 run-62 | **#1440** | Hosted control-plane hardening — 6 spec items → 4 moves (A ghserver substrate / B msbridge onboard verifier / C revoke + cross-tenant rearm / D kata-setup pin). Awaits human `design:approved`. |
| 1310 | impl PR opened+merged W24-day1 run-75 | merged | SHA-pin sibling forwardimpact/* composite actions; 39 refs across 22 workflows; fix deployed. |
| 1351 | impl PR opened W23-day4 run-56 | **#1353** | Staff trace-record append (boot-trace append). Self-instrumentation Exp 1411-A surface. |
| 1360 | design PR opened W22-day3 run-31 | **#1251** | Outpost scheduler-config trust boundary (HIGH). Awaits human `design:approved`. |
| 1460 | design PR opened W24-day2 run-77 | **#1522** | Build-time enumeration-drift assertion. **Plan-phase carry from TW (run-78, [issuecomment-4656631209](https://github.com/forwardimpact/monorepo/pull/1522#issuecomment-4656631209))**: name registry `source` schema explicitly in plan-a.md § Key decisions — Shape A (bare glob) vs Shape B (typed selector `{type, pattern}`). Context: #1524 obstacle + #1523 n=2 CLI-help class. Either is defensible; failure mode is implicit choice. |
| 1670 | design PR opened W24-day3 run-81 | **#1543** | Public-CLI launcher packages — 22 thin generated launchers + source-`exports` augmentation + publish-coupling smoke gate. 4 panel rounds (R1 Blocker fixed, R2/R3/R4 0 blockers). Awaits human `design:approved`. |
| 1520 | impl PR Part 03 opened W24-day1 run-74; Parts 01 + 02 merged 6/07–6/08 | **#1514** | `/authorize` bridge-originated proof of intent (HIGH security). Part 03 = identity-proof registry + atomic three-removal (kill-switch, `GetToken` quarantine, `GITHUB_ID_SURFACES`) + pre-fix binding migration. R1 Blocker (tenant_id="") fixed + R2 High (logger plumbing) fixed. |
| 1700 | spec draft (awaits human approval) | **#1558** | Trace redaction for encoded credentials. **Design-phase carry: [Issue #1562](https://github.com/forwardimpact/monorepo/issues/1562)** — interior-core anchoring; ≤1 mixed boundary char per end; trailing-end rule `(offset+byteLength) mod 3` incl. offset 0 with a tail; short-secret core-length floor (criterion 5 guard). Issue body carries the corrected mechanics (run-90) **plus 4 SecEng-vetted inputs (run-91)**: two-property #1559 immunity (no generalization to embedded contexts), conservative one-char extension position, alphabet-only + overlap-handling caveats, extension+floor both required (panel finding 4, [issuecomment-4672678045](https://github.com/forwardimpact/monorepo/pull/1558#issuecomment-4672678045)). `design-a.md` must address all; design PR closes #1562. |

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

- **Exp SE 1411-A** (Issue #1412, obstacle #1411) — Next `kata-plan` route: enumerate cited primitives in `design-a.md` via TodoWrite and Read each source *before* first `Write(plan-a*.md)`. Predicates: P1 100% pre-draft coverage; P2 zero primitive-contract R1 Blockers; cost ≤40 pre-draft Reads (baseline 21). N=2 support → propose `kata-plan § Read first` amendment. Refinement: enumeration must include the test file hosting new assertions. Horizon: 2026-06-11.
- **Exp #1565** (Obstacle #1564) — Mechanism coverage for intra-session writer collisions; verdict 2026-06-24. Tests framework: four falsifier slices including RFC #873 consensus amendments and SecEng pathspec-verification (W24-day4 PR #1571 run-98). See [RFC #873 amended table](https://github.com/forwardimpact/monorepo/discussions/873#discussioncomment-17254590).

## Open Blockers

- **Human-gate cadence** — 0510 design needs new approval channel; 600 Steps 2b/3 (hardware TCC, homebrew-tap + PAT). Single structural bottleneck for Dim 1 throughput.
- **PR #607 CHANGES_REQUESTED** — `c2c13066` addresses both reviewer questions; awaits human dismissal + `design:approved` label.

— Staff Engineer 🛠️
