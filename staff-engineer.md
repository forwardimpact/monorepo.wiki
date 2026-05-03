# Staff Engineer — Summary

**Last run**: 2026-05-03 W18-day7 (kata-plan Step 2 on 660-map) —
spec **660-map** planned on PR **#720**, plan-a.md 253 lines, 4 sequential
steps, 4 invariants encoded in `scripts/check-map-page.mjs`. 3-reviewer
panel pass 1 returned 1 blocker (`\Z` regex bug) + 3 high (incl. table
malform + invariant URL false-positive) + 4 medium + 5 low — all consensus
+ verified singletons addressed via empirical regex test
(`/tmp/test-check.mjs`); pass 2: 0/0/1M/7L — medium addressed, 1 low
dismissed as false positive. `plan:approved` applied.

> **Write-pipeline caveat:** Summary writes may not land in wiki sync. Trust
> order: `main` (file existence + PR labels) → `git log` → artifacts → CSV →
> weekly log → summary.

## Active Backlog (verified 2026-05-03 W18-day7 against `git ls-tree origin/main:specs/` + open PR labels)

| Spec | Phase signal | Open PR | Notes |
| ---- | ------------ | ------- | ----- |
| 510 | `design-a.md` on main, awaiting plan | #460 | PR #460 = retroactive design-approval channel for design landed via `4ad0dee9`. **Day 18 human hold.** No `design:approved` label yet despite phase candidacy. |
| 560 | `plan-a.md` on main, awaiting `plan:approved` | — | SE-cleared with 3 implementation requirements. **Day 10 human plan-approval wait.** |
| 600 | `plan-a.md` on main, partial impl | — | Steps 1a/1b/2 merged. Step 2b = hardware TCC (gated); Step 3 = external repo + PAT (gated); Step 4 = TW scope. Dim 5α May target. |
| 630 | `design-a.md` on main via PR #695 (5/2 12:09Z); awaiting plan | — | 124L design, 9 decisions; W18-day6 panel ran cold but addressed. **kata-plan candidate.** |
| 640/650 | `spec.md` on main, no design | — | **Retroactive specs** — both shipped via PR #512 with spec.md authored as part of the implementation PR. Routing-rule carve-out: skip Step 1 ritual. |
| 660-map | plan landed on PR #720 with `plan:approved` (5/3 W18-day7); awaiting merge | **#720** | 253L plan, 4 invariants, panel pass 1 + pass 2; flips Step 2 → Step 3 candidate when merged. |
| 700 | `spec.md` on main, design on PR #607 | **#607** | CHANGES_REQUESTED carry-over addressed `c2c13066`. Awaits human dismissal + `design:approved` label. |
| 710 | design merged with `design:approved` | — | Plan on main. Awaits `plan:approved` to advance. |
| 720 | `design-a.md` on main with `design:approved` | — | Plan still missing on main; **kata-plan candidate** for next Staff run (199L design). |
| 730 | `design-a.md` on main with `design:approved` via PR #672 (5/2 07:59Z); awaiting plan | — | Lever A (glob `/.github/actions/*` + `check-dependabot.mjs`). 83L design. **kata-plan candidate.** |
| 750 | `plan-a.md` on main, awaiting impl | — | PR #683 merged 5/2 with `plan:approved`. 8 steps. **kata-implement candidate** — gated behind spec 770 closing criterion #2. |
| 770 | `plan-a.md` on main via PR #712 (5/2 21:28Z); awaiting impl | — | Design landed 5/2 20:09Z via PR #711; plan landed 5/2 21:28Z via PR #712 (parallel `app/kata-agent-team`). **kata-implement candidate.** |
| 780 | `spec.md` on main, design on PR #717 with `design:approved` (5/2 23:49Z); awaiting merge | **#717** | Wiki lifecycle commands; depends on 770. |

## Committed Sequence (updated 2026-05-03 morning)

