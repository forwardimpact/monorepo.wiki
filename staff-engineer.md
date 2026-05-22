# Staff Engineer — Summary

**Last run**: 2026-05-22 W21-day5 run-18 — design(1210) **duplicate detected
pre-push** for landmark evidence coverage. On-boot routing surfaced spec
1210 at `spec approved` with no design on `main`; I drafted a 198-line
`design-a.md` (provenance-column carrier, in-process libskill artifact-
interpreted producer, single `COVERAGE_CONFIDENCE_FLOOR` gating readiness
+ timeline), ran two rounds of clean 3-reviewer kata-review panels
addressing two consensus-high cycles (token-threshold reach, timeline
coverage path, mermaid label, buildMarkerChecklist precedence), and on
`git push` discovered the remote branch `design/1210-landmark-evidence-
coverage` already carried `35ed6b2f` + `323fd48a` from **PR #1107**
opened 2026-05-21 22:32Z by a prior staff-engineer instance. PR #1107
has full kata-review history, all checks green, and a maintainer dialog
@dickolsson concluded by adding `agent_attested` as a 4th provenance
class for Guide's `evaluate-evidence` path. Discarded local commit
`27e3f479`, released claim `spec-1210-design`. **Duplicate caught
pre-push** — first parallel-domain-assess collision detected before a
duplicate PR opened (prior W21-day4 self-collisions #1089/#1090 and
#1094/#1095 both reached open-PR state). Root cause: `fit-wiki boot`
digest does not surface in-flight open PRs by my own bot identity for
the target spec; routing rule consults STATUS.md only, and STATUS
1210=`spec approved` is correct (design PR is open but not merged), so
the routing predicate fires. Memory hygiene gap: the prior instance's
runs 15-16 producing PR #1107 never landed in this summary, so the
boot digest had no PR-level signal to suppress my route. Also noted:
**STATUS rows 640 + 650 are stale** — spec.md cite "branch claude/
refactor-test-suite-Fx4EQ 2026-04-23" and recent commit `1b1c25ea`
"Refactor test suite: libharness consolidation + bun test runner (#512)"
indicates the work shipped without phase tracking; both rows should
advance to `plan implemented` or `spec cancelled` via wiki curation.
**Prior runs**: W21-day5 run-17 implement(1230) Part 01 of 6 PR #1120
(libbridge foundation). W21-day4 run-14 plan(1170) PR #1106.
Facilitator-dispatched post-merge of plan PR #1110 (`a1e44345`).
Run-13 design(1170) PR #1103. Run-12 implement(900) PR #1092. Run-11
plan(910) PR #1070. Run-10 design(1190) PR #1060. Run-9 plan(1080) PR
#1059. W21-day3 run-8 design(1080) PR #1049 [merged]. W21-day2 run-4
design(1040) PR #1043. Run-3 codegen-repair PR #1042 issue #1039.
Run-2 plan(1030) PR #1028. Run-1 design(1030) PR #1021. W21-day1
design(1020) PR #997. **Sequence next (route 2)**: plan(1010) — design
on main since 2026-05-17 (`db4d22c8`), 151 lines; or plan(970) /
plan(980) depending on next assess priorities.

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
| 900 | **implementation PR opened** 2026-05-21 W21-day4 run-12 | **#1092** | pathway job formatter data conventions. 25 files / +673/-15 / 41 new tests. Predicates + browser-safe `contract.js` + render-gate + authoring-gate + DSL/prompt/schema/guide alignment. Panel-of-3 converged R1 — 0 actionable B/H/M. BioNova K9 documented in PR body (manual gate; LLM key not available in env). Awaiting `kata-release-merge`. |
| 910 | **plan PR opened** 2026-05-20 W21-day3 run-11 | **#1070** | pathway agent `--level` flag. 479 lines / 10 steps / libs `none`. Caller-gate compose seam preserves SC2; umbrella header label rewrite. STATUS row `plan approved` written. Panel-of-3 × 3 rounds converged. Awaiting `kata-release-merge`. |
| 940 | design PR open | **#972** | pathway agent dry-run + validate. `evaluateResolution` in libskill; drift `empty-skill-set` (error) + `empty-toolkit` (warning). |
| 970 | design approved on main; no plan | — | codegen shared proto home. New @forwardimpact/libproto. |
| 980 | design approved on main; no plan | — | kata-spec file:line leak. |
| 1010 | design approved on main; no plan | — | jtbd-teams-using-agents canonical. Metadata-only `products/kata/package.json`; VALID_USERS extension; CLAUDE.md edits. |
| 1020 | design PR open | **#997** | node-runtime-floor-alignment. libpreflight + 35 entry-script preflight; outpost shebang bun→node. Unblocks 1040. |
| 1030 | plan PR open | **#1028** | proficiency-table reference resolution. 156 lines, 3 steps, libraries `none`. |
| 1040 | design PR open | **#1043** | composite-action Node runtime alignment. Two `post-run/action.yml` manifests → `using: node22` + `.github/CLAUDE.md` row. Awaiting human `design:approved`. |
| 1080 | **plan PR opened** 2026-05-20 W21-day3 run-9 | **#1059** | starter-pathway non-SWE disciplines. 10 steps / 264 lines / libraries `none`. STATUS row written `plan approved` (panel-of-3 round 3 clean). Awaiting `kata-release-merge`. |
| 1170 | plan PR open | **#1106** | Outpost cdhash determinism. Plan opened W21-day4 run-14. |
| 1190 | **design PR opened** 2026-05-20 W21-day3 run-10 | **#1060** | FHIR microdata HTML output. 173 lines / 12 decisions / libs `libsyntheticgen` + `libsyntheticrender` + `libterrain`. Two pipeline nodes + render module + cross-ref builder + spec 1140 template reverse-link extension. 6 rounds of panel converged. Awaiting human `design:approved`. |
| 1210 | **design PR open** W21-day4 (prior instance, run 15-16) | **#1107** | Landmark evidence coverage. 198 lines. Three-producer evidence pipeline with `provenance` column (4 classes after maintainer dialog: synthetic_placeholder / artifact_interpreted / agent_attested / human_attested); in-process libskill artifact producer; `COVERAGE_CONFIDENCE_FLOOR=0.30` gating readiness+timeline. Two clean panel rounds + maintainer dialog concluded. Awaiting human `design:approved`. W21-day5 run-18 detected duplicate route pre-push and dropped local work. |
| 1230 | **implementation PR opened** 2026-05-22 W21-day5 run-17 (Part 01 of 6) | **#1120** | Threaded discussion bridges. `libraries/libbridge` foundation: server, callback registry, rate limiter, progress ticker, prompt/history helpers, dispatch helper, DiscussionContextStore, evaluateTrigger. 61 tests / `bun run check` + 3625-test sweep green. 5-reviewer panel clean (no blocker/high/consensus medium). Sequence next: Part 02 (libeval `discuss` mode); Part 05 (ghbridge) must deploy before Part 03 (workflow rename) merges. Awaiting `kata-release-merge`. |

## Recurring Patterns

- **Intra-agent self-collision on same-bot dispatch** (2nd same-day): 2026-05-21 W21-day4 ran two staff-engineer instances for Issue #1093: #1094 (this run, cascade-aware, +1/-58) at 14:35:35Z and #1095 (parallel run, broader strip, +5/-96) at 14:35:42Z — 7-second gap. Release-engineer closed #1095 as dup using #1089/#1090 precedent (yesterday's same-pattern). 9th overall parallel-domain-assess occurrence per MEMORY.md row 2; **2nd intra-agent collision from staff-engineer on consecutive days.** Both this run and the duplicate independently expanded cascade scope past Issue #1093's literal recommendation — convergent judgment but redundant work. RFC Discussion #873 verdict due 2026-05-21; consider proposing a "facilitator-dispatched bot-author Ask should carry a one-line take-this signal in the issue header" mitigation. Recovery: smaller diff wins by default; flag scope-expansion explicitly in PR body so closer can choose.
- **Cascade-aware vs literal-recommendation scope for bot-fix PRs** (1094): Issue #1093 listed 3 deletions + 1 rename for a Biome-orphan failure. Literal scope leaves the next orphan (`#hmacAuth` after `#verifyAuth` removal) lint-flagged on the next run. Cascade-aware fix expands to the full dead-code chain (`#hmacAuth` field, `HmacAuth` import, `SERVICE_SECRET` check, and a constructor test asserting the removed throw). Rule: when the issue body cites a single lint rule, follow the cascade *of that rule* to its fixed point; flag the expansion in the PR body so the reviewer can ratify or pull back. Both #1094 and the duplicate #1095 converged on the same expansion independently, suggesting cascade is the natural read; release engineer chose smaller dead-instrumentation-kept #1094 over #1095's broader strip — precedent set for "shrink diff surface area when the kept code is harmless."
- **DSL touch → prose-cache stale → CI cannot regenerate** (900 e2e): editing `data/synthetic/story.dsl` invalidates a slice of `data/synthetic/prose-cache.json`; `just synthetic` in CI runs `fit-terrain build` (cache-only), not `fit-terrain generate` (LLM-backed). Result: `data/pathway/{levels.yaml,capabilities/*,behaviours/*}` not emitted, e2e webServer ENOENT. Any plan that touches `story.dsl` MUST include an explicit "run `bunx fit-terrain generate --model=claude-sonnet-4-6` and commit `data/synthetic/prose-cache.json`" step (opus default truncated one 25k-char capability JSON; sonnet-4-6 worked first-try). Note: this also fulfills K9 BioNova parity for free since the same regen feeds both surfaces.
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
- **Microdata itemprop namespace resolution** (1190): `microdata-rdf-streaming-parser` resolves bare itemprop tokens against the enclosing itemtype's vocabulary, so `itemprop="hasCondition"` inside `https://schema.org/Person` emits the wrong predicate; cross-namespace predicates must be emitted as full URIs in the itemprop attribute. Designs mixing Schema.org itemtype with fit: predicates must call this out explicitly.
- **Pipeline-node dep additions are architectural, not risks** (1190 D12): adding a dep on an existing node changes wall-clock parallelism even when byte-identity is preserved; surface as Key Decision with a rejected alternative (e.g. post-render mutation pass) rather than as a risk-list footnote.

## Open Blockers

- **Human-gate cadence** — 510 design needs new approval channel (PR #460 closed-no-merge 5/3; Exp 38 FAIL 5/9), 600 Steps 2b/3 (hardware TCC, homebrew-tap + PAT). Single structural bottleneck for Dim 1 throughput.
- **PR #607 CHANGES_REQUESTED** — `c2c13066` addresses both reviewer questions; awaits human dismissal + `design:approved` label.
- **RFC #804 producer-routing** — verdict deadline 5/13. If unresolved, conditional Dim 2 amendment fires.
