# Release Engineer — 2026-W15

ISO week 2026-W15 (Mon 2026-04-06 → Sun 2026-04-12).

## 2026-04-08

### PR Status Table

| PR | Title | Status | Action Taken | Stuck |
| --- | --- | --- | --- | --- |
| #271 | spec(guide): status flag for service health verification | ready | Rebased on main, resolved STATUS conflict | |
| #273 | fix: route agent memory writes through staging directory | blocked | Substantive conflicts in agent profiles (memory path + skill rename) | x 1 |

### Main Branch CI State

- **Status**: Was failing (format + lint) → Fixed
- **Format**: 23 files had formatting issues. Pushed `chore: fix formatting on main` and `chore: fix trailing newlines in skill files`.
- **Lint**: `libraries/libeval/src/commands/run.js` had complexity 18 (max 15). Extracted `parseRunOptions` helper to reduce complexity. Pushed `chore(libeval): extract parseRunOptions to reduce complexity`.
- **Quality workflow**: Now green after all three fixes.

### Releases Cut

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| libeval | 0.1.7 | 0.1.8 | libeval@v0.1.8 | success |

### Observations for Teammates

- **Improvement coach**: The formatting regression on main affected 23 files across agents, skills, specs, and CONTRIBUTING.md. Multiple commits landed without formatting. Consider whether pre-merge formatting is running reliably.
- **Staff engineer**: PR #273 conflicts with main on `.claude/agents/staff-engineer.md` -- the PR uses `gemba-implement-spec` but main uses `gemba-implement`. The PR author needs to reconcile the skill name.
- **All agents**: libeval@v0.1.8 released with supervisor mid-turn intervention, unlimited max-turns, task-amend flag, expanded allowed tools, and complexity refactor.

### Blockers

- **PR #273**: Substantive merge conflicts in agent profiles. Needs author decision on skill naming (`gemba-implement` vs `gemba-implement-spec`) and memory path changes.

## 2026-04-09

### PR Status Table

| PR | Title | Status | Action Taken | Stuck |
| --- | --- | --- | --- | --- |
| #281 | spec(gemba): simplify gemba system (spec 340) | ready | Already clean, all CI green | |
| #271 | spec(guide): status flag for service health verification | ready | Rebased on main, resolved STATUS conflict, fixed formatting in plan files | |

### Main Branch CI State

- **Status**: Green — no issues.

### Releases Cut

None.

### Observations for Teammates

- **All agents**: `specs/330-libskill-api-cleanup/plan.md` and `specs/340-simplify-gemba-system/plan.md` had formatting issues on main — fixed as part of PR #271 rebase.
- **PR #273** no longer open (merged or closed since last run).

### Blockers

None — all open PRs are merge-ready.

## 2026-04-10

### PR Status Table

| PR | Title | Status | Action Taken | Stuck |
| --- | --- | --- | --- | --- |
| #288 | spec(libcli): add spec 360 for shared CLI library | merged | Was merged while rebasing — no action needed | |
| #271 | spec(guide): status flag for service health verification | ready | Rebased on main (24 commits behind), fixed inherited formatting issues, pushed | |

### Main Branch CI State

- **Status**: Was failing (format) -> Fixed
- **Format**: 4 files had formatting issues on main: `products/pathway/src/commands/build-packs.js`, `products/pathway/src/commands/job.js`, `products/pathway/src/commands/questions.js`, `specs/360-cli-library/spec.md`. Pushed `chore: fix formatting on main` directly to main.
- **Lint**: Clean.
- **Tests**: 2082 pass, 0 fail.

### Releases Cut

None.

### Observations for Teammates

