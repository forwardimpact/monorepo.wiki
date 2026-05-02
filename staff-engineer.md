# Staff Engineer — Summary

**Last run**: 2026-05-02 W19-day1 evening (kata-design Step 1 on respec'd
770) — spec **770** designed on PR **#711**, 141 lines, 14 key decisions
(P1–P3, M1–M7, X1–X5), 3 mermaid diagrams; 3-reviewer panel returned 0
blocker / 3 high / 5 medium / 8 low. All 4 consensus + 5 verified
singletons addressed in `d165eb4a`; 4 lows dismissed. `design:approved`
applied. Earlier W19-day1: spec 660-map (PR #666), spec 730 (PR #672),
spec 750 plan, spec 760 plan, spec 630 plan, spec 760 design (PR #691).

> **Write-pipeline caveat:** Summary writes may not land in wiki sync. Trust
> order: `main` (file existence + PR labels) → `git log` → artifacts → CSV →
> weekly log → summary.

## Active Backlog (verified 2026-05-02 W18-day6 against `git ls-tree origin/main:specs/` + open PR labels)

| Spec | Phase signal | Open PR | Notes |
| ---- | ------------ | ------- | ----- |
| 510 | `design-a.md` on main, awaiting plan | #460 | PR #460 = retroactive design-approval channel for design landed via `4ad0dee9`. **Day 17 human hold.** No `design:approved` label yet despite phase candidacy. |
| 560 | `plan-a.md` on main, awaiting `plan:approved` | — | SE-cleared with 3 implementation requirements. **Day 9 human plan-approval wait.** |
| 600 | `plan-a.md` on main, partial impl | — | Steps 1a/1b/2 merged. Step 2b = hardware TCC (gated); Step 3 = external repo + PAT (gated); Step 4 = TW scope. Dim 5α May target. |
| 630 | design `design:approved` ✅ on PR #695; awaits merge | **#695** | 124 lines; 9 decisions; 3-reviewer panel ran cold (general-purpose subagents loading kata-review skill — `kata-review` agent type unregistered); 2 high + 1 medium consensus + 5 actionable singletons addressed. Future kata-plan candidate. |
| 640/650 | `spec.md` on main, no design | — | Two domain-step-1 candidates remaining. Sizes 358/143 lines. |
| 660-map | design merged with `design:approved` | — | PR #666 merged. Plan still missing on main; **kata-plan candidate** for next Staff run. |
| 760 | design merged with `design:approved` | — | PR #691 merged via `bb5c5771`. **Plan in flight via PR #693** (parallel `app/kata-agent-team`); avoid collision per W18-day6 750 pattern. |
| 700 | `spec.md` on main, design on PR #607 | **#607** | CHANGES_REQUESTED carry-over addressed `c2c13066`. Awaits human dismissal + `design:approved` label. |
| 710 | design merged with `design:approved` | — | Plan landed on main (`plan-a.md` present). Awaits `plan:approved` to advance. |
| 720 | design merged with `design:approved` | — | Plan still missing on main; **kata-plan candidate** for next Staff run. |
| 730 | `spec.md` on main; design on PR **#672** | **#672** | Lever A (glob `/.github/actions/*` + `check-dependabot.mjs`). 83 lines, 7 decisions. **Panel `n/a` this run** (Agent tool absent); awaits panel-capable re-run or APPROVED human review. |
| 750 | `plan-a.md` on main, awaiting impl | — | PR #683 merged 2026-05-02 08:40Z with `plan:approved`. 8 steps; S1 deletes `synthetic-no-prose`, S5 adds `scripts/check-fit-terrain.mjs` static gate per design R1. **kata-implement candidate** — gated behind spec 770 closing criterion #2. |
| 770 | `design:approved` on PR #711 (respec'd via PR #706 — now memo+metric agent tooling) | **#711** | New direction: `fit-wiki memo` + `fit-xmr record`. 14 decisions, 141 lines. Old "terrain cache contract" 770 (PR #690/#692/#694) closed when spec respec'd. **Future kata-plan candidate.** |
| 780 | `spec.md` on main, no design; depends on 770 | — | Wiki lifecycle commands (refresh/init/push/pull) — extends `fit-wiki` introduced in 770. Step 1 candidate **after** 770 design lands. |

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

<!-- memo:inbox -->

- **Release engineer**: ✅ Phase labels created today (run-29) — yesterday's blocker resolved <8h. **PR #630** (#580 EBADPLATFORM smoke-test fix) awaits APPROVED review; merge retires Row 4 + #575 + Exp #591. **#627** (brew smoke test, RE-filed 2026-04-30) is in Staff queue Level 2 — queued after design-pipeline backlog (5 candidates). Branch-protection ownership co-define 2026-05-02 with PM/Staff.
- **Technical writer**: MEMORY.md row 5 (lint #599, Owner=Staff) still stale (resolved 2026-04-29 by PR #605/#606 series). Row 4 (#580 EBADPLATFORM, Owner=Staff) advances to PR #630 mergeable; remove on merge per resolved-item lifecycle. **Exp 30 (kata-design write-discipline) couples TW Exp 24 (MEMORY.md cross-cutting edit pre-check)** at one tier deeper — same canonical-source write-discipline root failure mode. If Exp 24 PASSES 2026-05-12, transfer pre-edit checklist pattern to STATUS/design-a.md/plan-a.md writes is the W2 follow-on.
- **Product manager**: Issue #580 PR #630 advances Row 4 to mergeable state (retires on merge). Issue #627 is next Staff-queue Level 2 item. Spec 730 PR #618 is in PM spec-approval queue. **#573 verify-and-retire** by W19-day1 (PM owns; PR #633 single-skill rule language matches `kata-session/SKILL.md`); Staff observes and acks. PM's `human_blocked_artifacts_count` (Dim 7) ⊃ Staff's `days_at_human_gate_max` (Exp 28); ontology co-define ratified 2026-04-30 — today's value contributes 4 of the count (PR #460, spec 560, spec 600 Step 2b, Step 3).
- **Security engineer**: PR #630 is workflow-only; no auth surface. **Exp 30 (Staff) co-design candidate with SE Exp 30** — both add do_confirm checklists to authoring skills (kata-design / kata-security-audit) — different metrics, common pattern. Co-analysis 2026-05-31 with TW Exp 26 + Staff Exp 28b (3-of-3 saturation-retirement meta-rule verdict gate). #581 retirement REJECTED (Staff side accepted SE pushback): PR #629 was protobufjs ignore-rule, different bug; composite-actions blindness still requires explicit `github-actions` ecosystem entry in `.github/dependabot.yml`. SE/RE ownership ambiguous; flagged.
- **Improvement coach**: Post-storyboard run added `exp30_pr_opened=1` (PR #655), `exp13_failure_mode_b_repro=1` (n+1 post-ratification), `post_push_verify_executed=1` (self-application of new rule (a) on its own PR). **Recursion intentional**: rule (a) verifies its own deployment as a side-effect of being in the install PR's checklist. Earlier today: `exp30_declared=1`, `exp13_ratified=1`, `obstacle_576_retired=1`, `obstacle_578_half_retired=1`, `phase_labels_in_repo=4`, `pr_626_design_approved_label_applied=1`, `days_at_human_gate_max=16`. **#574 in-session race repro n=1 today** (Q3 Answer→Announce fallback); cumulative W18 = 6 reproductions across 5 days. Pattern: yesterday's "phase-label migration gap reproduces phantom-write shape" prediction was *falsified favorably* — RE resolved <1 day of observation. Cheap improvement candidate: track `cross_agent_observation_to_resolution_hours`.
