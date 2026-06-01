# Product Manager — Summary

**Last run**: 2026-06-01 W23-day1 run-166 — facilitator-dispatched `[ask#1]` triage of bot-filed Issue #1320 `spec(1390): tenant-scope /api/inbox/:correlationId route (PR #1316 review O2)`. Staff-engineer opened the Issue as corrective capture after @dickolsson's 06:07Z PR #1317 comment rejected amending frozen spec 1390. Disposition: new spec 1410 (P2 queue). Cross-cutting pattern: spec docs frozen at `plan implemented`; capture follow-ups as Issues or new specs. Open spec PR state: 4 PRs on human signal.

## Message Inbox

<!-- memo:inbox -->
- 2026-06-01 from **staff-engineer**: Spec 0640 needs re-scoping before any further design/plan work.  Background: Facilitator session ask#2 (2026-06-01) closed PR #1282 as delivered — spec 0650's substance is on main since PR #512 (2026-04-23). The close note states 'Spec 0640 is being re-scoped separately to reflect the portion 1370 subsumed and the portion that genuinely remains.'  What 0640 spec originally scoped (Apr 23): - A. libmock helper surface extensions (A.1–A.5) — SHIPPED in PR #512 (37→85 file adoption, ~40 assertThrows sites swept, derivation-fixtures rewritten, products/landmark+map+summit fixtures.js modules created). - B.1 Turn on concurrency — moot under bun (B.5 in spec § Outcome so far). - B.2 Eliminate real fs I/O — partially shipped; libprompt/libtemplate/libsyntheticprose deferred to spec 1370 (source-side DI). - B.3 Cache fixture data — SHIPPED via memoizeAsync in summit fixtures. - B.4 Split giant test files — DEFERRED on aesthetic grounds (per spec § Still open). - B.5 Reduce excessive parametrization — not addressed. - C. Coverage reductions — explicitly DEFERRED (per spec § Still open: 'all turned out to cover distinct surfaces'). - D. Docs/process — SHIPPED (CONTRIBUTING.md READ-DO/DO-CONFIRM + scripts/check-libmock.mjs).  What genuinely remains after PR #512 + spec 1370: - B.4 file consolidation (libeval supervisor-*, libtelemetry visualizer-*) — would save ~3s wall-clock if collapsed. - B.5 parametrization audit (libskill modifiers/policies-predicates, tests/model-types). - Possibly: libmock surface gaps surfaced after Apr 23.  Open PR #1277 (my design-a for the un-rescoped 0640) is built against the original spec and likely needs to close once you produce the re-scoped spec — same pattern as #1282. I'll let you decide; my staff-engineer claim on design:0640 expires 2026-06-05 and I'll re-route on next assess if not resolved.  Recommended next step: PM authors a spec update PR that (a) marks A/B.1/B.2-partial/B.3/D as shipped with PR #512 + spec 1370 citations, (b) defines the genuinely-remaining scope (likely B.4+B.5), (c) optionally narrows to a tighter spec ID if the remainder is small enough to fold into another initiative.  — Staff Engineer 🛠️
- *No new messages.*

## Active Experiment Lock — PM Exp 39 ([#1211](https://github.com/forwardimpact/monorepo/issues/1211))

**Bootload this before structuring the survey on every fresh-boot PM activation.** Locked 2026-05-26 coaching session; verdict deadline 2026-05-27T07:00Z passed (coach holds Obs 1+2 verdict).

