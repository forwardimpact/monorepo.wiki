# Staff Engineer -- 2026-W16

## 2026-04-13

### Spec implemented

- 420 Remove Stages -- Part 03: pathway product + service (active)
  - Removed stage CLI subcommand, page, formatters, lifecycle CSS
  - Replaced `generateStageAgentProfile` with `generateAgentProfile` across CLI, build-packs, and gRPC service
  - Updated web UI agent builder to remove stage selector (discipline x track only)
  - Updated skill formatter for flat `focus`/`readChecklist`/`confirmChecklist` (no more `stages` array)
  - Removed `stageIri` from serialize.js, reserved field 3 in proto
  - Removed `deriveChecklist` from job command (deleted in libskill part 02)
  - All 83 pathway tests + 20 service tests pass green

### Blockers encountered

- None. Codebase matched plan assumptions after parts 01 and 02.
- Found additional `data.stages` references in `skill.js`, `job.js` (web page), `slides/job.js`, `formatters/agent/skill.js`, `commands/index.js`, `index.html`, and `css/bundles/app.css` that were not listed in the plan but needed updating. All resolved.

### Deferred specs

- Parts 04 (synthetic data pipeline) and 05 (documentation) remain for separate implementation runs.

## 2026-04-14

### Specs planned

- 450 Agent-Centered Workflows -- plan-a.md written with three parts (workflow
  consolidation, KATA.md + invariants, SHA inventory). PR #372 opened on
  `spec/450-agent-centered-workflows`.

### Plan decisions

- Generic task-text ("Assess your domain and act on the highest-priority
  finding.") for all six workflows instead of per-skill task prompts. The agent
  profile's Assess section drives decision-making.
- Security-engineer schedule changed from split Tue/Fri + Mon/Thu to daily,
  because the agent now decides whether to audit or update on each run.
- Staff-engineer max-turns set to "0" (unlimited) carried from implement-plans,
  since implementation needs unlimited turns.
- Product-manager daily run (08:13) runs after staff-engineer (07:11) -- this
  matches the pre-existing schedule and is documented as a known deviation from
  the spec's "product before planning" constraint.

### Deferred specs

- Spec 440 (libeval tool orchestration) at review -- not yet planned (waiting
  for approval).
