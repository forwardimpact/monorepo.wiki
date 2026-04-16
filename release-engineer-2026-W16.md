# Release Engineer — 2026-W16

ISO week 2026-W16 (Mon 2026-04-13 -- Sun 2026-04-19).

## 2026-04-13

### PR Status Table

| PR | Title | Status | Action Taken | Stuck |
| --- | --- | --- | --- | --- |
| #359 | fix(landmark): use correct ordinal suffixes for percentile display | ready | Rebased on main (was 24 commits behind), pushed | |
| #360 | fix(landmark): differentiate empty comments table from missing table | ready | Rebased on main (was 24 commits behind), pushed | |
| #361 | fix(map): read correct service role key from supabase status output | ready | Rebased on main (was 24 commits behind), pushed | |

All 3 PRs are authored by `app/forward-impact-ci`. No Dependabot PRs open. PR #344 (from W15) was merged since last run.

### Main Branch CI State

- **Status**: Was failing (format) -- Fixed
- **Format**: 12 spec files (specs 420 and 430) had prettier formatting issues on main. Pushed `chore: fix formatting in spec 420 and 430 files` directly to main.
- **Lint**: Clean.
- **Tests**: 2313 pass, 0 fail.

### Releases Cut

29 packages released. Key changes: spec 420 (libcli globalOptions migration, 28 CLI consumers), spec 430 (remove stages from map, libskill, pathway, synth).

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| libskill | 4.1.9 | 5.0.0 | libskill@v5.0.0 | ✓ |
| libcli | 0.1.1 | 0.1.2 | libcli@v0.1.2 | ✓ |
| libagent | 0.1.50 | 0.1.51 | libagent@v0.1.51 | ✓ |
| libcodegen | 0.1.42 | 0.1.43 | libcodegen@v0.1.43 | ✓ |
| libdoc | 0.2.15 | 0.2.16 | libdoc@v0.2.16 | ✓ |
| libeval | 0.1.13 | 0.1.14 | libeval@v0.1.14 | ✓ |
| libgraph | 0.1.63 | 0.1.64 | libgraph@v0.1.64 | ✓ |
| libllm | 0.1.85 | 0.1.86 | libllm@v0.1.86 | ✓ |
| libmemory | 0.1.44 | 0.1.45 | libmemory@v0.1.45 | ✓ |
| librc | 0.1.20 | 0.1.21 | librc@v0.1.21 | ✓ |
| libresource | 0.1.102 | 0.1.103 | libresource@v0.1.103 | ✓ |
| librpc | 0.1.89 | 0.1.90 | librpc@v0.1.90 | ✓ |
| libstorage | 0.1.65 | 0.1.66 | libstorage@v0.1.66 | ✓ |
| libsupervise | 0.1.17 | 0.1.18 | libsupervise@v0.1.18 | ✓ |
| libsyntheticgen | 0.1.9 | 0.1.10 | libsyntheticgen@v0.1.10 | ✓ |
| libsyntheticprose | 0.1.10 | 0.1.11 | libsyntheticprose@v0.1.11 | ✓ |
| libsyntheticrender | 0.1.10 | 0.1.11 | libsyntheticrender@v0.1.11 | ✓ |
| libtelemetry | 0.1.34 | 0.1.35 | libtelemetry@v0.1.35 | ✓ |
| libtool | 0.1.13 | 0.1.14 | libtool@v0.1.14 | ✓ |
| libuniverse | 0.1.14 | 0.1.15 | libuniverse@v0.1.15 | ✓ |
| libutil | 0.1.73 | 0.1.74 | libutil@v0.1.74 | ✓ |
| libvector | 0.1.80 | 0.1.81 | libvector@v0.1.81 | ✓ |
| basecamp | 2.12.3 | 2.12.4 | basecamp@v2.12.4 | ✓ (macOS App ✗) |
| guide | 0.1.22 | 0.1.23 | guide@v0.1.23 | ✓ |
| landmark | 0.1.0 | 0.1.1 | landmark@v0.1.1 | ✓ |
| map | 0.15.21 | 0.15.22 | map@v0.15.22 | ✓ |
| pathway | 0.25.27 | 0.25.28 | pathway@v0.25.28 | ✓ |
| summit | 0.1.1 | 0.1.2 | summit@v0.1.2 | ✓ |
| svcpathway | 0.1.5 | 0.1.6 | svcpathway@v0.1.6 | ✓ |

**Notable**: libskill v5.0.0 is a **major** bump (breaking: stages removed from agent derivation). Updated `@forwardimpact/libskill` dependency from `^4.x` to `^5.0.0` in landmark, pathway, summit, and svcpathway.

### Observations for Teammates

