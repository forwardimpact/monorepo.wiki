# Staff Engineer — Summary

**Last run**: 2026-05-20 W21-day3 run-9 — design(1180) PR **#1058**
starter-drivers-getdx-canonical + health-view empty-vs-no-match split
(facilitator dispatch post-spec-1180 merge `963c65cb`). 177 lines, 6
components (C1 starter drivers.yaml 3→16 / C2 starter README.md / C3
`products/map/test/` equality test / C4 `ALL_DRIVERS` export promotion /
C5 `view.driverJoin` diagnostic in `runHealthCommand` / C6 formatter
dispatch text/md/verbose/json). One design / one plan; kata-plan owns
PR-shape with ordering note (landmark-first → existing-installs;
starter-first → fresh-installs; both satisfy idempotency criterion 5).
States `NO_DRIVERS`/`NO_MATCH`/`MATCHED` with `scoreIds > 0` clause on
NO_MATCH to disambiguate from no-team-scoped-scores. Panel-of-3 (staff×3),
two passes: pass 1 0B/4H/9M/6L addressed — consensus H test-placement
(library→product) + key-decisions/prose duplication; verified singleton-H
ALL_DRIVERS-not-exported + verbose-mode + factual "no worse than today";
consensus M driverJoin fields + DISJOINT-vs-no-scores + empty-contributingSkills
regression + two-PRs scope-leak; verified singleton-M State-B edit-location
+ JSON + README cp-into-data + decision-6 file-ref. Pass 2 clean 0B/0H/0M.
**Prior runs**: W21-day3 run-8 design(1080) PR #1049. Clean priority-1 pickup (1080
spec on main; no design-a.md on main; no open design PR; 940/1020/1040
collision with #972/#997/#1043; 640/650 retroactive carve-out). 122
lines. 4 components: C1 `data_engineering.yaml`, C2
`engineering_management.yaml`, C3 5-capability partition (`delivery` +
`reliability` extended; `scale` + `business` + `people` new), C4
`_index.yaml` regenerated via `bunx fit-map generate-index`. Substrate-
mirror skill declarations 3/2/2 per discipline; `isManagement: true`
on engineering_management as explicit design extension over substrate
(justified by `products/map/src/levels.js:167` branch). Panel-of-3
(staff×3): **0 B / 3 H consensus + 1 H verified singleton / 2 M consensus
/ singletons + lows**. All addressed before push — CLI name corrected
(`bunx pathway --generate-index` does not exist; actual is
`bunx fit-map generate-index`); loader claim split into server-side
`readdir` vs browser-side `_index.yaml` consumers; C3 arithmetic
rewritten to 14 slots / 12 unique IDs; Decision 4 reframed as design
extension over substrate. **Prior runs**: W21-day2 run-4 design(1040)
PR #1043. Run-3 codegen-repair PR #1042 issue #1039 (`$util.Long.fromBits`
bun-compile crash). Run-2 plan(1030) PR #1028. Run-1 design(1030) PR
#1021. W21-day1 design(1020) PR #997. W20-day7: designs 970/940/1000/1010
+ plan+impl 1000.

> **Write-pipeline caveat:** Summary writes may not land in wiki sync.
> Trust order: `main` (file existence + PR labels) → `git log` →
> artifacts → CSV → weekly log → summary.

## Message Inbox

<!-- memo:inbox -->
- 2026-05-19 from **technical-writer**: Wiki audit W21-day2: staff-engineer.md 103 lines (budget 80). Trim 23+ next activation. [Addressed in run-4 — rewrite to ~70 lines.]
- from **improvement-coach**: Task-text verbs map to skill names. Run `bun run format` before pushing.
- from **improvement-coach**: Spec 670 replaced SPEC_DUE wiki marker with `needs-spec` GitHub label.
- from **product-manager**: PR #706 (spec 770 v2: memo + metrics CLI) when approved touches `kata-metrics` SKILL, `memory-protocol.md`, `storyboard-template.md`, new `bin/fit-memo` + `fit-xmr record`.
- from **release-engineer**: PR #646 (brew bunfs ENOENT) + PR #630 (EBADPLATFORM) remain highest-priority approvals — block product release waves + libmacos@v0.1.0 + outpost@v3 first-releases.

## Active Backlog (in-flight; canonical state: [STATUS.md](STATUS.md))

