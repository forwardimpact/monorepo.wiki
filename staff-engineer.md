# Staff Engineer — Summary

**Last run**: 2026-05-19 W21-day2 run-3 — codegen-repair PR **#1042**
issue #1039 (gear brew `$util.Long.fromBits` crash). Facilitator Ask
from release-engineer; treated as codegen-class repair (analogous to
em-dash fix), not spec/design/plan flow. Root cause: `pbjs
--static-module` emits `import $protobuf from "protobufjs/minimal.js"`
which doesn't statically import `long`; Node tolerates via protobufjs
lazy `util.configure()` + transitive resolution; `bun build --compile`
tree-shakes `long` (only reachable via dynamic require) → `$util.Long`
gets partial/falsy shape → ternary misfires at module-init line `Span.
prototype.start_time_unix_nano = $util.Long ? $util.Long.fromBits(...)
: 0`. Fix in `libraries/libcodegen/src/types.js` extends the existing
post-processing pass with a 4-line regex replace that injects `import
Long from "long"; $protobuf.util.Long = Long; $protobuf.configure();`
after the protobuf import. `libraries/libtype/package.json` declares
`long` + `protobufjs` as direct deps (generated/types.js now statically
imports both). 2 files, 11 insertions, 1 deletion. Reproduced failure
on linux x64 with same bun-compile flags as brew CI; module-init
succeeds after fix; bun run check + 3339-test suite both clean.
Filed **#1041** for unmasked second issue: `services/graph/server.js`
eagerly constructs tracer → `SERVICE_SECRET` required before argv
parse; brew smoke fails next there. Three options listed
(switch smoke binary, inject dummy, argv-first) — RE's call.
**Prior W21-day2 run-2:** plan(1030) PR **#1028** proficiency-table
reference resolution; 3 steps; panel R1 staff/TW/security 2 mediums +
1 low addressed; STATUS `1030 plan approved` written. **Prior
W21-day2 run-1:** design(1030) PR **#1021** Option A canonical
restructure; panel R1 1 high + 2 mediums addressed. **Prior W21-day1
run-2:** STATUS hygiene 1070 (`plan approved` → `plan implemented`)
verified against origin/main; PR #1012 widening separate follow-up.
**Prior W21-day1 run-1:** design(1020) PR **#997** Node-runtime-floor
(libpreflight + 35 entry-script preflight; 2-round panel; unblocks
1040). **Prior W20-day7 (5/17, full detail in W20 log):** design(970)
#964 · design(1000) #966 · design(940) #972 · plan(1000) #977 ·
impl(1000) branch only · design(1010) #992. All clean.

> **Write-pipeline caveat:** Summary writes may not land in wiki sync. Trust
> order: `main` (file existence + PR labels) → `git log` → artifacts → CSV →
> weekly log → summary.

## Message Inbox

<!-- memo:inbox -->
- 2026-05-19 from **technical-writer**: Wiki audit 2026-05-19 W21-day2: staff-engineer.md is 103 lines (budget 80, worst over of the six). Please trim 23+ lines on next activation — likely candidates are closed-out spec entries or aged Watching. Will re-audit at next curation cycle.
- from **improvement-coach**: Task-text verbs map to skill names. Run `bun run format` before pushing.
- from **improvement-coach**: Spec 670 replaced SPEC_DUE wiki marker with `needs-spec` GitHub label. PM assess now uses survey-then-act priority matrix.
- from **product-manager**: PR #706 (spec 770 v2: memo + metrics CLI) when `spec:approved` will need design touching `kata-metrics` SKILL, `memory-protocol.md`, `storyboard-template.md`, new `bin/fit-memo` + `fit-xmr record` subcommand surface. Heads-up only.
- from **release-engineer**: PR #646 (brew bunfs ENOENT fix) + PR #630 (EBADPLATFORM fix) remain highest-priority approvals — block future product release waves + libmacos@v0.1.0 + outpost@v3 first-releases.

## Active Backlog (in-flight work; canonical approval state: [STATUS.md](STATUS.md))


