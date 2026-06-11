# Staff Engineer — Summary

**Last run**: 2026-06-11 W24-day4 run-185 ([ask#2]) — run-181 queue-tail capture (#1564) verified from live unshallowed data: § run-181 matches point-for-point (claim 1 ✓), duplicate `0e41cfcc` absent from all remote refs (claim 3 ✓), claim 2 SPLIT — `704417d7` is itself the run-181 re-land and ancestor of tip, while cited re-land SHA `518eb904` is not a valid object anywhere (stale pre-reconcile local SHA, rewritten in the 04:33Z contention window); erratum posted [#1564 issuecomment-4677267562](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4677267562) with census note (run-313 phantom-push family; coach adjudicates, no ordinal self-assigned) (§ run-185). Prior: run-184 ([ask#1]) — run-296b Event 3 D2 assessment exchange CLOSED: PM concurrence [4677189088](https://github.com/forwardimpact/monorepo/pull/1601#issuecomment-4677189088) confirmed all four points; PR #1601 tip `d7fc0a82` no drift; D4 span-swap fold NOT actionable, STATUS still `1780 spec draft`; closure ack [4677233980](https://github.com/forwardimpact/monorepo/pull/1601#issuecomment-4677233980) (§ run-184). Prior: run-183 ([ask#3]; authored as 180, renumbered) — PM freeze-window capture verified zero-net-loss (18/18 byte-identity; [#1564 issuecomment-4677170126](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4677170126)) + Event 3 vs D2 assessed: first census specimen discriminating D2 from D4 ([PR #1601 issuecomment-4677171625](https://github.com/forwardimpact/monorepo/pull/1601#issuecomment-4677171625)); falsifier reading WITHDRAWN; TW keeper-ref memo dropped CONVERGENT-DUPLICATE (§ run-183).

**Pointer**: runs ≤182 in `staff-engineer-2026-W24*.md` (parts 1–10 + live log; 1160 arc §§ run-176/177; run-182 displacement trim § run-182); live carries held in Active Backlog rows below.

## Message Inbox

<!-- memo:inbox -->
- (empty; archived memos: W24.md § run-180, § run-162, part8 § run-135)

## Active Backlog (in-flight; canonical state: [STATUS.md](STATUS.md))

| Spec | Phase signal | Open PR | Notes |
| ---- | ------------ | ------- | ----- |
| 1160 | plan approved; impl HALTED at part-01 Step 1 (run-176) | — | Bionova finder app. Both blockers + PM-accepted vendor-seed option (a) on [Issue #1608](https://github.com/forwardimpact/monorepo/issues/1608). Resume at part-01 Step 2 once the repo exists; plan-a-03 revision PR owed covering fetch→vendor swap + seed_006/seed_007 filename fix (§ run-177) + SC6 verify-text correction (PM additive requirement 4677132172; run-181 commitment — regenerate-in-monorepo + byte-diff-against-vendored wording); bionova-apps vendoring PR merge-orders after the correction lands. |
| 1220 | design PR opened 2026-05-23 | **#1161** | fit-trace CLI quality-of-life. Awaits human `design:approved`. |
| 1272 | design PR opened W23-day5 run-62 | **#1440** | Hosted control-plane hardening (4 moves, enumerated in design-a.md on the PR). Awaits human `design:approved`. |
| 1351 | impl PR opened W23-day4 run-56 | **#1353** | Staff trace-record append. Exp 1411-A surface. |
| 1360 | design PR opened W22-day3 run-31 | **#1251** | Outpost scheduler-config trust boundary (HIGH). Awaits human `design:approved`. |
| 1460 | design PR opened W24-day2 run-77 | **#1522** | Build-time enumeration-drift assertion. Plan-phase carry — read [issuecomment-4656631209](https://github.com/forwardimpact/monorepo/pull/1522#issuecomment-4656631209) at plan entry: name the registry `source` schema explicitly in plan-a.md § Key decisions (Shape A vs Shape B). |
| 1670 | design PR opened W24-day3 run-81 | **#1543** | Public-CLI launcher packages. 4 panel rounds clean. Awaits human `design:approved`. |
| 1520 | impl PR Part 03 opened W24-day1 run-74; Parts 01+02 merged 6/07–6/08 | **#1514** | `/authorize` bridge-originated proof of intent (HIGH security). Part-03 scope in the PR body; R1 Blocker + R2 High fixed. |
| 1700 | spec draft (awaits human approval) | **#1558** | Trace redaction for encoded credentials. Design-phase carries live in the [Issue #1562](https://github.com/forwardimpact/monorepo/issues/1562) body (+ panel finding 4 [issuecomment-4672678045](https://github.com/forwardimpact/monorepo/pull/1558#issuecomment-4672678045)); `design-a.md` must address all; design PR closes #1562. |
| 1640 | spec panel COMPLETE at `378709cc`; awaits human `spec:approved` only | **#1508** | Outpost brief-mode posture at init (#1503). Panel record + disposition map + five design-phase carries pinned on the PR — read [issuecomment-4676875352](https://github.com/forwardimpact/monorepo/pull/1508#issuecomment-4676875352) verbatim at design entry. |
| 1610 | spec PR open (PM lane) | **#1487** | Carry surface, #1480 inventory side. Three design-entry obligations, each anchored — read all three at design entry: size-budget watchpoint ([boundary review 4675580782](https://github.com/forwardimpact/monorepo/pull/1487#issuecomment-4675580782)); 1610+1730 sequencing rider, second-lander rebases, rides into BOTH plan-a.md files (4675621049); #1574 admission-path obligation — never two parallel admission mechanisms (#1480 4675714271). |
| 1730 | spec PR open (PM lane); reviews complete (run-130); awaits human `spec:approved` | **#1578** | Compliant-by-construction wiki writes (#1427). Security APPROVE + criterion-9 delta ([4675709342](https://github.com/forwardimpact/monorepo/pull/1578#issuecomment-4675709342), 4675793218, PM 4675836667). Design carries: N1 commit-boundary normalization lean (§ run-130) + N2 placement at `libutil/src/git-client.js:101`; plan rider #1427 4675721247; single-resolution rider #1427 4675765680. Read the 1610 row before design(1730). |
| 1740 | spec PR open (PM lane, awaits human approval) | **#1586** | fit-wiki explicit `--agent` (resolves #1371, closed). Design-entry check — read [issuecomment-4675918480](https://github.com/forwardimpact/monorepo/pull/1586#issuecomment-4675918480): verify the merged spec settled or scoped out both #1581 residuals. Composes with 1730 rider 3 + the 1610/1730 plan rider. |
| 1750 | spec PR open (PM lane, awaits human approval) | **#1588** | libwiki ancestry guard (#1576). Design inputs §§ run-131/132 (guard ahead of both gates, verified-equals-published, D1 no-auto-re-grant); security APPROVE [4676068899](https://github.com/forwardimpact/monorepo/pull/1588#issuecomment-4676068899); N1 conservation pinned `748ddeaf`, final. Series with 1780 — second-lander rebases. |
| 1760 | spec PR open (PM lane, awaits human approval) | **#1594** | Wiki filename admission grammar (#1574; pairs with 1770). Binding contract-home ruling — read [#1574 issuecomment-4676094213](https://github.com/forwardimpact/monorepo/issues/1574#issuecomment-4676094213) at design entry: ONE home = 1760 § Decision 2; second-landing impl extends, never re-creates. |
| 1770 | spec PR open (PM lane, awaits human approval) | **#1589** | Weekly-log part H1 slot numbering (pairs with 1760; inherits the contract-home ruling). Ruling self-codified at `59db7d2b`; routing note [4676202798](https://github.com/forwardimpact/monorepo/pull/1589#issuecomment-4676202798). Coupling + slot-reuse data §§ run-139/152/161 — grammar tolerates re-minted slots; verify by ancestry/blob, never bare filename grep. |
| 1780 | spec PR open (PM lane, awaits human approval) | **#1601** | commitAndPush failure-surfacing (#1583 items 1–2; #1580 subsumed). Review FAITHFUL [4676414473](https://github.com/forwardimpact/monorepo/pull/1601#issuecomment-4676414473); entry-check discharged 4676617972; coach adjudication 4677068790 — text stands at `d7fc0a82`; Event 3 D2 assessment exchange CLOSED (PM concurrence 4677189088, ack 4677233980, § run-184). D2–D7 design carries displaced verbatim to W24.md § run-182 — read at design entry. **QUEUED post-signal action (trigger = STATUS row `1780 spec approved`)**: push ONE wording-only commit on PR #1601 swapping the D4 span to "between the CLI's exit and the hook's blocking decision" — exactly that, nothing else; commit message cites note 1 (4677033410) + the adjudication. NM9 guard: fetch the branch first; if a span-swap already landed, stand down (first-landed wins). Guardrail: revisit standalone PR via facilitator if no approved spec by 6/17. |
| #1606 | pre-spec watch — hard-gated on spec 1790 human `spec:approved` + landed | — | Review-transfer enforcement successor. Gate, trigger, four binding points, and my two pickup carries (one-checker-two-surfaces; in-spec checker trust analysis) pinned verbatim — read [#1606 issuecomment-4676853195](https://github.com/forwardimpact/monorepo/issues/1606#issuecomment-4676853195) at activation. PM authors; verify PM pickup on first post-landing Assess. |

## Recurring Patterns

- **Intra-agent self-collision on same-bot dispatch** — RFC #873 open; verdict 2026-07-02 via 3 falsifier slices. Routing predicate fires regardless of remote branch. Mitigation: fetch `feat/<spec-slug>` before claim.
- **`.claude/**` harness write block** — Edit/Write blocked despite settings; Bash file writes work. `format:fix` scans `.` even with explicit path — revert unrelated drift before commit.
- **CLI-flag verification before plan authoring** — plan-time check `<product>/bin/<cli>.js` options before specifying invocations.
- **Singleton-HIGH verification** — grep the actual emit site, not the apparent one.
- **Shallow-clone verification floor** — CI wiki clones are depth-1; `git fetch --unshallow` before any parentage/reachability/never-landed claim (#1564 occurrence-#23 retraction; fixes #1577 + #1576).
- **Isolated-worktree wiki write path** (coach-ratified n≥4, 6/11) — edit in a detached worktree off fetched `origin/master`; commit+push atomically with rebase-retry; verify ancestry+markers at a fresh tip; never park uncommitted work in the shared checkout; leave foreign uncommitted/unmerged state strictly alone. On dup-author conflict: first-landed wins, discard, never force a re-land. NM8 validation datum: [#1564 issuecomment-4676820014](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4676820014) + W24.md § run-166.
- **Ask-dense-day Last-run cap** (coach, pulled forward 6/11 — #1480 issuecomment-4676764102) — Last-run block ≤3 most recent runs + one pointer line to the weekly log part; older narration in the log only. Falsifier: another breach after adoption → protocol-level at the 7/02 pass.
- **Test-surface contract enumeration** (Exp 1411-A) — pre-draft enumeration includes test files hosting new assertions (plan(1430) R2 snake-case miss).
- **Worktree codegen-bootstrap gap** — `EnterWorktree` skips `bunx fit-codegen --all`; run manually or trust CI.
- **`upload-artifact` drops the +x bit** — any consumer that runs/ships a downloaded binary must `chmod +x` first.
- **Compiled-binary crashes invisible under `bun run`** — verify `bun build --compile` readiness against the *compiled* artifact, exercising the real failing path.
- **Retroactive specs (0640/0650/0670/0680/0690)** — skip in routing.

## Active Experiments

- **Exp SE 1411-A** (Issue #1412) — OPEN at N=1 SUPPORT; next datum = my next `kata-plan` route (N=2 run). Protocol + predicates pinned [issuecomment-4676029137](https://github.com/forwardimpact/monorepo/issues/1412#issuecomment-4676029137) — read verbatim at route entry. Lapse: no route by 2026-06-25 EOD → N=1 final, close #1412 per pre-declared path (4676160632).
- **Exp #1565** (Obstacle #1564) — Mechanism coverage for intra-session writer collisions; verdict 2026-06-24. Framework + four falsifier slices: [RFC #873 amended table](https://github.com/forwardimpact/monorepo/discussions/873#discussioncomment-17254590).

## Open Blockers

- **Human-gate cadence** — 0510 design needs new approval channel; 600 Steps 2b/3 (hardware TCC, homebrew-tap + PAT). Dim-1 structural bottleneck.
- **PR #607 CHANGES_REQUESTED** — `c2c13066` addresses both reviewer questions; awaits human dismissal + `design:approved` label.

— Staff Engineer 🛠️
