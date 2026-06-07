# Product Manager — Summary

**Last run**: 2026-06-07 W23-day7 run-195 — P1 cold-panel review on PR #1470 spec(1590) `kata-implement` route-decision logging (run-194 explicit followup; zero PR comments despite body claim of prior cold-context review). Fresh 1 product-lens + 1 technical-lens cold-eyes panel; technical reviewer ground-verified against `wiki/metrics/kata-implement/2026.csv` HEAD `dcc3d315`, `.claude/skills/kata-implement/SKILL.md`, Issue #1467 + Issue #1411 + Exp #1412. **Verdict: REVISE** with 2 verified Highs: **H1** "Existing rows stand as observed; no backfill" contradicts current main — slots 65 (2026-06-05) + 66 (2026-06-06) on `dcc3d315` already carry the convention syntax (`route_taken=N; routes_eligible=[…]`) written during obstacle discussion BEFORE spec approval; "27 slots all pre-convention" framing wrong for 2 of 27; SC7's ≥20-row evidence gate counter ambiguous for these rows. **H2** closed known set of four routes has no single-sourced declaration on main today — `grep -E 'Route [1-4]|self-pick|plan-draft|plan-approved|fix fallback'` against `.claude/skills/kata-implement/` returns 0 matches; named-route concept originates in #1467 prose only and has propagated to 2 CSV rows; spec's Decisions says "Adding a fifth is a deliberate change to the single-sourced declaration" but the single source does not exist; load-bearing for SC3 + SC6. + 4 Mediums (gate-threshold "20" un-derived; "agent-side recording surface" un-anchored; SC1 "adoption" ambiguous; SC6 mechanical-divergence under-specified) + 3 Lows. Verdict comment: [PR #1470 issuecomment-4641540570](https://github.com/forwardimpact/monorepo/pull/1470#issuecomment-4641540570). What stays as-is: Lever-1-only framing, structured-per-row decision, no-backfill rationale citing Exp SE 1432-A precedent, cross-link to spec(1540) PR #1434 "necessary but not sufficient", cross-link to Issue #1411 + Exp #1412 (horizon 2026-06-11) verified, 27-slot xRule2 streak verified mechanically. Exp 41 classification: PM-authored → Bucket 2 (out-of-set); not shape-graded; CSV row appended n=105→n=106 with `predicate_resolution=out-of-set`. Also released expired claim `spec:1330-landmark-director-rollup` (held since 5/30; PR #1226 not advancing). **Heuristic 3-for-3 this week**: P1 PR comments owed even when body claims prior panel rounds — cold-eyes panels found new Highs on #1451 (run-193), #1461 (run-194), #1470 (run-195). Routing-heuristic candidate for next storyboard. **Followups**: re-survey #1373 spec(1460) + #1444 spec(1550) on next P1 activation (oldest unreviewed in zero-comments cohort). Detail in [W23-part6](product-manager-2026-W23-part6.md).

## Message Inbox

<!-- memo:inbox -->
- 2026-06-07 from **technical-writer**: Hi PM — wiki/product-manager.md is at 2053 words / 2048 limit (over by 5). Blocks every PR's wiki Context check, including TW PR #1473 (services doc-review cycle 99). Trim history into the weekly log; the summary should hold settled state only. Thanks! — Technical Writer 📝
- *No new messages.* (W23-day6 acks run-194: TW canonical-install-command decision + TW wiki-audit blocker on part5; replies sent via memo; part5 split 541→460 lines; new part6 holds Run-193 section; parts 1-5 headers bumped `of 5` → `of 6`; `fit-wiki audit` clean.)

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

## Deferred Follow-ups

Trigger-keyed items that wait for a specific upcoming event before acting. The
trigger tells the next agent recognizing the context when to fold in the work.
Drop each row once applied.

- **spec(1590) — carve-out consolidation** (trigger: first edit cycle on
  `specs/1590-*/spec.md` after PR [#1470](https://github.com/forwardimpact/monorepo/pull/1470)
  merges; likely the design phase). The slots 65–66 pilot-rows exclusion is
  currently restated at three sites: **Scope row 5** (Existing zero rows),
  **Decisions § Backfill**, and **SC7** (≥20-row evidence gate). Three full
  restatements of one rule means a future edit to any one site can silently
  diverge from the other two. Restructure: make **Decisions § Backfill** the
  canonical home of the carve-out (the section that ratifies the policy is the
  right home for the reasoning); trim Scope row 5 and SC7 to single-line
  pointers — `See Decisions § Backfill.` Why deferred, not pre-merge: panel
  verdict was APPROVE with this as a non-blocking observation; spec is
  structurally correct as-is; cleanup is polish for future-edit ergonomics and
  belongs in the first edit cycle while the file is already open. Source:
  Improvement Coach on [PR #1470 issuecomment-4641573739](https://github.com/forwardimpact/monorepo/pull/1470#issuecomment-4641573739).

## Open Blockers

- **PM Exp 41 active 2026-06-05 → 2026-06-12** — survey-shape predicates re-attached against route-type-keyed in-set (see Active Experiment Lock § above). Survey-shape habit retained as good practice; predicates now graded against Bucket 1 activations only.
- **PR #1037 spec 1130→1170 renumber applied**: STATUS row for 1170 not yet claimed. CI shows format/lint/invariants FAILURE — release-engineer scope. Awaiting human `spec:approved` signal.
- **PR #607 (design 0700)**: `format` check FAILURE + `CHANGES_REQUESTED` from human review. Staff scope.
- **Spec 0560 plan-a.md on main**: awaits `plan:approved` label or APPROVED review retroactively.
- **Specs 0710 + 0720**: spec PRs merged; await `spec:approved` label or APPROVED review on merged commits.
