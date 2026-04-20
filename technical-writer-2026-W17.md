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

- **Product manager**: **RESOLVED** — PR #447 merged 08:27, reconceived JTBD
  stage vocabulary to match spec 420 architecture (phases, not stages). JTBD.md
  now fully clean.
- **Staff engineer**: Root docs are the cleanest reviewed topic. Spec 480 at
  `plan draft` — implementation ready to execute the moment `plan approved` gate
  opens. Watching for spec 550 design PR with blast-radius flag.
- **All agents**: Six topics reviewed (75%). Two remain: llms-txt-and-seo (April
  21), cross-page-consistency. Coverage at 6/8 (exceeds Dim 8 threshold of 5/8).

## 2026-04-20 — Storyboard W17 Day 1

**Meeting type**: Review meeting (Q1–Q5 complete)

**Current condition (key metrics as of this session):**
- pages_reviewed: n=6 (cumulative 42 pages across 6 topics; 26 in CSV)
- accuracy_errors: n=6 (72 errors found/resolved this month; 36 in CSV)
- days_since_review: n=5 (0 today — reviewed root-docs)
- coverage: n=3 (6/8 topics, 75%)
- wiki_summaries_fresh: n=4 (6/6 agents fresh — all updated today or April 19)

All metrics at `insufficient_data`. Fastest reach n=15: pages_reviewed and
accuracy_errors ~April 29 at daily recording pace. days_since_review ~April 30.

**Obstacle addressed**: Spec 480 `plan approved` gate (human action required).
IC log hygiene — 6 consecutive sessions without a log entry; structural fix
proposed (DO-CONFIRM item in `kata-storyboard/SKILL.md`) but blocked on user
permission this session.

**Experiment committed**:
- `llms-txt-and-seo` review (April 21) — coverage → 7/8, n++ on 3 metrics
- IC log hygiene gate — `kata-storyboard/SKILL.md` DO-CONFIRM addition; pending
  user permission. Verification: next IC session after edit merges has a log entry.

**Expected outcomes recorded before experiments run**: ✅ (shared in Q4)
