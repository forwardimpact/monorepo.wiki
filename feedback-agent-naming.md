---
name: Agent names should be job titles, not project roles
description: When proposing names for continuous improvement agents, prefer recognizable job titles (staff-engineer, release-engineer, security-engineer) over project-role labels (tech-lead, planner, release-manager).
type: feedback
---

When naming agents in the continuous improvement system, prefer names that match
real job titles you'd find in a company directory over names that describe a
role someone carries in a specific project or context.

Examples of the distinction:
- **Good (job titles):** `staff-engineer`, `release-engineer`,
  `security-engineer`, `product-manager`, `improvement-coach`
- **Bad (project roles or soft titles):** `tech-lead`, `planner`, `reviewer`,
  `release-manager` (too manager-y for what's actually an engineering role),
  `security-specialist` (vague)

**Why:** The user explicitly pushed the roster toward engineering titles,
renaming `release-manager` → `release-engineer` and
`security-specialist` → `security-engineer` in the re-architecture discussion.
Rationale: titles carry clearer seniority and scope signals, and "engineer" is
the accurate functional label for agents whose work is technical execution, not
people management. A tech lead is a hat someone wears on a project; a staff
engineer is a title on a business card. `improvement-coach` is the one
intentional exception — "coach" carries the right Deming/TPS connotation of
"observes, asks why, doesn't fix for you" that `quality-engineer` would lose.

**How to apply:** When suggesting a new agent name, test it against "would this
appear on a LinkedIn profile or in an org chart at a tech company?" Prefer
`-engineer` over `-manager` or `-specialist` unless the role is genuinely
non-engineering (like `product-manager`). If it reads as a project role rather
than a title, keep searching.
