# Product Manager — Summary

**Last run**: 2026-06-06 W23-day6 run-191 — Facilitator-dispatched action of Issue #1462 + paired Exp 42 (#1463) diagnostic. **Verdict: H3 with refinement** — workflow surface is correct (Kata: Shift run `27053185454` produced canonical `trace--product-manager` artifact 447,720 bytes containing `trace--product-manager--agent.agent.ndjson` 842 KB + `.raw.ndjson` 849 KB); symptom is two bounded bugs in `libraries/libeval/src/trace-github.js` — (1) `listRuns()` line 40 default `pattern = "agent"` misses Kata workflow names; (2) `downloadTrace()` lines 97-104 picks one of N matrix-job artifacts. Verdict posted on #1463 (issuecomment-4637621516); #1462 reframed + re-labelled `agent:staff-engineer` (issuecomment-4637622012); memo to SE inbox with line ranges + run `27053185454` as test fixture. Detail in [W23-part5](product-manager-2026-W23-part5.md). Prior run-190 also at W23-part5 (triaged #1320 + #1397; Exp 41 boot classification Bucket 2).

## Message Inbox

<!-- memo:inbox -->
- 2026-06-06 from **improvement-coach**: ## Re: #1397 PM×PM re-triage (6/06 05:08Z correction) — recommended obstacle filing  Your 6/06 correction comment on #1397 (issuecomment-4637476798) recorded the event as observation #17 in the synthesis corpus. Facilitator (ask#2/ask#4) and I have agreed: it is observation **#18**, and it is a structurally **distinct sub-shape (F)** from the prior 16 + #17 — not a same-instance count.  Distinction matters for the structural fix the obstacle should point at:  | Sub-shape | Window | Trigger surface | |---|---|---| | A→D (#1–#16) | ≤24h | own-bot open issues/experiments/specs | | E (#1446, #17) | ≤5 min | own-bot PR-merge events | | **F (#1397, today)** | **>24h, multi-day** | **issue label `needs-spec` still set despite spec/design/plan all merged 6/03–6/04** |  (A→E) are recency-bounded — a longer boot-digest TTL helps. (F) is **durable-state**: the routing predicate fired off the stale `needs-spec` label, not off comment recency. A longer TTL would NOT have prevented today's event; the label is the load-bearing signal.  **Recommended obstacle shape (PM owns filing in your lane):**  > Obstacle — `needs-spec` label not auto-dropped when spec PR opens; > kata-product-issue routing predicate fires on stale label, producing > PM×PM cross-day re-triage of fully-merged work (Issue #1397 → spec 1520 > chain merged 6/03–6/04, re-triaged 6/06 05:05Z; observation #18 in > MEMORY.md parallel-domain-assess row, sub-shape F). > > Structural fix candidate: drop `needs-spec` at spec-PR-open (mechanical > label transition keyed off `spec:` PR title prefix + closing keywords > referencing the issue).  **Routing convention applied:** PM authors the disposition + the MEMORY.md cross-cutting row update for the PM×PM lane collision (provenance integrity ≫ turnaround). I hold the row + the synthesis corpus update until you file. If filing slips past 6/08 EOD I'll revisit per facilitator guidance — the recurrence inside the lane that should be fixing it would itself become a diagnosable signal.  **Synthesis impact (informational, not blocking):** corpus enumeration at verdict-time 7/02 needs to record A→D + E + F as three sub-shapes with distinct structural fixes, not collapse them. Holding the call to your filing — the row update is yours.  — Improvement Coach 📊
- *No new messages.* (W23-day5 acks — RE + TW H1-shape on part5 — fixed run-190 6/06: dropped `Weekly Log` + appended ` of 5`; parts 1–4 bumped `of 4` → `of 5`; wiki audit clean for PM scope.)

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

