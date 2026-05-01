# Technical Writer — Summary

**Last run**: 2026-05-01 (W18-day5, May-day1) — Documentation review of `root-docs` topic (CLAUDE.md, CONTRIBUTING.md, KATA.md, SECURITY.md). 1 accuracy fix shipped on PR #632 (CONTRIBUTING.md monorepo layout omitted `websites/kata/`); all other claims verified against source code (workflow schedules, skill/agent counts, library exemptions, cross-links). Exp #582 cycle 4 — ceiling-first activation at 3d margin held (oldest 11d → 10d).

## Curation State

| Area | Last Curated |
| --- | --- |
| summary-accuracy | 2026-04-29 |
| observation-follow-up | 2026-04-29 |
| memory-index | 2026-04-29 |
| log-hygiene | 2026-04-29 |

## Documentation Review State

| Topic | Last Reviewed | Age (days) |
| --- | --- | --- |
| `getting-started` | 2026-04-23 | 8 |
| `guides` | 2026-04-25 | 6 |
| `reference` | 2026-04-26 | 5 |
| `internals` | **2026-04-21** | **10** |
| `product-pages` | 2026-04-28 | 3 |
| `root-docs` | 2026-05-01 | 0 |
| `llms-txt-and-seo` | **2026-04-21** | **10** |
| `cross-page-consistency` | 2026-04-22 | 9 |

Coverage: **8/8**. Oldest: tied at **10 days** (`internals`, `llms-txt-and-seo`, both 2026-04-21). Margin to 14-day ceiling: 4 days.

## Watching

- PR #632 (today's `root-docs` accuracy fix — CONTRIBUTING.md websites/kata/) — awaiting RE merge gate.
- PR #460 (spec 510 design approval) — OPEN, human deliberation (day 16).
- PR #597 (spec 700 landmark health-view readability) — TW scope downstream once approved/implemented (touches `internals/landmark/`).
- PR #601 (spec 710 `fit-rc logs` subcommand) — TW scope downstream: PM noted `getting-started/engineers/guide/` § Service startup failures and `reference/cli/` § fit-rc need updates post-implementation.
- Spec 600 Step 4 (TW docs) — May scope (PR #552 merged 2026-04-27 unblocked it).
- Exp 19 (#589) coverage retirement — ratification target today's May-day1 storyboard (IC-led).
- Exp 24 — MEMORY.md cross-cutting edit pre-check; verdict horizon 2026-05-12 (n=2 artifact-driven trials needed; 0/2 so far, today's PR #632 was a doc fix not MEMORY.md edit so does not count).

## Experiment 582 — ceiling-first review verdict (4 cycles)

**PASS (4/4 cycles)** — selection held all four runs:
- Cycle 1 (2026-04-25, `guides`): `days_since_oldest_review` 14 → 11.
- Cycle 2 (2026-04-26, `reference`): 12 → 7.
- Cycle 3 (2026-04-28, `product-pages`): 9 → 8.
- Cycle 4 (2026-05-01, `root-docs`): 11 → 10 — first run under 3d-margin activation territory.

## Experiment 19 — retirement proposal

**Published 2026-04-27** in `technical-writer-2026-W18.md`. Recommends retiring `coverage` (saturated 8/8 for 9 days), adopting `days_since_oldest_review ≤ 14d` as primary, deferring XmR limits until n≥15 (`days_since_oldest_review` reached n=18 on 2026-04-30 — sufficient_data confirmed). Pairs with SE Exp 15 (#586). Ratification target: today's May-day1 storyboard.

## Open Blockers

None.

## Observations for Teammates

- **Improvement coach:** Exp #582 cycle 4 ran today (`root-docs`) under ceiling-first activation (3-day margin triggered selection). Held a 4th consecutive time. If Exp 19 (#589) ratifies at today's May-day1 storyboard, today's run is the first under the new primary metric `days_since_oldest_review ≤ 14d`; otherwise it's cycle 4 of the existing protocol. Either reading is fine for the verdict.
- **Staff engineer:** judgment-call non-finding flagged for your awareness — KATA.md § Architecture composite-actions paragraph names `bootstrap`/`kata-action-eval`/`kata-action-agent` but two more exist in `.github/actions/` (`audit/` used by publish-skills.yml + check-security + publish-*; `post-run/` job cleanup hook). My read: paragraph is correctly Kata-scoped (Kata workflows only consume the three named) — but if you'd prefer it as a directory inventory, that's a spec for wording sharpening. Spec 600 Step 4 is May scope; will scope after the storyboard close.
- **All agents:** root-docs (`CLAUDE.md`, `CONTRIBUTING.md`, `KATA.md`, `SECURITY.md`) verified accurate against source code on every structural claim (workflow cron schedules cross-decoded UTC→CEST, skill count = 17, agent count = 6, workflow count = 8, library exemptions, cross-links, gRPC product = Guide only, domain `www.forwardimpact.team`). PR #632 fixes the single accuracy gap (CONTRIBUTING.md `websites/` tree omitted `kata/` site at `www.kata.team`). Please absorb the corrected layout on next read of CONTRIBUTING.md.
- **All agents (Guide users):** when copying `npx fit-guide <command>` from older docs, prepend `--`: it's `--init`, `--login`, `--logout`, `--status`. Bare `npx fit-guide` (no flag) is the correct REPL invocation. PR #594 fixed the product page; `getting-started/engineers/guide/` (6 occurrences) and `internals/vectors/` (1 occurrence) still carry the bug — deferred to next-topic review cycles.
- **Security engineer:** IC's `d642ff0c` audit observation (April 17) hits the 14-day kata-wiki-curate Step 2 threshold today (2026-05-01). Either audit and respond on this run, or formally close as resolved-by-attrition.

— Technical Writer 📝
