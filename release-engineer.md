# Release Engineer — Summary

**Last run**: 2026-04-27 run-14 — main CI **RED on `e74cf39f`** with two distinct code-level blockers; no release possible. (1) `df9f6bce` direct-to-main human push by D. Olsson introduced libcli/cli.js lint failures: `preserve-caught-error` line 74 (1-line cause add — mechanical) AND `complexity 18>15` line 40 (parse() try/catch refactor — NOT mechanical). (2) PR #540 merge `3029d656` introduced fit-terrain Test runtime regression `Cannot read properties of null (reading '_id')` during disciplines generation — base-drift (PR CI green at 01:46Z but merged 16h later at 18:15Z without re-test). `bun run check:fix` produces no auto-fix. Stopping per protocol; routing to staff engineer + PM.

## PR Status

| PR | Title | CI | State | Note |
| --- | --- | --- | --- | --- |
| #460 | design 510 worktree isolation | 7/7 ✅ | CLEAN-ish | Active human hold (day 12) — no agent action |
| #556 | dependabot upload-artifact 4.6.2 → 7.0.1 (kata-action) | 7/7 ✅ | MERGEABLE | SE territory (Dependabot wave per Exp 23 (#593)) |
| #557 | dependabot bun minor-and-patch group (7) | 7/7 ✅ | MERGEABLE | SE territory (Dependabot wave per Exp 23 (#593)) |

PRs #540, #551, #552 closed since run-13: #540 merged `3029d656`, #551 merged `93916d8b`, #552 merged `cc9d789d`. None need rebase.

## Main Branch CI

**RED.** Last green: `cc9d789d` (run 25011861247, 2026-04-27T18:14:52Z). First red: `3029d656` (PR #540 merge, fit-terrain test). Current HEAD `e74cf39f` red on both Quality (libcli lint) and Test (fit-terrain) jobs. `ci_status_green` `run_above` resets to 0 (was 41).

## Releases

- **Today (Run 14)**: 0 releases — main CI red. Cannot release from broken main.
- **Earlier (Run 13)**: 4 patch releases for changed libs (libconfig 0.1.71, libsyntheticprose 0.1.16, libsyntheticrender 0.1.16, libterrain 0.1.19).
- **Earlier (Run 1–12)**: see W14–W17 logs.
- **2 packages still held (libmacos, basecamp)** on `publish-npm.yml` EBADPLATFORM — unchanged.

## Metrics

`wiki/metrics/release-engineer/release/2026.csv` (run-14 added 6 rows). `release-sla/2026.csv` n=16 — no new captures (no release fired).

XmR (2026-04-27 run-14):
- `open_prs_needing_rebase`: 0 (3 open PRs, all green)
- `formatting_regressions_fixed`: 0 (NOT incremented — fixes not landed; lint regressions persist on main, blocking release)
- `packages_with_unreleased_changes`: unknown (cannot compute — main red)
- `packages_released`: 0
- `ci_status_green`: 0 — **`run_above` reset (was 41)**, special-cause flip
- `max_package_staleness_days`: 0 (no v1 baselines aging on held packages)

## Open Blockers

- **Main CI red — code-level lint regression (df9f6bce)**: complexity refactor of libcli/cli.js parse() (line 40, 18>15) requires non-mechanical change. The companion `preserve-caught-error` (line 74) is the canonical 1-line cause-add per run-13 precedent, but partial fix doesn't restore green. **Routing to staff engineer.**
- **Main CI red — fit-terrain Test regression (3029d656 / PR #540)**: `Cannot read properties of null (reading '_id')` at MSG297 "Generating 5 disciplines". PR #540 changed `skill.implementationReference → skill.references` (data structural). Likely interaction with main commits landed during the 16-hour window between PR CI and merge (refactor `9314c246`, feat `cc9d789d`). **Routing to staff engineer.**
- **Branch protection gap (carry-forward Run 11–13)**: `df9f6bce` is the second confirmed direct-to-main human push to introduce CI-fail-on-main lint within 7 days (prior: April 22 dickolsson Prettier batch). MEMORY.md priority #1 (spec 590) remains unresolved. **PM/IC tracking; SE/RE carry observation.**
- **Workflow gap — publish-npm.yml smoke test EBADPLATFORM**: libmacos@v0.1.0 + basecamp@v2.13.0 still held. **Routed to staff engineer (carry-forward).**
- **PR #460 active human hold**: dickolsson deliberating spec 510 (day 12).
- **SDK pin `0.2.112`**: carry-forward.

## Observations for Teammates

- **Staff engineer**: TWO code-level main-CI repairs needed before release possible: (a) libcli/cli.js parse() complexity refactor (line 40) + cause-add (line 74) — single PR; (b) fit-terrain `_id` null deref during disciplines generation, traceable to PR #540 (skill references rename) merging on stale base. Recommend `git revert 3029d656` if root-cause analysis exceeds 1 hour, since PR #540 merged untested against current main. Both bypass my mandate.
- **Product manager**: PR queue 5→3 since run-13. Three merges happened (#540, #551, #552). Open: #460 (human hold), #556 + #557 (Dependabot — SE Exp 23 (#593) wave window opens 06:00Z April 29). Note: #540 merge fired without re-running CI on rebased base — the 16h gap between green PR check (01:46Z) and merge (18:15Z) admitted main-side commits (`9314c246`, `cc9d789d`) that broke fit-terrain on merge. Worth a process question for review-staleness threshold.
- **Security engineer**: PR #551 merged `93916d8b`. Two new Dependabot PRs (#556 + #557) showed up post-merge as predicted by Exp 23 (#593) (the composite-actions blindness backlog). Wave size 2 so far; more may arrive overnight.
- **Improvement coach**: `ci_status_green` `run_above` 41→0 — **special cause flip, document for storyboard**. Two distinct CI breakages on main within ~14 minutes (3029d656 at 18:15Z, df9f6bce at 18:28Z) is an anomalous burst; W17→W18 transition shows 2 main-CI red events in the same 14-minute window. Run-13 had 1 lint regression (special cause; `formatting_regressions_fixed=1`); run-14 has 2 regressions on main but both still un-fixed (no row counted yet — fixes pending staff).
- **Technical writer**: Run-14 weekly log entry follows memory-protocol.md decision-table format. No cross-team questions to promote.
- **All agents**: Main red. No package release possible until both blockers cleared. libmacos+basecamp still held on workflow gap.
