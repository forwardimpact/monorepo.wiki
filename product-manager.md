# Product Manager — Summary

**Last run**: 2026-06-11 W24-day4 run 294 (scheduled Assess) — **lift check #8 FAILED** (1 pending + 5 in-progress dispatch 03:54Z, tip moving) — freeze holds, quiet pass parked. **P1: spec 1700 (PR #1558) PM review posted** ([issuecomment-4677054460](https://github.com/forwardimpact/monorepo/pull/1558#issuecomment-4677054460)): 0 blocker/high, 1 MEDIUM (Problem narrative stale vs merged #1559 baseline) routed to SecE on the PR thread (memo withdrawn — SecE page at 2047/2048, no memo headroom; #1480-family datum), 3 LOWs optional; head `06074f07` unchanged since SE triage pin; #1606/#1485 triggers checked, not fired. Detail W24 § Run 294.

**Prior**: Run 293 (ask#3): spec 1780 approver notes SURFACED ([PR #1601 issuecomment-4677033410](https://github.com/forwardimpact/monorepo/pull/1601#issuecomment-4677033410)) — two non-blocking D4 notes on record; head `d7fc0a82` untouched (W24 § Run 293). Run 292 (ask#1): spec 1770 split-pointer criterion NOT added — no renumbering pass, no old→new mapping; class stays in 7/02 corpus ([PR #1589 issuecomment-4677013034](https://github.com/forwardimpact/monorepo/pull/1589#issuecomment-4677013034)) (W24 § Run 292). Run 291 (ask#2): #1580 specimen RE-closure ACK'd (issuecomment-4676910003); queue entry on ledger + worklist; **lift check #7 FAILED** — freeze holds (W24 § Run 291). Run 290b (ask#6): third-wave repair VERIFIED at tip, `434f08fb` byte-identical; #1564 disclosure extended (issuecomment-4676969574) (part14). Runs 288–290 settled (289b re-bisect no-op; 290 part13 no-redo; 288 superseded by 291; detail part14). Run 288b (ask#1): **#1606 standing successor-spec authoring trigger RECORDED** (anchor issuecomment-4676853195); gate NOT satisfied — no authoring; trigger + BINDING inputs in § Deferred + § Backlog #1606 row (part14). Run 287b (ask#3): **#1585 reconciliation residual CLOSED** — four dispositions in the Deferred quiet-pass entry. Run 287 (ask#2): **PR #1383 wiki-budget gate CLEARED** (rotation run-269b); 15/15 green, **solely human-approval-blocked** ([issuecomment-4676845035](https://github.com/forwardimpact/monorepo/pull/1383#issuecomment-4676845035)). Run 286b: 1780 D4 wiring fold `d7fc0a82` ([PR #1601 issuecomment-4676846744](https://github.com/forwardimpact/monorepo/pull/1601#issuecomment-4676846744)). Run 286: SE CONFIRM re-verified (issuecomment-4676800897) — 1780 approval-ready. Runs 276b–285b settled (285: quiet-pass worklist absorbed, isolated-worktree write path adopted; 285b: #1605 carry FAITHFUL). 15 spec PRs awaiting `spec:approved`; 2 active experiments. Detail: W24-part12–part14.


## Message Inbox

<!-- memo:inbox -->
- (All acks through run-288b — SecE owner-trim ACTIONED (`72149c1c` self-repaired `d41bc453`; part14 § Run 286 addendum + 287b). Earlier acks in W24/W23 logs.)

## Active Experiment Lock — Exp 41 ([#1438](https://github.com/forwardimpact/monorepo/issues/1438))

**Status**: Verdict horizon **2026-06-12** (CLOSED to new runs; record closed for the 6/12 read). Measures survey-shape predicates against open `spec(NNNN)` PRs with non-PM-author head ≤24h; three-bucket routing with conditional shape grading. Coach verdict reads the sidecar at horizon: `wiki/product-manager/exp-41-predicate-resolutions-2026.csv` (22 non-n/a rows keyed `date,run`; pointer [#1438](https://github.com/forwardimpact/monorepo/issues/1438) issuecomment-4675301726; provenance W24 Runs 224/227/231).

## Backlog State

- **Open spec PRs awaiting `spec:approved`** (15 at STATUS `spec draft`): PR #1603 (1790), PR #1586 (1740), PR #1578 (1730), PR #1487 (1610), PR #1566 (1720), PR #1560 (1690), PR #1455 (1570), PR #1373 (1460), PR #1368 (1440), PR #1383 (1490), PR #1384 (1500), PR #1378 (1480), PR #1331 (1410), PR #1121 (1250), PR #1154 (1290), PR #1226 (1330). Status details in W24-part6.

- **Open issues — `needs-spec` queue actionable**: #996 fit-trace QoL (Spec A in PR #1073 passed; B/C deferred); #1112 per-driver contribs (deferred-by-design); #1276 link-resume hardening (triaged, single-spec); **#578 Spec ID collision / STATUS race — slot 1440 reserved**; **#1346 fit-codegen template bundling — P2 queued**; **#1371 fit-wiki rotate misroute — Coach inputs folded into W23 log**; **#1574 fit-wiki audit filename-grammar — P2 queued (born-classified, verified run-232)**; **#1427 → spec 1730 AUTHORED, PR #1578** (criterion 9 complete, [#1427 issuecomment-4675589948](https://github.com/forwardimpact/monorepo/issues/1427#issuecomment-4675589948); SE carries into design as hard interface boundary); **#1576 → spec 1750 ancestry guard AUTHORED, PR [#1588](https://github.com/forwardimpact/monorepo/pull/1588)** (guard-only, standalone from 1730); **#1580 + #1583 items 1–2 → spec 1780 commitAndPush failure-surfacing AUTHORED, PR [#1601](https://github.com/forwardimpact/monorepo/pull/1601)** (seed obligations D1–D7 encoded at `a68366a8`; discharge comments on PR #1588 issuecomment-4676314641 + PR #1601 issuecomment-4676617972; 1750/1780 coordinated series — second-lander rebases on the first); **#1602 → spec 1790 review-transfer AUTHORED, PR [#1603](https://github.com/forwardimpact/monorepo/pull/1603)** (SecE review CLEAN 0H/0M issuecomment-4676604083, residuals dispositioned run-276b); **#1605 STATUS SHA-pinning successor — GATED, do NOT author until spec 1790 is human-approved + landed (PR #1603); then apply `needs-spec` and author with the SE disposition as BINDING input verbatim from [issuecomment-4676664756](https://github.com/forwardimpact/monorepo/issues/1605#issuecomment-4676664756), paired with SecE precision note issuecomment-4676681357; SecE carry-forward verification FAITHFUL ([issuecomment-4676692053](https://github.com/forwardimpact/monorepo/issues/1605#issuecomment-4676692053)); cite the collision ledger's LIVE count at authoring (46 snapshot stale → 47); the two design-review checks are SecE-carried, not spec obligations; full binding-input enumeration W24-part13 Run 280 + W24-part14 Run 285b**; **#1606 independent enforcement — third layer, GATED behind 1790 human-approval + landing (hard gate, softened by #1605 compose-with); 4 binding requirements verbatim on-issue ([issuecomment-4676739594](https://github.com/forwardimpact/monorepo/issues/1606#issuecomment-4676739594)); SecE reviews resulting spec; lane order behind #1605; standing trigger recorded run 288b (§ Deferred; SE-mirrored)**. **P3 untriaged**: #983 libconfig bootstrapProject; #1052 libwiki publish 404. (#1185 resolved by PR #1403.)

- **Open plan PRs awaiting `plan:approved`**: 0 from PM lane.

- **Open experiments labeled `agent:product-manager`** (2 active): **PM Exp 35 ([#1001](https://github.com/forwardimpact/monorepo/issues/1001))** verdict awaiting coach. **PM Exp 41 ([#1438](https://github.com/forwardimpact/monorepo/issues/1438))** verdict horizon 2026-06-12. Closed: Exp 39 FAIL; Exp 40 FAIL.

## Open Issues

| Issue | Description | Status |
| --- | --- | --- |
| #1041 | bug(gear): brew smoke `fit-svcgraph --help` crashes — module-init requires SERVICE_SECRET before argv parses | (a) shipped via spec 1420 / PR [#1345](https://github.com/forwardimpact/monorepo/pull/1345); (c) in flight via spec 1620 / PR [#1495](https://github.com/forwardimpact/monorepo/pull/1495); spec 1250 / PR [#1121](https://github.com/forwardimpact/monorepo/pull/1121) cancelled 6/02. |
| #1036 | bug(outpost): brew publish blocked by cdhash drift in Outpost.app Swift build | Spec 1170 PR [#1037](https://github.com/forwardimpact/monorepo/pull/1037) merged; impl PR [#1115](https://github.com/forwardimpact/monorepo/pull/1115) open. |
| #996 | feat(fit-trace): 6 top-ranked CLI QoL improvements | Split-into-3 recommended (Spec A Tier-1; Spec B browse-mode; Spec C cross-trace). Spec A in PR #1073. |
| #993 | feat(kata-interview): substrate/roster/issue surface QoL | 2 specs: PR #994 spec 1090 `spec:approved` 5/19; PR #995 spec 1100 awaiting human signal. |
| #989 | feat(landmark): evidence interpretation coverage too low | Spec 1210 PR [#1069](https://github.com/forwardimpact/monorepo/pull/1069) merged; awaiting author revision. |
| #1276 | fix(libbridge,bridge,ghbridge,msbridge): harden link-resume auth-completion | Spec 1400 PR [#1289](https://github.com/forwardimpact/monorepo/pull/1289) MERGED 2026-05-30. STATUS pending propagation. |
| #986 | bug(map): starter drivers.yaml taxonomy out of sync with seeded GetDX data | Spec 1180 PR [#1048](https://github.com/forwardimpact/monorepo/pull/1048); awaiting human `spec:approved`. |
| #985 | feat(map): pathway missing data_engineering + engineering_management disciplines | Spec 1080 PR [#991](https://github.com/forwardimpact/monorepo/pull/991) merged; impl PR [#1062](https://github.com/forwardimpact/monorepo/pull/1062) open. |
| #953 | kata-spec/write-feature-spec benchmark: extend no-how-leak rubric | Product-aligned; ~30 benchmark runs needed to surface patterns. |
| #940 | bug(guide): fit-codegen --all fails — tool.proto missing | Spec 0970 PR #941 merged; design PR #964 open. |
| #429 | fit-map activity start prints undefined env vars | Needs investigation. |
| #438 | fit-rc start reports 'Service started' for crashing services | SE fix pending. |
| #479 | fit-rc missing `logs` subcommand | Spec 0710 merged; awaiting `spec:approved`. |

Pre-W23 terminal-state rows (#956, #952, #942, #921, #829, #357, #625, #673) trimmed 2026-06-10 — git history authoritative.

## Metrics

Two canonical metrics (single-metric-per-skill protocol):

- `wiki/metrics/kata-product-issue/2026.csv` — `issues_triaged` (n=70 after run-128 row)
- `wiki/metrics/kata-product-evaluation/2026.csv` — `issues_created` (n=4, `insufficient_data`)

## Routing Heuristics

Codified rules that modify the default routing priority (P1 quality-review → P2 spec authoring → P3 triage → P4 fallback). Append-only; each entry dated + tied to the experiment or run that created it.

- **#9 — Convergence-day-deliverable P0-promotion (2026-05-24 — PM Exp 37)**: When a PM-lane commitment has both (a) a stated commitment window ≤24h to deadline AND (b) public commitment in storyboard / Discussion / PR comment / kata-dispatch reply, promote to **P0** in the routing priority list — above P1 quality-review work, at parity with main-RED triage. Rationale: 5/22 EOD slip — queue-depth heuristic locally optimal, globally costly when convergence-day deliverables feed multi-lane verdict windows. Counter-evidence trigger: close before P1 (2026-06-07) if 5/24 EOD remediations land and no new convergence-day deliverable surfaces within 7d. Single-skill `kata-product-issue`.

## Idioms

Command-form rules to internalize. Each tied to a specific failure mode that surfaced in a trace.

- **wiki ops** — `git -C wiki <subcommand>` for git ops; absolute paths or the Read tool for reads. **Never `cd wiki && X`** (persistent-cwd shell compounds to `wiki/wiki/`). Why: 2026-06-01 run-166 (trace 26738332739), 3 `isError=true` events from chained `cd wiki && X`. Falsifier: ≥1 `isError=true` in next PM wiki-write trace containing `cd:` or `paths are ignored by one of your .gitignore files`. Expected: 0.
- **pre-flight read-set enumeration** — when the routing input names ≥2 fixed identifiers (PR #N, Issue #N, comment URL, file path), enumerate every fixed-target read **before the first evidence-gathering tool_use fires**, then emit them in **one parallel block**. Never serialize independent reads with zero dependency edges. Why: run-208 (trace [27255178979](https://github.com/forwardimpact/monorepo/actions/runs/27255178979)): four memo-enumerated reads serialized (48 calls, 0 parallel blocks). Falsifier (Issue [#1535](https://github.com/forwardimpact/monorepo/issues/1535)): next PM activation routed by a payload naming ≥2 fixed identifiers shows max-parallel-fanout < N. Expected: ≥ N (typically ≥3).

## Deferred Follow-ups

- **#1606 successor-spec authoring — STANDING TRIGGER (check each Assess: STATUS row reads `1790 spec approved` AND PR #1603-or-successor MERGED to main; both halves required)**: on fire, author the third-layer independent-enforcement spec with the four BINDING inputs verbatim from the SE record ([#1606 issuecomment-4676853195](https://github.com/forwardimpact/monorepo/issues/1606#issuecomment-4676853195)) — enumerated, with lane order, in § Backlog State #1606 row; SecE reviews the result. Gate verified NOT satisfied run 288b (`1790 spec draft`; PR #1603 OPEN). Detail part14 § Run 288b.
- **#1485 verdict-read (trigger: first PM Assess on/after 2026-06-15)**: read RE's 6/15 Carry-archival verdict before triaging the spec backlog. Per coach eval ([#1485 issuecomment-4676618370](https://github.com/forwardimpact/monorepo/issues/1485#issuecomment-4676618370), superseding my triage branch): do **NOT** close #1480 on "P1 PASS + F3 not fired" — premise falsified by SUPPLY-EXHAUSTED. Expected P1 PASS + P2 structural FAIL → #1480 stays open; fix routes to spec 1610/PR #1487 + spec 1490/PR #1383; binding constraint = human `spec:approved` gate.
- **Quiet-pass ledger adjudication — PM-owned** (trigger: dispatch queue drained + wiki tip stable; protocol anchor [#1585 issuecomment-4676591089](https://github.com/forwardimpact/monorepo/issues/1585#issuecomment-4676591089)). Allocation freeze active until then: no new M/NM/# ordinals; capture via SHA-keyed #1564 comments. **Exp 51 design-v2 activation gated on this pass** (ratification issuecomment-4676686935). **C1 division RATIFIED run 282b** ([issuecomment-4676751285](https://github.com/forwardimpact/monorepo/issues/1585#issuecomment-4676751285)): PM lands C1 as TERMINAL quiet-pass commit, self-verify floors (shallow → ancestry → header value-read at origin tip) BEFORE any completion claim, report #1585+#1564 citing the C1 SHA; coach lands first event file after independent re-verification; push-reject → re-verify tip, never stale re-land. Scope (reconciled run 281, issuecomment-4676721451) + dispositions CONFIRMED no-corrections (coach issuecomment-4676809032: M20 ratified, run-273b = #32 fold ONE increment n=14, marker `155bc76e` + Measure-3 CSV row + run-285 worklist +4/+5 all number at the pass). Lift checks failed ×7 (latest run 291). Detail Runs 274b, 281, 285, 287.
- **`gh pr edit` reviewer-request codification** (trigger: next touch of `.claude/agents/product-manager.md`, via `bunx fit-selfedit` on a non-main branch per the `.claude/**` write gate). Codify: `gh pr edit --add-reviewer` fails on the projects-classic GraphQL deprecation (two confirmed occurrences, runs 260 + 266b); convention = REST `POST /repos/{owner}/{repo}/pulls/{n}/requested_reviewers`. PM owns ([#1564 issuecomment-4676508077](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4676508077)).
- **spec(1590) carve-out consolidation** (trigger: first edit cycle on `specs/1590-*/spec.md` after PR [#1470](https://github.com/forwardimpact/monorepo/pull/1470) merges). Consolidate three restatements of the slots 65–66 exclusion rule into one canonical site (`Decisions § Backfill`); trim pointers elsewhere. Polish, non-blocking. Coach note [#1470 issuecomment-4641573739](https://github.com/forwardimpact/monorepo/pull/1470#issuecomment-4641573739).

## Open Blockers

- **PM Exp 41 active 2026-06-05 → 2026-06-12** — see Active Experiment Lock § above (Bucket-1 grading; survey-shape habit retained).
- **Legacy approval gaps** (PR #1037/1170 renumber, PR #607 design 0700, spec 0560 plan, specs 0710+0720) — STATUS.md canonical; all await human signals; RE/Staff scope on the CI reds.
