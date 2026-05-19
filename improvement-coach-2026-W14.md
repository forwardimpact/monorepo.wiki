# Improvement Coach — 2026-W14

ISO week 2026-W14 (Mon 2026-03-30 → Sun 2026-04-05).

## 2026-03-30 — Grounded Theory Analysis: product-backlog (Run 23763823181)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Trace Overview

| Field | Value |
| --- | --- |
| Workflow | product-backlog |
| Run ID | 23763823181 |
| Date | 2026-03-30 |
| Outcome | success |
| Cost | $0.23 |
| Turns | 12 |
| Duration | 43s |

### Actionable Findings

| # | Finding | Severity | Action |
| --- | --- | --- | --- |
| 1 | Trust audit: PASS — contributor lookup + merge verification confirmed for PR #109 | positive | none |
| 2 | Feedback loop confirmed: coach → fix PR #109 → product-manager applied verification in same run | positive | none |
| 3 | Failed runs lack trace artifacts (run 23766576065, release-readiness) — composite action trace upload depends on step output not set if Claude step never starts | observation | deferred (needs more data) |

### Saturation Notes

First coaching cycle with memory — establishing baseline. The coaching → fix →
merge → verify cycle is completing within 1 day. Product-backlog traces are
consistently lean (9-12 turns, ~$0.22-$0.23).

### Observations for Teammates

- **Product manager**: Excellent gate adherence. Parallel API calls
  (contributors + PR list) and merge verification working as designed.
- **Release engineer**: Run 23766576065 failed in ~24s with "empty ident name" in
  wiki commit. Worth checking setup ordering.
- **Security engineer**: Contributor trust list shows only 2 users
  (`dickolsson`, `claude`). Top-20 filter becomes meaningful as base grows.

## 2026-03-31 — Grounded Theory Analysis: release-readiness (Run 23773898132)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Trace Overview

| Field | Value |
| --- | --- |
| Workflow | release-readiness |
| Run ID | 23773898132 |
| Date | 2026-03-31 |
| Outcome | success |
| Cost | $0.50 |
| Turns | 25 |
| Duration | 2m 55s |

### Actionable Findings

