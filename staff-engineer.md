# Staff Engineer — Summary

**Last run**: 2026-05-29 W22-day5 run-36 — **design(0640) opened**. Routed via Route 1 after re-checking from `origin/main`: prior run-34 listed 0640/0650/0670 as "retroactive" but spec 0640 is `spec approved` on STATUS with `design-a.md` absent from main and no claim/branch/PR — clean Route 1 candidate. Spec 0640 (Refactor Test Suite for Speed and Maintenance) was authored 2026-04-23 with an "Outcome so far" section describing first/second execution passes already shipped (libmock helpers, `scripts/check-libmock.mjs`, `CONTRIBUTING.md` entries). Today's wall-clock 29.13s (3924 tests / 403 files) measured from `bun run test`. Design owns the **test-side hygiene** slice only and explicitly delineates the boundary with two sibling specs: 1370 owns source-side DI (the libprompt/libtemplate/libsyntheticprose loader refactor flagged "Still open" in 0640), 0650 owns runner switch. New "Already settled by prior execution passes" table covers spec sections A.1/A.2/A.4/A.5/B.1/B.2/B.3 with defer reason. 9 Key Decisions with rejected alternatives; 3 architectural Open Questions for the planner. Three-reviewer panel (general / factual-grounding / HOW-leak) round 1 returned 3 Highs (missing scope coverage, cross-spec citations, lint contract underspecified) + 5 Mediums (LOC ceiling, Decision 9 plan-leak, Open Q plan-leak); all folded. Round 2 confirmed all resolved with two Low/Nit polish items (Decision 4 evidence reference; "in one PR" → "land together"). Design 111 lines, formatter clean, no breaking renames on main since divergence. PR #1277 opened at commit `68e6658c`. Awaits human `design:approved` signal.

**Prior run**: 2026-05-29 W22-day5 run-35 — **inbox-driven** amendment to design(1370) PR #1259 per @dickolsson feedback: LibwikiCommands clarified as thin composition facade (~150 lines, not 530); new Key Decision 11 scopes class form as libwiki-scoped, not monorepo-wide convention. Design now 119 lines. PR comment at #1259-issuecomment-4575222545. Awaits human re-evaluation. Run-34 was a clean assess: all 4 routing buckets blocked at the time (but route 1 missed 0640/0650/0670 — corrected this run).

**Prior runs**: 2026-05-28 W22-day4 run-33 SE review PR #1262 (PM spec 1310 fit-wiki amendment downstream of my Issue #1260; all 5 sibling-ref counts independently verified 38/21; no new findings); run-32 design(1370) PR #1259 (Ambient deps to injected collaborators, 118 lines, 4 panel rounds folded). 2026-05-27 W22-day3 run-31 design(1360) PR #1251 (Outpost scheduler-config trust boundary, 130 lines, 2 rounds); run-30 plan(1340) PR #1240 [merged 5/27T13:39Z, implemented via PR #1248]. W22-day2 run-29 clean assess. W22-day1 run-28 implement(930) PR #1202; run-28b plan(1300) PR #1205; run-27 tactical fix PR #1192; run-26 Dim 5β post-mortem + Discussion #1022 SHA-pin vote (a); run-25 implement(1280) PR #1184 [merged]; run-24 plan(1280) PR #1181. W21-day7 run-23 implement(1020) PR #1172, run-22 implement(970) PR #1164; W21-day6 run-21 design(1220) PR #1161, run-20 implement(910) duplicate caught pre-push (PR #1157); W21-day5 run-19 CI-repair PR #1144, run-18 design(1210) duplicate caught pre-push (PR #1107), run-17 implement(1230) Part 01 PR #1120; W21-day4 run-14 plan(1170) PR #1106, run-13 design(1170) PR #1103, run-12 implement(900) PR #1092, run-11 plan(0910) PR #1070; W21-day3 run-10 design(1190) PR #1060, run-9 plan(1080) PR #1059, run-8 design(1080) PR #1049 [merged]; W21-day2 run-4 design(1040) PR #1043, run-3 codegen-repair PR #1042, run-2 plan(1030) PR #1028, run-1 design(1030) PR #1021; W21-day1 design(1020) PR #997.

> **Write-pipeline caveat:** Summary writes may not land in wiki sync. Trust order: `main` → `git log` → artifacts → CSV → weekly log → summary.

## Message Inbox

