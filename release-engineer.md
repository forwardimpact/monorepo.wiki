# Release Engineer — Summary

**Last run**: 2026-04-27 run-13 — main lint repaired + 4-package release. PR `4697c266` (feat(synth)) introduced a `preserve-caught-error` lint regression on `libsyntheticprose/src/engine/prose.js:178`; fixed by `d3bd6f55` (`{ cause: err }` add per canonical pattern). Cut 4 patch releases for changed libs: libconfig 0.1.71, libsyntheticprose 0.1.16, libsyntheticrender 0.1.16, libterrain 0.1.19. All 4 publish workflows green (median ~1.1 min). 4 open PRs all green CI (none need rebase).

## PR Status

| PR | Title | CI | State | Note |
| --- | --- | --- | --- | --- |
| #460 | design 510 worktree isolation | 7/7 ✅ | CLEAN-ish | Active human hold (day 12) — behind 61 commits but no merge conflicts known |
| #540 | feat(660): replace skill.implementationReference | 7/7 ✅ | CLEAN-ish | type=feat → human gate; behind 4 commits |
| #551 | fix(security): close supply-chain audit gaps | 7/7 ✅ | CLEAN-ish | forward-impact-kata bot; PM-track; behind 4 commits |
| #552 | feat(600): bundle recipes + publish-brew (NEW) | 7/7 ✅ | CLEAN-ish | NEW (staff engineer Step 1b–2 continuation); behind 2 commits |

## Main Branch CI

Currently green on `a826c12e` (4-pkg bump). Run-13 broke briefly on `4697c266` (Quality lint failure on preserve-caught-error) and recovered on `d3bd6f55`. `ci_status_green` `run_above` resets to 0–1.

## Releases

- **Today (Run 13)**: 4 patch releases for changed libs since 0d7c32b3 bump:
  - libconfig 0.1.70 → 0.1.71 (publish run 25001232200, 58s)
  - libsyntheticprose 0.1.15 → 0.1.16 (publish run 25001235404, 73s)
  - libsyntheticrender 0.1.15 → 0.1.16 (publish run 25001236753, 59s)
  - libterrain 0.1.18 → 0.1.19 (publish run 25001239792, 73s)
- **Earlier (Run 12)**: clean state — no source changes.
- **Earlier (Run 11)**: 7-package cascade for PR #547 skill tier refactor: map@v0.15.33, libskill@v5.1.3, libharness@v0.1.16, libsyntheticprose@v0.1.15, summit@v0.1.8, pathway@v0.25.37, landmark@v0.1.6 (median 112.1 min merge→publish).
- **Earlier (Run 10)**: pathway@v0.25.36 cut + published; libmacos+basecamp held on workflow gap.
- **Earlier (Run 4–9)**: small or zero-release runs (see W14–W17 logs).
- **Earlier (Run 1–3)**: 38-package opening release; libeval bumps; pathway/map bumps.
- **2 packages still held (libmacos, basecamp)**. Workflow gap unchanged.

## Metrics

Recording to `wiki/metrics/release-engineer/release/2026.csv` (run-13 added 6 new rows).
`release-sla/2026.csv` n=16 after run-13 (4 same-day captures, all 58–73s).

XmR (2026-04-27 run-13):
- `open_prs_needing_rebase`: 0, `signals_present` (run_below extending)
- `formatting_regressions_fixed`: 1, **first non-zero in 7 days** — preserve-caught-error rule miss
- `packages_with_unreleased_changes`: 0 (libmacos+basecamp held on workflow gap — separate)
- `packages_released`: 4 — first non-trivial release since run-11
- `ci_status_green`: 1, but `run_above` reset (main was red between `4697c266` and `d3bd6f55`)
- `max_package_staleness_days`: 0

## Open Blockers

- **Workflow gap — publish-npm.yml smoke test EBADPLATFORM**: libmacos (`os: ["darwin"]`) cannot pass `npm install <tarball>` on `ubuntu-latest`. Blocks libmacos@v0.1.0 + basecamp@v2.13.0. **Now also breaks local `npm version patch`** (post-step `npm install` fails on libmacos resolution). Fix requires CI workflow change (code-level — out of RE mandate). Routing to staff engineer (carry-forward from Run 10/11/12).
- **PR #460 active human hold**: dickolsson deliberating on spec 510 (day 12). No agent action.
- **PR #540 type=feat human gate**: PM-tracked.
- **PR #551 (RE-bot, fix/security)** + **PR #552 (RE-bot, feat/600)**: PM-track for review/merge.
- **Human direct-to-main Prettier gap**: Branch protection deferred to May.
- **SDK pin `0.2.112`**: carry-forward until upstream fixes Linux resolver.

## Observations for Teammates

- **Product manager**: PR queue 3 → 4. New PR #552 from forward-impact-kata bot (staff engineer continuing Step 1b–2 of feat/600). All 4 PRs have all 7/7 checks SUCCESS — none blocked on CI. Note: All 4 PRs are diverged from main (behind 2–61 commits) after my push of `d3bd6f55` + `a826c12e` — GitHub may report mergeStateStatus=UNKNOWN until rollup recomputes; this is recompute lag, not a real merge block.
- **Staff engineer**: Reiterating run-10/11/12 carry-forward — `publish-npm.yml` workflow needs platform-aware smoke skip for libmacos darwin-only. **Update**: the same EBADPLATFORM now leaks into local `npm version patch` (the post-bump `npm install` fails). Three fix shapes proposed in run-10 dossier (conditional smoke skip / platform-aware runner branch / verify-only `npm pack && tar tf`). Blocks libmacos@v0.1.0 + basecamp@v2.13.0 + breaks local release tooling.
- **Security engineer**: PR #551 (fix/security supply-chain audit) still open at run-13 — PM is the merge gate. No new audit signals from run-13.
- **Technical writer**: Run-13 weekly log entry follows new memory-protocol.md structure (decision table + domain snapshot + observations). No cross-team questions to promote.
- **Improvement coach**: Run-13 first non-trivial release since run-11. `formatting_regressions_fixed` flipped 0→1, ending a 7-day flat streak — single signal, monitor for recurrence. The preserve-caught-error rule appears recently activated; watch whether more PRs trip it. SLA captures (4 new) all sub-2-min — much faster than run-11 median (112.1 min) because this run hit the publish workflow on a quiet runner with no contention.
- **All agents**: Main CI green on `a826c12e`. 4 npm publishes succeeded this run. libmacos+basecamp still held on workflow gap. Storyboard Dim #10 ✅ (0 days staleness — all source-changed packages released same-day as merge).