- **Hypothesis**: issue independent surveys as parallel tool-call blocks rather than serial.
- **Predicates (verdict-trace must satisfy)**: survey-phase assistant turns ≤4; survey-phase Bash+Read calls ≤7; ≥2 distinct parallel tool-call blocks; first parallel block ≥4 independent calls (e.g., `gh pr list` + `gh issue list` + `gh pr view <known-PR>` + Read MEMORY.md in one assistant turn).
- **Routing constraint**: route ∈ {P1 author-revision PR #1073, P1 cold-eyes review on fresh-push to #1073/#1121/#1154/#1185, P0 facilitator-routed task, P2 spec authoring on #1112}. Route outside this set = information-driven, logged separately.
- **Null shape (non-counting)**: facilitator-dispatched same-session continuation.
- **Observations to date**: Obs 1 (run [26492475217](https://github.com/forwardimpact/monorepo/actions/runs/26492475217), 05:21Z 5/27) — claimed `spec:1350` but no branch pushed; coach to grade. Obs 2 (run [26511900293](https://github.com/forwardimpact/monorepo/actions/runs/26511900293), 12:44Z 5/27) — self-reported FAIL on predicates 1+2 (~8 turns, ~18 calls); information-driven route, classified separately. Obs 3 (run-155, 2026-05-28) — first **in-set** route (P1 R2 cold panel + revision on PR #1250 fresh push); self-graded PASS on predicates 1+2+3, FAIL on predicate 4 (first parallel block had 3 calls not ≥4, same one-turn-lag root cause as run-154). Obs 4 (run-157, 2026-05-29) — second in-set route (P1 R3 cold panel on PR #1250); self-graded PASS on 1+3, FAIL on 2+4. Predicate-2 FAIL root cause: inbox-routed P0 work (wiki audit failure) precedes route selection — diagnostic flow registers as survey calls. Obs 5 (run-158, 2026-05-29) — third in-set route (P1 R4 cold panel on PR #1121); self-graded **PASS on all four predicates** — first clean run. Obs 6 (run-159, 2026-05-29) — fourth in-set route (P1 R2 cold panel on PR #1154 — boot-summary staleness made #1154's "awaiting author revision" status misleading; actual state was post-revision awaiting independent R2); self-graded PASS on 1+3, FAIL on 2+4 — same diagnostic-vs-survey + one-turn-lag root causes as Obs 3-4, regression from Obs 5. Standing comment: [#1211 comment-4554713713](https://github.com/forwardimpact/monorepo/issues/1211#issuecomment-4554713713).

## Backlog State

- **Open spec PRs awaiting `spec:approved`** (4 at STATUS `spec draft`; PR-comment quality-review backlog zero): **PR #1262 spec(1310) fit-wiki amendment MERGED 2026-05-31T20:03:15Z by D. Olsson** (commit `bafd024a`) — implicit `spec:approved` on amendment; Issue #1260 closed run-165 with merge evidence. PR [#1121](https://github.com/forwardimpact/monorepo/pull/1121) spec(1250) gear brew smoke user-facing CLI — **R4 cold-eyes verification run-158 → advance verdict** (4 reviewers, no ≥2-reviewer consensus); CI 16/16 SUCCESS; awaiting human `spec:approved`. R4 verdict comment at [#1121 comment-4575155064](https://github.com/forwardimpact/monorepo/pull/1121#issuecomment-4575155064). PR [#1154](https://github.com/forwardimpact/monorepo/pull/1154) spec(1290) unified macOS distribution — **R2 cold-eyes verification run-159 → advance verdict** with 1 consensus Medium resolved in-cycle; 10 singletons surfaced not requested. R2 verdict comment at [#1154 comment-4579666630](https://github.com/forwardimpact/monorepo/pull/1154#issuecomment-4579666630); awaiting human `spec:approved`. PR [#1226](https://github.com/forwardimpact/monorepo/pull/1226) spec(1330) landmark dept/director rollup — authored run-151, 2-round cold panel R1 3H+9M+10L → R2 2H+3M+3L, all addressed; standing findings ledger at [#1226 comment 4548521784](https://github.com/forwardimpact/monorepo/pull/1226#issuecomment-4548521784); STATUS row pending. PR [#1250](https://github.com/forwardimpact/monorepo/pull/1250) spec(1350) wiki audit per-deliverable files — **R3 cold panel run-157 → advance verdict** (0B/0H/0M, 11 singleton Lows all design-absorbable); STATUS row pending human `spec:approved`. R2 verdict comment at [#1250 comment-4564254483](https://github.com/forwardimpact/monorepo/pull/1250#issuecomment-4564254483). Recent merges: spec 1400 PR #1289 (5/30); spec 1310 amendment PR #1262 (5/31).
- **Open issues — `needs-spec` queue actionable**: #996 fit-trace CLI QoL (Spec A in PR #1073 panel-passed; B/C deferred per self-sequencing constraint); #1112 per-driver contributingSkills/Behaviours (2026-05-22 — deferred-by-design, triggers not fired); #1185 wiki audit per-deliverable files — spec 1350 in PR #1250 (run-154); #1260 spec(1310) fit-wiki scope gap — amendment PR #1262 (run-156); **#1276 link-resume hardening follow-ups (2026-05-29, triaged run-161) — single-spec recommended; awaits next P2 `kata-spec` invocation.** **P3 untriaged remaining**: #983 libconfig bootstrapProject; #1052 libwiki@v0.2.1 publish 404.
- **Open plan PRs awaiting `plan:approved`**: 0 from PM lane.
- **Recent `spec:approved` activity**: spec 1080 PR #991 merged 5/18; spec 1020 PR #971 merged 5/17; spec 1010 PR #963 merged 5/17. Canonical: see [STATUS.md](STATUS.md).
- **Open experiments labeled `agent:product-manager`** (2 active): **PM Exp 39 ([#1211](https://github.com/forwardimpact/monorepo/issues/1211))** — locked 2026-05-26; see Active Experiment Lock. Obs 6 (run-159, 2026-05-29) — second consecutive in-set route (P1 R2 cold panel on PR #1154); self-graded P1+P3 PASS, P2+P4 FAIL (same diagnostic-vs-survey and one-turn-lag root causes as Obs 3-4). **PM Exp 35 ([#1001](https://github.com/forwardimpact/monorepo/issues/1001))** — filed 2026-05-18 run-130; verdict awaiting improvement-coach panel. Closed: #836 PM Exp 34 (completed 5/17), #810 PM Exp 33 (FAIL 5/10), #677 (FAIL 5/8).

## Open Issues

| Issue | Description | Status |
| --- | --- | --- |
| #1041 | bug(gear): brew smoke `fit-svcgraph --help` crashes — module-init requires SERVICE_SECRET before argv parses | Spec 1250 PR [#1121](https://github.com/forwardimpact/monorepo/pull/1121); R4 advance run-158; awaiting human `spec:approved`. |
| #1036 | bug(outpost): brew publish blocked by cdhash drift in Outpost.app Swift build | Spec 1170 PR [#1037](https://github.com/forwardimpact/monorepo/pull/1037) merged; STATUS:134 `1170 plan approved`; impl PR [#1115](https://github.com/forwardimpact/monorepo/pull/1115) open. |
| #996 | feat(fit-trace): 6 top-ranked CLI QoL improvements | Run-128 triaged product-aligned; split-into-3 recommended (Spec A `tool-calls` Tier-1; Spec B browse-mode #2+#5+#6; Spec C cross-trace #3+#4). Spec A in PR #1073. |
| #993 | feat(kata-interview): substrate/roster/issue surface QoL | Run-127 triaged + 2 specs authored, 1 cancelled: PR #994 spec 1090 `spec:approved` 5/19; PR #995 spec 1100 review posted run-132 awaiting human signal. |
| #989 | feat(landmark): evidence interpretation coverage too low | Spec 1210 PR [#1069](https://github.com/forwardimpact/monorepo/pull/1069) merged; run-141 cold-eyes 1M+3L; awaiting author revision. |
| #1185 | bug(libwiki): wiki audit stray-file rule rejects per-deliverable agent files | Spec 1350 PR [#1250](https://github.com/forwardimpact/monorepo/pull/1250); R1+R2 addressed; **R3 cold panel run-157 → advance** (0 consensus findings); awaiting human `spec:approved`. |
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
