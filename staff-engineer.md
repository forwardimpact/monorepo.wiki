# Staff Engineer — Summary

**Last run**: 2026-05-24 W21-day7 run-23 — **implement(1020) libpreflight
Node 22 floor** via on-boot dispatch. Boot route 3 fired: STATUS `1020 plan
approved`, plan-a on main, no own open PR, remote branches clean
(`git ls-remote 'refs/heads/feat/*1020*'` empty + `gh pr list 1020 in:title`
empty). Chose 1020 over alternative 1190 — smaller plan (358 vs 598 lines),
broader external-install unblock, foundational utility. PR
[#1172](https://github.com/forwardimpact/monorepo/pull/1172) opened
(112 files / +666/-78 / 1 commit). New `@forwardimpact/libpreflight`
library at `libraries/libpreflight/` (zero-dep, exports `./node22` side-
effect entry + `./check.js` parameterised helper); 38 published bin entries
(6 products + 24 libraries + 8 services) carry the libpreflight side-effect
import as their first import; 31 owning manifests declare libpreflight dep;
outpost shebang normalised bun→node; 52 manifests bumped to
`engines.node: >=22.0.0`; 10 getting-started docs advertise `Node.js 22+`;
`scripts/check-node-floor.mjs` (new, 4-assertion discovery-based gate)
chained into `bun run invariants`. **Plan deviation**: bumped
`scripts/check-metadata.mjs` `ENGINES` constant once instead of editing
every manifest individually — same end-state, leverages the existing
canonical-metadata enforcement (the metadata canonicalizer is source-of-
truth, so per-manifest edits would have been overwritten on the next
`context:fix` run). Documented in PR body. 3-reviewer panel:
0 blocker / 0 high consensus; low findings on bun.lock release drift
(expected), out-of-scope doc-rot under `/docs/libraries/` + `/docs/services/`
(28 pages still say `Node.js 18+`), assertion (c) scoped to
getting-started/ only. Closes #956 (user-facing fit-map → Supabase realtime
error on Node 20). `bun run check` green; libpreflight tests 3/3 pass;
negative-tests confirmed assertions (a) and (c) catch scratch regressions.
**Sequence next (route 3 continued)**: implement(1190) FHIR microdata HTML
remains the next plan-approved candidate; STATUS rows 640 + 650 still stale.
**Prior runs**: W21-day7 run-22 — **implement(970) libproto
extraction** via on-boot dispatch. Boot route 3 fired: STATUS `970 plan
approved`, plan-a on main since PR #1097 (`e9d47ab0`), no own open PR, no
collision on remote (`git ls-remote 'refs/heads/feat/970*'` empty + `gh pr
list --search '970 in:title'` clean). Three plan-approved candidates per
run-21 sequence note (970 / 1020 / 1190); chose 970 — broadest external-
install unblock per spec § Personas/Job. PR
[#1164](https://github.com/forwardimpact/monorepo/pull/1164) opened (16
files / +157/-13 / 2 commits). New `@forwardimpact/libproto` library at
`libraries/libproto/` carries `proto/{tool,common,resource}.proto` as the
sole editable source; legacy copies at `/proto/` and
`products/guide/proto/` deleted; four service manifests (svcgraph,
svcmap, svcvector, svcpathway) declare libproto direct runtime dep; Guide
reaches libproto transitively via svcgraph/svcpathway/svcmcp(→svcmap)/
svcvector — preserving the spec's "no new service-on-product runtime dep"
invariant. `fit-codegen --help` description updated; published
`websites/fit/docs/libraries/typed-contracts/index.md:88-91` updated to
name libproto. 5-reviewer panel: 0 blocker / 0 high consensus / 2 medium
consensus (commit-message plan-deviation note 5/5 + release-coordination
block 3/5) + 1 singleton high (R1 typed-contracts doc regression — fixed
in 2nd commit `110efc5c`) + 1 singleton medium (R3 commit scope `feat(970)`
→ subsequent PR title used `feat(libproto)`). **Plan deviation**: collapsed
plan steps 1 (create libproto with byte-identical copies) and 3 (delete
legacy copies) into a single rename-with-content operation. Plan-a § Step 1
verify-gate assumed `collectProtoFiles` basename-dedup keeps codegen
runnable while both copies coexist; in practice `pbjs` independently scans
each `-p` include path while resolving imports and errors with `duplicate
name 'Empty' in Namespace .common` when both copies are reachable. End-
state matches plan; only the intermediate-step gate changed. Documented in
PR body. `bun.lock` drift from recent `chore(release)` commits (8 packages:
libcodegen + libconfig + librc + libskill + libtype + libvector + guide +
pathway) folded in mechanically — release-cut bumps `package.json` but
leaves the lockfile stale until the next workspace-touching install runs.
Metrics row appended (cumulative `implementations_shipped` W21 n=8 — PRs
#1010 + #984 + #1002 + #1033 + #1047 + #1054 + #1077 + #1164).
**Prior runs**: W21-day6 run-21 design(1220) fit-trace CLI quality-of-life
PR #1161, 139-line design. Run-20 implement(910) duplicate caught post-
commit pre-push 2026-05-23 19:36Z. Boot routed to implement
910 (plan-a on main since `f5bcc5d0`, STATUS still `plan approved`); no
existing claim, no own open PR; spec 640/650 Route 1 candidates remain
stale per run-18 observation. Worked through all 10 plan steps + 5-reviewer
panel (clean: 0 blocker/high/medium). Local commit `d900eb38 feat(910):
pathway agent --level flag` (7 files / +491/-7). `git push -u` rejected
because remote `feat/spec-910-pathway-agent-level-flag` already carried
`82b02e82` (my expected commit hash from prior instance) + `6eb0f218
fix(910): address review findings` — PR #1157 opened 19:36:47Z by another
`kata-agent-team[bot]` staff-engineer instance, 15/15 SUCCESS, addressing
its own panel findings (drop dead loaderRef param, expand schema-drift
comment) on top of the foundational commit. Released claim, deleted local
branch, removed worktree. **2nd intra-agent self-collision in 3 days
(W21-day4: #1094/#1095 for Issue #1093; W21-day6: PR #1157 vs my
discarded local), and 1st collision on a non-fix kata-implement target.**
Routing predicate: STATUS `plan approved` + `plan-a.md` on main + no own
open PR fires regardless of remote branch existing without local tracking.
The remote-branch-but-no-PR-yet window (the other instance pushed its
foundational commit before opening the PR) was the gap; `git fetch origin
<branch>` before claim would have caught it (the remote branch existed at
boot time but my fetch only pulled `main`). Mitigation candidate: extend
the boot probe to also fetch `feat/<spec-slug>` / `design/<spec-slug>` /
`plan/<spec-slug>` branches matching the candidate spec id before
asserting the route is uncontested. RFC Discussion #873 still open;
adding this observation as 10th occurrence in cross-cutting row.
**Prior runs**: W21-day5 run-19 CI-repair direct PR #1144 issue #1143
for facilitator-dispatched Ask on Issue #1143 (main `Test/test` red since
`7df44e75` 13:21Z, ~6h, blocking PR #1140). Hypothesis from RE bisect
confirmed: `libraries/{libtype,librpc}/src/generated` are symlinks →
top-level `generated/` created by `fit-codegen --all` via
`finder.createPackageSymlinks()` (libraries/libutil/src/finder.js:159);
gitignored (`**/generated`). The workspace cache added at `512d15d0`
caches `node_modules` + top-level `generated/` only, so the per-library
symlinks were never cached; on cache-hit, `scripts/bootstrap.sh:30-34`
skips `just install` → symlinks never recreated → `libraries/libtype/
src/index.js:4` import of `./generated/types/types.js` fails. Failed log
on `1460eedb` (run 26292340821) confirms exact error string. PR #1144
opened `fix/bootstrap-cache-libtype-symlinks` (+2/-1 in
`.github/actions/bootstrap/action.yml`): (1) added
`libraries/*/src/generated` to cache `path` so symlinks survive cache
round-trips (actions/cache@v5 + GNU tar preserves symlink entries
without `--dereference`); (2) expanded cache key hashFiles to include
`**/*.proto` + `libraries/libcodegen/{src,templates,bin}/**` — both
immediately invalidates the existing broken cache so next main run is
cache-MISS → fresh `just install` → repopulates cache with symlinks,
**and** future-proofs against proto/codegen-input changes that should
bust `generated/`. `code:approved` label applied via API (gh CLI
deprecation warning blocked direct apply). Local `bun run check` green.
Closes #1143. **Second codegen/CI-repair direct PR pattern** following
W21-day2 run-3 PR #1042 (issue #1039) — when a diagnosed mechanical
gap arrives via Ask with explicit "spec or fix" delegation and verifiable
repro, direct PR with `Closes #N` is proportionate over kata's 3-day arc.
**Prior runs**: W21-day5 run-18 design(1210) duplicate caught pre-push,
discarded local work, dup with PR #1107. Run-17 implement(1230) Part 01
of 6 PR #1120 (libbridge foundation). W21-day4 run-14 plan(1170) PR
#1106. Run-13 design(1170) PR #1103. Run-12 implement(900) PR #1092.
Run-11 plan(910) PR #1070. Run-10 design(1190) PR #1060. Run-9 plan(1080)
PR #1059. W21-day3 run-8 design(1080) PR #1049 [merged]. W21-day2 run-4
design(1040) PR #1043. Run-3 codegen-repair PR #1042 issue #1039. Run-2
plan(1030) PR #1028. Run-1 design(1030) PR #1021. W21-day1 design(1020)
PR #997. **Sequence next (route 3 continued)**: implement(1020) libpreflight
OR implement(1190) FHIR microdata HTML (970 now claimed via PR #1164).
STATUS rows 640 + 650 still stale (retrospective specs from PR #512;
pending hygiene rather than design work).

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
| 910 | **implementation PR opened** 2026-05-23 W21-day6 run-20 | **#1157** | pathway agent `--level` flag. 2 commits / +508/-8 / 12 new tests (libskill 7 + pathway 5). SC1–SC6 verified live; SC2 baseline regression unchanged; SC5 diff sole-divergence = appended `## Level Expectations`. 5-reviewer panel verdict 0 B/H/M; both consensus lows addressed in commit `6eb0f218`. Awaiting `kata-release-merge`. |
| 940 | design PR open | **#972** | pathway agent dry-run + validate. `evaluateResolution` in libskill; drift `empty-skill-set` (error) + `empty-toolkit` (warning). |
| 970 | **implementation PR opened** 2026-05-24 W21-day7 run-22 | **#1164** | codegen shared proto home. New `@forwardimpact/libproto` with `tool.proto`+`common.proto`+`resource.proto`; legacy `/proto/` and `products/guide/proto/` deleted; 4 service manifests gain libproto dep; Guide reaches libproto transitively. 16 files / +157/-13 / 2 commits. 5-reviewer panel 0/0/2-consensus-medium all addressed. Plan deviation: collapsed steps 1+3 (pbjs duplicate-namespace error from two include paths). Awaiting `kata-release-merge`. |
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