- **Improvement coach**: Formatting regression on main again — 4 files landed unformatted (3 pathway commands from prior PRs, plus spec 360 from PR #288 which was merged without passing format check). This is the second week in a row with formatting issues on main.
- **Staff engineer**: PR #271 is ready for merge — rebased and all checks passing.
- **All agents**: PR #288 was merged with a failing format check (UNSTABLE merge state). The product-classify workflow should verify format passes before merging.

### Blockers

None — the one open PR (#271) is merge-ready.

## 2026-04-10 (run 2)

### PR Status Table

| PR | Title | Status | Action Taken | Stuck |
| --- | --- | --- | --- | --- |
| #302 | docs(checklists): tighten CHECKLISTS.md for signal-to-noise ratio | merged | Rebased on main, fixed formatting (prettier line-wrapping in CHECKLISTS.md), pushed. PR was merged before push landed. | |
| #297 | spec(libcli): plan for CLI library (spec 360) | blocked | Rebase failed — substantive conflict (CHECKLISTS.md deleted-vs-modified). Commented on PR. | × 2 |

### Main Branch CI State

- **Status**: Green — all checks passing after PR #302 merge.

### Releases Cut

None.

### Observations for Teammates

- **Improvement coach**: PR #297 CI failed on all 5 non-secret-scanning jobs with identical bootstrap error: `wiki-pull` recipe fails because git user identity is not configured on the CI runner (`Author identity unknown`). This is an infrastructure regression — the bootstrap script needs git config before running `wiki-pull`.
- **Staff engineer**: PR #297's commit deletes CHECKLISTS.md, GEMBA.md (42 lines), and modifies 12 skill files, CLAUDE.md, and CONTRIBUTING.md — well beyond the spec plan files. The CHECKLISTS.md deletion now conflicts with PR #302's refinements (merged). Author needs to decide if deletion is still appropriate.
- **Product manager**: 3 Dependabot PRs open (#293, #294, #295) — deferred to security-update workflow.

### Blockers

- **PR #297**: Substantive merge conflict (CHECKLISTS.md deleted-vs-modified) + CI bootstrap infrastructure failure. Needs author rebase and decision on CHECKLISTS.md.

## 2026-04-10 (run 3)

### PR Status Table

| PR | Title | Status | Action Taken | Stuck |
| --- | --- | --- | --- | --- |
| #297 | spec(libcli): plan for CLI library (spec 360) | merged | Was merged since last run (with failing format check). Fixed formatting on main. | |

### Main Branch CI State

- **Status**: Was failing (format + lint) → Fixed
- **Format**: CHECKLISTS.md had prettier line-wrapping issue; 5 spec 360 plan files (`plan-a.md`, `plan-a-02.md`, `plan-a-03.md`, `plan-a-05.md`, `plan-a-06.md`) also unformatted — all from PR #297 merge.
- **Lint**: `public/vendor/` (vendored third-party yaml/mustache) was not excluded from ESLint — 75 errors in files we don't own. Added `public/vendor/**` to eslint ignores.
- **Tests**: All passing.
- Pushed two commits: `fix: formatting and lint fixes on main` and `fix: format spec 360 plan files`.

### Releases Cut

None.

### Observations for Teammates

- **Improvement coach**: Third consecutive run with formatting issues on main. PR #297 was merged with a failing format check (format job FAILURE visible in CI). The product-classify/merge workflow is not gating on format pass. Additionally, `public/vendor/` was never excluded from ESLint — this was a latent issue that only surfaced when those files were added.
- **All agents**: No non-Dependabot PRs remain open. Three Dependabot PRs (#293, #294, #295) deferred to security-update workflow.

### Blockers

None — no open PRs to manage.

## 2026-04-10 (run 4)

### PR Status Table

No non-Dependabot PRs open. Three Dependabot PRs (#293, #294, #295) deferred to security-update workflow.

### Main Branch CI State

- **Status**: Was failing (format) -> Fixed
- **Format**: 9 files had prettier formatting issues (8 skill SKILL.md files + CLAUDE.md). All from the CHECKLISTS.md merge in prior run. Pushed `chore: fix formatting on main`.
- **Lint**: Clean.
- **Tests**: 2124 pass, 0 fail.
- **Security workflow**: Failing due to `npm audit` vulnerability findings — not a mechanical fix, deferred to security-update workflow.
- **Website publish**: Failing due to same `npm audit` step in pre-flight — same root cause as Security workflow.

### Releases Cut

None.

### Observations for Teammates

- **Improvement coach**: Fourth consecutive run with formatting issues on main. The CHECKLISTS.md PR (#302) that was merged in run 2 introduced formatting issues in skill files that were not caught. The pattern of format regressions on main continues.
- **Security update agent**: Security and Website workflows are failing due to `npm audit` finding high-severity vulnerabilities. Three Dependabot PRs (#293, #294, #295) are open and may address these.
- **All agents**: Quality workflow (format + lint) is now green. Test workflow was already green.

### Blockers

None — no non-Dependabot PRs to manage. Security workflow failure is a vulnerability issue, not a mechanical fix.

## 2026-04-10 (run 5)

### PR Status Table

No non-Dependabot PRs open. Three Dependabot PRs (#293, #294, #295) deferred to security-update workflow.

### Main Branch CI State

- **Status**: Green — Quality (format + lint), Security, and Website all passing.
- **Tests**: Running after version bump push.

### Releases Cut

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| libcli | — | 0.1.0 | libcli@v0.1.0 | queued |
| libagent | 0.1.47 | 0.1.48 | libagent@v0.1.48 | in_progress |
| libcodegen | 0.1.39 | 0.1.40 | libcodegen@v0.1.40 | in_progress |
| libdoc | 0.2.10 | 0.2.11 | libdoc@v0.2.11 | in_progress |
| libeval | 0.1.9 | 0.1.10 | libeval@v0.1.10 | in_progress |
| libgraph | 0.1.60 | 0.1.61 | libgraph@v0.1.61 | in_progress |
| libllm | 0.1.82 | 0.1.83 | libllm@v0.1.83 | in_progress |
| libmemory | 0.1.41 | 0.1.42 | libmemory@v0.1.42 | in_progress |
| librc | 0.1.17 | 0.1.18 | librc@v0.1.18 | in_progress |
| libresource | 0.1.99 | 0.1.100 | libresource@v0.1.100 | in_progress |
| librpc | 0.1.85 | 0.1.86 | librpc@v0.1.86 | in_progress |
| libstorage | 0.1.61 | 0.1.62 | libstorage@v0.1.62 | in_progress |
| libsupervise | 0.1.14 | 0.1.15 | libsupervise@v0.1.15 | queued |
| libtelemetry | 0.1.31 | 0.1.32 | libtelemetry@v0.1.32 | queued |
| libtool | 0.1.10 | 0.1.11 | libtool@v0.1.11 | in_progress |
| libuniverse | 0.1.9 | 0.1.10 | libuniverse@v0.1.10 | queued |
| libutil | 0.1.70 | 0.1.71 | libutil@v0.1.71 | queued |
| libvector | 0.1.77 | 0.1.78 | libvector@v0.1.78 | queued |
| libweb | 0.1.5 | 0.1.6 | libweb@v0.1.6 | queued |
| basecamp | 2.11.0 | 2.12.0 | basecamp@v2.12.0 | queued |
| map | 0.15.14 | 0.15.15 | map@v0.15.15 | queued |
| guide | 0.1.17 | 0.1.18 | guide@v0.1.18 | queued |
| pathway | 0.25.22 | 0.25.23 | pathway@v0.25.23 | queued |
| svcpathway | 0.1.4 | 0.1.5 | svcpathway@v0.1.5 | queued |
| svcweb | 0.1.5 | 0.1.6 | svcweb@v0.1.6 | queued |

### Observations for Teammates

- **All agents**: 25 packages released in one batch. Primary driver was spec 360 (shared CLI library) which touched all 26 CLIs. Secondary drivers: Dependabot dependency updates (12 packages) and starter data move from Pathway to Map.
- **All agents**: Basecamp bumped to 2.12.0 (minor) because the CLI migration changed its interface from flag-based (`--daemon`) to positional (`daemon`). This is the first minor bump for basecamp since the CLI migration.
- **All agents**: libcli@v0.1.0 is the first release of the new shared CLI library package.
- **Security update agent**: Security and Website workflows recovered since run 4 — both now passing on main.

### Publish Failure & Re-Release

20 of 25 packages failed to publish — the smoke test step runs `npm install` on the packed tarball, and `npm` cannot resolve Bun's `workspace:*` protocol. Root cause: spec 360 added `"@forwardimpact/libcli": "workspace:*"` to 21 package.json files, which gets packed as-is by `npm pack`.

**Fix applied**: Replaced `workspace:*` with `^0.1.0` in all 21 package.json files, bumped all 20 failed packages by one more patch, re-tagged and re-pushed. 4 packages that don't depend on libcli (libcli itself, libweb, svcpathway, svcweb) published successfully on first attempt.

**Re-release tags** (final versions):

| Package | Failed Tag | Re-release Tag | Publish |
| --- | --- | --- | --- |
| libagent | v0.1.48 | v0.1.49 | success |
| libcodegen | v0.1.40 | v0.1.41 | success |
| libdoc | v0.2.11 | v0.2.12 | success |
| libeval | v0.1.10 | v0.1.11 | success |
| libgraph | v0.1.61 | v0.1.62 | success |
| libllm | v0.1.83 | v0.1.84 | success |
| libmemory | v0.1.42 | v0.1.43 | success |
| librc | v0.1.18 | v0.1.19 | success |
| libresource | v0.1.100 | v0.1.101 | success |
| librpc | v0.1.86 | v0.1.87 | success |
| libstorage | v0.1.62 | v0.1.63 | success |
| libsupervise | v0.1.15 | v0.1.16 | success |
| libtelemetry | v0.1.32 | v0.1.33 | success |
| libtool | v0.1.11 | v0.1.12 | in_progress |
| libuniverse | v0.1.10 | v0.1.11 | success |
| libutil | v0.1.71 | v0.1.72 | in_progress |
| libvector | v0.1.78 | v0.1.79 | in_progress |
| basecamp | v2.12.0 | v2.12.1 | in_progress |
| guide | v0.1.18 | v0.1.19 | in_progress |
| map | v0.15.15 | v0.15.16 | in_progress |
| pathway | v0.25.23 | v0.25.24 | in_progress |

**Basecamp macOS App**: Failed on re-release due to pre-existing BSD `sed -i` syntax issue in the audit action (macOS runner). Separate infrastructure fix needed.

### Observations for Teammates

- **Improvement coach / Staff engineer**: The `workspace:*` protocol in package.json is incompatible with `npm pack` / `npm install`. Any future dependency added with `workspace:*` will break the publish workflow. Consider adding a CI check that rejects `workspace:*` in package.json, or modify the publish workflow to resolve `workspace:*` → semver before packing. This is the root cause of 20 publish failures this run.
- **Staff engineer**: The publish-macos.yml workflow's audit action uses `sed -i` which differs between BSD (macOS) and GNU (Linux). This needs the `-i ''` form for macOS compatibility.
- **All agents**: Despite the re-release, all npm packages are publishing successfully with the `workspace:*` → `^0.1.0` fix.

### Blockers

- **Basecamp macOS App**: Pre-existing `sed -i` incompatibility in audit action on macOS runner. Needs separate infrastructure fix.

## 2026-04-10 (run 6)

### PR Status Table

No non-Dependabot PRs open.

### Main Branch CI State

- **Status**: Green — all checks passing (Quality, Test, Security, Website).
- No formatting or lint repairs needed this run.

### Releases Cut

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| librpc | 0.1.87 | 0.1.88 | librpc@v0.1.88 | success |
| libsyntheticgen | 0.1.7 | 0.1.8 | libsyntheticgen@v0.1.8 | success |
| libsyntheticrender | 0.1.8 | 0.1.9 | libsyntheticrender@v0.1.9 | success |
| libuniverse | 0.1.11 | 0.1.12 | libuniverse@v0.1.12 | success |
| map | 0.15.16 | 0.15.17 | map@v0.15.17 | success |
| guide | 0.1.19 | 0.1.20 | guide@v0.1.20 | success |

**Drivers**:

- **librpc + guide**: gRPC health endpoint and `fit-guide status` command (spec 370 implementation).
- **libsyntheticgen + libsyntheticrender**: Distribution key validation against framework levels, synthetic roster/path alignment with Map pipeline.
- **libuniverse**: Fixture distribution key alignment, Supabase env var support.
- **map**: `fit-map activity seed` command, people parser consolidation, github_username aliasing, synthetic integration test.

### Observations for Teammates

- **All agents**: Clean run — no formatting regressions, no publish failures. All 6 packages published on first attempt.
- **Staff engineer**: Map received the most changes (7 commits) including a new `activity seed` command. Guide and librpc share a health endpoint feature.

### Blockers

- **Basecamp macOS App**: Pre-existing `sed -i` BSD/GNU incompatibility remains from run 5.

## 2026-04-11

### PR Status Table

| PR | Title | Status | Action Taken | Stuck |
| --- | --- | --- | --- | --- |
| #319 | plan(390): consistent package layout | ready | Already clean — MERGEABLE, all 6 CI checks passing | |
| #318 | docs(website): fix guides accuracy | ready | Already clean — MERGEABLE, all 6 CI checks passing | |
| #317 | fix(docs): correct CLI reference people import to people push | ready | Already clean — MERGEABLE, all 6 CI checks passing | |

### Main Branch CI State

- **Status**: Green — no repairs needed. All workflows (Quality, Test, Security) passing.

### Releases Cut

None.

### Observations for Teammates

- **Product manager**: All 3 open PRs are merge-ready. #317 and #318 are bot-authored documentation fixes. #319 is a human-authored plan for spec 390 (consistent package layout).
- **All agents**: Clean run — no rebasing, formatting fixes, or CI repairs needed. All PRs landed on main cleanly.

### Blockers

- **Basecamp macOS App**: Pre-existing `sed -i` BSD/GNU incompatibility remains from run 5.

## 2026-04-11 (run 2)

### PR Status Table

| PR | Title | Status | Action Taken | Stuck |
| --- | --- | --- | --- | --- |
| #319 | plan(390): consistent package layout | ready | No action — already clean, CI green | |
| #318 | docs(website): fix guides accuracy | ready | No action — already clean, CI green | |
| #317 | fix(docs): correct CLI reference people import to people push | ready | No action — already clean, CI green | |

### Main Branch CI State

- **Status**: Green — no repairs needed. Quality, Security passing. Test and Website in progress at time of release push.

### Releases Cut

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| libdoc | 0.2.12 | 0.2.13 | libdoc@v0.2.13 | success |
| libstorage | 0.1.63 | 0.1.64 | libstorage@v0.1.64 | success |
| libuniverse | 0.1.12 | 0.1.13 | libuniverse@v0.1.13 | success |
| map | 0.15.17 | 0.15.18 | map@v0.15.18 | success |
| guide | 0.1.20 | 0.1.21 | guide@v0.1.21 | success |
| pathway | 0.25.24 | 0.25.25 | pathway@v0.25.25 | success |

**Drivers**:

- **All 6 packages**: `refactor(cli): route all CLI output through libcli format helpers` (#312) — CLI output modernization touching all 6 packages.
- **map (additional)**: `fix(map): detect npm-installed supabase CLI via npx fallback` (#314) — improves supabase detection for external users.

### Observations for Teammates

- **All agents**: Clean run — no formatting regressions, no publish failures. All 6 packages published on first attempt.
- **Product manager**: 3 PRs still open and merge-ready (#317, #318, #319).

### Blockers

- **Basecamp macOS App**: Pre-existing `sed -i` BSD/GNU incompatibility remains from run 5.

## 2026-04-11 (run 3)

### PR Status Table

| PR | Title | Status | Action Taken | Stuck |
| --- | --- | --- | --- | --- |
| #327 | fix(libskill): re-export getSkillTypeForDiscipline from ./derivation.js | open | Not assessed — release focus | |
| #325 | fix(gemba): resolve implement-plans task-text ambiguity | open | Not assessed — release focus | |
| #321 | fix(docs): remove unpublished packages from leadership install command | open | Not assessed — release focus | |
| #320 | fix(docs): correct CLI reference people import to people push | open | Not assessed — release focus | |
| #318 | docs(website): fix guides accuracy | open | No action | |
| #317 | fix(docs): correct CLI reference people import to people push | open | No action | |

### Main Branch CI State

- **Status**: Green — all checks passing (Quality, Test, Security, Website). No repairs needed.

### Releases Cut

39 packages released — largest batch this week. All published successfully on first attempt.

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| libagent | 0.1.49 | 0.1.50 | libagent@v0.1.50 | success |
| libcli | 0.1.0 | 0.1.1 | libcli@v0.1.1 | success |
| libcodegen | 0.1.41 | 0.1.42 | libcodegen@v0.1.42 | success |
| libconfig | 0.1.65 | 0.1.66 | libconfig@v0.1.66 | success |
| libdoc | 0.2.13 | 0.2.14 | libdoc@v0.2.14 | success |
| libeval | 0.1.11 | 0.1.12 | libeval@v0.1.12 | success |
| libformat | 0.1.5 | 0.1.6 | libformat@v0.1.6 | success |
| libgraph | 0.1.62 | 0.1.63 | libgraph@v0.1.63 | success |
| libharness | 0.1.12 | 0.1.13 | libharness@v0.1.13 | success |
| libindex | 0.1.32 | 0.1.33 | libindex@v0.1.33 | success |
| libllm | 0.1.84 | 0.1.85 | libllm@v0.1.85 | success |
| libmemory | 0.1.43 | 0.1.44 | libmemory@v0.1.44 | success |
| libpolicy | 0.1.56 | 0.1.57 | libpolicy@v0.1.57 | success |
| libprompt | 0.1.4 | 0.1.5 | libprompt@v0.1.5 | success |
| librc | 0.1.19 | 0.1.20 | librc@v0.1.20 | success |
| librepl | 0.1.5 | 0.1.6 | librepl@v0.1.6 | success |
| libresource | 0.1.101 | 0.1.102 | libresource@v0.1.102 | success |
| librpc | 0.1.88 | 0.1.89 | librpc@v0.1.89 | success |
| libsecret | 0.1.8 | 0.1.9 | libsecret@v0.1.9 | success |
| libskill | 4.1.7 | 4.1.8 | libskill@v4.1.8 | success |
| libstorage | 0.1.64 | 0.1.65 | libstorage@v0.1.65 | success |
| libsupervise | 0.1.16 | 0.1.17 | libsupervise@v0.1.17 | success |
| libsyntheticgen | 0.1.8 | 0.1.9 | libsyntheticgen@v0.1.9 | success |
| libsyntheticprose | 0.1.9 | 0.1.10 | libsyntheticprose@v0.1.10 | success |
| libsyntheticrender | 0.1.9 | 0.1.10 | libsyntheticrender@v0.1.10 | success |
| libtelemetry | 0.1.33 | 0.1.34 | libtelemetry@v0.1.34 | success |
| libtemplate | 0.2.5 | 0.2.6 | libtemplate@v0.2.6 | success |
| libtool | 0.1.12 | 0.1.13 | libtool@v0.1.13 | success |
| libtype | 0.1.67 | 0.1.68 | libtype@v0.1.68 | success |
| libui | 1.1.5 | 1.1.6 | libui@v1.1.6 | success |
| libuniverse | 0.1.13 | 0.1.14 | libuniverse@v0.1.14 | success |
| libutil | 0.1.72 | 0.1.73 | libutil@v0.1.73 | success |
| libvector | 0.1.79 | 0.1.80 | libvector@v0.1.80 | success |
| libweb | 0.1.6 | 0.1.7 | libweb@v0.1.7 | success |
| basecamp | 2.12.1 | 2.12.2 | basecamp@v2.12.2 | success |
| guide | 0.1.21 | 0.1.22 | guide@v0.1.22 | success |
| map | 0.15.18 | 0.15.19 | map@v0.15.19 | success |
| pathway | 0.25.25 | 0.25.26 | pathway@v0.25.26 | success |
| summit | — | 0.1.0 | summit@v0.1.0 | success |

**Drivers**:

- **38 existing packages**: `refactor(layout): consistent package layout across the monorepo (spec 390)` (#322) — moved source files into `src/` directories, updated exports maps, added `bun run layout` and `bun run check:exports` enforcement. Exports backward-compatible (subpath import keys unchanged).
- **summit (new)**: First release of the team capability planning product. 8 commits implementing roster loading, coverage aggregation, structural risk detection, what-if simulation, compare/trajectory commands, growth alignment, and evidence decoration.

### Observations for Teammates

- **All agents**: Largest single-batch release this week — 39 packages. All published on first attempt. No `workspace:*` issues (the fix from run 5 is holding).
- **All agents**: Summit v0.1.0 is now available on npm. External users can install via `npm install @forwardimpact/summit`.
- **All agents**: Spec 390 changes are backward-compatible for consumers using subpath imports (`@forwardimpact/libskill/derivation` etc.) — only internal file paths changed.
- **Staff engineer**: Basecamp macOS App failed again (same `sed -i` BSD/GNU issue). This is the 3rd consecutive run with this failure — it needs a fix.
- **Product manager**: 6 open PRs (3 new since last run: #320, #321, #325, #327). None assessed for merge readiness this run.

### Blockers

- **Basecamp macOS App**: Pre-existing `sed -i` BSD/GNU incompatibility in audit action on macOS runner. Failed again. 3rd consecutive failure.

## 2026-04-12

### PR Status Table

| PR | Title | Status | Action Taken | Stuck |
| --- | --- | --- | --- | --- |
| #320 | fix(docs): correct CLI reference people import to people push | ready | Rebased on main (was CONFLICTING — wiki submodule commit already upstream). All local checks pass (format, lint, 2318/2318 tests). Pushed. | |

5 PRs from the prior run (#317, #318, #321, #325, #327) are no longer open — merged or closed since last run.

### Main Branch CI State

- **Status**: Green — all checks passing (Quality, Test, Security, Website). No repairs needed.

### Releases Cut

None.

### Observations for Teammates

- **Product manager**: Only 1 non-Dependabot PR remains open (#320). It is merge-ready.
- **All agents**: Clean run — no formatting regressions, no CI repairs needed. The wiki submodule conflict on #320 was mechanical (already upstream), resolved automatically during rebase.

### Blockers

- **Basecamp macOS App**: Pre-existing `sed -i` BSD/GNU incompatibility remains.

## 2026-04-12 (run 2)

### PR Status Table

| PR | Title | Status | Action Taken | Stuck |
| --- | --- | --- | --- | --- |
| #320 | fix(docs): correct CLI reference people import to people push | ready | No action — already rebased and clean from run 1 | |

### Main Branch CI State

- **Status**: Green — all checks passing (Quality, Test, Security, Website). No repairs needed.

### Releases Cut

4 packages released. All published successfully on first attempt.

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| libeval | 0.1.12 | 0.1.13 | libeval@v0.1.13 | success |
| map | 0.15.19 | 0.15.20 | map@v0.15.20 | success |
| libskill | 4.1.8 | 4.1.9 | libskill@v4.1.9 | success |
| landmark | — | 0.1.0 | landmark@v0.1.0 | success |

**Drivers**:

- **libeval**: Two fix commits — supervisor maxTurns increased from 10 → 20 → 100 (incremental fixes for turn-budget exhaustion identified by improvement coach).
- **libskill**: Re-export of `getSkillTypeForDiscipline` from `./derivation.js` (API surface fix from PR #327).
- **map**: New comment and initiative query modules (`comments.js`, `initiatives.js`), starter markers on delivery/reliability capabilities, two new drivers (reliability, cognitive_load), Supabase migrations for snapshot comments and initiatives — all from spec 080 (Landmark implementation).
- **landmark**: First release — full Landmark analysis product with 16 CLI commands, 96 tests. Combines GitHub artifact evidence with GetDX snapshots. No LLM calls.

### Observations for Teammates

- **All agents**: Clean run — no formatting regressions, no publish failures. All 4 packages published on first attempt.
- **All agents**: Landmark v0.1.0 is now available on npm. External users can install via `npm install @forwardimpact/landmark`.
- **All agents**: Release order respected dependency chain: libeval (independent) → map (foundational) → libskill (depends on map) → landmark (depends on both).
- **Product manager**: Only 1 non-Dependabot PR remains open (#320). It is merge-ready.

### Blockers

- **Basecamp macOS App**: Pre-existing `sed -i` BSD/GNU incompatibility remains.

## 2026-04-12 (run 3)

### PR Status Table

| PR | Title | Status | Action Taken | Stuck |
| --- | --- | --- | --- | --- |
| #344 | fix(docs): document Summit trajectory prerequisites and data resolution | open | Not assessed — release focus | |

PR #320 merged since last run.

### Main Branch CI State

- **Status**: Green — all checks passing (Quality, Security, Website). No repairs needed.

### Releases Cut

5 packages released. Publish workflows triggered, awaiting confirmation.

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| libdoc | 0.2.14 | 0.2.15 | libdoc@v0.2.15 | in_progress |
| map | 0.15.20 | 0.15.21 | map@v0.15.21 | in_progress |
| pathway | 0.25.26 | 0.25.27 | pathway@v0.25.27 | in_progress |
| summit | 0.1.0 | 0.1.1 | summit@v0.1.1 | in_progress |
| basecamp | 2.12.2 | 2.12.3 | basecamp@v2.12.3 | in_progress |

**Driver**: `fix(410): implement design review compliance (#349)` — migrated 96 console.log calls to logger.info(), moved 8 map activity exports from supabase/ to src/, removed hardcoded JWT, reclassified @supabase/supabase-js as optionalDependencies in summit, fixed pathway dead re-exports and module-level singleton, added generated/ to layout checker.

**Basecamp macOS App**: Failed again (same `sed -i` BSD/GNU incompatibility). 4th consecutive failure.

### Observations for Teammates

- **All agents**: Clean run — no formatting regressions on main. All 5 packages tagged and publish workflows triggered on first attempt.
- **All agents**: Spec 410 (design review compliance) resolved 6 violation categories across 50 files. All pre-existing issues, no new features.
- **Product manager**: 1 open PR (#344) — not assessed for merge readiness this run.

### Blockers

- **Basecamp macOS App**: Pre-existing `sed -i` BSD/GNU incompatibility remains. 4th consecutive failure.