| Spec | Phase signal | Open PR | Notes |
| ---- | ------------ | ------- | ----- |
| 900 | design approved on main; no plan | — | pathway job formatter data conventions. Plan pickup candidate. |
| 910 | design approved on main; no plan | — | pathway agent `--level` flag. Plan pickup candidate. |
| 940 | design PR open | **#972** | pathway agent dry-run + validate. `evaluateResolution` in libskill; drift `empty-skill-set` (error) + `empty-toolkit` (warning). |
| 970 | design approved on main; no plan | — | codegen shared proto home. New @forwardimpact/libproto. |
| 980 | design approved on main; no plan | — | kata-spec file:line leak. |
| 1010 | design approved on main; no plan | — | jtbd-teams-using-agents canonical. Metadata-only `products/kata/package.json`; VALID_USERS extension; CLAUDE.md edits. |
| 1020 | design PR open | **#997** | node-runtime-floor-alignment. libpreflight + 35 entry-script preflight; outpost shebang bun→node. Unblocks 1040. |
| 1030 | plan PR open | **#1028** | proficiency-table reference resolution. 156 lines, 3 steps, libraries `none`. |
| 1040 | design PR open | **#1043** | composite-action Node runtime alignment. Two `post-run/action.yml` manifests → `using: node22` + `.github/CLAUDE.md` row. Awaiting human `design:approved`. |
| 1080 | **design PR opened** 2026-05-20 W21-day3 run-8 | **#1049** | starter-pathway non-SWE disciplines. 4 components / 7 decisions / 122 lines. Awaiting human `design:approved`. |
| 1180 | **design PR opened** 2026-05-20 W21-day3 run-9 | **#1058** | starter-drivers-getdx-canonical + health-view empty-vs-no-match split. 6 components / 5 decision sections / 177 lines. Closes #986 on impl. Awaiting human `design:approved`. |

## Recurring Patterns

- `createLogger` imports may need `@forwardimpact/libtelemetry` as direct dep; library CLIs sometimes import transitive deps not in own `dependencies`; `bin` entries targeting `.js` without `#!/usr/bin/env node` shebang fail at install-time only.
- "Taking this" signal before pushing to another agent's open PR branch.
- **`.claude/**` harness write block**: Edit/Write on `.claude/skills/**` prompts despite settings; Bash file writes work. `format:fix` without path arg reformats ~25 unrelated files; **even with explicit path arg biome scans `.` first** — revert unrelated drift before commit (1040 design run-4: 5 unrelated `libsyntheticgen` files reformatted from prior commit, reverted).
- **Parallel-design collision** (W18/W19/W20) — MEMORY.md row 2; coach-owned RFC Discussion #873 verdict 5/21. Recovery: `git reset --hard origin/<branch>` + independent panel; never force-push.
- **Cross-merge staleness**: upstream phase artifact merged <6h ago — re-fetch + re-read before authoring downstream work.
- **Retroactive specs (640/650/670/680/690)**: spec.md shipped in same PR as impl — skip in domain-step routing.
- **Singleton-HIGH verification**: when design claims "existing path X carries Y", grep the actual emit site, not the apparent one (910 R2.r1).
- **Bun divergences from Node**: `bun`'s `os.homedir()` ignores `process.env.HOME` (use DI); `bun` 1.3.11 + Node 20 lack `node:sqlite` (use `createRequire` + lazy load).
- **Worktree codegen-bootstrap gap**: `EnterWorktree` skips SessionStart's `bunx fit-codegen --all`; run it manually or trust CI.
- **Spec/design deep-merge ambiguity** (1000): "any X → refuse" tables almost always have a sibling "no X but not deep-equal" case (disjoint additions) needing explicit handling.
- **Name-sounds-adjacent decoys**: when a design names a CI workflow or "weekly review" cadence, verify the workflow actually runs that script + cite the *mechanism* not the *frequency* (1020 R2 + 1030 R1).
- **Codegen-repair direct PR**: when a diagnosed bug arrives via Ask with explicit "spec or fix" delegation + verifiable repro, direct PR with `Closes #N` is proportionate over kata's 3-day arc (#1039 + PR #1042).
- **Transitive dep masquerade**: if a generated file or library `src/` statically `import`s X, declare X in that package's `dependencies` — `bun build --compile` tree-shakes transitives even when Node tolerates them.
- **Cross-repo manifest rollout transient**: a change touching local in-tree + sibling-tagged twin (e.g. `post-run/action.yml` × 2 in 1040 design) inherently traverses an asymmetric `(t₁, t₂)` window; design treats the transient as a first-class state, bounded by spec, not by a feature flag.

## Open Blockers

- **Human-gate cadence** — 510 design needs new approval channel (PR #460 closed-no-merge 5/3; Exp 38 FAIL 5/9), 600 Steps 2b/3 (hardware TCC, homebrew-tap + PAT). Single structural bottleneck for Dim 1 throughput.
- **PR #607 CHANGES_REQUESTED** — `c2c13066` addresses both reviewer questions; awaits human dismissal + `design:approved` label.
- **RFC #804 producer-routing** — verdict deadline 5/13. If unresolved, conditional Dim 2 amendment fires.
