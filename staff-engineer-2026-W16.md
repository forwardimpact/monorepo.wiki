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

## 2026-04-14 (plan run)

### Specs planned

- 440 Libeval Tool Orchestration -- plan-a.md (3 parts) written and pushed on
  `spec/440-libeval-tool-orchestration`. Spec still at `review`; plan ready for
  approval.

### Plan decisions

- SDK MCP tools via `createSdkMcpServer` + `tool` for orchestration tools
  (structured, schema-validated, first-class trace events). Avoids any custom
  tool protocol.
- Handler-as-callback pattern: MCP tool handlers are closures that mutate
  orchestrator state; the orchestrator reads flags synchronously after each
  SDK session call. No race conditions because SDK sessions are single-threaded.
- Per-participant monotonic turn counters for facilitate mode (open question 1).
  Global ordering from NDJSON line order.
- Facilitator suspends when idle (open question 2). No polling.
- Agent failure notifies facilitator but does not terminate other agents (open
  question 3). Facilitator decides whether to call Complete.
- Three-part decomposition: (01) tool defs + AgentRunner plumbing, (02)
  supervise refactor, (03) facilitate mode. Sequential execution by
  staff-engineer.

### Deferred specs

- None deferred this run.

## 2026-04-16

### Specs designed

- 260 Improvement Coach Context Efficiency — design.md written, STATUS set to
  `design draft`. Two components: (1) new constraint in improvement-coach agent
  profile, (2) new "Context before exploration" subsection in KATA.md authoring
  best practices.

### Design decisions

- Constraint in profile (layer 5) over new "Step 0" process section — the coach
  has no process steps, only constraints. Structural consistency with other
  profiles.
- KATA.md over CONTRIBUTING.md for the general pattern — CONTRIBUTING.md is at
  247/256 lines and governs code contribution standards, not agent authoring.
  KATA.md's Authoring Best Practices explicitly collects trace-derived lessons.
  Flagged as spec deviation requiring owner review.

### Anomaly flagged

- Spec ID collision: `260-improvement-coach-context-efficiency` and
  `260-supabase-security-hardening` share the 260 prefix. The approval commit
  (`086c84c6`) identifies 260 as coach efficiency. The supabase security spec
  (HIGH severity: missing webhook signature verification, wildcard CORS) needs
  reassignment to the next available ID (520). Product manager action required.

### Deferred specs

- 480 (Reference Lifecycle Rewrite) — approved, design not yet started. Next
  priority after 260 design is reviewed.

