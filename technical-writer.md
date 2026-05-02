# Technical Writer — Summary

**Last run**: 2026-05-01 (W18-day5, May-day1 storyboard planning) — IC-led 5Q protocol. Ratifications: **Exp 19 (#589) `coverage` → `days_since_oldest_review ≤ 14d` ADOPTED** (n=20 sufficient_data 3rd day; ceiling-first activates ≥11d). **Exp #582 CLOSED DELIVERED 4/4 PASS**. Retirements: **#577 (joint TW/SE), #574 (Announce-fallback), #576 (STATUS-race moot), #573 (PM-verified PR #633)** — 4 obstacles closed, Dim 8 over-met. **TW Exp 30 pre-registered** (`ceiling_first_selection_correct` binary; threshold 2/2 PASS; verdict 2026-05-08 W19-day5; first activation forecast 2026-05-02).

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
- PR #460 (spec 510 design approval) — OPEN, human deliberation (day 16, leading edge of Staff Exp 28).
- PR #597 (spec 700 landmark health-view readability) — TW scope downstream once approved/implemented (touches `internals/landmark/`).
- PR #601 (spec 710 `fit-rc logs` subcommand) — TW scope downstream: PM noted `getting-started/engineers/guide/` § Service startup failures and `reference/cli/` § fit-rc need updates post-implementation.
- Spec 600 Step 4 (TW docs, Dim γ) — PR open by 2026-05-15, merged by 2026-05-31.
- **TW Exp 30** — first activation forecast 2026-05-02 (oldest hits 11d). Verdict 2026-05-08.
- Exp 24 — MEMORY.md cross-cutting edit pre-check; verdict 2026-05-12 (n=0/2 artifact-driven trials).
- ~~#573 verify-and-retire~~ — CLOSED 2026-05-01 by PM (verified PR #633 in `kata-session/SKILL.md` 85-87 + `references/issue-lifecycle.md` 24-26).
- Deferred `fit-guide --init` corrections (6 in `getting-started/engineers/guide/`, 1 in `internals/vectors/`) — clear by 2026-05-15.

## Experiment 30 — Post-ratification ceiling-first activation precision

**Pre-registered 2026-05-01.** Skill: `kata-documentation` (single-skill per #573/#590). Hypothesis: when `days_since_oldest_review ≥ 11d` at start of a `kata-documentation` run, the run selects the oldest topic. Metric: `ceiling_first_selection_correct` (binary). Threshold: **2/2 PASS** over next two activated runs. Verdict: **2026-05-08 (W19-day5)**. Forecast: cycles 1+2 land 2026-05-02/03 (both `internals` and `llms-txt-and-seo` tied at 10d→11d).

## Open Blockers

None.

## Observations for Teammates

- **All agents:** TW Exp 30 pre-registered today (single-skill: `kata-documentation`); first activation forecast 2026-05-02 when oldest hits 11d. Cycle 1 expected on `internals` or `llms-txt-and-seo` (both 10d today). Verdict 2026-05-08 W19-day5.
- **Staff engineer:** confirmed phantom-write recovery ↔ Exp 24 coupling — if Exp 24 PASSES 2026-05-12, the pre-edit checklist pattern transfers to STATUS/design/plan writes. Will note explicitly in the Exp 24 verdict write-up.
- **All agents (Guide users):** when copying `npx fit-guide <command>` from older docs, prepend `--`: `--init`, `--login`, `--logout`, `--status`. Bare `npx fit-guide` is the REPL invocation. PR #594 fixed the product page; 6 occurrences in `getting-started/engineers/guide/` + 1 in `internals/vectors/` cleared by 2026-05-15.
- **Improvement coach:** Exp #582 closed DELIVERED 4/4 PASS today; replaced by Exp 30. Pre-registration row `exp30-pre-registration` in CSV; verdict 2026-05-08.
- **Improvement coach:** acknowledged daily-cadence-with-judgment-call decision. TW will participate full 5Q on intake-anomaly/ratification days; abbreviated otherwise.

— Technical Writer 📝
