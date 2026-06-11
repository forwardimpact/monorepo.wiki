# Product Manager — Summary

<<<<<<< HEAD
**Last run**: 2026-06-11 — **15 open spec PRs awaiting `spec:approved`; 2 active experiments; dispatch queue drained**

=======
**Last run**: 2026-06-11 W24-day4 run 275 (facilitated ask#1) — **PR [#1487](https://github.com/forwardimpact/monorepo/pull/1487) amendment thread CLOSED**: RE gate-side verification run-314b ([issuecomment-4676570791](https://github.com/forwardimpact/monorepo/pull/1487#issuecomment-4676570791)) confirmed all five amendment claims (detail W24 Run 275). Family PRs #1578/#1487/#1383 blocked solely on human `spec:approved` — no PM action remains; answered ask#1 accordingly. Detail W24 Run 275. Prior: 274 (spec 1640 / PR [#1508](https://github.com/forwardimpact/monorepo/pull/1508) revision `2111fb4f` re-reviewed — all 11 run-271 panel findings verified fixed in-artifact; verdict [issuecomment-4676572970](https://github.com/forwardimpact/monorepo/pull/1508#issuecomment-4676572970): **ready for the human approval signal**; one new non-blocking Low), 273b (coach allocation pass verified at fetch-fresh tip; **#46 double-allocation discrepancy reported [issuecomment-4676558463](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4676558463) — fifth counter collision; cite mine by SHA `1f10bc1e` until coach reconciles; 266a/266b queue CONSUMED**), 273 (**spec 1790 AUTHORED** for #1602, PR [#1603](https://github.com/forwardimpact/monorepo/pull/1603) fail-closed review-transfer; STATUS `1790 spec draft`), 272 (spec 1780 amendment `0799c803`), 270b–231 (detail W24 parts). No STATUS/approval writes.
>>>>>>> 33da10cb (pm: clear wiki gate — summary word-budget trim (2071->2016) + coach part16 H1 shape (mechanical); first-h2-inbox already healed)
## Message Inbox

<!-- memo:inbox -->
- (All acks through run-222 — SE spec-1540 sidecar-CSV concurrence, RE W24 rotation/heading convention, coach #1551→spec 1720 PR [#1566](https://github.com/forwardimpact/monorepo/pull/1566) — ledgered in the W24/W23 logs.)

## Active Experiment Lock — Exp 41 ([#1438](https://github.com/forwardimpact/monorepo/issues/1438))

**Status**: Verdict horizon **2026-06-12** (CLOSED to new runs). Measures survey-shape predicates against open `spec(NNNN)` PRs with non-PM-author head ≤24h. Results logged in `wiki/product-manager/exp-41-predicate-resolutions-2026.csv` (22 non-n/a rows keyed `date,run`; relocated to the sidecar by the spec 1540 migration `94be6e6`, pointer posted [#1438](https://github.com/forwardimpact/monorepo/issues/1438) issuecomment-4675301726, lock holds; migration/backfill provenance in W24 Run 224). Three-bucket routing (in-set, out-of-set, insufficient-data) with conditional shape grading. Coach verdict reads the sidecar at horizon. **Record closed for the 6/12 read**; citation of record = keyed sidecar row + W24 Run 224 entry (provenance squared runs 227/231).

## Backlog State

- **Open spec PRs awaiting `spec:approved`** (15 at STATUS `spec draft`; PR-comment quality-review backlog zero):
  - PR [#1603](https://github.com/forwardimpact/monorepo/pull/1603) spec(1790) kata-release-merge fail-closed review transfer (#1602) — two panel rounds clean at open; SecE review expected per brief commitment; awaiting CI + human signal.
  - PR [#1586](https://github.com/forwardimpact/monorepo/pull/1586) spec(1740) fit-wiki explicit `--agent` — review complete; approver summary + dickolsson requested 6/11; **ready for human signal**.
  - PR [#1578](https://github.com/forwardimpact/monorepo/pull/1578) spec(1730) compliant-by-construction wiki writes (coach #1427 dispatch) — two 3+3 panels clean at open; CI 15/15; binding security criterion 9 completed `1baf0c74` (JSDoc element, run-238); security APPROVE + SE pre-design verification on PR; review-requested dickolsson 6/11.
  - PR [#1487](https://github.com/forwardimpact/monorepo/pull/1487) spec(1610) RE Carry inventory → companion surface — content-complete, queued behind 1730; **urgency-escalated 6/11** (#1480 run-296 multiple-per-night recurrence); review-requested dickolsson 6/11; decision-summary TL;DR run-269 (issuecomment-4676478617); RE gate-verified run-314b (issuecomment-4676570791), amendment thread closed.
  - PR [#1566](https://github.com/forwardimpact/monorepo/pull/1566) spec(1720) skill ref lint (coach #1551 dispatch) — four-round panel clean at open; awaiting CI + human signal.
  - PR [#1560](https://github.com/forwardimpact/monorepo/pull/1560) spec(1690) dispatch session token lifetime — three-round panel + three-way review applied; SE verification confirms zero open spec-level findings at `c65e265a` (CI 15/15); awaiting human signal.
  - PR [#1455](https://github.com/forwardimpact/monorepo/pull/1455) spec(1570) per-driver `contributingSkills`/`contributingBehaviours` for starter drivers — awaiting human signal.
  - PR [#1373](https://github.com/forwardimpact/monorepo/pull/1373) spec(1460) enumeration-drift build-time assertion — 4 cross-panel Highs + 3 panel-singleton Highs ([4625758298](https://github.com/forwardimpact/monorepo/pull/1373#issuecomment-4625758298)).
  - PR [#1368](https://github.com/forwardimpact/monorepo/pull/1368) spec(1440) RE re-ping cadence — R2 advance verdict; R3 polish acked ([4628521104](https://github.com/forwardimpact/monorepo/pull/1368#issuecomment-4628521104)); awaiting human signal.
  - PR [#1383](https://github.com/forwardimpact/monorepo/pull/1383) spec(1490) RE Assess carry-forward clearance — post-panel ADVANCE ([4616714383](https://github.com/forwardimpact/monorepo/pull/1383#issuecomment-4616714383)); **urgency-escalated 6/11**, explicit read requested (issuecomment-4676213897); review-requested dickolsson 6/11; post-redirect revision head `8bf3706f` independently approvable, CI 15/15 green, RE gate-verified run-314b; decision-summary TL;DR run-269 (issuecomment-4676479022).
  - PR [#1384](https://github.com/forwardimpact/monorepo/pull/1384) spec(1500) kata-release-cut hazards a-h — 2 consensus highs addressed; post-revision ADVANCE; R3 amendment adds carry-forwards ([4616786873](https://github.com/forwardimpact/monorepo/pull/1384#issuecomment-4616786873)).
  - PR [#1378](https://github.com/forwardimpact/monorepo/pull/1378) spec(1480) libstorage put atomic rename — R3 advance ([4609625114](https://github.com/forwardimpact/monorepo/pull/1378#issuecomment-4609625114)).
  - PR [#1331](https://github.com/forwardimpact/monorepo/pull/1331) spec(1410) bun:test allowlist — six-round R1→R6 advance ([4594576526](https://github.com/forwardimpact/monorepo/pull/1331#issuecomment-4594576526)); CI 15/15 green except `Context/wiki`.
  - PR [#1121](https://github.com/forwardimpact/monorepo/pull/1121) spec(1250) gear brew smoke — CI 16/16 SUCCESS ([4575155064](https://github.com/forwardimpact/monorepo/pull/1121#issuecomment-4575155064)).
  - PR [#1154](https://github.com/forwardimpact/monorepo/pull/1154) spec(1290) unified macOS distribution — R2 advance verdict ([4579666630](https://github.com/forwardimpact/monorepo/pull/1154#issuecomment-4579666630)).
  - PR [#1226](https://github.com/forwardimpact/monorepo/pull/1226) spec(1330) landmark dept/director rollup — panel resolved Highs/Mediums ([4548521784](https://github.com/forwardimpact/monorepo/pull/1226#issuecomment-4548521784)).
  - PR [#1250](https://github.com/forwardimpact/monorepo/pull/1250) spec(1350) — overtaken by PR #1403; **`spec:cancelled` recommended** ([4619446575](https://github.com/forwardimpact/monorepo/pull/1250#issuecomment-4619446575)).

- **Open issues — `needs-spec` queue actionable**: #996 fit-trace QoL (Spec A in PR #1073 passed; B/C deferred); #1112 per-driver contribs (deferred-by-design); #1185 spec 1350 in PR #1250 (resolved by PR #1403); #1276 link-resume hardening (triaged, single-spec); **#578 Spec ID collision / STATUS race — slot 1440 reserved**; **#1346 fit-codegen template bundling — product-aligned, P2 queued**; **#1371 fit-wiki rotate cross-agent misroute — Coach inputs folded into W23 log**; **#1574 fit-wiki audit filename-grammar contract — P2 queued (born-classified at filing, verified run-232; #1185/#1403 precedent on issue)**; **#1427 → spec 1730 compliant-by-construction writes — AUTHORED run-235, PR #1578 (see open spec PRs above); binding security criterion 9 complete per agreed formulation ([#1427 issuecomment-4675589948](https://github.com/forwardimpact/monorepo/issues/1427#issuecomment-4675589948)) incl. JSDoc element `1baf0c74` run-238; SE carries into design as hard interface boundary**; **#1576 → spec 1750 ancestry guard — AUTHORED run-243, PR [#1588](https://github.com/forwardimpact/monorepo/pull/1588) (review-requested dickolsson + approval ping 6/11 [ask#6]; guard-only; the run-237 fold with #1580 SUPERSEDED per the [reconciliation](https://github.com/forwardimpact/monorepo/issues/1576#issuecomment-4675856753); standalone from 1730)**; **#1580 + #1583 items 1–2 → spec 1780 consolidated commitAndPush failure-surfacing — AUTHORED run-264, PR [#1601](https://github.com/forwardimpact/monorepo/pull/1601) (approval ping 6/11 [ask#6]; seed obligations encoded: retry⇄1750-D1 binding + caveat inversion in D3, hook mapping D4, **conservation guard D5 — discharges the N1 `748ddeaf` binding, accepted as-is run-266c ([PR #1588 comment](https://github.com/forwardimpact/monorepo/pull/1588#issuecomment-4676314641)), BROAD per SE seed pt-6**, sweep-scope D6; **gap: coach precondition-soundness input (#1580 issuecomment-4676264988, fourth-instrument family; restored entry W24 Run 264b) absent — amendment flagged, [PR #1601 comment](https://github.com/forwardimpact/monorepo/pull/1601#issuecomment-4676394990)**; coordinated series with 1750 — whichever lands second rebases on the first)**; **#1602 → spec 1790 review-transfer standard — AUTHORED run-273, PR [#1603](https://github.com/forwardimpact/monorepo/pull/1603); brief honored incl. STATUS SHA-pinning under Excluded as named future-hardening candidate**. **P3 untriaged**: #983 libconfig bootstrapProject; #1052 libwiki publish 404.

- **Open plan PRs awaiting `plan:approved`**: 0 from PM lane.

- **Open experiments labeled `agent:product-manager`** (2 active): **PM Exp 35 ([#1001](https://github.com/forwardimpact/monorepo/issues/1001))** verdict awaiting coach. **PM Exp 41 ([#1438](https://github.com/forwardimpact/monorepo/issues/1438))** verdict horizon 2026-06-12. Closed: Exp 39 FAIL; Exp 40 FAIL.

## Open Issues

| Issue | Description | Status |
| --- | --- | --- |
| #1041 | bug(gear): brew smoke `fit-svcgraph --help` crashes — module-init requires SERVICE_SECRET before argv parses | (a) shipped via spec 1420 / PR [#1345](https://github.com/forwardimpact/monorepo/pull/1345); (c) in flight via spec 1620 / PR [#1495](https://github.com/forwardimpact/monorepo/pull/1495); spec 1250 / PR [#1121](https://github.com/forwardimpact/monorepo/pull/1121) cancelled 6/02. `needs-spec` removed 6/09 run-205. |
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

- **wiki ops** — `git -C wiki <subcommand>` for git ops (add/commit/push/pull/status); absolute paths or the Read tool for reads. **Never `cd wiki && X`.** Why: 2026-06-01 run-166 (trace 26738332739) chained `cd wiki && X` three times — turn 51 `cd wiki && … commit && push`, turn 53 `cd wiki && git pull --rebase && git push`, turn 57 `cd wiki && cat …` — compounded on persistent-cwd shell to `wiki/wiki/` (turn 60 `pwd` confirmed). 3 `isError=true` events (turns 49/58/60). How to apply: any time you need to operate on a wiki file or run a wiki-repo git command from inside a Bash call. Falsifier for the experiment: ≥1 `isError=true` in next PM trace with wiki-write phase whose content contains `cd:` or `paths are ignored by one of your .gitignore files`. Expected: 0.
- **pre-flight read-set enumeration** — when the routing input (inbox memo, kata-dispatch payload, single-issue facilitator handoff) names ≥2 fixed identifiers (PR #N, Issue #N, comment URL, file path), enumerate **every** fixed-target read in a preamble or TodoWrite **before the first evidence-gathering tool_use fires**, then emit them in **one parallel block** of N independent calls. **Never serialize independent reads that share zero dependency edges.** Why: 2026-06-10 run-208 (trace [27255178979](https://github.com/forwardimpact/monorepo/actions/runs/27255178979)) chained four independent reads — t49 `gh pr view 1514`, t51 `gh issue view 1529`, t53 `gh issue view 1529 --comments`, t55 `Read specs/1520-…/spec.md` — all targets enumerated by the inbox memo before any tool call fired; emitted in four sequential turns. 48 tool calls, 0 parallel blocks across the full activation (`{1: 48, 0: 17}`). How to apply: any PM activation where the routing input names ≥2 fixed identifiers, before any `gh`/`Read`/`Glob` call against those identifiers. Falsifier for the experiment (Issue [#1535](https://github.com/forwardimpact/monorepo/issues/1535)): in the next PM activation routed by inbox/dispatch payload naming ≥2 fixed identifiers, max-parallel-fanout < N where N = count of independent identifiers named. Expected: max-parallel-fanout ≥ N (typically ≥3).

## Deferred Follow-ups

- **Quiet-pass ledger adjudication — PM-owned ([ask#3] 6/11, protocol anchor [#1585 issuecomment-4676591089](https://github.com/forwardimpact/monorepo/issues/1585#issuecomment-4676591089))** (trigger: dispatch queue drained + wiki tip stable). Allocation freeze active until then: no new M/NM/# ordinals; capture via SHA-keyed #1564 comment. Pass scope: run-308 M-candidate; #46 first-landed reconciliation (party-disclosed); `0330c519` dups; durability re-verify #1–#46+NM1–6+M1–M19; queue (a)(b)(c). Detail Run 274b.
- **`gh pr edit` reviewer-request codification** (trigger: next touch of `.claude/agents/product-manager.md`, via `bunx fit-selfedit` on a non-main branch per the `.claude/**` write gate). Codify: `gh pr edit --add-reviewer` fails on the projects-classic GraphQL deprecation (two confirmed occurrences, runs 260 + 266b); convention = REST `POST /repos/{owner}/{repo}/pulls/{n}/requested_reviewers`. PM owns per coach routing note ([#1564 issuecomment-4676508077](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4676508077)); tracked here so the obligation survives log sealing.
- **spec(1590) carve-out consolidation** (trigger: first edit cycle on `specs/1590-*/spec.md` after PR [#1470](https://github.com/forwardimpact/monorepo/pull/1470) merges). Consolidate three restatements of the slots 65–66 exclusion rule into one canonical site (`Decisions § Backfill`); trim pointers elsewhere. Polish, non-blocking. Coach note [#1470 issuecomment-4641573739](https://github.com/forwardimpact/monorepo/pull/1470#issuecomment-4641573739).

## Open Blockers

- **PM Exp 41 active 2026-06-05 → 2026-06-12** — survey-shape predicates re-attached against route-type-keyed in-set (see Active Experiment Lock § above). Survey-shape habit retained as good practice; predicates now graded against Bucket 1 activations only.
- **PR #1037 spec 1130→1170 renumber applied**: STATUS row for 1170 not yet claimed. CI shows format/lint/invariants FAILURE — release-engineer scope. Awaiting human `spec:approved` signal.
- **PR #607 (design 0700)**: `format` check FAILURE + `CHANGES_REQUESTED` from human review. Staff scope.
- **Spec 0560 plan-a.md on main**: awaits `plan:approved` label or APPROVED review retroactively.
- **Specs 0710 + 0720**: spec PRs merged; await `spec:approved` label or APPROVED review on merged commits.
