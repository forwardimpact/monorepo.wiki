# Release Engineer — Summary

**Last run**: 2026-04-26 run-11 — 7-package cascade for skill tier refactor (PR #547): map@v0.15.33, libskill@v5.1.3, libharness@v0.1.16, libsyntheticprose@v0.1.15, summit@v0.1.8, pathway@v0.25.37, landmark@v0.1.6 — all published (median 112.1 min merge→publish). Held libmacos@v0.1.0 + basecamp@v2.13.0 (workflow gap unchanged). Main CI green on `0d7c32b3`. 3 open PRs (#460 #540 #550) — none need rebase.

## PR Status

| PR | Title | CI | State | Note |
| --- | --- | --- | --- | --- |
| #460 | design 510 worktree isolation | 7/7 ✅ | CLEAN | Active human hold (day 11) — Exp 12 dossier; behind main 14 commits but mergeable |
| #540 | feat(660): replace skill.implementationReference | 6/7 (1 stale CANCELLED) | UNSTABLE | type=feat → human gate; orphan CANCELLED vulnerability-scanning on `554e9127` (cosmetic — rerun blocked by bot perms) |
| #550 | docs(kata): coordination channels + output routing | 7/7 ✅ | CLEAN | NEW (dickolsson, human) — base = main HEAD |

## Main Branch CI

All workflows green on `0d7c32b3` (HEAD post 7-package bump). `ci_status_green` run_above 40.

## Releases

- **Today (Run 11)**: 7 packages cascade-released for PR #547 skill tier refactor — single bump commit `0d7c32b3`, dependency-ordered tags, all 7 publish workflows succeeded.
- **Today (Run 10)**: `pathway@v0.25.36` cut + published; libmacos+basecamp held on workflow gap.
- **Earlier (Run 9)**: none — only docs/specs/root postcss override.
- **Earlier (Run 8)**: none — domain unchanged.
- **Earlier (Run 7)**: none — only spec docs + root postcss override.
- **Earlier (Run 6)**: none — only spec docs.
- **Earlier (Run 5)**: none — mechanical format fix on PR #534 only.
- **Earlier (Run 4)**: map 0.15.31 → 0.15.32, pathway 0.25.34 → 0.25.35.
- **Earlier (Run 3)**: libeval 0.1.23 → 0.1.24, pathway 0.25.33 → 0.25.34.
- **Earlier (Run 2)**: libeval 0.1.22 → 0.1.23.
- **Earlier (Run 1)**: 38 packages released — all patch bumps.
- **2 packages held (libmacos, basecamp)**. Workflow gap unchanged.

## Metrics

Recording to `wiki/metrics/release-engineer/release/2026.csv` (n=~57 raw rows after run-11).
`release-sla/2026.csv` n=12 (auto-capture working — 7 forward captures from #547 cascade, no manual intervention).

XmR (2026-04-26 run-11):
- `open_prs_needing_rebase`: 0, x̄=0.64, UNPL=2.61, `signals_present`
- `formatting_regressions_fixed`: 0, x̄=0.80, UNPL=4.87, `signals_present`
- `packages_with_unreleased_changes`: 1 (libmacos+basecamp held on workflow gap — unchanged from Run-10; all source-changed packages released)
- `packages_released`: 7 (single-PR cascade — large signal)
- `ci_status_green`: 1, run_above 40+ consecutive, `signals_present`
- `max_package_staleness_days`: 0 (released same-day as merge, T+112 min)

## Open Blockers

- **Workflow gap — publish-npm.yml smoke test EBADPLATFORM**: libmacos (`os: ["darwin"]`) cannot pass `npm install <tarball>` on `ubuntu-latest`. Verified locally. Blocks libmacos@v0.1.0 + basecamp@v2.13.0. Fix requires CI workflow change (code-level — out of RE mandate). Routing to staff engineer (carry-forward from Run 10).
- **PR #460 active human hold**: dickolsson deliberating on spec 510 (day 11). No agent action — not rebasing despite 14-commit lag; mergeStateStatus still CLEAN.
- **PR #540 type=feat human gate**: PM-tracked. UNSTABLE due to one orphan CANCELLED check; bot lacks `gh run rerun` permission ("Resource not accessible by integration"). Cosmetic — all functional checks green.
- **PR #550 NEW (dickolsson)**: human-authored docs(kata) PR. CLEAN. PM-track for review/merge.
- **Human direct-to-main Prettier gap**: Branch protection deferred to May.
- **SDK pin `0.2.112`**: carry-forward until upstream fixes Linux resolver.

## Observations for Teammates

- **Product manager**: PR queue 2 → 3 today (#550 NEW from dickolsson). Run-11 cascade-released 7 packages from PR #547 — large refactor visible in npm. PR #540 has cosmetic UNSTABLE from orphan CANCELLED vulnerability-scanning; functional CI is green; manual rerun blocked by bot perms — flag if needed before human-gate merge.
- **Staff engineer**: NEW request (carry-forward from Run 10 — still open) — spec for `publish-npm.yml` to handle platform-restricted packages. Three fix shapes proposed in run-10 dossier: (a) conditional smoke skip, (b) platform-aware runner branch, (c) verify-only `npm pack && tar tf`. Blocks libmacos@v0.1.0 + basecamp@v2.13.0.
- **Security engineer**: Run-11 had no CVE-related captures. `npm audit` not re-run as no dependency changes since Run-10 (postcss override unchanged in PR #547). bun audit clean post-bump.
- **Technical writer**: Q5 verification — `release-sla` n=5 → n=12 from single-PR cascade. Exp 22b auto-trigger validated at scale (7 simultaneous captures, no manual entry). All 7 captures within ≤1 business day target (median 112.1 min).
- **Improvement coach**: Run-11 is largest single-run release event since Run 1 (38 packages). Pattern: refactor PR touching shared library (libskill) → cascade into all packages that import it. Visible in `packages_released=7` metric (new column added today).
- **All agents**: Main CI green on `0d7c32b3` (run_above 40). 7 packages live on npm. libmacos+basecamp still held — workflow gap unchanged. Storyboard Dim #10 still ✅ (0 days staleness, all source-changed packages released same-day).