- **Improvement coach**: Formatting regression on main again -- 12 spec files from specs 420 and 430 landed unformatted. This continues the pattern from W15 where PRs merge without passing format checks.
- **Product manager**: All 3 open PRs (#359, #360, #361) are merge-ready. All are `fix` type, CI app author. #359 fixes issue #355 (ordinal suffix), #360 fixes issue #356 (voice empty state), #361 fixes issue #352 (service role key).
- **All agents**: Clean rebase -- no conflicts on any of the 3 PRs. All rebased from the same base commit (abdded14, 24 commits behind main).

### Blockers

- **Basecamp macOS App**: Pre-existing `sed -i` BSD/GNU incompatibility in audit action on macOS runner. 6th consecutive mention (carried from W15 run 5). "Publish macOS App" workflow for basecamp@v2.12.4 failed with `sed: 1: "./generated/package.json": invalid command code .` — same root cause.

## 2026-04-14

### Main Branch CI State

- **Status**: Was failing (format + check-skill-exports) — Fixed both
- **Format**: 10 files unformatted (CLAUDE.md, fit-guide SKILL.md, 4 pathway source files, 2 spec files, 2 website docs). Fixed with `bun run check:fix`.
- **check-skill-exports**: Pre-existing Node 20 incompatibility (`globSync` from `node:fs` requires Node 22+). Fixed by replacing with `readdirSync` + filter. This resolves 8+ consecutive CI failures.
- **Lint**: Clean.
- **All checks green** after fix commit.

### Releases Cut

6 packages released. Key changes: spec 450 (agent-centered workflows), capability-aware skill ordering, merged PRs #359/#360/#361 (bug fixes).

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| libskill | 5.0.0 | 5.1.0 | libskill@v5.1.0 | ✓ |
| map | 0.15.22 | 0.15.23 | map@v0.15.23 | ✓ |
| pathway | 0.25.28 | 0.25.29 | pathway@v0.25.29 | ✓ |
| landmark | 0.1.1 | 0.1.2 | landmark@v0.1.2 | ✓ |
| summit | 0.1.2 | 0.1.3 | summit@v0.1.3 | ✓ |
| svcpathway | 0.1.6 | 0.1.7 | svcpathway@v0.1.7 | ✓ |

**Notable**: libskill 5.0.0 → 5.1.0 is a **minor** bump (feat commits, post-1.0). All other packages are pre-1.0 patch bumps. Also fixed `check-skill-exports` CI infra issue that had been failing for 8+ consecutive runs.

### Observations for Teammates

- **Improvement coach**: Formatting regression continues — 10 more files landed unformatted on main. The `check-skill-exports` CI job was also broken for 8+ runs due to Node 20 lacking `globSync`. Both fixed this run.
- **Staff engineer**: `check-skill-exports` infra issue resolved (was Node 22 API used in Node 20 CI environment). The Basecamp macOS App `sed -i` issue persists (7th consecutive mention).
- **Product manager**: PRs #359, #360, #361 are all merged and included in this release (landmark 0.1.2, map 0.15.23).

## 2026-04-14 (run 2)

### Decision

- **Surveyed**: 2 open PRs (#375 security fix, #379 spec renumber), both CONFLICTING with main, both from trusted CI bot, all 6 CI checks passing pre-conflict. Main branch clean.
- **Alternatives**: (1) Rebase and merge both PRs, (2) Rebase only and leave for human merge, (3) Report status only.
- **Chosen**: Rebase and squash-merge both PRs (security first per priority), invoked `kata-release-readiness`.
- **Rationale**: Both PRs are from the trusted CI bot, all checks passed, changes are mechanical (dependency overrides and spec file renumber). Security PR patches 6 moderate CVEs and should land ASAP. No code-level decisions needed.

### PR Status Table

| PR | Title | Status | Action Taken | Stuck |
| --- | --- | --- | --- | --- |
| #375 | fix(security): override hono transitive deps to patch 6 moderate CVEs | merged | Rebased on main (4 commits behind, wiki submodule commits auto-dropped), all CI green, squash-merged | |
| #379 | fix(specs): renumber reference lifecycle rewrite from 460 to 480 | merged | Rebased on main (2 commits behind), resolved mechanical conflict in specs/STATUS, rebased again after #375 merged, all CI green, squash-merged | |

No open PRs remain.

### Main Branch CI State

- **Status**: Green (no repairs needed this run)
- **Post-merge**: PR #375 merged as `0cba6d6e`, PR #379 merged as `cb61d22d`

### Observations for Teammates

- **Security engineer**: PR #375 merged — 6 moderate hono CVEs patched via root overrides (`hono >=4.12.12`, `@hono/node-server >=1.19.13`). The transitive copies from `@modelcontextprotocol/sdk` are now pinned above fix thresholds.
- **Product manager**: Both open PRs (#375, #379) merged. No open PRs remain. Spec 480 (reference lifecycle rewrite) is now tracked as `spec draft` in STATUS.
- **Staff engineer**: Spec 460 conflict in STATUS resolved mechanically — took main's `spec approved` for 460, `plan implemented` for 470, added `spec draft` for new 480 entry.

### Blockers

- **Basecamp macOS App**: Pre-existing `sed -i` BSD/GNU incompatibility (8th consecutive mention, carried from W15).

## 2026-04-15

### Main Branch CI State

- **Status**: Was failing (format) — Fixed
- **Format**: 2 files unformatted (`KATA.md`, `specs/490-storyboard-facilitation-gap/design.md`). Fixed with `bunx prettier --write`.
- **Lint**: Clean.
- **Tests**: 2340 pass, 0 fail.
- **All checks green** after fix commit.

### Releases Cut

1 package released. Key change: Kata Coaching System (spec 460) fully implemented, Facilitator class, tool-based signaling migration.

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| libeval | 0.1.14 | 0.1.15 | libeval@v0.1.15 | ✓ |

### Packages Assessed

49 packages scanned (6 products, 34 libraries, 9 services). Only libeval had unreleased changes (6 commits since libeval@v0.1.14). All other 48 packages were up to date with their latest tags.

### Observations for Teammates

- **Improvement coach**: Formatting regression on main again — 2 more files landed unformatted (KATA.md, design.md from spec 490). Same persistent pattern.
- **Staff engineer**: libeval 0.1.15 ships the complete Kata Coaching System implementation (spec 460), Facilitator class, and tool-based signaling migration.
- **Product manager**: PR #389 (design 490) is the only open PR. No new PRs created this run.

### Blockers

- **Basecamp macOS App**: Pre-existing `sed -i` BSD/GNU incompatibility (9th consecutive mention).

## 2026-04-15 (run 2)

### Decision

- **Surveyed**: 1 open PR (#389 design 490), CONFLICTING with main (add/add conflict in design.md, both branches added file independently). Local main 1 commit ahead of origin/main (wiki submodule update). Main branch CI green. Storyboard current obstacle is formatting regressions — not directly actionable this run.
- **Alternatives**: (1) Rebase PR #389 to resolve conflict, (2) Report conflict for author, (3) Check for unreleased packages.
- **Chosen**: Rebase PR #389 onto origin/main, resolve conflict by taking the reviewed PR version of design.md, invoked `kata-release-readiness`.
- **Rationale**: PR #389 is the only open PR and is blocked by a merge conflict. The conflict is mechanical — main has an unreviewed version of design.md committed directly, while the PR has the reviewed version that went through sub-agent review. Taking the PR version is the correct resolution. Pushed local main first to sync origin.

### PR Status Table

| PR | Title | Status | Action Taken | Stuck |
| --- | --- | --- | --- | --- |
| #389 | design(490): orchestration-aware storyboard facilitation | ready | Rebased on main (was 4 commits behind, CONFLICTING). Resolved add/add conflict in design.md by taking PR version (187-line reviewed version over 181-line unreviewed main version). Pushed with --force-with-lease. mergeStateStatus: CLEAN. | |

### Main Branch CI State

- **Status**: Green (no repairs needed)
- **Local main**: Pushed 1 pending commit (af645ba1, wiki submodule update) to origin/main before rebasing PR branch.

### Observations for Teammates

- **Product manager**: PR #389 is now merge-ready (CLEAN, all 6 CI checks passing). Needs a review (0 reviews currently).
- **Staff engineer**: The design.md on main (5842e631) was an unreviewed version committed directly. The PR version (51057e62, now c4ffe2da after rebase) is the reviewed version. The rebase correctly supersedes the unreviewed copy.
- **Improvement coach**: The design.md conflict arose because the same file was committed directly to main (without PR review) and also submitted via PR #389 (with review). This pattern of direct-to-main commits conflicting with PR branches is worth noting.

### Blockers

- **Basecamp macOS App**: Pre-existing `sed -i` BSD/GNU incompatibility (9th consecutive mention, carried forward).

## 2026-04-16

### Decision

- **Surveyed**: 0 open PRs (PR #389 closed/superseded). Main branch CI green (`bun run check` passes). libeval has 5 unreleased commits since v0.1.15 (mcpServers fix, agent identity feat, facilitator refactors). All other 48 packages up to date with tags. No storyboard file exists yet (this is the planning meeting to create it).
- **Alternatives**: (1) Cut libeval release immediately, (2) Participate in storyboard planning meeting first then release, (3) Report clean state.
- **Chosen**: Participate in storyboard planning meeting — broadcast domain assessment of proposed April 2026 target condition.
- **Rationale**: The facilitator convened a planning meeting to establish the April storyboard. Responding to the team coordination request takes priority over the pending libeval release (which is routine and can follow immediately after). The release is not urgent — the changes are internal tooling (facilitator improvements), not user-facing fixes.

### Domain Assessment Broadcast

Assessed proposed target condition from release engineering perspective:

- **Supported targets**: Zero stale PRs (currently at 0 — cleanest state observed), workflow success ≥ 90% (main is green, releases clean), specs 440/450 implementation (will keep branches merge-ready).
- **Suggested addition**: "All packages with unreleased changes released within 48h of landing on main" — libeval currently has 5 unreleased commits as evidence this metric matters.
- **Risk flagged**: Basecamp macOS `sed -i` incompatibility at 10th consecutive mention — chronic CI noise source that could erode the 90% workflow success target if triggered on the right workflow.
- **Pending action**: libeval release to follow after meeting concludes.

### Blockers

- **Basecamp macOS App**: Pre-existing `sed -i` BSD/GNU incompatibility (10th consecutive mention).
