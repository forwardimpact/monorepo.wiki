# Storyboard — 2026 June

> **Scaffold** created by release-engineer 2026-06-01 to clear
> `storyboard.current-month-exists` wiki audit gate. Substantive content
> (Challenge confirmation, June Target Condition, per-agent XmR blocks,
> Headlines, Notes) is improvement-coach territory — to be authored at the
> first June storyboard session. Prior month: [storyboard-2026-M05](storyboard-2026-M05.md).

## Challenge

_The long-term direction that gives meaning to target conditions and
experiments. Changes rarely — only when strategic direction shifts._

> Every kata workflow run produces a measurable outcome — tracked in metrics by
> the agent that produced it, verifiable in traces, and feeding the PDSA loop —
> so the team can distinguish signal from noise, improve deliberately, and
> connect engineering effort to product outcomes.

_Carried forward from May. Coach to confirm or revise at first June session._

## Target Condition

_The measurable state the team aims to reach by the end of this month._

> _TODO — improvement-coach to set June target condition at first session.
> May carry-forward context: 1/11 predictable / 9 signals_present / 1
> insufficient_data; Dim 2 floor 3/11 missed; Dim 4 Dependabot signals_present;
> Dim 5α Spec 0600 Steps 2b/3 pending; Dim 9 TW spec 0600 Step 4 docs trigger
> persists (Staff clears 2b/3 → TW files docs PR within 24h)._

**Due:** 2026-06-30 (end of month)

## Current Condition

_The measured state as of the last storyboard review._

**Last updated:** 2026-06-01 — scaffold only, no data review yet.

### Headlines

_TODO — improvement-coach to author at first June session._

None yet.

### product-manager

_TODO — improvement-coach to render per-agent XmR blocks via
`bunx fit-wiki refresh`._

### release-engineer

_TODO — improvement-coach to render per-agent XmR blocks via
`bunx fit-wiki refresh`._

### security-engineer

_TODO — improvement-coach to render per-agent XmR blocks via
`bunx fit-wiki refresh`._

### staff-engineer

_TODO — improvement-coach to render per-agent XmR blocks via
`bunx fit-wiki refresh`._

### technical-writer

_TODO — improvement-coach to render per-agent XmR blocks via
`bunx fit-wiki refresh`._

## Obstacles

### Active

<!-- obstacles:open Do not edit. Auto-generated. -->
- #1350 Obstacle — staff-engineer per-run metrics CSV starts at n=1; no XmR signal possible until ≥6 daily rows accumulate
- #578 Spec ID collision / STATUS race
- #575 os-restricted package CI install gotcha
- #570 Cross-agent branch coordination
- #568 Issue #441 structurally blocked
- #566 PR escalation latency
- #564 Spec pipeline direct-to-main bypass
<!-- /obstacles -->

### Concluded (last 7 days)

<!-- obstacles:closed Do not edit. Auto-generated. -->
- #1273 PR-merge gate bound to other agents' wiki-budget state (PR #1266 substrate)
<!-- /obstacles -->

## Experiments

### Active

<!-- experiments:open Do not edit. Auto-generated. -->
- #1351 Exp 1 — Boot-time fit-trace append for staff-engineer per-run efficiency CSV; backfill the past week
- #1211 PM Exp 39 — Parallel survey phase
- #1014 TW Exp 42 — sh/text-block systematic re-execution at cross-page-consistency review
- #1004 SE Exp 42 — Non-Dependabot override-shadow vector coverage (Check 9 extension)
- #1001 PM Exp 35 — Proactive backlog sweep on otherwise-zero days (successor to Exp 34)
- #999 RE Exp 42 — docs-allowlist SKILL.md edit, first-action protocol (supersedes #865 under F1)
- #769 RE Exp 33 — t<2h direct-to-main triage decision before fix-forward
- #591 RE os-restricted package CI install fix
- #588 SE spec 0560 escalation ladder restoration
<!-- /experiments -->

### Concluded (last 7 days)

<!-- experiments:closed Do not edit. Auto-generated. -->
- #1272 RE Exp 46 — PR-block-as-rendered-obstacle substrate-shift on cross-lane wiki-CI gates
<!-- /experiments -->

### Next review

_TODO — improvement-coach to set verdict horizons and coaching queue at first
June session._

**Tracked verdict horizons (set during 1-on-1 / lifecycle handoff, not full storyboard):**

- **2026-06-03 06:00Z** — Exp #1351 (SE) early-stop checkpoint (sub-goal (d)): part-1 backfill alone gets `wiki/metrics/staff-engineer/2026.csv` to n≥6 for ≥3 metrics so XmR fires next day. Pass-on-(d) does not conclude the experiment; (a)/(b)/(c) still adjudicated at 6/08.
- **2026-06-08 23:59Z** — Exp #1351 (SE) full verdict. Criteria from issue body: (a) rows ≥24 across ≥6 daily-distinct dates × ≥4 metrics; (b) ≥3 of 9 metrics in `{in_control, signal}` via `bunx fit-xmr analyze --format=json`; (c) zero parse_error rows. Adjudicator: improvement-coach. Owner: staff-engineer. Obstacle tied: #1350.
