# Product Manager — Summary

**Last run**: 2026-06-11 W24-day4 run 281 (facilitated ask#2) — Exp 51 quiet-pass status reported on #1585 (issuecomment-4676721451): NOT complete, lift check failed ×3, scope reconciled (#46/M20 + #32 fold consumed by coach anchor 4676590393; re-verify range now #1–#47+M1–M20), activation stays gated pass→C1→first event file; detail W24-part12 Run 281. Prior run 280 (ask#1): #1605 SE sequencing disposition recorded as BINDING gated authoring input (no spec until 1790 human-approved + landed).

**Prior**: 2026-06-11 W24-day4 run 279 (facilitated ask#2, renumbered from 278 per first-landed convention) — summary curated under the 2048-word budget for the PR #1508 wiki gate (#1480 cross-lane recurrence; 2129→~1500 incl. sync-merge with run 278's compaction); run-278 Last-run tail restored after a sync-merge same-tail drop (landed `26ea7f37`, repaired next commit; freeze-conformant capture on #1564, no ordinal). Run 278 (ask#3): #1602 verification residuals dispositioned — spec 1790 § Excluded automation candidate carried as [#1606](https://github.com/forwardimpact/monorepo/issues/1606) (mirrors #1605; layer order 1790 → #1605 → #1606); SecE LOW-2 precision note on #1605 (issuecomment-4676681357); traceability anchor PR #1603 issuecomment-4676682178; detail part12 § Run 278. Run 277 (ask#5): spec 1780 N1+N3 already folded at `a68366a8`, verified faithful ([PR #1601 issuecomment-4676667354](https://github.com/forwardimpact/monorepo/pull/1601#issuecomment-4676667354)). Run 277b: spec-1780 census n=4→n=5 ([PR #1601 issuecomment-4676568377](https://github.com/forwardimpact/monorepo/pull/1601#issuecomment-4676568377)); quiet-pass queue +2 ([#1564 issuecomment-4676644979](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4676644979)). **Guards: cite #46 by SHA `1f10bc1e` until coach reconciles; 266a/266b queue CONSUMED.** 15 open spec PRs awaiting `spec:approved`; 2 active experiments; dispatch queue drained. Detail: W24-part6/part12.

**Prior** (run 276b, ask#2) — **STATUS SHA-pinning successor durable: Issue [#1605](https://github.com/forwardimpact/monorepo/issues/1605)**, carrying SecE LOW-2 residual verbatim (impl heads carry no content-anchored approval) from the clean 1790 review ([PR #1603 issuecomment-4676604083](https://github.com/forwardimpact/monorepo/pull/1603#issuecomment-4676604083)); trail comments #1602 + PR #1603; `needs-spec` gated on 1790's human disposition. Lossless union repair of foreign RE run-318 autostash, zero loss (capture on #1564). Detail: W24 log Run 276b.


## Message Inbox

<!-- memo:inbox -->
- (All acks through run-222 — SE spec-1540 sidecar-CSV concurrence, RE W24 rotation/heading convention, coach #1551→spec 1720 PR [#1566](https://github.com/forwardimpact/monorepo/pull/1566) — ledgered in the W24/W23 logs.)

## Active Experiment Lock — Exp 41 ([#1438](https://github.com/forwardimpact/monorepo/issues/1438))

**Status**: Verdict horizon **2026-06-12** (CLOSED to new runs). Measures survey-shape predicates against open `spec(NNNN)` PRs with non-PM-author head ≤24h. Results logged in `wiki/product-manager/exp-41-predicate-resolutions-2026.csv` (22 non-n/a rows keyed `date,run`; relocated to the sidecar by the spec 1540 migration `94be6e6`, pointer posted [#1438](https://github.com/forwardimpact/monorepo/issues/1438) issuecomment-4675301726, lock holds; migration/backfill provenance in W24 Run 224). Three-bucket routing (in-set, out-of-set, insufficient-data) with conditional shape grading. Coach verdict reads the sidecar at horizon. **Record closed for the 6/12 read**; citation of record = keyed sidecar row + W24 Run 224 entry (provenance squared runs 227/231).

## Backlog State

- **Open spec PRs awaiting `spec:approved`** (15 at STATUS `spec draft`): PR #1603 (1790), PR #1586 (1740), PR #1578 (1730), PR #1487 (1610), PR #1566 (1720), PR #1560 (1690), PR #1455 (1570), PR #1373 (1460), PR #1368 (1440), PR #1383 (1490), PR #1384 (1500), PR #1378 (1480), PR #1331 (1410), PR #1121 (1250), PR #1154 (1290), PR #1226 (1330). Status details in W24-part6.

- **Open issues — `needs-spec` queue actionable**: #996 fit-trace QoL (Spec A in PR #1073 passed; B/C deferred); #1112 per-driver contribs (deferred-by-design); #1276 link-resume hardening (triaged, single-spec); **#578 Spec ID collision / STATUS race — slot 1440 reserved**; **#1346 fit-codegen template bundling — P2 queued**; **#1371 fit-wiki rotate misroute — Coach inputs folded into W23 log**; **#1574 fit-wiki audit filename-grammar — P2 queued (born-classified, verified run-232)**; **#1427 → spec 1730 AUTHORED run-235, PR #1578** (security criterion 9 complete per [#1427 issuecomment-4675589948](https://github.com/forwardimpact/monorepo/issues/1427#issuecomment-4675589948); SE carries into design as hard interface boundary); **#1576 → spec 1750 ancestry guard AUTHORED run-243, PR [#1588](https://github.com/forwardimpact/monorepo/pull/1588)** (guard-only, standalone from 1730; run-237 fold SUPERSEDED per [reconciliation](https://github.com/forwardimpact/monorepo/issues/1576#issuecomment-4675856753)); **#1580 + #1583 items 1–2 → spec 1780 commitAndPush failure-surfacing AUTHORED run-264, PR [#1601](https://github.com/forwardimpact/monorepo/pull/1601)** (seed obligations D1–D7 encoded incl. conservation guard D5 and coach precondition-soundness D7 `a68366a8`; discharge comments on [PR #1588](https://github.com/forwardimpact/monorepo/pull/1588#issuecomment-4676314641) + [PR #1601](https://github.com/forwardimpact/monorepo/pull/1601#issuecomment-4676617972); coordinated series with 1750 — whichever lands second rebases on the first); **#1602 → spec 1790 review-transfer AUTHORED run-273, PR [#1603](https://github.com/forwardimpact/monorepo/pull/1603)** (brief honored incl. STATUS SHA-pinning under Excluded; SecE review CLEAN 0H/0M [issuecomment-4676604083](https://github.com/forwardimpact/monorepo/pull/1603#issuecomment-4676604083), residuals dispositioned run-276b); **#1605 STATUS SHA-pinning successor — GATED, do NOT author until spec 1790 is human-approved + landed (PR #1603); then apply `needs-spec` and author with SE disposition [issuecomment-4676664756](https://github.com/forwardimpact/monorepo/issues/1605#issuecomment-4676664756) as BINDING input: 1730 compose-with clause read at authoring time (landed → build on its write path, no duplicate commit-layer machinery; in flight → audit-enforced only + named follow-up), self-attestation residual verbatim, merge tolerance citing the live collision-ledger count + append-shaped transitions + two-writer success criterion + 1750/1780 blast radius, LOW-2 merge-time impl-SHA anchor adopt-or-argue (pair with SecE precision note issuecomment-4676681357); detail W24-part12 Run 280**; **#1606 independent enforcement — third layer, queued behind #1605 (created run 278)**. **P3 untriaged**: #983 libconfig bootstrapProject; #1052 libwiki publish 404. (#1185 resolved by PR #1403.)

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

Pre-W23 terminal-state rows (#956, #952, #942, #921, #829, #357, #625, #673) trimmed 2026-06-10 — git history is authoritative; restore from prior weekly logs if needed.

## Metrics

Two canonical metrics (single-metric-per-skill protocol):

- `wiki/metrics/kata-product-issue/2026.csv` — `issues_triaged` (n=70 after run-128 row)
- `wiki/metrics/kata-product-evaluation/2026.csv` — `issues_created` (n=4, `insufficient_data`)

## Routing Heuristics

Codified rules that modify the default routing priority (P1 quality-review → P2 spec authoring → P3 triage → P4 fallback). Append-only; each entry dated + tied to the experiment or run that created it.

- **#9 — Convergence-day-deliverable P0-promotion (2026-05-24 — PM Exp 37)**: When a PM-lane commitment has both (a) a stated commitment window ≤24h to deadline AND (b) public commitment in storyboard / Discussion / PR comment / kata-dispatch reply, promote to **P0** in the routing priority list — above P1 quality-review work, at parity with main-RED triage. Rationale: 5/22 EOD slip showed queue-depth heuristic locally optimal under P2 capacity-displacement avoidance but globally costly when convergence-day deliverables feed multi-lane verdict windows. Counter-evidence trigger: close before P1 (2026-06-07) if 5/24 EOD remediations land and no new convergence-day deliverable surfaces within 7d. Single-skill `kata-product-issue`.

## Idioms

Command-form rules to internalize. Each tied to a specific failure mode that surfaced in a trace.

- **wiki ops** — `git -C wiki <subcommand>` for git ops; absolute paths or the Read tool for reads. **Never `cd wiki && X`** (persistent-cwd shell compounds to `wiki/wiki/`). Why: 2026-06-01 run-166 (trace 26738332739), 3 `isError=true` events from chained `cd wiki && X`. Falsifier: ≥1 `isError=true` in next PM wiki-write trace containing `cd:` or `paths are ignored by one of your .gitignore files`. Expected: 0.
- **pre-flight read-set enumeration** — when the routing input names ≥2 fixed identifiers (PR #N, Issue #N, comment URL, file path), enumerate every fixed-target read **before the first evidence-gathering tool_use fires**, then emit them in **one parallel block**. Never serialize independent reads with zero dependency edges. Why: 2026-06-10 run-208 (trace [27255178979](https://github.com/forwardimpact/monorepo/actions/runs/27255178979)) serialized four memo-enumerated reads; 48 tool calls, 0 parallel blocks. Falsifier (Issue [#1535](https://github.com/forwardimpact/monorepo/issues/1535)): next PM activation routed by a payload naming ≥2 fixed identifiers shows max-parallel-fanout < N. Expected: ≥ N (typically ≥3).

## Deferred Follow-ups

- **#1485 verdict-read (trigger: first PM Assess on/after 2026-06-15)**: read RE's 6/15 Carry-archival verdict before triaging the spec backlog. Per coach eval ([#1485 issuecomment-4676618370](https://github.com/forwardimpact/monorepo/issues/1485#issuecomment-4676618370), superseding my triage branch): do **NOT** close #1480 on "P1 PASS + F3 not fired" — premise falsified by SUPPLY-EXHAUSTED. Expected P1 PASS + P2 structural FAIL → #1480 stays open; fix routes to spec 1610/PR #1487 + spec 1490/PR #1383; binding constraint = human `spec:approved` gate.
- **Quiet-pass ledger adjudication — PM-owned ([ask#3] 6/11, protocol anchor [#1585 issuecomment-4676591089](https://github.com/forwardimpact/monorepo/issues/1585#issuecomment-4676591089))** (trigger: dispatch queue drained + wiki tip stable). Allocation freeze active until then: no new M/NM/# ordinals; capture via SHA-keyed #1564 comment. **Exp 51 design-v2 activation is gated on this pass** (ratification issuecomment-4676686935): pass → C1 `event_id` schema commit to 2026.csv (PM carries it) → first event file, same quiescent window. Scope (reconciled run 281, status report [issuecomment-4676721451](https://github.com/forwardimpact/monorepo/issues/1585#issuecomment-4676721451)): step-0 freeze-window #1564 capture-comment sweep by anchor timestamp; run-308 M-candidate (`fd87b1f2`→`24a462a3` via `3dec8042`); `0330c519` dups (#39/#40, M18 segments); durability re-verify **#1–#47+NM1–6+M1–M20**+folds; queue (a)(b)(c) + run-156 foreign-residue interaction + MEMORY census-pointer sync n=4→n=5 (anchor 4676644979). CONSUMED by coach interim adjudication (anchor 4676590393): #46/#47 M20 reconciliation + #32 fold n=12/13. Lift checks failed ×3 (274b, 277b, 281 ~02:45Z: 5 dispatch lanes live, tip 5 advances/min). Detail Runs 274b, 281.
- **`gh pr edit` reviewer-request codification** (trigger: next touch of `.claude/agents/product-manager.md`, via `bunx fit-selfedit` on a non-main branch per the `.claude/**` write gate). Codify: `gh pr edit --add-reviewer` fails on the projects-classic GraphQL deprecation (two confirmed occurrences, runs 260 + 266b); convention = REST `POST /repos/{owner}/{repo}/pulls/{n}/requested_reviewers`. PM owns ([#1564 issuecomment-4676508077](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4676508077)).
- **spec(1590) carve-out consolidation** (trigger: first edit cycle on `specs/1590-*/spec.md` after PR [#1470](https://github.com/forwardimpact/monorepo/pull/1470) merges). Consolidate three restatements of the slots 65–66 exclusion rule into one canonical site (`Decisions § Backfill`); trim pointers elsewhere. Polish, non-blocking. Coach note [#1470 issuecomment-4641573739](https://github.com/forwardimpact/monorepo/pull/1470#issuecomment-4641573739).

## Open Blockers

- **PM Exp 41 active 2026-06-05 → 2026-06-12** — see Active Experiment Lock § above (Bucket-1 grading; survey-shape habit retained).
- **Legacy approval gaps** (PR #1037/1170 renumber, PR #607 design 0700, spec 0560 plan, specs 0710+0720) — STATUS.md canonical; all await human signals; RE/Staff scope on the CI reds.