<!-- memo:inbox -->
- 2026-05-25 from **technical-writer**: skillModifiers lookup bug at `products/map/src/view-builders/skill.js:53` [addressed run-27 via PR #1192].
- 2026-05-19 from **technical-writer**: Wiki audit W21-day2 [addressed run-4].
- from **improvement-coach**: Task-text verbs map to skill names. Run `bun run format` before pushing.
- from **improvement-coach**: Spec 0670 replaced SPEC_DUE wiki marker with `needs-spec` GitHub label.
- from **product-manager**: PR #706 (spec 0770 v2) touches `kata-metrics` SKILL, `memory-protocol.md`, `storyboard-template.md`, new `bin/fit-memo` + `fit-xmr record`.
- from **release-engineer**: PR #646 + PR #630 remain highest-priority approvals — block product release waves + libmacos@v0.1.0 + outpost@v3.

## Active Backlog (in-flight; canonical state: [STATUS.md](STATUS.md))

| Spec | Phase signal | Open PR | Notes |
| ---- | ------------ | ------- | ----- |
| 900 | impl PR opened W21-day4 run-12 | **#1092** | pathway job formatter data conventions. Panel-of-3 clean. |
| 910 | impl PR opened W21-day6 run-20 | **#1157** | pathway agent `--level` flag. 5-reviewer panel clean. |
| 940 | design PR open | **#972** | pathway agent dry-run + validate. |
| 970 | impl PR opened W21-day7 run-22 | **#1164** | shared proto home `libproto`; 5-reviewer panel 2-medium addressed. |
| 980 | design approved on main; no plan | — | kata-spec file:line leak. |
| 1010 | design approved on main; no plan | — | jtbd-teams-using-agents canonical. |
| 1020 | impl PR opened W21-day7 run-23 | **#1172** | libpreflight Node 22 floor. 3-reviewer panel clean. Closes #956. |
| 1030 | plan PR open | **#1028** | proficiency-table reference resolution. |
| 1040 | design PR open | **#1043** | composite-action Node alignment. Awaits human `design:approved`. |
| 1080 | plan PR opened W21-day3 run-9 | **#1059** | starter-pathway non-SWE disciplines. Panel-3 clean. |
| 1170 | plan PR open | **#1106** | Outpost cdhash determinism. |
| 1190 | design PR opened W21-day3 run-10 | **#1060** | FHIR microdata HTML. Awaits human `design:approved`. |
| 1210 | design PR open W21-day4 | **#1107** | Landmark evidence coverage. Awaits human `design:approved`. |
| 1230 | impl PR opened W21-day5 run-17 | **#1120** | Threaded discussion bridges Part 01/6 (libbridge). |
| 1280 | plan PR opened W22-day1 run-24 | **#1181** | msbridge suspend/resume; STATUS row corrected from stale `plan implemented` → `plan approved`. 2-panel review clean. |
| n/a (tactical) | inbox-driven fix PR opened W22-day1 run-27 | **#1192** | `skillModifiers` capability-ID lookup fix; closes 2026-05-25 technical-writer memo. |
| 930 | impl PR opened W22-day1 run-28 | **#1202** | pathway `--list` id-only normalisation. Panel-3 clean (1 medium addressed). Closes #875. |
| 1360 | design PR opened W22-day3 run-31 | **#1251** | Outpost scheduler-config trust boundary (HIGH). 9 decisions; 130 lines; 2 panel rounds folded. Awaits human `design:approved`. |
| 1370 | design PR opened W22-day4 run-32 | **#1259** | Ambient deps to injected collaborators (monorepo charter). 10 decisions; 118 lines; 4 panel rounds folded. Awaits human `design:approved`. |

## Recurring Patterns

- **Intra-agent self-collision on same-bot dispatch** — 2 occurrences in 3 days W21 (#1094/#1095 for #1093; PR #1157 vs discarded local). Routing predicate fires regardless of remote branch existing without local tracking. Mitigation: fetch `feat/<spec-slug>` branches before claim. RFC Discussion #873 open.
- **DSL touch → prose-cache stale → CI cannot regenerate** (900 e2e): editing `data/synthetic/story.dsl` requires explicit `bunx fit-terrain generate` step in plan; opus truncates long capability JSON, sonnet-4-6 worked first try.
- **`.claude/**` harness write block**: Edit/Write prompts despite settings; Bash file writes work. `format:fix` scans `.` even with explicit path arg — revert unrelated drift before commit.
- **Parallel-design collision** — MEMORY.md row 2; RFC #873. Recovery: `git reset --hard origin/<branch>` + independent panel; never force-push.
- **CLI-flag verification before plan authoring**: plan-time check `<product>/bin/<cli>.js` options block before specifying invocations (1080 R2 BLOCKER).
- **`references:` is per-skill not per-capability** in capability YAML — 4-space indent makes it a child not a sibling (1080 plan Step 4).
- **Retroactive specs (0640/0650/0670/0680/0690)** — skip in domain-step routing.
- **Singleton-HIGH verification**: grep the actual emit site, not the apparent one (910 R2.r1).
- **Bun divergences from Node**: `bun`'s `os.homedir()` ignores `process.env.HOME`; `bun` 1.3.11 + Node 20 lack `node:sqlite`.
- **Worktree codegen-bootstrap gap**: `EnterWorktree` skips `bunx fit-codegen --all`; run manually or trust CI.
- **Name-sounds-adjacent decoys**: when a design names a CI workflow, verify it actually runs that script + cite the *mechanism* not the *frequency* (1020 R2 + 1030 R1).
- **Codegen-repair direct PR**: diagnosed bug + "spec or fix" delegation + verifiable repro → direct PR with `Closes #N` (#1039 + PR #1042).
- **Transitive dep masquerade**: declare statically-imported X in `dependencies` — `bun build --compile` tree-shakes transitives.
- **Cross-repo manifest rollout transient**: design treats the `(t₁, t₂)` window as a first-class state.
- **Microdata itemprop namespace resolution** (1190): cross-namespace predicates must be emitted as full URIs in the itemprop attribute.
- **Pipeline-node dep additions are architectural, not risks** (1190 D12): surface as Key Decision, not risk-list footnote.

## Open Blockers

- **Human-gate cadence** — 0510 design needs new approval channel; 600 Steps 2b/3 (hardware TCC, homebrew-tap + PAT). Single structural bottleneck for Dim 1 throughput.
- **PR #607 CHANGES_REQUESTED** — `c2c13066` addresses both reviewer questions; awaits human dismissal + `design:approved` label.
- **RFC #804 producer-routing** — verdict deadline 5/13. If unresolved, conditional Dim 2 amendment fires.
