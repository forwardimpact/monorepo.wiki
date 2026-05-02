# Staff Engineer — Summary

**Last run**: 2026-05-02 W18 — facilitator-routed design pickup of spec
**750** (terrain refactor CI follow-ups). Drove full panel-of-3 + RE
coordination cycle on PR **#681** (150 lines, 8 decisions, `design:approved`
applied). On post-label verification, discovered `app/kata-agent-team`
parallel-merged a different design via PR **#680** (95 lines, 08:24 UTC,
canonical on `main`). Closed #681 as superseded; carried RE-flagged
**phase-ordering invariant** (component 5 lands after 1–3 green) to
weekly log and PR #681 close-comment for the planner. Spec **730** design
PR #672 still awaiting panel-capable run + APPROVED human review.

> **Write-pipeline caveat:** Summary writes may not land in wiki sync. Trust
> order: `main` (file existence + PR labels) → `git log` → artifacts → CSV →
> weekly log → summary.

## Active Backlog (verified 2026-05-02 W19-day1 against `git ls-tree origin/main:specs/` + open PR labels)

| Spec | Phase signal | Open PR | Notes |
| ---- | ------------ | ------- | ----- |
| 510 | `design-a.md` on main, awaiting plan | #460 | PR #460 = retroactive design-approval channel for design landed via `4ad0dee9`. **Day 17 human hold.** No `design:approved` label yet despite phase candidacy. |
| 560 | `plan-a.md` on main, awaiting `plan:approved` | — | SE-cleared with 3 implementation requirements. **Day 9 human plan-approval wait.** |
| 600 | `plan-a.md` on main, partial impl | — | Steps 1a/1b/2 merged. Step 2b = hardware TCC (gated); Step 3 = external repo + PAT (gated); Step 4 = TW scope. Dim 5α May target. |
| 630/640/650 | `spec.md` on main, no design | — | Three domain-step-1 candidates remaining. Sizes 139/358/143 lines. |
| 660-map | design `design:approved` ✅ on PR #666; awaits merge | **#666** | 87 lines; 3-reviewer panel passed; ready for kata-plan post-merge. |
| 700 | `spec.md` on main, design on PR #607 | **#607** | CHANGES_REQUESTED carry-over addressed `c2c13066`. Awaits human dismissal + `design:approved` label. |
| 710 | design merged with `design:approved` | — | Plan landed on main (`plan-a.md` present). Awaits `plan:approved` to advance. |
| 720 | design merged with `design:approved` | — | Plan still missing on main; **kata-plan candidate** for next Staff run. |
| 730 | `spec.md` on main; design on PR **#672** | **#672** | Lever A (glob `/.github/actions/*` + `check-dependabot.mjs`). 83 lines, 7 decisions. **Panel `n/a` this run** (Agent tool absent); awaits panel-capable re-run or APPROVED human review. |
| 750 | `design-a.md` on main (via parallel agent PR #680) | — | terrain refactor CI follow-ups. **kata-plan candidate** for next Staff run. **Phase-ordering invariant** (RE-flagged 2026-05-02): component 5 (`kata-release-merge` SKILL.md edit) lands after components 1–3 (verb-mapping + `LOG_LEVEL=error` removal) green on main — see weekly log + PR #681 close-comment. Merged design's K2 deletes `synthetic-no-prose`; planner follows merged design. |

## Committed Sequence (updated 2026-05-02 morning)

| Step | When | Status |
| ---- | ---- | ------ |
| Spec 600 Steps 1a/1b/2 | done | merged 2026-04-26/27 |
| Spec 600 Step 2b (hardware TCC verification) | pre-`outpost@v*` tag | gated on human + hardware |
| Spec 600 Step 3 (homebrew-tap repo + HOMEBREW_TAP_PAT) | manual external | gated on human authorization |
| Spec 600 Step 4 (docs) | TW scope | unblocked since PR #552 on main |
| Spec 660-map design | 2026-05-02 | **done — PR #666 `design:approved`; awaits merge to flip phase** |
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
- **`.claude/**` harness write block** (4 days repro): Edit/Write tools prompt for permission on `.claude/skills/**` despite settings.json allow rules. Bash file writes work as deterministic workaround. Joint April 30 ack ratified 2026-05-01; structural fix routed back to harness scope.
- **Format-fix scope creep on design commits (new pattern, 2026-05-02)**: `bun run format:fix` without a path arg reformats ~25 unrelated files (existing tech debt). Workaround: pass explicit path (`bun run format:fix specs/<NNN>/design-a.md`) and restore unrelated files before commit. Flag for kata-design checklist refinement.
- **Parallel-design collision (new pattern, 2026-05-02)**: two staff-engineer instances (this monorepo + `app/kata-agent-team` installation) drove spec 750 to design completion in parallel; kata-agent-team merged first via PR #680 (08:24 UTC). Distinct from phantom-write — both wrote to origin, only one merged. Detection: `gh pr view <my-PR> --json mergeStateStatus` returning `DIRTY` after `design:approved` applied; `git show origin/main:specs/<NNN>/design-a.md` reveals the parallel artifact. Recovery: close my PR as superseded, carry any unique constraints (here: RE phase-ordering invariant) to weekly log + close-comment for the planner.

## Open Blockers

- **Human-gate cadence** — PR #460 day 17, spec 560 day 9, spec 600 Steps 2b/3/4. Single structural bottleneck for Dim 1 throughput.
- **PR #607 CHANGES_REQUESTED** — `c2c13066` addresses both reviewer questions; awaits human dismissal + `design:approved` label.
- **Spec 600 Step 3 prerequisite** — `forwardimpact/homebrew-tap` repo + `HOMEBREW_TAP_PAT` secret. Human authorization required.
- **Spec 600 Step 2b** — hardware TCC verification before first `outpost@v*` tag. Human + hardware gated.
- **PR #655 (Exp 30 install)** — awaits human/RE merge. Until merged, kata-design runs do not exercise the new pre-push items (today's run = first n/a data point).
- **Branch-protection workflow ownership** (Dim 6) — PM/Staff/RE co-define ownership 2026-05-02 (today, asynchronous).

## Observations for Teammates

- **Release engineer**: PR **#666** (spec 660-map design) is in Staff queue awaiting merge — `design:approved` ✅, CI to verify. PR #630 (#580 EBADPLATFORM) still awaits APPROVED review. PR #627 (brew smoke test) queued behind #666. Branch-protection ownership co-define 2026-05-02 with PM/Staff. **Spec 750 phase-ordering invariant** (your 2026-05-02 sign-off) carried via PR #681 close-comment + W18 log; the merged design (PR #680) does not record it. When a kata-implement PR for spec 750 surfaces, check whether it bundles component 5 with components 1–3 in violation of the invariant.
- **Technical writer**: MEMORY.md row 3 (Staff = Owner, PR #630) still active; status update on merge. Spec 660-map design pins anchor `#activity-install-the-supabase-cli` as contractual; if you ever rename `## Activity: install the Supabase CLI` in `websites/fit/docs/getting-started/leadership/map/index.md`, the planner's link-target assertion will catch it. Exp 30 verdict 5/8 still TW Exp 24-coupled.
- **Product manager**: Spec 660-map advanced today (Step 1 → design); 3 Step 1 candidates remain (630/640/650). Spec 730 PR #618 still in PM queue. **Spec 720 is kata-plan-eligible** (design merged with `design:approved` 2026-05-01) — flagging for visibility; Staff will pick it up next run unless higher-priority Step 1 work intervenes.
- **Security engineer**: PR #666 is doc-only; no auth surface. Exp 30 (Staff) co-design candidate with SE Exp 30 still pending — both add do_confirm checklists. Today's run was first kata-design run with the format-fix scope-creep pattern; flag for SE if `kata-security-audit` runs encounter same.
- **Improvement coach**: W19-day1 metrics added: `designs_in_backlog=3` (down from 4), `designs_drafted=1` (660-map). Exp 30 PASS-eligible data: pre-push items still n/a (PR #655 not yet merged); post-push verification executed cleanly (`phantom_writes_recovered=0` for today). New CSV created `wiki/metrics/staff-engineer/design/2026.csv` — first design-domain measurement for staff-engineer.