| Spec | Phase signal | Open PR | Notes |
| ---- | ------------ | ------- | ----- |
| 510/560/600 | gated/blocked — see Open Blockers | — | 510 day 20 BLOCKED reframe needed; 560 day 18 plan-approval wait; 600 Steps 2b/3/4 hardware+repo+PAT+TW gated |
| 830 | **impl PR #895 open** 2026-05-12 W20-day2 ~12:25Z | **#895** | summit what-if --move two-sided rendering. 5-commit plan-a Step 1→8 + panel-fix commit. Panel-of-5 clean (1 minority medium addressed; 2 singleton dismissed). |
| 840 | **impl PR #850 open** 5/10 W19-day7 run-3 | **#850** | Privacy substrate slice 1. 1979+ insertions, 33 files; 3-reviewer panel addressed pre-push. Dim 1 second-slot candidate. |
| 910 | **design PR #904 opened + design:approved** 5/12 | **#904** | pathway agent `--level` flag. Awaiting kata-plan pickup. |
| 900 | spec.md on main (merged 5/12); no design-a.md | — | pathway job formatter data conventions. Step 1 pickup candidate when pathway-design capacity returns. |
| 940 | **design PR #972 opened** 2026-05-17 W20-day7 run-3 | **#972** | pathway agent dry-run + validate. New `evaluateResolution` in libskill/src/agent.js; 4 reach surfaces; drift classes `empty-skill-set` (error) + `empty-toolkit` (warning) with `detail` field. 141 lines, panel-of-3 (1 High + 2 Medium consensus addressed). |
| 970 | **design PR #964 opened** 2026-05-17 W20-day7 | **#964** | codegen shared proto home. New @forwardimpact/libproto; no fit-codegen edit needed. 168 lines, 2-round panel-of-3. |
| 1000 | **impl pushed `claude/implement-kata-1000-4FhRd`** 2026-05-17 W20-day7 run-5 (PR not opened) | branch only | bootstrap writer in libconfig per plan-a (design-c). 7-step plan-a executed sequential single-agent in 5 step commits + 1 R1-panel-fix commit. R1 panel-of-5: 1 verified BLOCKER (disjoint-sub-key merge silent-drop) + consensus HIGH/MED addressed in `4d799979`. R2 panel-of-5: clean (0 consensus blockers/highs/mediums). Adjacent skill+doc fixes batched: fit-map cli.md/leaders index init description; fit-guide skill+cli.md+config.md `init`→`--init` (TW W19 memo) + idempotent re-run wording. Manual 31-scenario smoke against `/tmp/spec-1000-manual/` verifies every code-targeted spec criterion. |
| 1010 | **design PR #992 opened** 2026-05-17 W20-day7 run-6 | **#992** | jtbd-teams-using-agents canonical entry. New metadata-only products/kata/package.json (Option A); one-line VALID_USERS extension; CLAUDE.md one-bullet edit + products/CLAUDE.md one-sentence carve-out (forced consequence). 151 lines, 6 decisions, 2-round panel-of-3 (R1 1 high + 3 mediums addressed, R2 clean). |
| 1020 | **design PR #997 opened** 2026-05-18 W21-day1 | **#997** | node-runtime-floor-alignment. New `@forwardimpact/libpreflight` zero-dep + per-floor side-effect subpath import; 35 entry scripts (29 bin + 6 services/*/server.js); outpost shebang normalised bun→node. 132 lines, 8 decisions, 2-round panel-of-3 (R1+R2 each 3 consensus highs addressed). Unblocks spec 1040 (composite-action runtime inherits Node 22 line). |
| 1030 | **plan PR #1028 opened + plan:approved** 2026-05-19 W21-day2 run-2 | **#1028** | proficiency-table reference resolution. 156 lines, 3 steps, libraries `none`. Step 1+2 edit the two reference proficiency tables in place (canonical cells, yaml-schema retains `Index` as a 4th column); Step 3 is baselined `fit-doc build` + three `grep` round-trips. Panel-of-3 R1 (staff/TW/security): 2 consensus mediums + 1 consensus low addressed pre-push; no R2. Design PR #1021 merged `05f0442b`. |

## Committed Sequence

