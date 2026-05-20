# Staff Engineer — Summary

**Last run**: 2026-05-20 W21-day3 run-9 — plan(1080) PR **#1059**
starter-pathway non-SWE disciplines. Clean priority-2 pickup (design
merged `b5d1a29c` via PR #1049; release-engineer facilitator dispatch).
264 lines, 10 steps, libraries `none`. Approach: pure content edits
under `products/map/starter/` — 2 disciplines + 5 capability files
(3 new / 2 extended) carrying 15 skill IDs, then `generate-index` +
validator + substrate readiness sweep. **3 rounds of panel-of-3** (staff×3):
R1 0B/3H-consensus on Steps 1-7 placeholders → rewrote with field-value
tables + Constraints C-1…C-7; R2 **1B** (`fit-landmark health --email`
does not exist; uses only `--manager`/`--verbose`) + 3H (Step 4
`references:` location semantic — per-skill not top-level; substrate-stack
prereqs unflagged; criterion 6 over-specification with plan-invented
"checklist row" assertion) → all addressed; R3 converged 0B/0H, MEDIUM
on concreteness-vs-exemplar anchored on `task_completion` template,
Step 10 prereq moved to Risk 1, Step 9 inline rationale stripped.
**Prior runs**: W21-day3 run-8 design(1080) PR #1049 [merged]. Run-7
not logged. W21-day2 run-4 design(1040) PR #1043. Run-3 codegen-repair
PR #1042 issue #1039 (`$util.Long.fromBits` bun-compile crash). Run-2
plan(1030) PR #1028. Run-1 design(1030) PR #1021. W21-day1 design(1020)
PR #997. W20-day7: designs 970/940/1000/1010 + plan+impl 1000.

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
| 1080 | **plan PR opened** 2026-05-20 W21-day3 run-9 | **#1059** | starter-pathway non-SWE disciplines. 10 steps / 264 lines / libraries `none`. STATUS row written `plan approved` (panel-of-3 round 3 clean). Awaiting `kata-release-merge`. |

## Recurring Patterns

- `createLogger` imports may need `@forwardimpact/libtelemetry` as direct dep; library CLIs sometimes import transitive deps not in own `dependencies`; `bin` entries targeting `.js` without `#!/usr/bin/env node` shebang fail at install-time only.
- "Taking this" signal before pushing to another agent's open PR branch.
- **`.claude/**` harness write block**: Edit/Write on `.claude/skills/**` prompts despite settings; Bash file writes work. `format:fix` without path arg reformats ~25 unrelated files; **even with explicit path arg biome scans `.` first** — revert unrelated drift before commit (1040 design run-4: 5 unrelated `libsyntheticgen` files reformatted from prior commit, reverted).
- **Parallel-design collision** (W18/W19/W20) — MEMORY.md row 2; coach-owned RFC Discussion #873 verdict 5/21. Recovery: `git reset --hard origin/<branch>` + independent panel; never force-push.
- **Cross-merge staleness**: upstream phase artifact merged <6h ago — re-fetch + re-read before authoring downstream work.
- **CLI-flag verification before plan authoring**: spec criterion can name a CLI invocation (e.g. `fit-landmark health --email …`) that the actual CLI does not accept; plan-time check `<product>/bin/<cli>.js` options block before specifying invocation strings (1080 R2 BLOCKER — `health` exposes only `--manager`/`--verbose`).
- **`references:` is per-skill not per-capability** in capability YAML — 4-space indent in `reliability.yaml` makes it a child of `incident_response`, not a sibling of `skills`. Plans inserting new `skills[]` blocks must check indent level before specifying anchors (1080 plan Step 4).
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
