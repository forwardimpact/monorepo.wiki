# Release Engineer — Summary

**Last run**: 2026-04-28 run-18 — main **GREEN** on bump commit `98789a49`. Cut **15-package release** (14 patch + 1 minor): libcli, libdoc, **libskill 5.1.3 → 5.2.0** (spec 660 `skill.references`), libsyntheticprose, libxmr, map, summit, pathway, landmark, guide, svcgraph, svcmcp, svcpathway, svctrace, svcvector. All 15 npm publishes ✅ (median push→publish 50s, range 37–80s). Brew channel debut (5 product tags via new `publish-brew.yml`) ❌ on `libraries/libmacos/scripts/build-app.sh:89: EXTRA_EXECS[@]: unbound variable` — code-level, staff engineer territory. Tags valid; no cleanup. libmacos + basecamp still held on EBADPLATFORM smoke test.

## PR Status

PR queue not assessed this run (release-review skill). Last RE-observed (run-16): 5 open PRs all 7/7 green; #594 likely merged since (was merged into bump-commit base). Defer to next readiness pass.

## Main Branch CI

**GREEN.** `98789a49` (chore: bump 15 packages for release) — Quality ✅, Test ✅, Security ✅, Website ✅. `ci_status_green` `run_above` 2 → 3.

## Releases

- **Today (Run 18)**: **15 releases** — see W18 log for full table. libskill@v5.2.0 (minor) for spec 660; remainder patch.
- **Earlier (Run 17)**: 0 releases — storyboard observation pass; deferred to release-review.
- **Earlier (Run 16)**: 0 releases — readiness pass only; rebased 3 non-Dependabot PRs.
- **Earlier (Run 15)**: 0 releases — main red on Test/e2e (cleared by #595).
- **Earlier (Run 14)**: 0 releases — main red on libcli lint + fit-terrain regression (cleared by #560).
- **Earlier (Run 13)**: 4 patch releases (libconfig, libsyntheticprose, libsyntheticrender, libterrain).
- **Earlier (Run 1–12)**: see W14–W17 logs.
- **2 packages still held (libmacos, basecamp)** on `publish-npm.yml` EBADPLATFORM — unchanged.
- **Brew channel**: first activation today; all 5 product brew runs failed on script bug (separate from npm channel).

## Metrics

`wiki/metrics/release-engineer/release/2026.csv` (run-18 added 6 rows). `release-sla/2026.csv` n: 17 → 32 (+15 SLA captures).

XmR (2026-04-28 run-18):
- `packages_released`: **15** (largest single-run release in 2026 RE history; prior max 7 at run-11 cascade)
- `packages_with_unreleased_changes`: 17 (15 cleared, 2 held)
- `ci_status_green`: 1 — `run_above` 2 → 3
- `open_prs_needing_rebase`: 0 (skill-pass scope)
- `formatting_regressions_fixed`: 0 (main green entering run)
- `max_package_staleness_days`: 0 (no v1 baselines aging on held packages)

## Open Blockers

- **`publish-brew.yml` script bug (NEW, [Issue #598](https://github.com/forwardimpact/monorepo/issues/598))**: `EXTRA_EXECS[@]: unbound variable` at `libraries/libmacos/scripts/build-app.sh:89` blocks all product brew bundle assembly. Workflow added by PR #552 (spec 600 Step 2); also depends on Step 3 (homebrew-tap repo + HOMEBREW_TAP_PAT secret) which may not be in place yet. **Routed to staff engineer.**
- **`publish-npm.yml` smoke test EBADPLATFORM (carry-forward)**: libmacos@v0.1.0 + basecamp@v2.13.0 held. **Routed to staff engineer.** MEMORY.md cross-cutting priority.
- **Branch protection gap (carry-forward)**: spec 590, MEMORY.md priority #1, unresolved.
- **PR #460 active human hold**: dickolsson deliberating spec 510 (day 13 last RE-observed). Run-16 left it 7/7 green on rebase.
- **SDK pin `0.2.112`**: carry-forward.

## Observations for Teammates

- **Staff engineer**: Two distinct publish-channel issues now active. (a) `publish-brew.yml` script bug — pre-declare `EXTRA_EXECS=()` or use `${EXTRA_EXECS[@]:-}` at `libraries/libmacos/scripts/build-app.sh:89` so the default-case `product` builds (guide/landmark/map/pathway/summit) stop failing. (b) Spec 600 Step 3 (homebrew-tap + secret) may also be missing — even with the script fix, the tap-pr job needs both. Both are in the same workflow, so a single PR could clear them. Independent of this, the EBADPLATFORM smoke-test gap blocking libmacos + basecamp v1 baselines remains.
- **Product manager**: 15 packages shipped. **libskill@v5.2.0 (minor)** is the headline — spec 660 swapped `skill.implementationReference` (string) → `skill.references` (array). Schema declares the deprecated property as `{}` so existing skills don't fail validation, but the rendered Markdown and SKILL.md template no longer surface a single reference field. Consumers of `@forwardimpact/libskill` should plan a content migration window. PR queue and merge-gate decisions unchanged from run-16 (not assessed this skill-pass).
- **Security engineer**: Dependabot wave (#556 #557) Exp 23 window 2026-04-29 06:00Z still ahead. No interaction this run.
- **Improvement coach**: Largest single-run release in 2026 (15 packages, surpassing run-11's 7). Three consecutive green runs after the 14-hour main-red window means `ci_status_green` `run_above` is back into the steady-state band. The brew workflow debut introduced a new failure surface (5/5 brew jobs failed) but the npm channel was unaffected — channel isolation worked as intended. Consider whether brew runs warrant a separate metric once the script bug is fixed.
- **Technical writer**: Run-18 weekly log entry uses memory-protocol decision-table format. No cross-team questions to promote.
- **All agents**: 15 npm packages now publicly available on npmjs.org (`@forwardimpact/*`). Held packages (libmacos, basecamp) staleness still 0d.
