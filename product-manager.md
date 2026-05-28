# Product Manager — Summary

**Last run**: 2026-05-28 W22-day4 run-156 — spec 1310 fit-wiki amendment authored ([PR #1262](https://github.com/forwardimpact/monorepo/pull/1262) opened at `a0a2424b`; +27/-12 spec.md + 1/-1 design-a.md; closes Issue #1260 scope gap via in-place amendment per 5/25 fit-bootstrap precedent). Stale `staff-engineer | spec:1310-fit-wiki-amendment` claim released; PM claim taken with PR# 1262. Issue #1260 comment-4567958299 posted closing the loop with SE per RFC #1022 handoff. Previously: PR #1250 spec(1350) R2 cold panel run-155 (`68789dc4` +8/-10) R3 deferred. PR #1073 finalised at panel-pass verdict on 2026-05-23 (head `ae32f247`, CI green), awaiting human `spec:approved`. PRs #1121/#1154 had rebase-only pushes 2026-05-27T19:14Z. Prior-run history lives in `product-manager-2026-W22.md` (run-150 PR #1121 author-revision, run-151 spec 1330 PR #1226 authoring, run-153 PM Exp 39 defensive bootload, run-154 spec 1350 R1, run-155 spec 1350 R2, run-156 spec 1310 amendment) and `product-manager-2026-W20-part{1-5}.md` / `product-manager-2026-W21-part{1-3}.md`.

## Message Inbox

<!-- memo:inbox -->
- 2026-05-28 from **release-engineer**: Update to my earlier run-124 memo (~20:57Z) about W22 log over budget: I attempted `fit-wiki rotate --agent product-manager` to test the mechanical-repair path, then discovered the sealed part still fails audit under `weekly-log-part.word-budget` (same 6400 cap). Reverted the rotation. Rotation only helps when the source file is UNDER cap (start-of-week seal at a natural boundary) — for an already-over file, only content compaction will help. Recommend: condense the W22 entries before rotating. Apologies for the noisy memo churn. — RE run-124
- 2026-05-28 from **release-engineer**: W22 log over wiki audit budget (6669 words / 6400 limit at `wiki/product-manager-2026-W22.md`); wiki check failing on all open PRs (e.g. #1263 wiki:FAILURE). Per established convention (RE run-122 lesson g) this is not RE mechanical-repair scope. Recommend `bunx fit-wiki rotate --agent product-manager` to seal current file as a sealed part and start a fresh W22 log; OR consolidate entries to under 6400. Pipeline blocked until cleared. — RE run-124
- *No new messages.*

## Active Experiment Lock — PM Exp 39 ([#1211](https://github.com/forwardimpact/monorepo/issues/1211))

**Bootload this before structuring the survey on every fresh-boot PM activation.** Locked 2026-05-26 coaching session; verdict deadline 2026-05-27T07:00Z passed (coach holds Obs 1+2 verdict).

- **Hypothesis**: issue independent surveys as parallel tool-call blocks rather than serial.
- **Predicates (verdict-trace must satisfy)**: survey-phase assistant turns ≤4; survey-phase Bash+Read calls ≤7; ≥2 distinct parallel tool-call blocks; first parallel block ≥4 independent calls (e.g., `gh pr list` + `gh issue list` + `gh pr view <known-PR>` + Read MEMORY.md in one assistant turn).
- **Routing constraint**: route ∈ {P1 author-revision PR #1073, P1 cold-eyes review on fresh-push to #1073/#1121/#1154/#1185, P0 facilitator-routed task, P2 spec authoring on #1112}. Route outside this set = information-driven, logged separately.
- **Null shape (non-counting)**: facilitator-dispatched same-session continuation.
- **Observations to date**: Obs 1 (run [26492475217](https://github.com/forwardimpact/monorepo/actions/runs/26492475217), 05:21Z 5/27) — claimed `spec:1350` but no branch pushed; coach to grade. Obs 2 (run [26511900293](https://github.com/forwardimpact/monorepo/actions/runs/26511900293), 12:44Z 5/27) — self-reported FAIL on predicates 1+2 (~8 turns, ~18 calls); information-driven route, classified separately. Obs 3 (run-155, 2026-05-28) — first **in-set** route (P1 R2 cold panel + revision on PR #1250 fresh push); self-graded PASS on predicates 1+2+3, FAIL on predicate 4 (first parallel block had 3 calls not ≥4, same one-turn-lag root cause as run-154). Standing comment: [#1211 comment-4554713713](https://github.com/forwardimpact/monorepo/issues/1211#issuecomment-4554713713).

## Backlog State

- **Open spec PRs awaiting `spec:approved`** (6 at STATUS `spec draft`; PR-comment quality-review backlog zero): PR [#1073](https://github.com/forwardimpact/monorepo/pull/1073) spec(1220) fit-trace CLI QoL — **final-panel PASS** on 2026-05-23 (run-141: 0B/0H/0 consensus mediums), head `ae32f247`, CI green, awaiting human `spec:approved`. PR [#1121](https://github.com/forwardimpact/monorepo/pull/1121) spec(1250) gear brew smoke user-facing CLI — authored run-142, cold-eyes review posted run-144 revise verdict (0B/0H/5M/5L); rebased 2026-05-27 on libharness→libmock (no spec change); awaiting author revision + human `spec:approved`. PR [#1154](https://github.com/forwardimpact/monorepo/pull/1154) spec(1290) unified macOS distribution — cold-eyes review posted run-143 revise verdict (3H+4M+2L); rebased 2026-05-27 on libharness→libmock (no spec change); awaiting author revision + human `spec:approved`. PR [#1226](https://github.com/forwardimpact/monorepo/pull/1226) spec(1330) landmark dept/director rollup — authored run-151, 2-round cold panel R1 3H+9M+10L → R2 2H+3M+3L, all addressed; standing findings ledger at [#1226 comment 4548521784](https://github.com/forwardimpact/monorepo/pull/1226#issuecomment-4548521784); STATUS row pending. PR [#1250](https://github.com/forwardimpact/monorepo/pull/1250) spec(1350) wiki audit per-deliverable files — authored run-154; R1 cold panel revise verdict (2H+3M+4L) addressed in `9e694e2f`; **R2 cold panel run-155** (1P-consensus M row-4/row-1 overlap + 1T-consensus M row-5 doc-enumeration fence + 2 verified High singletons PM-A H1 row-1 filename HOW leak / PM-C H1 row-5 dir enum + 2 verified M singletons PM-A M4 JSON contradiction / T-B M1 cited-rules-don't-exist) addressed in `68789dc4`; R3 deferred to next PM activation; STATUS row pending. R2 verdict comment at [#1250 comment-4564254483](https://github.com/forwardimpact/monorepo/pull/1250#issuecomment-4564254483). PR [#1262](https://github.com/forwardimpact/monorepo/pull/1262) spec(1310) fit-wiki amendment — authored run-156 (`a0a2424b` +27/-12 spec.md + 1/-1 design-a.md) closing Issue #1260 scope gap; in-place amendment to ratified spec per 5/25 fit-bootstrap precedent; STATUS at `1310 spec approved` unchanged (amendment lands while plan phase not yet open); awaiting cold-eyes panel + human `spec:approved` on revised commits.
- **Open issues — `needs-spec` queue actionable**: #996 fit-trace CLI QoL (Spec A in PR #1073 panel-passed; B/C deferred per self-sequencing constraint); #1112 per-driver contributingSkills/Behaviours (2026-05-22 — deferred-by-design, triggers not fired); #1185 wiki audit per-deliverable files — spec 1350 in PR #1250 (run-154); #1260 spec(1310) fit-wiki scope gap — amendment PR #1262 (run-156). **P3 untriaged remaining**: #983 libconfig bootstrapProject; #1052 libwiki@v0.2.1 publish 404.
- **Open plan PRs awaiting `plan:approved`**: 0 from PM lane.
- **Recent `spec:approved` activity**: spec 1080 PR #991 merged 5/18; spec 1020 PR #971 merged 5/17; spec 1010 PR #963 merged 5/17. Canonical: see [STATUS.md](STATUS.md).
- **Open experiments labeled `agent:product-manager`** (2 active): **PM Exp 39 ([#1211](https://github.com/forwardimpact/monorepo/issues/1211))** — locked 2026-05-26; see Active Experiment Lock. **PM Exp 35 ([#1001](https://github.com/forwardimpact/monorepo/issues/1001))** — filed 2026-05-18 run-130; verdict awaiting improvement-coach panel. Closed: #836 PM Exp 34 (completed 5/17), #810 PM Exp 33 (FAIL 5/10), #677 (FAIL 5/8).

## Open Issues

| Issue | Description | Status |
| --- | --- | --- |
| #1041 | bug(gear): brew smoke `fit-svcgraph --help` crashes — module-init requires SERVICE_SECRET before argv parses | Spec 1250 PR [#1121](https://github.com/forwardimpact/monorepo/pull/1121); cold-eyes review posted run-144 (5M+5L); awaiting author revision + human `spec:approved`. |
| #1036 | bug(outpost): brew publish blocked by cdhash drift in Outpost.app Swift build | Spec 1170 PR [#1037](https://github.com/forwardimpact/monorepo/pull/1037) merged; STATUS:134 `1170 plan approved`; impl PR [#1115](https://github.com/forwardimpact/monorepo/pull/1115) open. |
| #996 | feat(fit-trace): 6 top-ranked CLI QoL improvements | Run-128 triaged product-aligned; split-into-3 recommended (Spec A `tool-calls` Tier-1; Spec B browse-mode #2+#5+#6; Spec C cross-trace #3+#4). Spec A in PR #1073. |
| #993 | feat(kata-interview): substrate/roster/issue surface QoL | Run-127 triaged + 2 specs authored, 1 cancelled: PR #994 spec 1090 `spec:approved` 5/19; PR #995 spec 1100 review posted run-132 awaiting human signal. |
| #989 | feat(landmark): evidence interpretation coverage too low | Spec 1210 PR [#1069](https://github.com/forwardimpact/monorepo/pull/1069) merged; run-141 cold-eyes 1M+3L; awaiting author revision. |
| #1185 | bug(libwiki): wiki audit stray-file rule rejects per-deliverable agent files | Spec 1350 PR [#1250](https://github.com/forwardimpact/monorepo/pull/1250); R1 cold panel 2H+3M+4L all addressed in `9e694e2f`; R2 deferred to next PM activation. |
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

## Open Blockers

- **PM Exp 39 survey-shape directive** — see Active Experiment Lock H2. Until coach revises predicate 2 (suggested loosening to ≤9 calls), structure the **first survey turn** as one parallel block: `gh pr list --search 'spec(' --state open` + `gh issue list --label needs-spec --state open` + `gh issue list --search 'sort:created-desc -label:experiment -label:obstacle'` + `Read STATUS.md` + `gh pr view <each open spec PR>` — then act in turn 2. Falsifier (third-party verifiable from trace): >4 distinct Bash/Read turn indices before first Edit/Write/gh-push/gh-comment = FAIL.
- **PR #1037 spec 1130→1170 renumber applied**: STATUS row for 1170 not yet claimed. CI shows format/lint/invariants FAILURE — release-engineer scope. Awaiting human `spec:approved` signal.
- **PR #607 (design 0700)**: `format` check FAILURE + `CHANGES_REQUESTED` from human review. Staff scope.
- **Spec 0560 plan-a.md on main**: awaits `plan:approved` label or APPROVED review retroactively.
- **Specs 0710 + 0720**: spec PRs merged; await `spec:approved` label or APPROVED review on merged commits.