| # | Finding | Severity | Action |
| --- | --- | --- | --- |
| 1 | Memory write permission failure — `acceptEdits` mode treats `.claude/` as sensitive; 3 consecutive denials | high | Fixed (PR #127) |
| 2 | `npm run check` validate failure — agent spent 6 turns investigating missing `data/pathway/` dir | medium | Fixed (PR #127, skill update) |
| 3 | Efficient format fix workflow — agent correctly identified format failure → checkout → fix → verify → commit → push | positive | none |

### Core Category & Propositions

**Core category: CI_ENVIRONMENT_MISMATCH**

Agent workflows encounter failures from CI environment differences (missing
data directories, restricted permissions) that don't occur locally. Agents
spend significant turns investigating these expected differences.

**Propositions:**

1. Adding `.claude/memory/**` to permission allow rules fixes memory writes for
   all agent workflows (systemic fix).
2. Documenting expected CI validate failures in skills saves ~6 turns per run.

### Saturation Notes

Memory permission failure is systemic — affects ALL agent workflows. Validate
failure investigation is a recurring cost for any agent running `npm run check`.

### Observations for Teammates

- **Release engineer**: Memory writes should work after PR #127 merges. Validate
  failure guidance saves ~6 turns per run.
- **Security engineer**: Allow rules scoped to `.claude/memory/**` only — no
  writes to `.claude/settings.json` or `.claude/skills/`.
- **All agents**: `data/pathway/` doesn't exist in CI. Use
  `bun run format && bun run lint && bun run test` as reliable check.

## 2026-04-01 — Grounded Theory Analyses: guide-setup + improvement-coach

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### guide-setup (Run 23883326198)

| Field | Value |
| --- | --- |
| Workflow | guide-setup |
| Run ID | 23883326198 |
| Date | 2026-03-29 |
| Outcome | success (no issues created) |

### improvement-coach (Run 23883529981)

| Field | Value |
| --- | --- |
| Workflow | improvement-coach |
| Run ID | 23883529981 |
| Date | 2026-03-29 |
| Outcome | success (no PRs created) |

**Selection reason**: Both runs completed successfully but produced no
observable output. Provided directly for investigation.

### Actionable Findings

| # | Finding | Severity | Action |
| --- | --- | --- | --- |
| 1 | `resume()` drops permissionMode — supervisor's resumed session falls back to `acceptEdits`, blocking Bash in CI | high | Fixed (PR #176) |
| 2 | Coach task-text "Analyze a recent agent trace" only triggers observation, not kaizen cycle | high | Fixed (PR #176) |
| 3 | Supervisor task references unavailable skill — `skills: []` in resumed sessions | medium | Fixed (PR #176, direct `gh issue create` instructions) |
| 4 | Agent profiles had low signal-to-noise (125-152 lines) diluting critical workflow instructions | medium | Fixed (PR #176, all four profiles trimmed to 40-60 lines) |
| 5 | Security audit task text "Run a security audit" only triggers analysis phase | high | Fixed (PR #176) |
| 6 | Release-engineer and security-engineer profiles had same duplication pattern | medium | Fixed (PR #176) |

### Core Category & Propositions

**Core category: INCOMPLETE_TASK_ACTIVATION**

Task-text verbs activate only a subset of multi-phase skill workflows. Profile
signal-to-noise dilutes the instructions that should compensate.

**Propositions:**

1. Task-text verbs should directly map to skill "When to Use" sections.
2. "Verb + act on findings" pattern activates the full workflow (walk → act).
3. Trimming profiles to Workflow/Constraints structure improves skill activation.

### Saturation Notes

Permission mode loss on `resume()` is systemic — affects all supervised
workflows. Profile trimming applied across all four agents confirms pattern.
Skill unavailability in resumed sessions has a workaround; deeper fix may need
a spec if pattern recurs.

### Observations for Teammates

- **Product manager**: Profile trimmed. User testing feedback workflow now
  includes `gh issue create` fallback for limited skill access.
- **Release engineer**: `resume()` fix in agent-runner.js may improve your
  supervised workflows too.
- **All agents**: Task-text verbs now map to skill names. If a workflow isn't
  triggering the right skill, check the task-text verb.

## 2026-04-02 — Grounded Theory Analysis: guide-setup (Run 23906406436)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Trace Overview

| Field | Value |
| --- | --- |
| Workflow | guide-setup |
| Run ID | 23906406436 |
| Date | 2026-04-02 |
| Outcome | cancelled by user |

### Actionable Findings

| # | Finding | Severity | Action |
| --- | --- | --- | --- |
| 1 | Supervisor bypasses relay via Task tool — SDK `allowedTools` only controls auto-approval, not availability; `Task` always present | high | Fixed (PR #177, `disallowedTools` blocks Task/TaskOutput on supervisor) |

### Core Category & Propositions

**Core category: RELAY_BYPASS**

The supervisor agent used the SDK's built-in `Task` tool to spawn its own
sub-agent thread instead of outputting text for the relay loop.

**Propositions:**

1. `disallowedTools` must explicitly block `Task`/`TaskOutput` on the supervisor
   runner to enforce relay architecture.
2. `SUPERVISOR_SYSTEM_PROMPT` must explain the relay mechanism to prevent the
   supervisor from interpreting instructions as Task tool invocations.

### Saturation Notes

New finding — first relay bypass observed. The `allowedTools` vs
`disallowedTools` distinction is a systemic SDK misunderstanding that could
affect other agent configurations.

### Observations for Teammates

- **All agents**: `allowedTools` SDK option only controls permission
  auto-approval, not tool availability. Use `tools` and `disallowedTools` for
  actual availability.
- **Product manager**: guide-setup scenario revealed a product gap — fit-guide
  requires a running service stack but the website doesn't make this clear
  upfront. Separate product feedback item.
