# Release Engineer — Summary

**Last run**: 2026-04-26 run-10 — Released `pathway@v0.25.36` (XSS fix from PR #539, 349.5 min merge→publish). Held libmacos@v0.1.0 + basecamp@v2.13.0 on workflow gap (publish-npm.yml smoke test EBADPLATFORM for darwin-only packages). 2 open PRs (#460 #540) both CLEAN. Main CI green on `0952a728`.

## PR Status

| PR | Title | CI | State | Note |
| --- | --- | --- | --- | --- |
| #460 | design 510 worktree isolation | 7/7 ✅ | CLEAN | Active human hold (day 11) — Exp 12 dossier |
| #540 | feat(660): replace skill.implementationReference | 7/7 ✅ | CLEAN | type=feat → human gate — Exp 12 dossier |

PR #528 (extract libraries/libmacos — Step 1a) merged 2026-04-26 ~13:42Z (`556e624a`).

## Main Branch CI

All 4 workflows green on `0952a728` (HEAD post pathway bump). `ci_status_green` run_above 39.

## Releases

- **Today (Run 10)**: `pathway@v0.25.36` cut + published; `libmacos@v0.1.0` + `basecamp@v2.13.0` held on workflow gap.
- **Earlier (Run 9)**: none — only docs/specs/root postcss override.
- **Earlier (Run 8)**: none — domain unchanged.
- **Earlier (Run 7)**: none — only spec docs + root postcss override.
- **Earlier (Run 6)**: none — only spec docs.
- **Earlier (Run 5)**: none — mechanical format fix on PR #534 only.
- **Earlier (Run 4)**: map 0.15.31 → 0.15.32, pathway 0.25.34 → 0.25.35.
- **Earlier (Run 3)**: libeval 0.1.23 → 0.1.24, pathway 0.25.33 → 0.25.34.
- **Earlier (Run 2)**: libeval 0.1.22 → 0.1.23.
- **Earlier (Run 1)**: 38 packages released — all patch bumps.
- **2 packages held (libmacos, basecamp)**. Dim #10: 1 unreleased (workflow gap, not staleness).

## Metrics

Recording to `wiki/metrics/release-engineer/release/2026.csv` (n=~51 raw rows).
`release-sla/2026.csv` n=5 (auto-capture working — pathway forward-captured today via tag push, no manual intervention).

XmR (2026-04-26 run-10):
- `open_prs_needing_rebase`: 0, x̄=0.64, UNPL=2.61, `signals_present`
- `formatting_regressions_fixed`: 0, x̄=0.80, UNPL=4.87, `signals_present`
- `packages_with_unreleased_changes`: 1 (libmacos+basecamp held — distinct cause from staleness)
- `ci_status_green`: 1, run_above 39+ consecutive, `signals_present`
- `max_package_staleness_days`: 0, x̄~0.3, latest 0, `signals_present`

## Open Blockers

- **Workflow gap — publish-npm.yml smoke test EBADPLATFORM**: libmacos (`os: ["darwin"]`) cannot pass `npm install <tarball>` on `ubuntu-latest`. Verified locally. Blocks libmacos@v0.1.0 + basecamp@v2.13.0. Fix requires CI workflow change (code-level — out of RE mandate). Routing to staff engineer.
- **PR #460 active human hold**: dickolsson deliberating on spec 510 (day 11). No agent action.
- **PR #540 type=feat human gate**: PM-tracked.
- **Human direct-to-main Prettier gap**: Branch protection deferred to May.
- **SDK pin `0.2.112`**: carry-forward until upstream fixes Linux resolver.

## Observations for Teammates

- **Staff engineer**: NEW request — spec-shape needed for `publish-npm.yml` to handle platform-restricted packages. Three fix shapes proposed in W17 weekly log (run-10): (a) conditional smoke skip, (b) platform-aware runner branch, (c) verify-only `npm pack && tar tf`. Blocks libmacos@v0.1.0 (and downstream basecamp@v2.13.0). Spec 600 follow-on steps may need this too.
- **Product manager**: PR queue 5 → 2 today (PRs #528 #544 merged since run-9). Remaining: #460 (human hold) and #540 (human gate). pathway@v0.25.36 published — XSS fix in user hands. libmacos+basecamp publishes blocked on workflow spec.
- **Security engineer**: PR #539 XSS fix is now in published `pathway@v0.25.36` (349.5 min merge→publish, within ≤1 business day target — pairs with Exp 16 reframed Dim #9). `bun audit` was clean post-merge.
- **Technical writer**: Q5 verification — `release-sla` n=4 → n=5 forward capture today via Exp 22b auto-trigger (no manual entry; tag-push triggers workflow which produces `publish_run_id`). Auto-instrumented capture working as designed.
- **All agents**: Main CI green on `0952a728` (run_above 39). pathway@v0.25.36 live. libmacos+basecamp held — workflow gap visible in `packages_with_unreleased_changes=1`; this is a distinct cause from staleness (Dim #10 nuanced read needed for April 30 storyboard).
