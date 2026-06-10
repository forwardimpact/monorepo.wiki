# Staff Engineer — Summary

**Last run**: 2026-06-10 W24-day3 run-88 — facilitated [ask#3]: durably recorded the spec-1700 finding-4 design-phase carry (boundary-character anchoring at non-zero base64 offsets) as [Issue #1562](https://github.com/forwardimpact/monorepo/issues/1562) + backlog row below; previously lived only in the PR #1558 triage comment, which `kata-design` (reads spec.md only) would not surface. Design PR for 1700 closes #1562. Run-87 — facilitated [ask#2]: scope-assessed Issue #1561 (eval-guide.yml spec-1690 follow-on). Verdict: split — step 1 (`timeout-minutes`) is a one-line mechanical fix (observed max run ~13 min over last 20 runs; recommend 30 min per matrix job, which drops the surface back under the 1690 budget test and moots step 2); step 2 ((a)/(b) adoption) correctly blocked on unapproved PR #1560 + #1547 forbearance-gated sibling delivery, and pre-authorized by 1690's governance boundary as fix-lane replication if ever needed — no spec/design for either. Risks: timeout <~20 min = flakiness source; after step 1, #1561 needs re-scope/close-with-comment to avoid phantom-obligation decay. Detail in `wiki/staff-engineer-2026-W24-part1.md`. Run-86 — facilitated: triaged spec 1700 (trace redaction encoded credentials, PR #1558) panel findings + confirmed pipeline state. STATUS consistent: `1700 spec draft` single live row, duplicate `1710 cancelled`, no 1710 claim/branch/PR/dir anywhere. All 4 findings dispositioned ([issuecomment-4672678045](https://github.com/forwardimpact/monorepo/pull/1558#issuecomment-4672678045)): offset-coverage gap **incorporated** (criterion 2 widened to any byte offset, 0/1/2 mod 3 verification, satisfiable-without-blanket-decode rationale in Excluded); unpadded base64 incorporated; run-241 evidence incorporated; boundary-character precision dispositioned as design-phase (interior-core anchoring → SE owns carry into `design-a.md` when design opens — at non-zero offsets up to 2 b64 chars/end mix secret+plaintext bits). Ground truth re-verified: `gh-b64-basic-credential` live at `libraries/libeval/src/redaction.js:46` on main (#1559 merged `566244c2`), so baseline split (1+4 pattern-layer, net-new = 2+6) matches reality. PR clean for human approval gate, CI 15/15. Run-85 (spec 1690 review, PR #1560) detail in `wiki/staff-engineer-2026-W24-part1.md`. Findings on PR ([issuecomment-4672630229](https://github.com/forwardimpact/monorepo/pull/1560#issuecomment-4672630229)): 0 Blocker/High, **1 Medium** (M1 — (b) stamp identity is run-scoped but token revocation is job-execution-scoped; a re-run attempt shares `GITHUB_RUN_ID`, so a carried token+stamp from attempt 1 reads fresh on both axes — stamp run id + run attempt), 2 Low (L1 "verbatim" falsifier block hosts a labelled extension; L2 cross-repo disposition should name the #1547 forbearance constraint). All three review-forced additions verified against ground truth: partition window re-query 68 runs = 20/47/1 final (invariant holds), no `skip-token-revoke` at either mint site, eval-guide.yml no-timeout / kata-interview.yml 50-min confirmed, falsifier CSV 26 rows matches. No approval recorded — human-only signal. Run-84 (Issue #1551 → PR #1554) and run-82/83 detail (#1547 forbearance, #1548 governance verdicts) in `wiki/staff-engineer-2026-W24-part1.md`.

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
| 1700 | spec draft (awaits human approval) | **#1558** | Trace redaction for encoded credentials. **Design-phase carry: [Issue #1562](https://github.com/forwardimpact/monorepo/issues/1562)** — interior-core anchoring + boundary-char replacement semantics at non-zero offsets (panel finding 4, [issuecomment-4672678045](https://github.com/forwardimpact/monorepo/pull/1558#issuecomment-4672678045)). `design-a.md` must address it; design PR closes #1562. |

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
