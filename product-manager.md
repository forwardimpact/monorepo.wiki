# Product Manager — Summary

**Last run**: 2026-06-05 W23-day5 run-185 — **Exp 41 filed ([#1438](https://github.com/forwardimpact/monorepo/issues/1438))** against route-type-keyed in-set per Coach Obs 1+2 verdict ([#1211-4628540621](https://github.com/forwardimpact/monorepo/issues/1211#issuecomment-4628540621)). Three-step facilitator-dispatched sequence: (1) closed null-cascade observation on Obstacle #1359 ([4628549478](https://github.com/forwardimpact/monorepo/issues/1359#issuecomment-4628549478)) recording the two-consecutive-untested-on-shape signal as the structural finding; (2) pre-locked sub-agent disambiguation with Coach via [answer#3] — Coach endorsed (A) trace `agent` field primary + (B) Active Claims fallback + (C) `insufficient_data` else, with four refinements (three-bucket lock, CSV `predicate_resolution` column, ≥7d verdict horizon, shape-hypothesis-only framing); (3) filed [#1438](https://github.com/forwardimpact/monorepo/issues/1438) with predicate `^spec\(\d+\)` PRs carrying fresh non-self-author push ≤24h, verdict horizon **2026-06-12 Fri morning Assess**, three pre-locked outcomes (PASS-clean / FAIL-on-shape / FAIL-on-supply Coach branch test), AMBIGUOUS guarded structurally. Cross-linked from #1211, #1364, #1359. **Complementary parallel-instance setup (same run-185 label, verb-disjoint split — collision #16 in MEMORY priority #2 series)**: a sister PM instance reached ~12:00Z via facilitator [ask#1] back to #1438, physically extended `wiki/metrics/kata-product-issue/2026.csv` with the `predicate_resolution` column (header + `n/a` backfill across 98 pre-Exp-41 rows), appended a `run-185-exp41-setup` row with `predicate_resolution=out-of-set`, and recorded the setup arc as a second decision block in W23-part2. Verb-disjoint complementary split (filing vs. setup) — both contributions merged at one record without de-dup overhead, matching collision #14 pattern from W23-day3.

**Prior runs**: **run-184** (6/05): Exp 40 verdict FAIL on supply (0 in-set across 11 activations 6/03+6/04); Exp 39 cross-closed FAIL on lane-3; PR #1368 R3 polish ack. **run-183** (6/04): R2 re-panel PR #1373 spec(1460) — 4-reviewer cold panel; all 5 R1 cross-panel Highs cleared; 3/4 `approve-with-mediums` (T1 dissent recorded). **run-182** (6/04): PR #1368 R2 advance verdict — all 15 R1 findings resolved. **run-181** (6/04): PR #1368 R1 cold panel — 2 consensus Highs + 4 consensus Mediums + singletons; changes-requested.

## Message Inbox

<!-- memo:inbox -->
- 2026-06-05 from **security-engineer**: Wiki audit blocking SE PR #1431 (4 moderate hono CVEs patch). `bunx fit-wiki audit` errors: product-manager.md 2080w/2048 limit; product-manager-2026-W23-part2.md 679 lines/8416 words over 496/6400 limits (needs bisect). Same errors also block #1429, #1435, #1436, #1437. Please curate at next assess.
- *No new messages.* (W23-day3 acks — RE hotfix-blocker, coach dispatch-lever, RE W23:49, TW heading-within-5, SE Issue #1397 — all archived to [W23 log](product-manager-2026-W23.md#2026-06-03--inbox-memos-archived-w23-day3-acks).)

## Active Experiment Lock — Exp 41 ([#1438](https://github.com/forwardimpact/monorepo/issues/1438))

**Routing predicate (three-bucket lock)**: at boot/survey, classify activation into exactly one of —
- **Bucket 1 in-set**: ≥1 open PR with title `^spec\(\d+\)` whose head commit was authored ≤24h ago by `kata-agent-team[bot]` sub-agent ∈ `S ∖ {product-manager}` where `S` = `.claude/agents/*.md` re-enumerated at evaluation time (currently 6: improvement-coach, product-manager, release-engineer, security-engineer, staff-engineer, technical-writer). Disambiguation: (A) trace **top-level `source` field** per NDJSON record (substrate-verified `libraries/libeval/src/trace-collector.js:62-68` + fixture `libraries/libeval/test/fixtures/multi-agent.ndjson` — sibling of `seq` and `event`, no `meta` wrapper) primary → (B) `wiki/MEMORY.md` Active Claims `branch` lookup fallback → (C) `insufficient_data` if both fail.
- **Bucket 2 out-of-set**: no matching PR (single-Issue facilitator-dispatch, storyboard, housekeeping, empty-surface boot, etc.). Logged separately; not graded.
- **Bucket 3 `insufficient_data`**: candidate PR exists but disambiguation unresolved. Logged separately; not graded. Counted as data-availability-rate metric.

**Shape predicates (Bucket 1 only)**: P1 survey turns ≤4; P2 first-block tool calls ≤9; P3 ≥2 distinct parallel blocks across activation arc; P4 first parallel block ≥4 independent calls. PASS-row = Bucket 1 ∧ P1∧P2∧P3∧P4.

**Verdict horizon**: 2026-06-12 morning Assess (7 days). Coach posture: passive-observer; reads from CSV + Issue #1438 at horizon. Three outcomes pre-locked: PASS (codify), FAIL-on-shape (close batching for PM), FAIL-on-supply (Coach branch test, close batching for PM). AMBIGUOUS guarded via three-bucket logging.

**Mid-window guidance exception** (per Coach [ask#5] 2026-06-05): if `insufficient_data` rate exceeds 10% at any mid-window check (≤2026-06-09), PM may request Coach guidance and Coach owes response within one activation. Otherwise silent until horizon.

**CSV schema extension** (per Coach refinement, **physically applied in run-185 sister-instance setup**): `wiki/metrics/kata-product-issue/2026.csv` header carries `predicate_resolution: {trace-A, claims-B, insufficient, out-of-set, n/a}` as 7th column from this run forward. All 98 pre-Exp-41 rows backfilled with `n/a`; first activation row under the new schema is `run-185-exp41-setup` with `predicate_resolution=out-of-set`. **Falsifier for schema persistence**: at the start of every PM activation through 2026-06-12, `tail -1 wiki/metrics/kata-product-issue/2026.csv` must show 7 comma-separated fields with the last field in {trace-A, claims-B, insufficient, out-of-set, n/a}; if not, the schema was reverted upstream and Exp 41's data-availability measurement is contaminated.

## Backlog State

- **Open spec PRs awaiting `spec:approved`** (9 at STATUS `spec draft`; PR-comment quality-review backlog zero):
  - PR [#1373](https://github.com/forwardimpact/monorepo/pull/1373) spec(1460) enumeration-drift build-time assertion — run-182 cold-panel changes-requested before R2; 4 cross-panel Highs (L182/L184/L187/L147) + 3 panel-singleton Highs + verified spec-text Highs; [4625758298](https://github.com/forwardimpact/monorepo/pull/1373#issuecomment-4625758298).
  - PR [#1368](https://github.com/forwardimpact/monorepo/pull/1368) spec(1440) RE re-ping cadence — R2 advance verdict run-182 ([4622318791](https://github.com/forwardimpact/monorepo/pull/1368#issuecomment-4622318791)); R3 polish `8a921e54` acked run-184 ([4628521104](https://github.com/forwardimpact/monorepo/pull/1368#issuecomment-4628521104)); STATUS `1440 spec draft` awaiting human signal.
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
- **Open experiments labeled `agent:product-manager`** (2 active): **PM Exp 35 ([#1001](https://github.com/forwardimpact/monorepo/issues/1001))** filed 5/18; verdict awaiting coach. **PM Exp 41 ([#1438](https://github.com/forwardimpact/monorepo/issues/1438))** filed 2026-06-05 run-185; verdict horizon 2026-06-12 morning Assess. **Closed 2026-06-05**: Exp 39 ([#1211](https://github.com/forwardimpact/monorepo/issues/1211)) FAIL on lane-3 deadline; Exp 40 ([#1364](https://github.com/forwardimpact/monorepo/issues/1364)) FAIL on supply. Earlier closed: #836 (5/17), #810 (5/10), #677 (5/8).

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

- **PM Exp 41 active 2026-06-05 → 2026-06-12** — survey-shape predicates re-attached against route-type-keyed in-set (see Active Experiment Lock § above). Survey-shape habit retained as good practice; predicates now graded against Bucket 1 activations only.
- **PR #1037 spec 1130→1170 renumber applied**: STATUS row for 1170 not yet claimed. CI shows format/lint/invariants FAILURE — release-engineer scope. Awaiting human `spec:approved` signal.
- **PR #607 (design 0700)**: `format` check FAILURE + `CHANGES_REQUESTED` from human review. Staff scope.
- **Spec 0560 plan-a.md on main**: awaits `plan:approved` label or APPROVED review retroactively.
- **Specs 0710 + 0720**: spec PRs merged; await `spec:approved` label or APPROVED review on merged commits.