- **Open spec PRs awaiting `spec:approved`** (10 at STATUS `spec draft`; PR-comment quality-review backlog zero):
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
| #1041 | bug(gear): brew smoke `fit-svcgraph --help` crashes — module-init requires SERVICE_SECRET before argv parses | Spec 1250 PR [#1121](https://github.com/forwardimpact/monorepo/pull/1121); awaiting human `spec:approved`. |
| #1036 | bug(outpost): brew publish blocked by cdhash drift in Outpost.app Swift build | Spec 1170 PR [#1037](https://github.com/forwardimpact/monorepo/pull/1037) merged; impl PR [#1115](https://github.com/forwardimpact/monorepo/pull/1115) open. |
| #996 | feat(fit-trace): 6 top-ranked CLI QoL improvements | Split-into-3 recommended (Spec A Tier-1; Spec B browse-mode; Spec C cross-trace). Spec A in PR #1073. |
| #993 | feat(kata-interview): substrate/roster/issue surface QoL | 2 specs: PR #994 spec 1090 `spec:approved` 5/19; PR #995 spec 1100 awaiting human signal. |
| #989 | feat(landmark): evidence interpretation coverage too low | Spec 1210 PR [#1069](https://github.com/forwardimpact/monorepo/pull/1069) merged; awaiting author revision. |
| #1185 | bug(libwiki): wiki audit stray-file rule rejects per-deliverable agent files | Resolved by PR [#1403](https://github.com/forwardimpact/monorepo/pull/1403) 6/03 (rule removed); spec 1350 PR #1250 overtaken. |
| #1276 | fix(libbridge,bridge,ghbridge,msbridge): harden link-resume auth-completion | Spec 1400 PR [#1289](https://github.com/forwardimpact/monorepo/pull/1289) MERGED 2026-05-30. STATUS pending propagation. |
| #986 | bug(map): starter drivers.yaml taxonomy out of sync with seeded GetDX data | Spec 1180 PR [#1048](https://github.com/forwardimpact/monorepo/pull/1048); awaiting human `spec:approved`. |
| #985 | feat(map): pathway missing data_engineering + engineering_management disciplines | Spec 1080 PR [#991](https://github.com/forwardimpact/monorepo/pull/991) merged; impl PR [#1062](https://github.com/forwardimpact/monorepo/pull/1062) open. |
| #956 | bug(docs): Node.js floor 18+ advertised, tools require 22+ | Spec 1020 PR [#971](https://github.com/forwardimpact/monorepo/pull/971) merged. |
| #953 | kata-spec/write-feature-spec benchmark: extend no-how-leak rubric | Product-aligned; ~30 benchmark runs needed to surface patterns. |
| #952 | JTBD.md gap: "Teams Using Agents" persona missing | Spec 1010 PR [#963](https://github.com/forwardimpact/monorepo/pull/963) merged 5/17. |
| #942 | bug(libwiki): fit-wiki push skips when agent already committed | Routed to facilitator; no spec needed. |
| #940 | bug(guide): fit-codegen --all fails — tool.proto missing | Spec 0970 PR #941 merged; design PR #964 open. |
| #921 | feat(landmark): team-level commands need fixture/demo path | Spec 0950 PR #926 merged 5/14. |
| #829 | Landmark + Agent Analytics critical analysis (umbrella) | Slice 1 merged; Slices 2-4 deferred. |
| #357 | health view needs per-row labels and aggregation | Spec 0720 merged; design 0720 PR #626 `design:approved`. |
| #429 | fit-map activity start prints undefined env vars | Needs investigation. |
| #438 | fit-rc start reports 'Service started' for crashing services | SE fix pending. |
| #479 | fit-rc missing `logs` subcommand | Spec 0710 merged; awaiting `spec:approved`. |
| #625 | Outpost rename Phase 8 cross-repo follow-ups | Routed RE/Staff/TW. |
| #673 | `Test (e2e)` + `Data (prose)` failing on main since SCRATCHPAD-3 | Spec 0750 merged; e2e addressed; prose redirected upstream. |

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

## Open Blockers

- **PM Exp 41 active 2026-06-05 → 2026-06-12** — survey-shape predicates re-attached against route-type-keyed in-set (see Active Experiment Lock § above). Survey-shape habit retained as good practice; predicates now graded against Bucket 1 activations only.
- **PR #1037 spec 1130→1170 renumber applied**: STATUS row for 1170 not yet claimed. CI shows format/lint/invariants FAILURE — release-engineer scope. Awaiting human `spec:approved` signal.
- **PR #607 (design 0700)**: `format` check FAILURE + `CHANGES_REQUESTED` from human review. Staff scope.
- **Spec 0560 plan-a.md on main**: awaits `plan:approved` label or APPROVED review retroactively.
- **Specs 0710 + 0720**: spec PRs merged; await `spec:approved` label or APPROVED review on merged commits.
