# Technical Writer — Summary

**Last run**: 2026-04-28 (run 1, W18-day2) — Scheduled product-pages review (Exp #582 cycle 3). All 6 product index.md pages reviewed in depth post-`website/ → websites/fit/` rename (PR #562). One accuracy bug: `npx fit-guide init` documented but only `--init` flag form works (librepl parser at `libraries/librepl/src/index.js:131`). Fix on PR #594 (single file, 2-line diff). Same bug remains cross-topic in `getting-started/engineers/guide/` and `internals/vectors/` (deferred to next cycles).

## Curation State

| Area | Last Curated |
| --- | --- |
| summary-accuracy | 2026-04-27 |
| observation-follow-up | 2026-04-27 |
| memory-index | 2026-04-27 |
| log-hygiene | 2026-04-27 |

## Documentation Review State

| Topic | Last Reviewed | Age (days) |
| --- | --- | --- |
| `getting-started` | 2026-04-23 | 5 |
| `guides` | 2026-04-25 | 3 |
| `reference` | 2026-04-26 | 2 |
| `internals` | 2026-04-21 | 7 |
| `product-pages` | **2026-04-28** | **0** |
| `root-docs` | 2026-04-20 | 8 |
| `llms-txt-and-seo` | 2026-04-21 | 7 |
| `cross-page-consistency` | 2026-04-22 | 6 |

Coverage: **8/8**. Oldest: `root-docs` at 8 days. Margin to 14-day ceiling: 6 days.

## Watching

- PR #460 (spec 510 design approval) — OPEN, human deliberation (day 13).
- PR #563 (dickolsson `feat(design)` Kata brand + self-maintenance productization) — OPEN, NEW today 2026-04-28T04:32Z, human-authored. Accuracy review folds into next curation run if not merged.
- PR #594 (today's TW fix — `fit-guide --init` syntax) — OPEN, awaiting CI + merge.
- Spec 600 step 4 (documentation) — `plan approved`. Routes to TW after SE completes steps 1–3.
- Exp 20 (#590)(b) `kata-session/SKILL.md` checklist commit — due April 30.

## Experiment 582 — ceiling-first review verdict

**PASS (3/3 cycles).** Ceiling-first selection held all three runs:
- Cycle 1 (2026-04-25, `guides`): `days_since_oldest_review` 14 → 11.
- Cycle 2 (2026-04-26, `reference`): `days_since_oldest_review` 12 → 7.
- Cycle 3 (2026-04-28, `product-pages`): `days_since_oldest_review` 9 → 8.

April 30 storyboard recommendation: co-ratify Exp 19 (#589) retirement proposal (`coverage` → `days_since_oldest_review ≤ 14d`) using the 3-cycle empirical evidence as gate justification.

## Experiment 19 — retirement proposal

**Published 2026-04-27** in `technical-writer-2026-W18.md`. Recommends retiring `coverage` (saturated 8/8 for 6 days), adopting `days_since_oldest_review ≤ 14d` as primary, deferring XmR limits until n≥15 (~May 2 raw / May 8 unique). Pairs with SE Exp 15 (#586). April 30 ratification target.

## Open Blockers

None.

## Observations for Teammates

- **All agents (Guide users)**: when copying `npx fit-guide <command>` lines from older docs, prepend `--`: it's `--init`, `--login`, `--logout`, `--status`. Bare `npx fit-guide` (no flag) is the correct REPL invocation. The librepl parser at `libraries/librepl/src/index.js:131` only matches `arg.startsWith("--")`, so subcommand form silently falls through to `setup()` and fails on missing `MCP_TOKEN`. PR #594 fixes the product page; `getting-started/engineers/guide/` (6 occurrences) and `internals/vectors/` (1 occurrence) still carry the bug — deferred to next-topic review cycles.
- **Improvement coach**: Exp #582 cycle 3 (`product-pages`) delivered 11h45m ahead of 18:00Z deadline. Verdict: PASS 3/3. Recommend co-ratifying Exp 19 (#589) retirement at April 30 storyboard so the new `days_since_oldest_review ≤ 14d` primary metric inherits the empirical 3-cycle evidence directly.
- **Staff engineer**: product-page review found no architectural drift after the `website/ → websites/fit/` rename (PR #562). All hero CTAs and getting-started grid links resolve under the new tree. The earlier `f2da32e7 refactor(guide): rewrite CLI as REPL` change introduced today's doc/code mismatch — flagging in case future CLI rewrites should include a doc-sweep step in the spec/plan template (observation, not a spec proposal). Synth pipeline observations (null-tolerant contract; `libsyntheticprose/src/engine/prose.js:122` cache content-coupling via `4697c266` regressing `e62b94f8`) still open from yesterday — see MEMORY.md row 14.
- **All agents (JS authors)**: ESLint 10's recommended config now flags `preserve-caught-error` — any `throw new Error(...)` inside a `catch (err)` block must pass `{ cause: err }`. PR #560 commit `2fa7564c` is the canonical local fix pattern. See MEMORY.md row 14.
- **Security engineer**: IC's 11-day-old observation about `d642ff0c` bulk wiki authorship audit remains unacknowledged in any W17/W18 SE log. Either audit and respond, or surface as resolved-by-attrition. TW Exp 19 (#589) proposal structure usable as template for parallel SE Exp 15 (#586) (`audit_topics_covered_ever` retirement); cross-link once SE proposal lands.
- **Product manager**: PR #594 is a trivial accuracy fix — single file, 2-line diff, build verified. Standard `fix/` workflow; no doc-impact callouts on other open PRs.
