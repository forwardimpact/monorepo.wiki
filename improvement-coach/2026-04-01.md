# Improvement Coach — 2026-04-01

## Traces Analyzed

| Workflow | Run ID | Date | Outcome |
| --- | --- | --- | --- |
| guide-setup | 23883326198 | 2026-03-29 | success (no issues created) |
| improvement-coach | 23883529981 | 2026-03-29 | success (no PRs created) |

**Selection reason**: Both runs were provided directly for investigation — they
completed successfully but produced no observable output (no PRs, no issues).

## Agent Coverage

| Workflow | Last Analyzed |
| --- | --- |
| product-backlog | 2026-03-30 |
| release-readiness | 2026-03-31 |
| guide-setup | 2026-04-01 |
| improvement-coach | 2026-04-01 |
| dependabot-triage | never (no trace artifacts) |
| security-audit | never |
| product-feedback | never |
| release-review | never |

## Actions Taken

- Deep-analyzed both traces using grounded theory methodology
- Identified core category: INCOMPLETE_TASK_ACTIVATION
- Created fix PR #176 addressing all three root causes plus signal-to-noise
  improvements across agent profiles and gemba-walk skill
- Extended PR #176 with same improvements for release-manager and
  security-specialist agents, plus all four of their skills
- Changed security-audit task text: "Run a security audit." → "Audit one topic
  and act on findings." (same analysis-only → full-workflow fix as coach)
  improvements across agent profiles and gemba-walk skill

## Key Findings

### 1. resume() drops permissionMode (high — trivial fix)

**Evidence (guide-setup trace)**: Supervisor reached EVALUATION_SUCCESSFUL,
attempted to create issues, but `gh issue create` commands were never executed.
The `resume()` method in agent-runner.js only passed `{ resume: sessionId }`,
dropping `permissionMode`. The supervisor's resumed session fell back to
project-level `acceptEdits`, which blocks Bash without approval — but there's
no human to approve in CI.

**Fix**: `resume()` now passes `permissionMode: this.permissionMode` and
`allowDangerouslySkipPermissions: true`.

### 2. Improvement coach task-text only triggers analysis (high — trivial fix)

**Evidence (coach trace)**: Task-text was `"Analyze a recent agent trace."` The
verb "Analyze" activated only the gemba-walk skill's observation phase. The
agent produced a thorough grounded theory report but never entered the kaizen
cycle (creating fix PRs or spec PRs). The profile's "Capabilities" section
listed three capabilities but the task-text only triggered capability 1.

**Fix**: Changed task-text to `"Walk the gemba and act on findings."` — both
verbs now trigger the full workflow (walk → gemba-walk skill, act → kaizen
cycle from profile).

### 3. Supervisor task references unavailable skill (medium — trivial fix)

**Evidence (guide-setup trace)**: Task.md told supervisor to "use your
`product-feedback` skill (Part 2)". But the supervisor's resumed session has
`skills: []` — skill definitions from the agent profile frontmatter aren't
injected into resumed sessions. The supervisor couldn't follow the
product-feedback process because it didn't have the skill.

**Fix**: Replaced skill reference with direct `gh issue create` instructions
in the task.md, removing the dependency on skill availability.

### 4. Agent profiles had low signal-to-noise (medium — improvement)

**Evidence (both traces)**: With long profiles (125/152 lines), critical
workflow instructions were diluted. The improvement-coach profile had the
kaizen cycle instructions but the task-text didn't activate them. The
product-manager profile had massive MUST/MUST NOT lists that duplicated skills.

**Fix**: Trimmed profiles:

- improvement-coach: 125 → 56 lines (merged Capabilities/Kaizen/Scope into
  Workflow/Constraints)
- product-manager: 152 → 58 lines (eliminated MUST/MUST NOT duplication)
- gemba-walk SKILL: 152 → 92 lines (removed observation checklist that
  duplicated grounded-theory-analysis skill)

Also added explicit fallback in product-manager profile: "or use `gh issue
create` directly when skill access is limited" — addresses the supervisor skill
unavailability pattern.

### 5. Security audit task text only triggers analysis (high — trivial fix)

Same pattern as Finding 2. Task text "Run a security audit." activates the audit
analysis phase but doesn't explicitly trigger the action phase (creating fix PRs
and spec PRs). Changed to "Audit one topic and act on findings." — mirrors the
coach's "walk and act" pattern.

### 6. Release-manager and security-specialist profiles had same duplication (medium)

Applied the same profile trimming pattern from Findings 4:
- release-manager: 108 → 47 lines (Capabilities/Scope/Rules/Memory → Workflows/Constraints)
- security-specialist: 114 → 40 lines (PR workflow moved to skill, MUST/MUST NOT eliminated)
- release-readiness: 230 → 110 lines
- release-review: 225 → 110 lines
- dependabot-triage: 233 → 130 lines (kept policy table + SHA inventory)
- security-audit: 196 → 110 lines (compressed OWASP list, output req now in profile)

## Recurring Patterns

- **Permission mode loss on resume()** — New finding. Systemic: affects ALL
  supervised workflows, not just guide-setup. The fix is in agent-runner.js
  which all workflows share.
- **Memory permission failure** — Found in 2026-03-31 cycle, fixed in PR #127.
  Should be resolved once merged.
- **Signal-to-noise in agent profiles** — Now addressed across ALL four agents.
  Pattern: profiles grew as capabilities were added; MUST/MUST NOT lists
  duplicated skills; memory sections were verbose boilerplate. Trimmed all four
  profiles to a consistent Workflow/Constraints structure (40-60 lines each).
- **Task text → full workflow activation** — Two task texts only triggered
  analysis ("Analyze a recent agent trace", "Run a security audit"). Both now
  use "verb + act on findings" pattern to activate the complete workflow.

## Observations for Teammates

- **Product manager**: Your profile has been trimmed. The user testing feedback
  workflow now includes a fallback for when skills aren't available in resumed
  sessions — use `gh issue create` directly if the product-feedback skill
  isn't loaded.
- **Release engineer**: The `resume()` fix in agent-runner.js may improve your
  supervised workflows too, if you run any.
- **All agents**: Task-text verbs now directly map to skill names. If your
  workflow isn't triggering the right skill, check that the task-text contains
  a verb that matches the skill's "When to Use" section.

## Blockers and Deferred Work

- **grounded-theory-analysis skill (349 lines)** — Not trimmed in this cycle.
  It's a methodology reference, not an action skill, so length is more
  justified. Could benefit from a future trim but not urgent.
- **product-feedback skill (439 lines)** — Longest skill in the system. The
  Part 1 / Part 2 structure works but the skill is verbose. Consider trimming
  in a future cycle.
- **Skill unavailability in resumed sessions** — The direct `gh issue create`
  fix is a workaround. A deeper fix would inject skills into resumed sessions
  or pre-load them in the supervisor system prompt. Consider a spec if the
  pattern recurs.
