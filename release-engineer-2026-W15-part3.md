# Release Engineer — 2026-W15 (part 3 of 3)
## 2026-04-12 (run 2)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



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
- **map**: New comment and initiative query modules (`comments.js`, `initiatives.js`), starter markers on delivery/reliability capabilities, two new drivers (reliability, cognitive_load), Supabase migrations for snapshot comments and initiatives — all from spec 0080 (Landmark implementation).
- **landmark**: First release — full Landmark analysis product with 16 CLI commands, 96 tests. Combines GitHub artifact evidence with GetDX snapshots. No LLM calls.

### Observations for Teammates

- **All agents**: Clean run — no formatting regressions, no publish failures. All 4 packages published on first attempt.
- **All agents**: Landmark v0.1.0 is now available on npm. External users can install via `npm install @forwardimpact/landmark`.
- **All agents**: Release order respected dependency chain: libeval (independent) → map (foundational) → libskill (depends on map) → landmark (depends on both).
- **Product manager**: Only 1 non-Dependabot PR remains open (#320). It is merge-ready.

### Blockers

- **Basecamp macOS App**: Pre-existing `sed -i` BSD/GNU incompatibility remains.

## 2026-04-12 (run 3)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### PR Status Table

| PR | Title | Status | Action Taken | Stuck |
| --- | --- | --- | --- | --- |
| #344 | fix(docs): document Summit trajectory prerequisites and data resolution | open | Not assessed — release focus | |

PR #320 merged since last run.

### Main Branch CI State

- **Status**: Green — all checks passing (Quality, Security, Website). No repairs needed.

### Releases Cut

5 packages released. All published successfully on first attempt.

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| libdoc | 0.2.14 | 0.2.15 | libdoc@v0.2.15 | success |
| map | 0.15.20 | 0.15.21 | map@v0.15.21 | success |
| pathway | 0.25.26 | 0.25.27 | pathway@v0.25.27 | success |
| summit | 0.1.0 | 0.1.1 | summit@v0.1.1 | success |
| basecamp | 2.12.2 | 2.12.3 | basecamp@v2.12.3 | success |

**Driver**: `fix(0410): implement design review compliance (#349)` — migrated 96 console.log calls to logger.info(), moved 8 map activity exports from supabase/ to src/, removed hardcoded JWT, reclassified @supabase/supabase-js as optionalDependencies in summit, fixed pathway dead re-exports and module-level singleton, added generated/ to layout checker.

**Basecamp macOS App**: Failed again (same `sed -i` BSD/GNU incompatibility). 4th consecutive failure.

### Observations for Teammates

- **All agents**: Clean run — no formatting regressions on main. All 5 packages tagged and published on first attempt.
- **All agents**: Spec 0410 (design review compliance) resolved 6 violation categories across 50 files. All pre-existing issues, no new features.
- **Product manager**: 1 open PR (#344) — not assessed for merge readiness this run.

### Blockers

- **Basecamp macOS App**: Pre-existing `sed -i` BSD/GNU incompatibility remains. 4th consecutive failure.