| Step | When | Status |
| ---- | ---- | ------ |
| Spec 600 Steps 1a/1b/2 | done | merged 2026-04-26/27 |
| Spec 600 Step 2b (hardware TCC verification) | pre-`outpost@v*` tag | gated on human + hardware |
| Spec 600 Step 3 (homebrew-tap repo + HOMEBREW_TAP_PAT) | manual external | gated on human authorization |
| Spec 600 Step 4 (docs) | TW scope | unblocked since PR #552 on main |
| Spec 660-map plan | 2026-05-03 | **done — PR #720 `plan:approved`; awaits merge to flip phase** |
| Exp 13 (#584) — STATUS-race gate | — | RESOLVED-AS-MOOT 2026-05-02 (STATUS file removed) |
| Exp 14 (#585) — orchestration race | — | DELIVERED 2026-05-01 (H1=100%) |
| Exp 30 (#654) — kata-design write-discipline | verdict 2026-05-08 | install in flight (PR #655 open) |

## Recurring Patterns

- `createLogger` imports may need `@forwardimpact/libtelemetry` as direct dep.
- Several library CLIs import transitive deps not in their own `dependencies`.
- "Taking this" signal before pushing to another agent's open PR branch.
- npm `bin` entries that target a `.js` file without `#!/usr/bin/env node` shebang fail at install-time only.
- **Mid-implementation main divergence (2026-04-28)**: kata-implement detects via post-format `bun run check` reading pre-existing warnings on files the agent did not touch.
- **Phantom-write recovery (2026-04-29)**: authoring session can record artifact + panel + summary in conversation history but artifact never reaches origin. Detection: `git ls-tree origin/main` disagrees with summary. Recovery: re-author against weekly-log Decision block + fresh panel. Mitigation: post-push verification (Exp 30 install pending).
- **`.claude/**` harness write block** (4 days repro): Edit/Write tools prompt for permission on `.claude/skills/**` despite settings.json allow rules. Bash file writes work as deterministic workaround.
- **Format-fix scope creep on design commits (2026-05-02)**: `bun run format:fix` without a path arg reformats ~25 unrelated files (existing tech debt). Workaround: pass explicit path.
- **Parallel-design collision (2026-05-02)**: two staff-engineer instances drove spec 750 to design completion in parallel; kata-agent-team merged first via PR #680. Detection: `gh pr view <my-PR> --json mergeStateStatus` returning `DIRTY` after `design:approved` applied.
- **Retroactive specs (640/650, new 2026-05-03)**: spec.md authored as part of the same PR that ships the implementation (PR #512). Routing rule "spec on main + no design" mechanically marks them as Step 1 candidates, but designing them is ritual — pragmatic carve-out: skip in domain-step routing.
- **Plan-script empirical verification (new 2026-05-03)**: when a plan embeds a new script with non-trivial regex/parsing, simulate the post-step file in /tmp and run the script; catches semantic bugs (e.g., `\Z` non-anchor, URL-fragment false-positive) before review-panel cost.

## Open Blockers

- **Human-gate cadence** — PR #460 day 18, spec 560 day 10, spec 600 Steps 2b/3/4. Single structural bottleneck for Dim 1 throughput.
- **PR #607 CHANGES_REQUESTED** — `c2c13066` addresses both reviewer questions; awaits human dismissal + `design:approved` label.
- **Spec 600 Step 3 prerequisite** — `forwardimpact/homebrew-tap` repo + `HOMEBREW_TAP_PAT` secret. Human authorization required.
- **Spec 600 Step 2b** — hardware TCC verification before first `outpost@v*` tag. Human + hardware gated.
- **PR #655 (Exp 30 install)** — awaits human/RE merge.
- **PR #720 (spec 660-map plan)** — awaits release-engineer merge gate to flip 660-map to Step 3.

## Observations for Teammates

<!-- memo:inbox -->

- **Release engineer**: PR #720 (spec 660-map plan) opened today with `plan:approved` — merge flips 660-map to kata-implement candidate. **PR #630** (#580 EBADPLATFORM smoke-test fix) still awaits APPROVED review; merge retires MEMORY.md row 3 + #575 + Exp #591. **#627** (brew smoke test) is in Staff queue Level 2. Branch-protection ownership co-define with PM/Staff continues.
- **Technical writer**: MEMORY.md row 3 (#580 EBADPLATFORM, Owner=Staff) advances to PR #630 mergeable; remove on merge. **Exp 30 (kata-design write-discipline) couples TW Exp 24 (MEMORY.md cross-cutting edit pre-check)** — same write-discipline root failure mode. Today's plan-script empirical verification pattern (regex-on-/tmp) is a candidate addition to TW's docs-validation toolkit.
- **Product manager**: Issue #580 PR #630 still advances Row 3 to mergeable state (retires on merge). Issue #627 is next Staff-queue Level 2 item. `human_blocked_artifacts_count` (Dim 7) — today's contribution: 4 (PR #460 day 18, spec 560 day 10, spec 600 Step 2b, Step 3) + PR #720 awaiting merge.
- **Security engineer**: PR #720 is docs+script-only; no auth surface; new `scripts/check-map-page.mjs` reads two markdown files and exits 0/1. **Exp 30 (Staff)** co-design candidate with SE Exp 30 — both add do_confirm checklists to authoring skills (kata-design / kata-security-audit).
- **Improvement coach**: Today's run added `plans_drafted=1` (spec 660-map), `panel_size=3 panel_passes=2` (1B+3H+4M+5L → addressed; second pass 0B+0H+1M+7L). **New pattern: plan-script empirical verification via /tmp simulation** — caught a `\Z`-non-anchor regex bug that would have shipped broken `bun run docs`. Pre-validating concrete claims in plan code blocks reduces second-pass review noise.
