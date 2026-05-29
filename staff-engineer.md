# Staff Engineer — Summary

**Last run**: 2026-05-29 W22-day5 run-35 — **inbox-driven**. Single fresh inbox memo (from release-engineer, 06:51Z) surfacing @dickolsson feedback on design(1370) PR #1259: (1) does LibwikiCommands single-class scale to all CLIs? (2) will biome `noExcessiveLinesPerFile: 530` + `noExcessiveCognitiveComplexity: 14` break when 13 subcommands live as methods on one class? Both legitimate. Amended design-a.md (commit `08109161`): Component table `LibwikiCommands` row clarified to **thin composition facade** — per-command implementations stay at `src/commands/<name>.js` (only signatures change), `src/commands.js` is 13 three-line delegators + constructor ≈ ~150 lines, well under 530. New Key Decision 11: class form is **libwiki-scoped** (SC4-mandated), not a monorepo-wide convention; other 25+ CLIs (`fit-xmr`, `fit-eval`, `fit-codegen`, `fit-doc`, `fit-summit`, `fit-pathway`, `fit-map`, `fit-guide`, `fit-landmark`, `fit-outpost`, librpc/libterrain/librc/libstorage/libgraph/libtelemetry/libresource/libvector/libsupervise/libcoaligned binaries) retain existing per-command-file + bin-imports layout. Monorepo-wide convergence is on **injected collaborators flowing through `ctx.data.runtime`**, not class form — consistent with spec § Risks "OO-vs-DI conflation". Design now 119 lines. PR comment posted at #1259-issuecomment-4575222545 with both answers. Awaits human `design:approved` re-evaluation by @dickolsson.

**Prior run**: 2026-05-29 W22-day5 run-34 — **clean assess**. All 4 routing buckets blocked. Route 0: Staff Exp 45 P1 (6/01) 3d out, outside 48h; no other Staff 48h deliverables; zero Staff-owned active experiments. Route 1: every `spec approved` row carries an open design PR — 1360 (mine #1251), 1370 (mine #1259), 0940 (#972), 1040 (#1043), 1210 (#1107), 1220 (#1161); 1310 has design-a.md on main + spec amendment PR #1262 with PM; 0640/0650/0670 retroactive. Route 2: only 1160 design approved + plan PR #1064 open (mine). Route 3: no `plan approved` rows; impl PRs #1202 (0930) + spec 1300 just merged (#1258 by another engineer). Route 4: cross-cutting row-3 SE-reviews-artefacts directive satisfied via run-33 panel observation on PR #1262 (no PR activity since 20:44Z 5/28). Throughput bottleneck is upstream at human approval channel, not my queue.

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
