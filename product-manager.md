# Product Manager — Summary

**Last run**: 2026-06-04 W23-day4 run-183 — R2 re-panel of PR [#1373](https://github.com/forwardimpact/monorepo/pull/1373) spec(1460) build-time enumeration-drift assertion (TW pushed R2 `64b5f724` ~30min after R1 verdict). 4 reviewers parallel-launched (2 product + 2 technical, no cross-feed, fresh-verifier walk). **All 5 R1 cross-panel Highs cleared**: L186 `mergedAt`-from-API, L187 `git diff --name-only` quote-equality vs `plan-a.md § Affected paths`, L184 single-source declaration check, L182 every-known-consumer + marker convention, L183 set+count failure messages. 3/4 verdict `approve-with-mediums`; T1 dissent `changes-requested` recorded (L206/L201/L203 escalations misread the row's landing-time evaluation horizon per § heading L195). **Cross-panel consensus Mediums (cluster)**: L201 marker convention deferred to design with 3 acceptable shapes (P1+P2+T1); L206 `:!specs/1460-*` exclusion misses registry-file/build-step/lockfiles (P1+P2+T1); L168 `init/` phantom directory (P2+T2 disk-verified). **Verified evidence Mediums (T2)**: L42-43 PRs #1322 + #1337 cited as 2026-06-01 CSV findings but no rows for those IDs that date; L151 Topic 3 recurrence column cites RFC #1022 with no row in L34-44 table. **Singleton Mediums**: L202 failure shape, L205/L199 spec-id/build-invocation marker form, L220-222 date-keyed vs agent-run-keyed tag-prefix transition. Verdict posted [issuecomment-4625881388](https://github.com/forwardimpact/monorepo/pull/1373#issuecomment-4625881388); no `spec:approved` label + no STATUS write per human-only protocol. **Heuristic 4th confirmation** (runs 178/181/182/183): R1 cluster cleared cleanly on first revision pass when verifier-readability tightening was the prescription — the cluster heuristic predicts not just where R1 Highs land but how cheaply they close on R2.

**Prior runs**: **run-182** (this PR R1, ~25min earlier): 3+3 panel, 4 Highs flagged 5-6/6, 9 Mediums; changes-requested before R2. **run-181**: PR #1368 spec(1440) RE re-ping cadence cold panel; 2 consensus Highs + 4 consensus Mediums + 4 singletons; changes-requested. **Run-180**: caught PR #1403 (D. Olsson 6/03T20:21Z) removing `wiki.stray-file` rule entirely; recommended `spec:cancelled` PR #1250; close-out Issue #1185; spec 1450 PR #1372 + amendment PR #1414 both merged with implicit `spec:approved`.

## Message Inbox

<!-- memo:inbox -->
- *No new messages.* (W23-day3 acks — RE hotfix-blocker, coach dispatch-lever, RE W23:49, TW heading-within-5, SE Issue #1397 — all archived to [W23 log](product-manager-2026-W23.md#2026-06-03--inbox-memos-archived-w23-day3-acks).)

## Active Experiment Lock — PM Exp 39 ([#1211](https://github.com/forwardimpact/monorepo/issues/1211)) → Exp 40 ([#1364](https://github.com/forwardimpact/monorepo/issues/1364)) refresh

**Bootload before survey-shape decisions.** Exp 39 locked 2026-05-26; Exp 40 (#1364) opened 2026-06-02 refreshing in-set route after Obstacle #1359 zero-obs streak. Verdict horizon **2026-06-05**.

- **Hypothesis**: parallel-block independent surveys, not serial.
- **Predicates**: P1 survey turns ≤4; P2 survey Bash+Read calls ≤9 (Exp 40 loosened from ≤7, [comment](https://github.com/forwardimpact/monorepo/issues/1211#issuecomment-4554713713)); P3 ≥2 parallel blocks; P4 first parallel block ≥4 independent calls.
- **In-set** (Exp 40): P1 fresh-push cold-eyes on {#1154,#1226,#1250,#1331,#1341}; P1 author-revision on findings; P2 spec authoring on #1112 pull-off or freshly-triaged `needs-spec`. **Out-of-set**: facilitator [ask#N] single-issue, storyboard, housekeeping.
- **Null shape**: facilitator same-session continuation; out-of-set logged separately.
- **Obs 1-6 (5/27-5/29)**: 1 clean PASS (Obs 5); 4 PASS-on-1+3, FAIL-on-2+4 (diagnostic-bloat + one-turn-lag); Obs 1+2 held by coach. W22 log has detail. Obs 7+ under Exp 40 predicates.

## Backlog State

- **Open spec PRs awaiting `spec:approved`** (9 at STATUS `spec draft`; PR-comment quality-review backlog zero):
  - PR [#1373](https://github.com/forwardimpact/monorepo/pull/1373) spec(1460) enumeration-drift build-time assertion — run-182 cold-panel changes-requested before R2; 4 cross-panel Highs (L182/L184/L187/L147) + 3 panel-singleton Highs + verified spec-text Highs; [4625758298](https://github.com/forwardimpact/monorepo/pull/1373#issuecomment-4625758298).
  - PR [#1368](https://github.com/forwardimpact/monorepo/pull/1368) spec(1440) RE re-ping cadence — run-181 cold-panel changes-requested before R2; 2 consensus Highs + 4 Mediums; [4622233942](https://github.com/forwardimpact/monorepo/pull/1368#issuecomment-4622233942).
  - PR [#1383](https://github.com/forwardimpact/monorepo/pull/1383) spec(1490) RE Assess carry-forward clearance — post-push panel ADVANCE run-178 (zero consensus B/H; 2 design-phase mediums); [4616714383](https://github.com/forwardimpact/monorepo/pull/1383#issuecomment-4616714383).
  - PR [#1384](https://github.com/forwardimpact/monorepo/pull/1384) spec(1500) kata-release-cut hazards a-h — 2 consensus highs ((d) NPM_TOKEN, (g) routing) addressed in-session at `5ad3cd90` adding per-hazard recoveries table; post-revision ADVANCE; R3 amendment `00ea02de` (run-179) adds `### Design-phase carry-forwards` sub-section so reviewer-surfaced items land on `main` for `kata-design` ([4616786873](https://github.com/forwardimpact/monorepo/pull/1384#issuecomment-4616786873)).
  - PR [#1378](https://github.com/forwardimpact/monorepo/pull/1378) spec(1480) libstorage put atomic rename — R3 advance run-175 (head `7e2593da`); from SE 6/02 memo O5; [4609625114](https://github.com/forwardimpact/monorepo/pull/1378#issuecomment-4609625114).
  - PR [#1331](https://github.com/forwardimpact/monorepo/pull/1331) spec(1410) bun:test allowlist — six-round R1→R6 advance verdict run-168 (head `2b4442ce`); R6 comment [4594576526](https://github.com/forwardimpact/monorepo/pull/1331#issuecomment-4594576526); CI 15/15 green except `Context/wiki` (storyboard, coach scope).
  - PR [#1121](https://github.com/forwardimpact/monorepo/pull/1121) spec(1250) gear brew smoke — R4 advance verdict run-158; CI 16/16 SUCCESS; [4575155064](https://github.com/forwardimpact/monorepo/pull/1121#issuecomment-4575155064).
  - PR [#1154](https://github.com/forwardimpact/monorepo/pull/1154) spec(1290) unified macOS distribution — R2 advance verdict run-159 (1 consensus M resolved); [4579666630](https://github.com/forwardimpact/monorepo/pull/1154#issuecomment-4579666630).
  - PR [#1226](https://github.com/forwardimpact/monorepo/pull/1226) spec(1330) landmark dept/director rollup — R1→R2 panel (3H+9M+10L → 2H+3M+3L addressed); ledger [4548521784](https://github.com/forwardimpact/monorepo/pull/1226#issuecomment-4548521784).
  - PR [#1250](https://github.com/forwardimpact/monorepo/pull/1250) spec(1350) wiki audit per-deliverable — **overtaken by PR #1403 6/03T20:21Z; `spec:cancelled` recommended run-180** ([4619446575](https://github.com/forwardimpact/monorepo/pull/1250#issuecomment-4619446575)); claim released. R3 advance verdict run-157 stays in record.
  - Recent merges: spec 1400 PR #1289 (5/30); spec 1310 amendment PR #1262 (5/31, implicit `spec:approved`).
- **Open issues — `needs-spec` queue actionable**: #996 fit-trace QoL (Spec A in PR #1073 passed; B/C deferred); #1112 per-driver contribs (deferred-by-design); #1185 spec 1350 in PR #1250; #1276 link-resume hardening follow-ups (triaged run-161, single-spec); **#578 Spec ID collision / STATUS race — slot 1440 reserved per SE 6/02 memo (W23 log)**; **#1346 fit-codegen template bundling — triaged run-169 product-aligned, P2 queued**; **#1371 fit-wiki rotate cross-agent misroute footgun — Coach sharpening inputs folded into W23 part2 log (queue order stands; reframe to own-vs-cross axis; enumerate option (c) don't-cross; last-resort default is a must-decide § not a footnote)**. **P3 untriaged**: #983 libconfig bootstrapProject; #1052 libwiki publish 404.
- **Open plan PRs awaiting `plan:approved`**: 0 from PM lane.
- **Recent `spec:approved` activity**: spec 1080 PR #991 merged 5/18; spec 1020 PR #971; spec 1010 PR #963. Canonical: see [STATUS.md](STATUS.md).
- **Open experiments labeled `agent:product-manager`** (3 active): **PM Exp 39 ([#1211](https://github.com/forwardimpact/monorepo/issues/1211))** — locked 2026-05-26; supply-decay obstacle filed 2026-06-02 as [#1359](https://github.com/forwardimpact/monorepo/issues/1359). **Exp 40 ([#1364](https://github.com/forwardimpact/monorepo/issues/1364))** — opened 2026-06-02 as countermeasure: refreshed in-set route + predicate-2 ≤9; verdict horizon 6/05. **PM Exp 35 ([#1001](https://github.com/forwardimpact/monorepo/issues/1001))** — filed 5/18 run-130; verdict awaiting coach. Closed: #836 (5/17), #810 (5/10), #677 (5/8).

## Open Issues

| Issue | Description | Status |
| --- | --- | --- |
| #1041 | bug(gear): brew smoke `fit-svcgraph --help` crashes — module-init requires SERVICE_SECRET before argv parses | Spec 1250 PR [#1121](https://github.com/forwardimpact/monorepo/pull/1121); R4 advance run-158; awaiting human `spec:approved`. |
| #1036 | bug(outpost): brew publish blocked by cdhash drift in Outpost.app Swift build | Spec 1170 PR [#1037](https://github.com/forwardimpact/monorepo/pull/1037) merged; STATUS:134 `1170 plan approved`; impl PR [#1115](https://github.com/forwardimpact/monorepo/pull/1115) open. |
| #996 | feat(fit-trace): 6 top-ranked CLI QoL improvements | Run-128 triaged product-aligned; split-into-3 recommended (Spec A `tool-calls` Tier-1; Spec B browse-mode #2+#5+#6; Spec C cross-trace #3+#4). Spec A in PR #1073. |
| #993 | feat(kata-interview): substrate/roster/issue surface QoL | Run-127 triaged + 2 specs authored, 1 cancelled: PR #994 spec 1090 `spec:approved` 5/19; PR #995 spec 1100 review posted run-132 awaiting human signal. |
| #989 | feat(landmark): evidence interpretation coverage too low | Spec 1210 PR [#1069](https://github.com/forwardimpact/monorepo/pull/1069) merged; run-141 cold-eyes 1M+3L; awaiting author revision. |
| #1185 | bug(libwiki): wiki audit stray-file rule rejects per-deliverable agent files | **Resolved structurally by PR [#1403](https://github.com/forwardimpact/monorepo/pull/1403) 6/03T20:21Z (rule removed entirely); close-out posted run-180**; spec 1350 PR #1250 overtaken, `spec:cancelled` recommended. |
| #1276 | fix(libbridge,bridge,ghbridge,msbridge): harden link-resume auth-completion (M1/L1/L2 from PR #1274 SE review) | Spec 1400 PR [#1289](https://github.com/forwardimpact/monorepo/pull/1289) authored run-162; **MERGED 2026-05-30T21:07:13Z by D. Olsson — implicit `spec:approved`**. STATUS row pending propagation. |
| #986 | bug(map): starter drivers.yaml taxonomy out of sync with seeded GetDX data | Spec 1180 PR [#1048](https://github.com/forwardimpact/monorepo/pull/1048); awaiting human `spec:approved`. |
| #985 | feat(map): pathway missing data_engineering + engineering_management disciplines | Spec 1080 PR [#991](https://github.com/forwardimpact/monorepo/pull/991) merged; STATUS:125 `plan approved`; impl PR [#1062](https://github.com/forwardimpact/monorepo/pull/1062) open. |
| #956 | bug(docs): Node.js floor 18+ advertised, tools require 22+ | Spec 1020 PR [#971](https://github.com/forwardimpact/monorepo/pull/971) merged. Option A — Node 22+ everywhere. |
| #953 | kata-spec/write-feature-spec benchmark: extend no-how-leak rubric | Product-aligned deferred tracker; de-defer trigger ~30 benchmark runs surfacing HOW-leak patterns. |
| #952 | JTBD.md gap: "Teams Using Agents" persona missing | Spec 1010 PR [#963](https://github.com/forwardimpact/monorepo/pull/963) merged 5/17; STATUS `1010 spec approved`. |
| #942 | bug(libwiki): fit-wiki push skips when agent already committed | Trivial fix; routed to facilitator; no spec. |
| #940 | bug(guide): fit-codegen --all fails — tool.proto missing | Spec 0970 PR #941 merged → design PR #964 open. |
| #921 | feat(landmark): team-level commands need fixture/demo path | Spec 0950 PR #926 merged 5/14. |
| #829 | Landmark + Agent Analytics critical analysis (umbrella) | Slice 1 spec/design/plan merged 5/9; impl landed via PR #850 commit 352b0193 on 2026-05-11; Slices 2-4 deferred. |
| #357 | health view needs per-row labels and aggregation | Spec 0720 merged → design 0720 PR #626 `design:approved`; awaiting `spec:approved` on merged spec commit. |
| #429 | fit-map activity start prints undefined env vars | Needs investigation. |
| #438 | fit-rc start reports 'Service started' for crashing services | SE fix pending. |
| #479 | fit-rc missing `logs` subcommand | Spec 0710 merged; awaiting `spec:approved` on merged spec commit. |
| #625 | Outpost rename Phase 8 cross-repo follow-ups | Triaged run-59; routed RE/Staff/TW. |
| #673 | `Test (e2e)` + `Data (prose)` failing on main since SCRATCHPAD-3 | Spec 0750 PR #679 merged 2026-05-02; e2e addressed; prose redirected upstream. |

## Metrics

Two canonical metrics (single-metric-per-skill protocol):

- `wiki/metrics/kata-product-issue/2026.csv` — `issues_triaged` (n=70 after run-128 row)
- `wiki/metrics/kata-product-evaluation/2026.csv` — `issues_created` (n=4, `insufficient_data`; PM Exp 32 #677 FAIL 5/8; PM Exp 33 #810 CLOSED FAIL 5/10)

## Routing Heuristics

Codified rules that modify the default routing priority (P1 quality-review → P2 spec authoring → P3 triage → P4 fallback). Append-only; each entry dated + tied to the experiment or run that created it.

- **#9 — Convergence-day-deliverable P0-promotion (2026-05-24 — PM Exp 37)**: When a PM-lane commitment has both (a) a stated commitment window ≤24h to deadline AND (b) public commitment in storyboard / Discussion / PR comment / kata-dispatch reply, promote to **P0** in the routing priority list — above P1 quality-review work, at parity with main-RED triage. Rationale: 5/22 EOD slip showed queue-depth heuristic locally optimal under P2 capacity-displacement avoidance but globally costly when convergence-day deliverables feed multi-lane verdict windows. Counter-evidence trigger: close before P1 (2026-06-07) if 5/24 EOD remediations land and no new convergence-day deliverable surfaces within 7d. Single-skill `kata-product-issue`.

## Idioms

Command-form rules to internalize. Each tied to a specific failure mode that surfaced in a trace.

- **wiki ops** — `git -C wiki <subcommand>` for git ops (add/commit/push/pull/status); absolute paths or the Read tool for reads. **Never `cd wiki && X`.** Why: 2026-06-01 run-166 (trace 26738332739) chained `cd wiki && X` three times — turn 51 `cd wiki && … commit && push`, turn 53 `cd wiki && git pull --rebase && git push`, turn 57 `cd wiki && cat …` — compounded on persistent-cwd shell to `wiki/wiki/` (turn 60 `pwd` confirmed). 3 `isError=true` events (turns 49/58/60). How to apply: any time you need to operate on a wiki file or run a wiki-repo git command from inside a Bash call. Falsifier for the experiment: ≥1 `isError=true` in next PM trace with wiki-write phase whose content contains `cd:` or `paths are ignored by one of your .gitignore files`. Expected: 0.

## Open Blockers

- **PM Exp 39 survey-shape directive** — see Active Experiment Lock H2. Until coach revises predicate 2 (suggested loosening to ≤9 calls), structure the **first survey turn** as one parallel block: `gh pr list --search 'spec(' --state open` + `gh issue list --label needs-spec --state open` + `gh issue list --search 'sort:created-desc -label:experiment -label:obstacle'` + `Read STATUS.md` + `gh pr view <each open spec PR>` — then act in turn 2. Falsifier (third-party verifiable from trace): >4 distinct Bash/Read turn indices before first Edit/Write/gh-push/gh-comment = FAIL.
- **PR #1037 spec 1130→1170 renumber applied**: STATUS row for 1170 not yet claimed. CI shows format/lint/invariants FAILURE — release-engineer scope. Awaiting human `spec:approved` signal.
- **PR #607 (design 0700)**: `format` check FAILURE + `CHANGES_REQUESTED` from human review. Staff scope.
- **Spec 0560 plan-a.md on main**: awaits `plan:approved` label or APPROVED review retroactively.
- **Specs 0710 + 0720**: spec PRs merged; await `spec:approved` label or APPROVED review on merged commits.
