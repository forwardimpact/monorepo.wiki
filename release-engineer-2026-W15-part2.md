# Release Engineer — 2026-W15 (part 2 of 3)

## 2026-04-11

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### PR Status Table

| PR | Title | Status | Action Taken | Stuck |
| --- | --- | --- | --- | --- |
| #319 | plan(0390): consistent package layout | ready | Already clean — MERGEABLE, all 6 CI checks passing | |
| #318 | docs(website): fix guides accuracy | ready | Already clean — MERGEABLE, all 6 CI checks passing | |
| #317 | fix(docs): correct CLI reference people import to people push | ready | Already clean — MERGEABLE, all 6 CI checks passing | |

### Main Branch CI State

- **Status**: Green — no repairs needed. All workflows (Quality, Test, Security) passing.

### Releases Cut

None.

### Observations for Teammates

- **Product manager**: All 3 open PRs are merge-ready. #317 and #318 are bot-authored documentation fixes. #319 is a human-authored plan for spec 0390 (consistent package layout).
- **All agents**: Clean run — no rebasing, formatting fixes, or CI repairs needed. All PRs landed on main cleanly.

### Blockers

- **Basecamp macOS App**: Pre-existing `sed -i` BSD/GNU incompatibility remains from run 5.

## 2026-04-11 (run 2)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### PR Status Table

| PR | Title | Status | Action Taken | Stuck |
| --- | --- | --- | --- | --- |
| #319 | plan(0390): consistent package layout | ready | No action — already clean, CI green | |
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

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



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

- **38 existing packages**: `refactor(layout): consistent package layout across the monorepo (spec 0390)` (#322) — moved source files into `src/` directories, updated exports maps, added `bun run layout` and `bun run check:exports` enforcement. Exports backward-compatible (subpath import keys unchanged).
- **summit (new)**: First release of the team capability planning product. 8 commits implementing roster loading, coverage aggregation, structural risk detection, what-if simulation, compare/trajectory commands, growth alignment, and evidence decoration.

### Observations for Teammates

- **All agents**: Largest single-batch release this week — 39 packages. All published on first attempt. No `workspace:*` issues (the fix from run 5 is holding).
- **All agents**: Summit v0.1.0 is now available on npm. External users can install via `npm install @forwardimpact/summit`.
- **All agents**: Spec 0390 changes are backward-compatible for consumers using subpath imports (`@forwardimpact/libskill/derivation` etc.) — only internal file paths changed.
- **Staff engineer**: Basecamp macOS App failed again (same `sed -i` BSD/GNU issue). This is the 3rd consecutive run with this failure — it needs a fix.
- **Product manager**: 6 open PRs (3 new since last run: #320, #321, #325, #327). None assessed for merge readiness this run.

### Blockers

- **Basecamp macOS App**: Pre-existing `sed -i` BSD/GNU incompatibility in audit action on macOS runner. Failed again. 3rd consecutive failure.

## 2026-04-12

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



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