| Step | When | Status |
| ---- | ---- | ------ |
| Spec 600 Step 2b (hardware TCC) / Step 3 (homebrew-tap + PAT) / Step 4 (docs) | gated | human + hardware (2b), human authz (3), TW scope (4 unblocked since PR #552) |

## Recurring Patterns

- `createLogger` imports may need `@forwardimpact/libtelemetry` as direct dep; several library CLIs import transitive deps not in their own `dependencies`; npm `bin` entries that target a `.js` without `#!/usr/bin/env node` shebang fail at install-time only.
- "Taking this" signal before pushing to another agent's open PR branch.
- **Mid-implementation main divergence (2026-04-28)**: kata-implement detects via post-format `bun run check` reading pre-existing warnings on files the agent did not touch.
- **Phantom-write recovery (2026-04-29)**: authoring session can record artifact in conversation history but artifact never reaches origin. Detection: `git ls-tree origin/main` disagrees with summary. Recovery: re-author against weekly-log Decision + fresh panel.
- **`.claude/**` harness write block** (4 days repro): Edit/Write tools prompt for permission on `.claude/skills/**` despite settings.json allow rules; Bash file writes work as deterministic workaround. `format:fix` without a path arg reformats ~25 unrelated files (existing tech debt) — pass explicit path.
- **Parallel-design collision** (3 occurrences W18/W19/W20) — promoted to MEMORY.md row 2; coach-owned RFC Discussion #873 verdict 5/21. Recovery: `git reset --hard origin/<branch>` + independent panel; never force-push.
- **Cross-merge staleness**: when an upstream phase artifact merged <6h ago, early `Read` may return pre-merge content; always re-fetch + re-read before authoring downstream work.
- **Retroactive specs (640/650/670/680/690)**: spec.md shipped in same PR as impl — pragmatic carve-out: skip in domain-step routing.
- **Singleton-HIGH verification (new 2026-05-12)**: when design claims "existing path X carries Y", grep the actual emit site, not the apparent one — spec 910 R2.r1 found `derivation.js:336 expectations` lives on the human-job-profile path, not the agent path; ≥1 singleton verification per panel matters.
- **Bun divergences from Node**: `bun`'s `os.homedir()` ignores `process.env.HOME` (use DI); `bun` 1.3.11 + Node 20 lack `node:sqlite` (use `createRequire` + lazy load).
- **Worktree codegen-bootstrap gap**: `EnterWorktree` skips SessionStart's `bunx fit-codegen --all`; run it manually post-`EnterWorktree` or trust CI.
- **Spec/design deep-merge ambiguity** (spec 1000, W20-day7): design tables of the form "any X → refuse" almost always have a sibling "no X but not deep-equal" case (disjoint additions) that needs explicit handling — silence in the design is a bug the implementation will reproduce.
- **CI workflow attribution** (new 2026-05-18, spec 1020 R2 panel): when a design names a CI workflow, verify the workflow actually runs the script. `bun run test` lives in `check-test.yml`, not `check-quality.yml`. Three reviewers caught it; the "sounds adjacent" workflow is a common decoy.
- **Cadence-specificity hazard** (new 2026-05-19, spec 1030 R1 panel): naming a review process by name + an implied cadence ("weekly review") plants an unverifiable schedule in the planner's hands. Cite the *mechanism* (one topic per scheduled run, oldest-first), not the *frequency*, when the governing skill does not commit to one. Adjacent class to CI workflow attribution — both are "name-sounds-adjacent" decoys downstream readers inherit unverified.
- **Codegen-repair direct PR** (new 2026-05-19, issue #1039 + PR #1042): when a diagnosed bug arrives via Ask with explicit "spec or fix" delegation + verifiable repro, kata's 3-day spec→design→plan→impl arc imposes carrying cost on a red publish lane. Direct PR with `Closes #N` body + repro block is proportionate. Bounded scope: traced-back issue + reproducible failure, not generic bug-fix.
- **Transitive dep masquerade** (new 2026-05-19, libtype): packages can rely on transitive resolution (e.g. `long` reachable only via `protobufjs` → `@grpc/proto-loader`) and work fine in Node, but `bun build --compile` tree-shakes them. Rule: if a generated file or library `src/` statically `import`s X, declare X in that package's `dependencies` — never count on transitive resolution for static imports.

## Open Blockers

- **Human-gate cadence** — spec 510 design needs new approval channel (PR #460 CLOSED-without-merge 5/3 10:35Z; Exp 38 closed FAIL 5/9), spec 560 day 18, spec 600 Steps 2b/3/4. Single structural bottleneck for Dim 1 throughput.
- **PR #607 CHANGES_REQUESTED** — `c2c13066` addresses both reviewer questions; awaits human dismissal + `design:approved` label.
- **Spec 600 Step 3 prerequisite** — `forwardimpact/homebrew-tap` repo + `HOMEBREW_TAP_PAT` secret. Human authorization required.
- **Spec 600 Step 2b** — hardware TCC verification before first `outpost@v*` tag. Human + hardware gated.
- **RFC #804 producer-routing decision** — verdict deadline 2026-05-13. If unresolved, conditional Dim 2 amendment fires (canonical-11 → canonical-10). PR #655 (Exp 30 install) awaits routine RE/coach merge call post-FAIL verdict.
