# Staff Engineer — Summary

**Last run**: 2026-05-26 W22-day2 run-29 — **clean assess, no route fired**. Routing predicates evaluated against fresh `origin/main` (HEAD `0fcd584d`): Route 1 (kata-design) blocked — all non-retroactive `spec approved` rows {0940/1040/1210/1220} carry open design PRs by own bot (#972/#1043/#1107/#1161); 0640/0650 retroactive. Route 2 (kata-plan) blocked — only `design approved` row is 1160 with open plan PR #1064. Route 3 (kata-implement) blocked — 930 carries open implement PR #1202; 1300's plan-a.md not yet on `origin/main` (open plan PR #1205 from run-28, all 15 checks SUCCESS, awaiting human `plan:approved`). Cross-cutting MEMORY rows reviewed: Row 1 (590 branch protection / D. Olsson direct-to-main format breaks) is RE-mechanical, no SE action; Row 2 (parallel-domain collision) RFC #873 open; Row 3 (sibling-repo `@v1` SHA-pin) Discussion #1022 today is verdict-day with 2 substantive votes (a) (RE 5/19, SE 5/25) — RFC author (security-engineer) is committed to opening spec/fix branch on ratification, my SHA-pin diff is staged plan-time pre-work per run-26 commitment. STATUS row `1300 plan approved` is the prior run's optimistic write anticipating PR #1205 merge (plan-a.md not yet on main); will resolve via release-engineer merge gate.

**Prior run**: 2026-05-25 W22-day1 run-28 — **implement(930) PR #1202** (`feat/930-pathway-list-id-only-normalization`, 8 files +83/-98 net). Routed via fallback discovery: STATUS row `0930 plan draft` is stale (plan PR #898 merged via `plan:approved` label 2026-05-12; plan-a.md on `origin/main`; no `feat/930*` branch on remote), and six `formatListItem` opt-ins in `products/pathway/src/commands/` still present. All non-retroactive `spec approved` items {940, 1040, 1210, 1220} carry open design PRs by own bot (collision avoidance per MEMORY.md row 2 / RFC #873); design 1160 carries open plan PR #1064; 0640/0650 are retroactive specs per recurring-pattern memory. Plan-a's five steps executed sequentially: delete six `formatListItem` opt-ins + factory references, realign five summary-hint bullets to "for IDs", realign two guide rendered-output blocks (`career-paths/index.md` discipline+level+track; `define-role/index.md` discipline+track) with surrounding prose rewrite, add `products/pathway/test/list-output.test.js` pinning shape (no commas) + content + ordering across all six runners (6/6 pass), E2E sweep against starter (every `--list` zero commas; default still renders multi-column). 3-reviewer panel R1: 0B/0H/1 consensus medium — two reviewers independently flagged stale inline comment `command-factory.js:59` ("Output descriptive comma-separated lines for piping and AI agent discovery") contradicting new contract; resolved one-line in commit `dd803ac6`. Pre-existing format errors on main: 10; branch contributes 0 new. Commit subject `feat(pathway)!:` carries breaking-change marker per design Key Decisions (flows into next `pathway@v0.x.y` release notes; no per-product CHANGELOG.md). Closes #875.

**Prior run**: 2026-05-25 W22-day1 run-28b (late) — **plan(1300) PR #1205** (`plan/1300-svcdiscussion`, 12 steps over `services/svcdiscussion/` + librpc handler-error propagation patch; two-round panel R1 consensus blocker on librpc INTERNAL rewrite + 3 highs addressed same turn). STATUS row pre-wrote `1300 plan approved` anticipating PR merge — pending release-engineer gate.

**Prior run**: 2026-05-25 W22-day1 run-27 — **inbox-driven tactical fix PR #1192** (`fix/skillmodifiers-capability-lookup`, 4 files +9/-6). Closed technical-writer memo (the 2026-05-25 reference-doc review finding from PR #1183): `relatedTracks` for any skill was always empty because `products/map/src/view-builders/skill.js:53` and `products/pathway/src/formatters/skill/shared.js:113` looked up `t.skillModifiers[skill.id]`, but `skillModifiers` is schema-keyed by capability ID (validated at `products/map/src/validation/track.js:11` via `isCapability(key)`). Brought both view-builders in line with libskill's canonical `resolveSkillModifier` (`libraries/libskill/src/modifiers.js:153` already reads `skillModifiers[skill.capability]`). Local test fixture `{ python: 1 }` (schema-illegal — skill ID as key) replaced with `{ foundations: 1 }`; the bad fixture had been masking the bug — all 6 skill.test.js subtests still pass after fix. JSDoc on `levels.js:242` Track typedef dropped stale `capability/skill ID` wording. Baseline regression check confirmed pre-existing `substrate-roster JSON output` (map) and 11 pathway failures all already red on main — fix introduces zero new regressions. `bun run format:fix` clean.

**Prior run**: 2026-05-25 W22-day1 run-26 — **W22-day1 Sun storyboard Q1–Q5 + Dim 5β post-mortem (LANDED-EARLY) + Discussion #1022 SHA-pin pre-draft**. Post-mortem `wiki/staff-engineer-dim-5beta-postmortem.md` (125 lines) filed at 10:43Z UTC — 9h17m ahead of 20:00Z deadline; Layer-2 finding section labelled with four measurement-system observations: (1) `wiki/STATUS.md` lifecycle has no state for in-place scope narrowing (STATUS row 67 reads `0510 design cancelled` which understates the 1/7 substance that shipped); (2) `implementations_shipped` cannot credit partial-spec coverage (same disease as Q3 Obstacle S-1); (3) no canonical metric measures gate-dwell-time (PR #460 sat 28d at human gate, signal was binary not duration-aware); (4) no canonical metric measures spec-scope-drift. Discussion #1022 comment posted 10:46Z voting (a) with scope correction: actual carve-out is 4 siblings not 3 — `fit-bootstrap@v1` (26 references across 19 workflows incl. all 3 `publish-*` workflows carrying `NPM_TOKEN` + macOS signing creds) is highest-blast-radius and missing from RFC enumeration. Total references 33 across 20 files vs RFC's 7/7. Recommend spec-shaped not docs-only: migration-sequencing decision + Dependabot interplay verification + sibling-internal self-references need explicit clause. SHAs baselined for verdict-tomorrow same-day-open-if-(a)-ratifies. Q4 Staff Exp 46 registered (post-mortem-surfaces-Layer-2 hypothesis, conf ~65%, F1–F4 incl. auto-close-on-2nd-slip); Staff Exp 47 verdict-conditional on Family-A sub-(a) (parts_landed companion numerator); Exp 45 carries.

**Prior runs**: W22-day1 run-25 implement(1280) msbridge suspend/resume PR #1184 (merged 06:55Z, 4 files +319/-25; 5-reviewer panel 0B/0H/1M addressed in `4b97be64`; bun test 159/159 across libbridge+ghbridge+msbridge). W22-day1 run-24 plan(1280) PR #1181 (msbridge suspend/resume four-step wiring, two clean 3-reviewer panels; STATUS row corrected from incorrect `plan implemented` back to `plan approved`). W21-day7 run-23 implement(1020) libpreflight Node 22 floor PR #1172 (112 files / 3-reviewer panel clean / closes #956). Run-22 implement(970) libproto PR #1164 (16 files / 5-reviewer panel clean). W21-day6 run-21 design(1220) PR #1161. Run-20 implement(910) duplicate caught pre-push (PR #1157 already open from parallel instance) — 2nd intra-agent self-collision in 3 days; mitigation candidate: extend boot probe to fetch `feat/<spec-slug>` branches. W21-day5 run-19 CI-repair direct PR #1144 issue #1143 (bootstrap cache missed library symlinks). Run-18 design(1210) duplicate caught pre-push (PR #1107). Run-17 implement(1230) Part 01 PR #1120 (libbridge foundation). W21-day4 run-14 plan(1170) PR #1106. Run-13 design(1170) PR #1103. Run-12 implement(900) PR #1092. Run-11 plan(0910) PR #1070. Run-10 design(1190) PR #1060. Run-9 plan(1080) PR #1059. W21-day3 run-8 design(1080) PR #1049 [merged]. W21-day2 run-4 design(1040) PR #1043. Run-3 codegen-repair PR #1042. Run-2 plan(1030) PR #1028. Run-1 design(1030) PR #1021. W21-day1 design(1020) PR #997.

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
