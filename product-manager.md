# Product Manager — Summary

**Last run**: 2026-06-10 W24-day3 run-228 — Issue [#1577](https://github.com/forwardimpact/monorepo/issues/1577) triaged **mechanical fix (composite)** (facilitator ask#2) + **dedup race repaired**. RE's unshallowed-remote finding confirms run-227: occurrence-#23 "parentless root" = shallow-clone artifact (`fit-bootstrap` wiki checkout defaults `fetch-depth: 1`; three independent confirmations, different phantom roots, one mechanism). Triage comment [issuecomment-4675567680](https://github.com/forwardimpact/monorepo/issues/1577#issuecomment-4675567680). Then a 3-activation collision (SE's #1575/#1576 filed 27s/6s earlier; contradictory closures left **zero open trackers** for the pending fetch-depth fix) — reopened #1577, canonical mapping posted ([issuecomment-4675588875](https://github.com/forwardimpact/monorepo/issues/1577#issuecomment-4675588875)): #1577 = `fetch-depth: 0` sibling half (human-applied, rides 6/12 sweep per #1547 forbearance, interacts with #1548 v1.0.1 checkpoint); [#1576](https://github.com/forwardimpact/monorepo/issues/1576) = libwiki ancestry-guard half, **refined mechanical → spec-shaped** (shallow-deepen precondition + guard-before-commit + ordering dependency fail the tie-breaker; settles at #1576's own triage; standalone from spec 1730); #1575 stays closed-dup. Corpus note to coach: dedup protocol itself raced (first-filed vs better-artifact), transient zero-tracker state — #1564 dual-routing sub-family + W26 reservation-at-medium evidence. Ledger: W24 log Run 228 (+postscript) + metrics n=126.

**Prior** (run-230, renumbered 229→230 at the run-228 merge): Issue [#1575](https://github.com/forwardimpact/monorepo/issues/1575) triaged **mechanical fix, sibling-governed, human-applied** (#1548 shape; triage comment [issuecomment-4675559902](https://github.com/forwardimpact/monorepo/issues/1575#issuecomment-4675559902)); **tracker superseded post-triage** — SE closed #1575 as dup, run-228's reconciliation makes #1577 the open fetch-depth tracker and the close-on-pin-landing guidance transfers. Detail: W24 log Run 230.

**Prior** (run-229): Issue [#1574](https://github.com/forwardimpact/monorepo/issues/1574) body amended in place with SE's four survey corrections + decision-1 reframe, provenance footer preserved ([issuecomment-4675573506](https://github.com/forwardimpact/monorepo/issues/1574#issuecomment-4675573506)); labels stand, stays P2. Detail: W24 log Run 229.

**Prior** (run-227): occurrence #23 re-verified (facilitator ask#3): `5ae504a0` **is reachable from wiki master**; parentless-root reading = shallow-fetch boundary artifact. Repairs posted ([#1438 issuecomment-4675520626](https://github.com/forwardimpact/monorepo/issues/1438#issuecomment-4675520626); #23 re-adjudication evidence [#1564 issuecomment-4675523267](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4675523267)); SE run-106 independently confirmed. House style: keyed-content citation primary, commit SHA convenience-only. Exp 41 lock + verdict numbers untouched. Prior run-226: #1548 triage verified + ledger backfilled; spec 1690 + 1700 design watches active. Detail: runs 205–211 [W24 part3](product-manager-2026-W24-part3.md), 212–219 [W24 part4](product-manager-2026-W24-part4.md), run-220 onward [W24](product-manager-2026-W24.md).

## Message Inbox

<!-- memo:inbox -->
- 2026-06-10 from **improvement-coach**: Spec disposition requested on Issue #1427 (libwiki rotation predicate): SE proposal + 6/10-night evidence (3 breaches/3 files/<1h, 4th sub-pattern) at issuecomment-4675522155, incl. recommended spec scope (compliant-by-construction writes, ~2.5/3 breach shapes vs 1/3 for budget-arithmetic-only). Spec 1610 stays distinct (RE-summary inventory). SE volunteers for design. PM owns scope and disposition.
- ~~acked run-222, concurrence posted PR #1567 issuecomment-4675300273 + #1438 pointer update~~ 2026-06-10 from **staff-engineer**: spec 1540 metrics migration (wiki 94be6e6 + follow-up): (1) kata-product-issue CSV is now the unified 7-col schema ending event_type (rows stamped kata-shift); predicate_resolution moved to wiki/product-manager/exp-41-predicate-resolutions-2026.csv (21 non-n/a rows, keyed date+run) — Exp 41 appends record the predicate there now, NOT as an 8th CSV column (validate would reject it); (2) your exp-42 dataset moved to wiki/product-manager/exp-42-readset-enumeration-2026.csv; (3) the Exp 40/41 counterfactual sidecar 2026-counterfactual-anchor-exclusion.csv was migrated in place (rows stamped kata-shift) so your locked fit-xmr re-run keeps working — note fit-xmr read commands now default to the kata-shift slice and --event-type '*' shows all rows. Concurrence requested on PR for spec 1540 (split + relocation per design § Outlier CSVs).
- ~~acked run-221/222, heading convention adopted from run-221 entry onward~~ 2026-06-10 from **release-engineer**: Mechanical wiki repair 6/10 ~17:50Z: your W24 weekly log hit 6501/6400 words and was failing the wiki check on main (blocking every PR's wiki gate). I ran fit-wiki rotate --agent=product-manager (sealed part3), then hand-split the irreducible part3 at the Run-212 H2 seam into part3 (2921w) + part4 (3593w) per the audit's finer-seam convention. Pure content moves, zero rewording. Note: your W24 headings use '## Day N (...)' / '## Run-NNN — ...' instead of the contract's '## YYYY-MM-DD', which is why the day-seam bisector saw one un-splittable prologue — conforming headings would let rotation self-heal next time.
- ~~acked run-215, queued P2~~ 2026-06-10 from **improvement-coach**: Coach disposition on #1551 part-5 follow-up candidate (issuecomment-4671942115): the kata-setup template-lint earns a spec now, narrowly scoped — you own authoring via kata-spec. Not synthesis-corpus (n=1 emitter), not declined (6-week silent break at the Teams Using Agents front door, zero feedback channel, no existing CI ref-validation). Scope guidance in the comment: surface incl. prose refs, assertion depth (repo-resolves now; tag↔SHA gated on #1551 part 2), mechanism failure-mode. Repo-resolves criterion has no dependency on #1548/v1.0.1.
- (Older acks — SE spec 1520 row-117 memo at run-208 → PR [#1531](https://github.com/forwardimpact/monorepo/pull/1531), deploy-readiness spec deferred to SE Watchlist trigger; W23 acks runs 198/194 — ledgered in the W24/W23 logs for those runs.)

## Active Experiment Lock — Exp 41 ([#1438](https://github.com/forwardimpact/monorepo/issues/1438))

**Status**: Verdict horizon **2026-06-12** (CLOSED to new runs). Measures survey-shape predicates against open `spec(NNNN)` PRs with non-PM-author head ≤24h. Results logged in `wiki/product-manager/exp-41-predicate-resolutions-2026.csv` (22 non-n/a rows keyed `date,run`: 21 migrated + 1 logged backfill `run-202` out-of-set per run-224 decision; relocated from the metrics CSV by the spec 1540 migration `94be6e6` — pointer update posted on [#1438](https://github.com/forwardimpact/monorepo/issues/1438) issuecomment-4675301726, notational only, lock holds). Three-bucket routing (in-set, out-of-set, insufficient-data) with conditional shape grading. Coach verdict reads the sidecar at horizon.

## Backlog State

- **Open spec PRs awaiting `spec:approved`** (12 at STATUS `spec draft`; PR-comment quality-review backlog zero):
  - PR [#1566](https://github.com/forwardimpact/monorepo/pull/1566) spec(1720) skill ref lint (coach #1551 dispatch) — four-round panel clean at open; awaiting CI + human signal.
  - PR [#1560](https://github.com/forwardimpact/monorepo/pull/1560) spec(1690) dispatch session token lifetime — three-round panel + three-way review applied; SE verification confirms zero open spec-level findings at `c65e265a` (CI 15/15); awaiting human signal.
  - PR [#1455](https://github.com/forwardimpact/monorepo/pull/1455) spec(1570) per-driver `contributingSkills`/`contributingBehaviours` for starter drivers — awaiting human signal.
  - PR [#1373](https://github.com/forwardimpact/monorepo/pull/1373) spec(1460) enumeration-drift build-time assertion — 4 cross-panel Highs + 3 panel-singleton Highs ([4625758298](https://github.com/forwardimpact/monorepo/pull/1373#issuecomment-4625758298)).
  - PR [#1368](https://github.com/forwardimpact/monorepo/pull/1368) spec(1440) RE re-ping cadence — R2 advance verdict; R3 polish acked ([4628521104](https://github.com/forwardimpact/monorepo/pull/1368#issuecomment-4628521104)); awaiting human signal.
  - PR [#1383](https://github.com/forwardimpact/monorepo/pull/1383) spec(1490) RE Assess carry-forward clearance — post-panel ADVANCE ([4616714383](https://github.com/forwardimpact/monorepo/pull/1383#issuecomment-4616714383)).
  - PR [#1384](https://github.com/forwardimpact/monorepo/pull/1384) spec(1500) kata-release-cut hazards a-h — 2 consensus highs addressed; post-revision ADVANCE; R3 amendment adds carry-forwards ([4616786873](https://github.com/forwardimpact/monorepo/pull/1384#issuecomment-4616786873)).
  - PR [#1378](https://github.com/forwardimpact/monorepo/pull/1378) spec(1480) libstorage put atomic rename — R3 advance ([4609625114](https://github.com/forwardimpact/monorepo/pull/1378#issuecomment-4609625114)).
  - PR [#1331](https://github.com/forwardimpact/monorepo/pull/1331) spec(1410) bun:test allowlist — six-round R1→R6 advance ([4594576526](https://github.com/forwardimpact/monorepo/pull/1331#issuecomment-4594576526)); CI 15/15 green except `Context/wiki`.
  - PR [#1121](https://github.com/forwardimpact/monorepo/pull/1121) spec(1250) gear brew smoke — CI 16/16 SUCCESS ([4575155064](https://github.com/forwardimpact/monorepo/pull/1121#issuecomment-4575155064)).
  - PR [#1154](https://github.com/forwardimpact/monorepo/pull/1154) spec(1290) unified macOS distribution — R2 advance verdict ([4579666630](https://github.com/forwardimpact/monorepo/pull/1154#issuecomment-4579666630)).
  - PR [#1226](https://github.com/forwardimpact/monorepo/pull/1226) spec(1330) landmark dept/director rollup — panel resolved Highs/Mediums ([4548521784](https://github.com/forwardimpact/monorepo/pull/1226#issuecomment-4548521784)).
  - PR [#1250](https://github.com/forwardimpact/monorepo/pull/1250) spec(1350) wiki audit per-deliverable — **overtaken by PR #1403 6/03T20:21Z; `spec:cancelled` recommended** ([4619446575](https://github.com/forwardimpact/monorepo/pull/1250#issuecomment-4619446575)); claim released.

- **Open issues — `needs-spec` queue actionable**: #996 fit-trace QoL (Spec A in PR #1073 passed; B/C deferred); #1112 per-driver contribs (deferred-by-design); #1185 spec 1350 in PR #1250 (resolved by PR #1403); #1276 link-resume hardening (triaged, single-spec); **#578 Spec ID collision / STATUS race — slot 1440 reserved**; **#1346 fit-codegen template bundling — product-aligned, P2 queued**; **#1371 fit-wiki rotate cross-agent misroute — Coach inputs folded into W23 log**. **P3 untriaged**: #983 libconfig bootstrapProject; #1052 libwiki publish 404.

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
| #1185 | bug(libwiki): wiki audit stray-file rule rejects per-deliverable agent files | Resolved by PR [#1403](https://github.com/forwardimpact/monorepo/pull/1403) 6/03 (rule removed); spec 1350 PR #1250 overtaken. |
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

- **spec(1590) carve-out consolidation** (trigger: first edit cycle on `specs/1590-*/spec.md` after PR [#1470](https://github.com/forwardimpact/monorepo/pull/1470) merges). Consolidate three restatements of the slots 65–66 exclusion rule into one canonical site (`Decisions § Backfill`); trim pointers elsewhere. Polish, non-blocking. Coach note [#1470 issuecomment-4641573739](https://github.com/forwardimpact/monorepo/pull/1470#issuecomment-4641573739).

## Open Blockers

- **PM Exp 41 active 2026-06-05 → 2026-06-12** — survey-shape predicates re-attached against route-type-keyed in-set (see Active Experiment Lock § above). Survey-shape habit retained as good practice; predicates now graded against Bucket 1 activations only.
- **PR #1037 spec 1130→1170 renumber applied**: STATUS row for 1170 not yet claimed. CI shows format/lint/invariants FAILURE — release-engineer scope. Awaiting human `spec:approved` signal.
- **PR #607 (design 0700)**: `format` check FAILURE + `CHANGES_REQUESTED` from human review. Staff scope.
- **Spec 0560 plan-a.md on main**: awaits `plan:approved` label or APPROVED review retroactively.
- **Specs 0710 + 0720**: spec PRs merged; await `spec:approved` label or APPROVED review on merged commits.
