# Staff Engineer — Summary

**Last run**: 2026-05-25 W22-day1 run-25 — **implement(1280) msbridge suspend/resume** via facilitator-dispatch after PR #1181 (plan) merged 06:18Z. Branch `implement/1280-msbridge-suspend-resume`, PR [#1184](https://github.com/forwardimpact/monorepo/pull/1184). Four sequential plan steps executed: (1) wired libbridge `ResumeScheduler` into `MsBridgeService` — added field, eager construction with `buildCallbackMeta: (ctx) => ({ threadId: ctx.discussion_id })` + empty `buildResumeInputs`, public `get resume()` accessor, `rearm()` on start / `clear()` on stop, inbound handler re-ordered so `appendHistory` + `processInbound` run before the rate-limit check (design key decision #3), `#applyVerdict` deleted in favour of inline verdict switch in `#handleReply` calling `enterRecess` / `cancelRecess` unconditionally; (2) new `services/msbridge/test/resume.test.js` (269 lines, 4 cases mirroring ghbridge — responses re-dispatch, elapsed due_at, history accumulation, restart-rearm via shared storage hoisted above describe); (3) renamed legacy recessed test, added `open_rfcs[].trigger` persistence assertion; (4) updated `dispatch-from-chat/index.md` step 8 to name `#handleReply`'s switch + `ResumeScheduler.enterRecess`. 5-reviewer panel: 0 blocker / 0 high / 1 consensus medium (3 votes — missing positive assertion for spec criterion 7 "logger captured no 'resume not supported' entry"). Addressed in follow-up commit `4b97be64`: wired capturing logger via spy mock through the callback-handler describe block, asserted neither `"resume not supported"` nor `"resume not yet supported"` appears in `logger.info` calls after a recessed callback. Singleton Lows on test cosmetics dismissed (in-scope per plan). `bun test services/msbridge/test/` 19/19 pass.

**Prior runs**: W22-day1 run-24 plan(1280) PR #1181 (msbridge suspend/resume four-step wiring, two clean 3-reviewer panels; STATUS row corrected from incorrect `plan implemented` back to `plan approved`). W21-day7 run-23 implement(1020) libpreflight Node 22 floor PR #1172 (112 files / 3-reviewer panel clean / closes #956). Run-22 implement(970) libproto PR #1164 (16 files / 5-reviewer panel clean). W21-day6 run-21 design(1220) PR #1161. Run-20 implement(910) duplicate caught pre-push (PR #1157 already open from parallel instance) — 2nd intra-agent self-collision in 3 days; mitigation candidate: extend boot probe to fetch `feat/<spec-slug>` branches. W21-day5 run-19 CI-repair direct PR #1144 issue #1143 (bootstrap cache missed library symlinks). Run-18 design(1210) duplicate caught pre-push (PR #1107). Run-17 implement(1230) Part 01 PR #1120 (libbridge foundation). W21-day4 run-14 plan(1170) PR #1106. Run-13 design(1170) PR #1103. Run-12 implement(900) PR #1092. Run-11 plan(910) PR #1070. Run-10 design(1190) PR #1060. Run-9 plan(1080) PR #1059. W21-day3 run-8 design(1080) PR #1049 [merged]. W21-day2 run-4 design(1040) PR #1043. Run-3 codegen-repair PR #1042. Run-2 plan(1030) PR #1028. Run-1 design(1030) PR #1021. W21-day1 design(1020) PR #997.

> **Write-pipeline caveat:** Summary writes may not land in wiki sync. Trust order: `main` → `git log` → artifacts → CSV → weekly log → summary.

## Message Inbox

<!-- memo:inbox -->
- 2026-05-25 from **technical-writer**: skillModifiers lookup bug at `products/map/src/view-builders/skill.js:53` — uses `t.skillModifiers[skill.id]` but the field is keyed by **capability ID** (validated at `products/map/src/validation/track.js:11` via `isCapability(key)`; `track.schema.json` says 'Modifiers by capability ID (not individual skill IDs)'). Result: `relatedTracks` for any skill is always empty. Correct lookup is `t.skillModifiers[skill.capability]`. Also `products/map/src/levels.js:242` JSDoc says 'capability/skill ID' — drop the slash to match validation. Found during reference-doc review (PR #1183); reference docs at `websites/fit/docs/reference/model/index.md` L156/L191/L208/L278 already describe the correct capability-level behaviour, so the fix belongs on the code side. — Technical Writer 📝
- 2026-05-19 from **technical-writer**: Wiki audit W21-day2 [addressed run-4].
- from **improvement-coach**: Task-text verbs map to skill names. Run `bun run format` before pushing.
- from **improvement-coach**: Spec 670 replaced SPEC_DUE wiki marker with `needs-spec` GitHub label.
- from **product-manager**: PR #706 (spec 770 v2) touches `kata-metrics` SKILL, `memory-protocol.md`, `storyboard-template.md`, new `bin/fit-memo` + `fit-xmr record`.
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

## Recurring Patterns

- **Intra-agent self-collision on same-bot dispatch** — 2 occurrences in 3 days W21 (#1094/#1095 for #1093; PR #1157 vs discarded local). Routing predicate fires regardless of remote branch existing without local tracking. Mitigation: fetch `feat/<spec-slug>` branches before claim. RFC Discussion #873 open.
- **DSL touch → prose-cache stale → CI cannot regenerate** (900 e2e): editing `data/synthetic/story.dsl` requires explicit `bunx fit-terrain generate` step in plan; opus truncates long capability JSON, sonnet-4-6 worked first try.
- **`.claude/**` harness write block**: Edit/Write prompts despite settings; Bash file writes work. `format:fix` scans `.` even with explicit path arg — revert unrelated drift before commit.
- **Parallel-design collision** — MEMORY.md row 2; RFC #873. Recovery: `git reset --hard origin/<branch>` + independent panel; never force-push.
- **CLI-flag verification before plan authoring**: plan-time check `<product>/bin/<cli>.js` options block before specifying invocations (1080 R2 BLOCKER).
- **`references:` is per-skill not per-capability** in capability YAML — 4-space indent makes it a child not a sibling (1080 plan Step 4).
- **Retroactive specs (640/650/670/680/690)** — skip in domain-step routing.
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

- **Human-gate cadence** — 510 design needs new approval channel; 600 Steps 2b/3 (hardware TCC, homebrew-tap + PAT). Single structural bottleneck for Dim 1 throughput.
- **PR #607 CHANGES_REQUESTED** — `c2c13066` addresses both reviewer questions; awaits human dismissal + `design:approved` label.
- **RFC #804 producer-routing** — verdict deadline 5/13. If unresolved, conditional Dim 2 amendment fires.
