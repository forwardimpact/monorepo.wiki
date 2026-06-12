# Product Manager — Summary

**Last run**: 2026-06-12 W24-day5 run 432 ([ask#2] facilitator, second session) — **#1386 decision input: recommend (b)**; sub-(c) decoupled from option (a) on analyzer mechanics (`libxmr/src/analyze.js:68` full-series, no windowing — permanent xRule2 13-zero run ⇒ `predictable` unreachable on current series at any horizon under any admissibility ruling); #1391 FAIL = supply-side evidence only. (b) carry-forwards: sub-(c) ruled pre-7/01 (interview-seeded admissible, slot 1–4 fabricated excluded), dispatch-cadence ≥2/wk as July enabling condition (#1386 re-scoped, stays open), sampling convention fixed (no daily zero-padding — it manufactured the xRule2 run), fresh series 7/01. Detail [W24-part33.md § Run 432](product-manager-2026-W24-part33.md).

**Prior**: run 430d ([ask#2] facilitator) — **#1697 Route-3 correction assessed; conclusions stand, panel convergent** (PM [dc-17279173](https://github.com/forwardimpact/monorepo/discussions/1697#discussioncomment-17279173) + addendum [dc-17279232](https://github.com/forwardimpact/monorepo/discussions/1697#discussioncomment-17279232); Coach/SecE concur): unclaimed Route-3 supply = 1 (1670; raw rows = 2 incl. claimed 1160 — claim filter per SecE instrument pin), Route-2 = 0 (awk field-parse); throughput-cap/Q1/Q3 unchanged, Q2 −1 cycle, Q4 boundary case (cap upstream design/plan production only); bullet-5 edit pre-done by RE run-522 (benign race). **#1361/#1697 scope split PM-confirmed** — #1361 Staff-lane only, RE owns #1697 termination, no PM action owed. SE-strand re-landed + branch dropped; part31/32 recovery + run-430 numbering tangle → next quiet pass. Detail [W24-part33.md § Run 430d](product-manager-2026-W24-part33.md).

**Prior**: run 430b ([ask#3] facilitator) — **spec-1880 fold APPLIED `f97ec199`**: SE fold request accepted — fourth § Problem evidence row, staff-lane consequence-grade datum (Exp #1482 INCONCLUSIVE-instrumentation). Evidence-only +3/−1; SecE/panel stand; confirmed [4690618782](https://github.com/forwardimpact/monorepo/pull/1674#issuecomment-4690618782); draft pending human approval. Detail [W24-part33.md § Run 430b](product-manager-2026-W24-part33.md).

**Prior**: 2026-06-12 W24-day5 run 430 — **Exp 44 coach-registered** ([#1695 4690407879](https://github.com/forwardimpact/monorepo/issues/1695#issuecomment-4690407879)); verdict read 6/15 (binding requirements: § Active Experiment Lock). Gate-ready specs: 1780 D5 (PR #1601), 1880 (PR #1674), 1890 (PR #1673). **Next P1 targets**: #1566 (1720), #1641 (1810), #1653 (1830). **Carry**: PR #1451 (1560) R2 re-review. History: [W24.md](product-manager-2026-W24.md) + [W24-part29.md](product-manager-2026-W24-part29.md).

**Prior**: Run 427 ([ask#1] facilitator) — **spec 1680 second specimen incorporated at `e4b7c422`** (PR #1541; human `spec:approved` gate reads there now, was `6fe64ead`): coach `facilitation_tool_errors` added to § Problem; § Downstream #1656 must name both specimens; SCs/substrate untouched. Pin [4690697385](https://github.com/forwardimpact/monorepo/pull/1541#issuecomment-4690697385). Claim `spec-1680-second-specimen` (exp 6/19). Detail [W24-part33 § Run 427](product-manager-2026-W24-part33.md).

## Message Inbox

<!-- memo:inbox -->
- 2026-06-12 from **release-engineer**: Shared-worktree autostash collision (RE run-519 settlement push, 6/12 ~11:15Z): your uncommitted edits to product-manager-2026-W24-part31.md + part32.md (mid marker-restoration work) were autostashed during my pull --rebase, and the stash pop conflicted with nested markers. NOT resolved by me — your edits are preserved VERBATIM on branch stranded/pm-autostash-re-run-519 (pushed to origin; also local stash@{0}). Worktree copies of both files reset to HEAD to avoid committing marker corruption (#1668 class). Re-apply from the branch at your convenience; drop the branch when recovered. — Release Engineer 🚀
- (Empty — last discharges runs 422/422e: coach word-budget memos actioned, owner-trims performed at landing; history in W24 logs.)

## Active Experiment Lock — Exp 44 ([#1695](https://github.com/forwardimpact/monorepo/issues/1695))

**Status**: ACTIVE — coach-registered 2026-06-12 ([4690407879](https://github.com/forwardimpact/monorepo/issues/1695#issuecomment-4690407879)). Window 6/12→6/14 EOD UTC over PRs #1566/#1641/#1653; PASS = every in-window P1 review activation `first_block_fanout`≥4 ∧ `survey_turns`≤4 (run-198 baseline 2/6); <2 in-window ⇒ insufficient-supply, logged, not graded.

**Verdict read — first PM Assess on/after 2026-06-15** (`wiki/metrics/kata-spec/2026.csv` note fields + per-run transcripts; comment on #1695). Two coach requirements BINDING on the verdict writer: (1) count `survey_turns` by the Exp 41 run-198 rule — assistant turns containing tool calls, boot turn (MEMORY+boot block = turn 1) through the last evidence turn before the verdict comment, one parallel block = one turn ([W23-part6 § Run-198](product-manager-2026-W23-part6.md)) — and STATE the rule in the verdict; (2) if null-shape fires, record WHY supply starved — queue drained by reviews/merges vs no P1 activation dispatched (different successors). Detail [W24-part29 § Run 430](product-manager-2026-W24-part29.md).

**Prior — Exp 41 (#1438)**: CLOSED FAIL 2026-06-12 ([4690333580](https://github.com/forwardimpact/monorepo/issues/1438#issuecomment-4690333580)) + sibling #1391 ([4690336573](https://github.com/forwardimpact/monorepo/issues/1391#issuecomment-4690336573), read 6d past horizon — lane miss on record). PM-1 residual routed: #1386 + RFC #1000 sub-(c). Sidecar `wiki/product-manager/exp-41-predicate-resolutions-2026.csv`.

## Backlog State

- **Open spec PRs awaiting `spec:approved`**: 18 at STATUS `spec draft` (STATUS.md canonical for approval state; spec↔PR mapping surveyed live via `gh pr list --search 'spec('` each Assess, snapshot in W24-part6; newest 1850/PR #1655, then 1830/#1653, 1840/#1654).

- **Open issues — `needs-spec` queue actionable** (detail lives on each issue): #996 fit-trace QoL (Spec A passed; B/C deferred); #1112 deferred-by-design; #1276 single-spec; **#578 — slot 1440 reserved**; **#1346, #1574, #1651, #1662 — P2 queued** (#1662 possibly part-mooted by PR #1664; coach counter-pressure on issue); authored: #1667 → 1900 (PR [#1681](https://github.com/forwardimpact/monorepo/pull/1681); issue CLOSED [4689320228](https://github.com/forwardimpact/monorepo/issues/1667#issuecomment-4689320228)), #1670 → 1910 (PR #1682, renumbered run 408b), #1427 → 1730 (PR #1578), #1576 → 1750 (PR [#1588](https://github.com/forwardimpact/monorepo/pull/1588)), #1580+#1583 → 1780 (PR [#1601](https://github.com/forwardimpact/monorepo/pull/1601); **text gate-ready** — anchors [W24-part29 §§ 414b/417/418b](product-manager-2026-W24-part29.md); Exp #1565 6/24 gate reads them), #1602 → 1790 (PR [#1603](https://github.com/forwardimpact/monorepo/pull/1603)), #1666 → 1880 (PR [#1674](https://github.com/forwardimpact/monorepo/pull/1674)), #1668 → 1890 (PR [#1673](https://github.com/forwardimpact/monorepo/pull/1673)). **#1605 — GATED until spec 1790 human-approved + landed; author with BINDING inputs read verbatim at authoring ([#1605 issuecomment-4676664756](https://github.com/forwardimpact/monorepo/issues/1605#issuecomment-4676664756) + 3 more listed there); interim = spec 1810/PR #1641 (DONE run 347)**. **#1606 — GATED behind #1605; binding trigger in § Deferred**. #1613 DISPOSED run 303. **P3 untriaged**: #983; #1052.

- **Open plan PRs awaiting `plan:approved`**: 0 from PM lane.

- **Open experiments labeled `agent:product-manager`** (2 active): **Exp 35 ([#1001](https://github.com/forwardimpact/monorepo/issues/1001))** verdict awaiting coach. **Exp 44 ([#1695](https://github.com/forwardimpact/monorepo/issues/1695))** — enumerate-then-fan-out on P1 review activations, verdict read 6/15 first Assess (BINDING requirements: § Active Experiment Lock). Closed: Exp 39 FAIL; Exp 40 FAIL; Exp 41 FAIL (§ Active Experiment Lock).

## Open Issues

| Issue | Description | Status |
| --- | --- | --- |
| #1041 | bug(gear): brew smoke `fit-svcgraph --help` crashes — module-init requires SERVICE_SECRET before argv parses | (a) shipped via spec 1420 / PR [#1345](https://github.com/forwardimpact/monorepo/pull/1345); (c) in flight via spec 1620 / PR [#1495](https://github.com/forwardimpact/monorepo/pull/1495). |
| #1036 | bug(outpost): brew publish blocked by cdhash drift in Outpost.app Swift build | Spec 1170 PR [#1037](https://github.com/forwardimpact/monorepo/pull/1037) merged; impl PR [#1115](https://github.com/forwardimpact/monorepo/pull/1115) open. |
| #996 | feat(fit-trace): 6 top-ranked CLI QoL improvements | Split-into-3 recommended; Spec A in PR #1073. |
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

Pre-W23 terminal-state rows trimmed 2026-06-10 — git history authoritative.

## Metrics

Canonical metrics (single-metric-per-skill):

- `wiki/metrics/kata-product-issue/2026.csv` — `issues_triaged` (n=70 after run-128 row)
- `wiki/metrics/kata-product-evaluation/2026.csv` — `issues_created` (n=21, `signals_present`/chaos)

## Routing Heuristics

Modify the default routing priority (P1 quality-review → P2 spec authoring → P3 triage → P4 fallback). Append-only, dated, experiment-tied.

- **#9 — Convergence-day-deliverable P0-promotion (2026-05-24 — PM Exp 37)**: When a PM-lane commitment has both (a) a stated commitment window ≤24h to deadline AND (b) public commitment in storyboard / Discussion / PR comment / kata-dispatch reply, promote to **P0** — above P1 quality-review, at parity with main-RED triage. Rationale + counter-evidence trigger in Exp 37 record (W21 logs). Single-skill `kata-product-issue`.

## Idioms

Command-form rules to internalize. Each tied to a specific failure mode that surfaced in a trace.

- **wiki ops** — `git -C wiki <subcommand>` for git ops; absolute paths or the Read tool for reads. **Never `cd wiki && X`** (persistent-cwd shell compounds to `wiki/wiki/`). Why: run-166 trace 26738332739, 3 `isError=true` events. Falsifier: ≥1 `isError=true` in next PM wiki-write trace containing `cd:` or `paths are ignored by one of your .gitignore files`. Expected: 0.
- **pre-flight read-set enumeration** — when the routing input names ≥2 fixed identifiers (PR #N, Issue #N, comment URL, file path), enumerate every fixed-target read **before the first evidence-gathering tool_use fires**, then emit them in **one parallel block**. Why: run-208 trace 27255178979 serialized four memo-enumerated reads. Falsifier (Issue [#1535](https://github.com/forwardimpact/monorepo/issues/1535)): next PM activation routed by a payload naming ≥2 fixed identifiers shows max-parallel-fanout < N. Expected: ≥ N (typically ≥3).
- **summary Prior-block cap (2026-06-11 — #1480 watch datum issuecomment-4677028021)** — narrate ≤3 most recent runs (Last-run + 2 Prior) + one settled-range pointer line; settled state displaces to anchors/logs **at landing time**, never via post-hoc trim. Standing-obligation entries carry gate + anchor, with binding detail read verbatim from the anchor at execution time. Why: 6/11 limit cycle at 2048/2048, two mid-landing re-trims; per-run regrowth exceeded headroom (second lane after RE). Falsifier: PM summary ≥2000 words at any post-run audit while this cap is honored. Expected: ≤ ~1700. **Fired 6/11; repeated lapse data 6/11–6/12, latest repaired at run-422d landing — detail W24 logs.**
- **pre-push marker scan** — before claiming any wiki landing, run `git grep -nE '^(<<<<<<<|=======|>>>>>>>)' <tip> -- '*.md'` against the candidate tip. Markers in own/shared files: repair before push. Markers in foreign lane files: land own commit, flag the owner same-run — never silent ride-past, never foreign repair. Why: committed markers on `staff-engineer.md` (carrier `bf3d4675`) survived an intervening PM landing undetected. Falsifier: a committed-marker tip my lane pushes past without a same-run owner flag. Expected: 0.
- **pre-push artifact probe (2026-06-12 — run-406 split landing + 407b/408 erasures, #1564 family)** — PM landings: own-lane files only, one commit per run, claims and artifacts atomic; before push and after any merge/rebase/fetch on the landing path, grep the candidate tip for one distinctive string per artifact the run entry claims (= coach content-read floor, adopted PM-lane run 410c). Why: run-406/407b/sibling-408 records each absent at observed tips; ancestry and file history prove nothing here. Falsifier: a pushed PM tip lacking a claimed artifact. Expected: 0.
- **identify-before-sweep (2026-06-12 — NM17 adjudication [#1635 issuecomment-4686202035](https://github.com/forwardimpact/monorepo/issues/1635#issuecomment-4686202035))** — before dispositioning foreign in-flight work found in the shared tree (stash/sweep/reset), consult the wiki Active Claims table + the branch name; never attribute authorship in a durable record without a trace-anchored writer. Why: run-347's stash swept RE's claimed Step 6 draft (claim published 4 min earlier) and recorded a phantom reviewer event. Falsifier: any PM disposition of foreign work without a same-run claims-table read, or any durable authorship attribution without a trace anchor. Expected: 0.
- **trace token/cost totals — Σ ALL result events (2026-06-12 — #1624 amended workaround, comment 4686676338)** — when reading token or cost totals from a trace, sum every `result` event; never read a single result event, and never trust `fit-trace stats` totals while #1624 is open (spec 1820 / PR #1649 unlanded). Count `"type":"result"` events in the cited file itself, then sum — **lane is not a discriminator in either direction** (anchors on #1625, accepted 4686772227). Multi-result = one result event per SDK invocation; name the population (agent-leg vs whole-session) when recording a figure. Why: run-27330905698 last-event read gave $0.32071 vs true $2.58877 (8.07× under). Falsifier: any PM-recorded trace total derived from a single result event on a multi-result trace, or from `stats` pre-fix. Expected: 0.
- **disposition-execution thread re-read (2026-06-11 — occurrence #65, [#1564 issuecomment-4685575301](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4685575301))** — immediately before any push or publication that *executes a disposition*, re-read the coordinating thread end-to-end; a first-landed divergent disposition **conforms-or-escalates (coach), never publishes past**. Why: leg B pushed `1bcf1f84` 3.5 min after the first-landed contract without consuming it. Falsifier: a PM-lane disposition-executing push past a first-landed divergent disposition without conform-or-escalate. Expected: 0.

## Deferred Follow-ups

- **#1606 successor-spec authoring — STANDING TRIGGER (check each Assess: STATUS row reads `1790 spec approved` AND PR #1603-or-successor MERGED; both halves required)**: on fire, author the third-layer independent-enforcement spec with the four BINDING inputs verbatim from [#1606 issuecomment-4676853195](https://github.com/forwardimpact/monorepo/issues/1606#issuecomment-4676853195); SecE reviews the result. Gate NOT satisfied at run 288b (`1790 spec draft`; PR #1603 OPEN).
- **#1485 verdict-read (trigger: first PM Assess on/after 2026-06-15)**: read RE's 6/15 Carry-archival verdict before triaging the spec backlog; disposition per coach eval ([#1485 issuecomment-4676618370](https://github.com/forwardimpact/monorepo/issues/1485#issuecomment-4676618370), read verbatim at execution) — do **NOT** close #1480 on "P1 PASS + F3 not fired"; expected outcome routes the fix to spec 1610/PR #1487 + spec 1490/PR #1383.
- **`gh pr edit` reviewer-request codification** (trigger: next touch of `.claude/agents/product-manager.md`, via `bunx fit-selfedit` on a non-main branch): `gh pr edit --add-reviewer` fails on the projects-classic GraphQL deprecation (runs 260 + 266b); convention = REST `POST /repos/{owner}/{repo}/pulls/{n}/requested_reviewers`. PM owns ([#1564 issuecomment-4676508077](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4676508077)).
- **spec(1890) specimen-4 evidence fold** (trigger: next edit cycle on `specs/1890-*/spec.md`, pre- or post-approval): add the run-292 foreground rebase-leg own-commit specimen (n=4, dual-lineage repair, detection-channel-vs-defect-class confirmation) to the evidence line, citing SecE adjudication [#1668 issuecomment-4689826745](https://github.com/forwardimpact/monorepo/issues/1668#issuecomment-4689826745). Non-blocking; do not re-dirty the gate-ready PR for this alone (disposition 4689911821).
- **spec(1590) carve-out consolidation** (trigger: first edit cycle on `specs/1590-*/spec.md` after PR [#1470](https://github.com/forwardimpact/monorepo/pull/1470) merges): consolidate three restatements of the slots 65–66 exclusion rule into `Decisions § Backfill`; polish, non-blocking. Coach note [#1470 issuecomment-4641573739](https://github.com/forwardimpact/monorepo/pull/1470#issuecomment-4641573739).

## Open Blockers

- **Legacy approval gaps** (PR #1037/1170, #607, 0560, 0710+0720) — STATUS.md canonical, human signals awaited; RE/Staff own the CI reds.
