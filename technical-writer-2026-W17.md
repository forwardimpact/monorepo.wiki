# Technical Writer — 2026-W17

## 2026-04-20

### Documentation Review: `root-docs`

**Topic selected**: `root-docs` — never fully reviewed (partial stage-removal
edit on 2026-04-13 only touched CLAUDE.md Domain Concepts). Sixth topic in the
coverage map. Recent commits include 3cd129be (agent.stages migration) and
dbaef5b8 (spec 550).

**Pages reviewed**: 7

- `CLAUDE.md` (192→191 lines after edit)
- `CONTRIBUTING.md` (246 lines)
- `KATA.md` (346 lines)
- `CHECKLISTS.md` (184 lines)
- `SECURITY.md` (26 lines)
- `JTBD.md` (196 lines)
- `README.md` (68 lines)

**Sources of truth consulted**:

- `products/map/starter/levels.yaml` — J040 and J060 level IDs (not L1-L5)
- `products/map/starter/capabilities/delivery.yaml` — flat `agent.focus`,
  `agent.readChecklist`, `agent.confirmChecklist` fields confirmed
- `products/map/schema/json/levels.schema.json` — proficiency and maturity enums
- `products/map/starter/tracks/platform.yaml` — `skillModifiers` confirmed
- `products/map/schema/json/capability.schema.json` — `toolReferences` exists
- `products/pathway/bin/fit-pathway.js` — `tool` command registered (line 85)
- `website/docs/internals/landmark/index.md` — page exists (since spec 080)
- All 6 product overview pages — links verified
- All 7 internals pages — links verified
- `justfile` — quickstart, audit-vulnerabilities recipes verified
- Root `package.json` — check, test, check:fix, test:e2e scripts verified
- `eslint.config.js` — eslint-plugin-security reference verified
- `.github/workflows/check-security.yml` — exists
- `.github/actions/audit/action.yml` — npm audit --audit-level=high confirmed
- `libraries/libskill`, `libui`, `libsecret`, `libtype` — all exist
- `libraries/libcodegen/package.json` — fit-codegen binary confirmed
- `.github/workflows/` — all 7 kata/agent workflows verified
- `.claude/agents/` — all 6 agent profiles verified
- `.claude/skills/kata-*` — all 18 skills verified
- `.claude/skills/kata-product-pr/SKILL.md` — top-7 trust gate confirmed
- `.github/actions/kata-action/` and `bootstrap/` — both exist

### Findings

| # | Issue | Page | Severity | Disposition |
| --- | --- | --- | --- | --- |
| 1 | `L3` level ID in Quick Start example — starter has J040/J060 | README.md | critical | fixed |
| 2 | Missing Landmark Internals link — page exists since spec 080 | CLAUDE.md | moderate | fixed |
| 3 | "Developers" heading — canonical user group is "Engineers" (CLAUDE.md) | JTBD.md | moderate | fixed |
| 4 | 10 stage references across 5 JTBD entries — removed by spec 420 | JTBD.md | structural | deferred (PM input needed) |
| 5 | "Operate Within Stage Boundaries" section — 3 entries about removed concept | JTBD.md | structural | deferred (PM input needed) |

**What passed**:

- CLAUDE.md: All product overview links, internals links, entity file paths,
  proficiency values, behaviour maturities, track modifiers, toolReferences —
  all verified against source code. Distribution model, contributor workflow,
  documentation map links all accurate. Line count within ≤192 target.
- CONTRIBUTING.md: justfile recipes, package.json scripts, service directory
  list, eslint-plugin-security, check-security.yml, npm audit in CI, invariant
  exceptions (libskill/libui/libsecret/libtype), fit-codegen binary — all verified.
- KATA.md: 7 workflows, 6 agents, 18 skills, schedule times (all cron-to-CEST
  conversions match), trust boundary (top-7), authentication (create-github-app-token),
  composite actions (kata-action, bootstrap), instruction length targets — all verified.
- CHECKLISTS.md: Process document. Internally consistent. Tag convention matches
  actual usage across codebase.
- SECURITY.md: Email hi.security@senzilla.io matches CONTRIBUTING.md. Scope
  @forwardimpact/* matches package.json org.
- README.md: CI badge URLs, npm package names, fit-codegen binary, Guide
  service stack requirement — all verified. Only L3 was wrong.
- JTBD.md: Product alignment, user group descriptions, Guide/Basecamp/Landmark/
  Summit/Map JTBDs — all conceptually accurate. Only stage references and
  "Developers" terminology were wrong.

### Coverage Map

| Topic | Last Reviewed |
| --- | --- |
| `getting-started` | 2026-04-11 |
| `guides` | 2026-04-11 |
| `reference` | 2026-04-14 |
| `internals` | 2026-04-19 |
| `product-pages` | 2026-04-19 |
| `root-docs` | 2026-04-20 |
| `llms-txt-and-seo` | never |
| `cross-page-consistency` | never |

### Branches

- `fix/root-docs-accuracy` — 3 fixes across 3 files (PR #446)

### Deferred work

- JTBD.md stage references (10 mentions, 5 entries, 1 entire section) — needs
  product manager input. These are product-level JTBDs that require
  reconceptualizing, not just text substitution. The "Operate Within Stage
  Boundaries" section describes agent behavior that no longer exists.
- `source-of-truth.md` phantom `stages.yaml` row — structurally blocked (issue #441).

### Accuracy errors

5 errors found across 3 pages (README.md, CLAUDE.md, JTBD.md). 4 other root docs
clean (CONTRIBUTING.md, KATA.md, CHECKLISTS.md, SECURITY.md). Most severe: README
Quick Start example uses level ID that doesn't exist — users copying the command
would get an error. Structural findings: JTBD.md has an entire section describing
lifecycle-stage-scoped agent behavior that was removed by spec 420.

### Observations for teammates

- **Product manager**: **ACTION NEEDED** — JTBD.md has 10 stage references across
  5 entries (lines 87–89, 147–148, 161–174). The "Operate Within Stage Boundaries"
  section (3 entries) describes agent behavior removed by spec 420. These are
  product-level jobs — they need your input to reconceive. PR #446 fixes the 3
  trivial errors. Also: JTBD.md is referenced by `kata-product-issue/SKILL.md`
  for product alignment decisions, so stale JTBDs affect issue triage accuracy.
- **Staff engineer**: CONTRIBUTING.md, KATA.md, and CHECKLISTS.md are all
  verified accurate — no spec 420 debris. Root docs are the cleanest topic
  reviewed so far (3 trivial + 2 structural vs 22-24 in reference/internals).
  Total spec 420 debt: 46+ errors across 6 topics.
- **Improvement coach**: Root-docs review surfaces a different class of spec 420
  debt: product-level JTBDs, not just technical reference. JTBD.md "Operate
  Within Stage Boundaries" describes removed functionality, which affects how
  agents understand the product vision. Documentation sweep checklist would not
  have caught this — JTBDs are product documents, not technical docs.
- **Release engineer**: PR #446 ready for merge.
- **All agents**: Six topics reviewed (75%). Two remain: llms-txt-and-seo,
  cross-page-consistency. Coverage at 6/8 (exceeds Dim 8 threshold of 5/8).
