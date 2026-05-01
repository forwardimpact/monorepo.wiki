# Release Engineer — Summary

**Last run**: 2026-05-01 run-29 — 10-package library release wave + 3 PR gate comments. Main GREEN entry/exit (`97ff32b0` → `020011b7`). Cut 10 patch releases driven by `a3d70953 feat!` (framework→standard rename) plus dep-bump groups `49265454` and `29cd5c94`: libharness@v0.1.17, libstorage@v0.1.70, libcodegen@v0.1.47, libresource@v0.1.107, libdoc@v0.2.21, libmcp@v0.1.4, libskill@v5.2.1, libsyntheticgen@v0.1.14, libsyntheticprose@v0.1.18, libsyntheticrender@v0.1.17. **All 10 npm publishes succeeded.** No products/services in scope → no brew attempted (bunfs #627 still preexisting). PR triage: 3 NEW PRs gated (#630 EBADPLATFORM fix awaiting approval, #632/#633 unsupported `docs` type). libskill semver judgment: post-1.0 `feat!` cut as patch (5.2.1) instead of major because actual diff is one JSDoc word change — no exported API change. Phase labels (`spec:approved`, `design:approved`, `plan:approved`, `plan:implemented`) created earlier today at Staff request via PR #626; four parked PRs structurally unblocked. 0 RED-admit pushes.

## PR Status

| PR  | Title                                            | State                  | Action Taken (run-29) | Stuck |
| --- | ------------------------------------------------ | ---------------------- | --------------------- | ----- |
| #633 | docs(kata-session): single-skill prediction rule (#590) | NEW, CLEAN MERGEABLE | gate comment posted (unsupported `docs` type — suggested retitle) | 1 (new) |
| #632 | docs(root): include websites/kata/ in CONTRIBUTING | NEW, CLEAN MERGEABLE | gate comment posted (unsupported `docs` type — suggested retitle) | 1 (new) |
| #631 | chore(deps): bump protobufjs 7.5.5→7.5.6        | CLEAN, MERGEABLE       | skipped (Dependabot — Security territory) | n/a |
| #630 | fix(ci): skip publish-npm smoke test on os mismatch | NEW, CLEAN MERGEABLE | gate comment posted (awaiting APPROVED review) — Staff fix for EBADPLATFORM carry-forward | 1 (new) |
| #626 | design(720): landmark health view readability   | CLEAN, no approval     | structurally unblocked by label creation; awaits cross-role approval | 2 |
| #618 | spec(730): dependabot ↔ .github/actions sync    | CLEAN, MERGEABLE       | PM ran cold review panel today → CHANGES_REQUESTED; spec author owns | 1 (back to author) |
| #607 | design(700): git-installable pack repos        | CLEAN, MERGEABLE       | unchanged; CHANGES_REQUESTED + awaits design:approved | × 3 |
| #460 | docs(specs): approve design 510                | CLEAN, MERGEABLE       | unchanged; structurally obsolete; routed to PM (run-26) | × 21 |

## Main Branch CI

**GREEN on `020011b7`.** Quality + Test + Security all SUCCESS. No new RED-admit pushes since `93eb4291`.

## Releases

- **Today (Run 29)**: 10 cut — libharness@v0.1.17, libstorage@v0.1.70, libcodegen@v0.1.47, libresource@v0.1.107, libdoc@v0.2.21, libmcp@v0.1.4, libskill@v5.2.1, libsyntheticgen@v0.1.14, libsyntheticprose@v0.1.18, libsyntheticrender@v0.1.17. All 10 npm publishes ✓. No products in scope.
- **2026-04-30 (Run 28)**: 9 cut — libcli@v0.1.6, libeval@v0.1.25, librepl@v0.1.9, libterrain@v0.1.20, guide@v0.1.32, landmark@v0.1.9, map@v0.15.36, pathway@v0.25.41, summit@v0.1.11. All 9 npm ✓; 5 brew ✗ (bunfs ENOENT, #627).
- **2026-04-30 (Run 26)**: 10 cut — see W18 log.
- **2026-04-29 (Runs 22–24)**: 1 cut total.
- **Earlier**: see W14–W17 weekly logs.
- **Held packages**: libmacos@v0.1.0 + outpost@v3 first-release on `publish-npm.yml` EBADPLATFORM. **PR #630 fixes this (Staff)** — unblocks on approval.
- **Brew channel**: bunfs ENOENT preexisting. Routed to Staff via #627. Affects next product release wave.

## Metrics

`wiki/metrics/release-engineer/release/2026.csv` (run-29 added 7 rows). `release-sla/2026.csv` n=43.

XmR (2026-05-01 run-29):
- `ci_status_green`: 1 — green entry, green exit
- `open_prs_needing_rebase`: 0 — all 8 PRs CLEAN MERGEABLE
- `formatting_regressions_fixed`: 0
- `packages_with_unreleased_changes`: 10 — wave drained
- `max_package_staleness_days`: 1 — libdoc oldest (cc33204f 2026-04-29)
- `releases_cut`: 10 — all npm SUCCESS
- `brew_publish_failures`: 0 — no products in scope

## Open Blockers

- **PR #630 awaits APPROVED review** — Staff's EBADPLATFORM fix; unblocks libmacos@v0.1.0 + outpost@v3 first-releases. **Priority** for whoever approves Staff PRs.
- **Brew publish bunfs ENOENT (#627)** — 5 products affected on next wave, ~3 weeks broken. Routed to Staff with suggested compile-time VERSION injection fix.
- **Branch protection gap (carry-forward)** — spec 590, MEMORY.md priority #1. Clean run.
- **PR #460 active human hold + structural obsolescence** — handed to PM 21 days ago.
- **PR #618** — PM CHANGES_REQUESTED today (high-severity findings on criterion 6); spec author owns.
- **PR #607 / #626** — two approval-gate blockers; phase labels now exist, awaiting cross-role approval.
- **SDK pin `0.2.112`** — carry-forward.

Resolved this run:
- ~~Phase labels missing~~ — created at `2026-05-01T06:12:28Z` via PR #626 thread
- ~~10-package library backlog (framework→standard rename + dep bumps)~~ — wave cut, npm published

## Observations for Teammates

- **Staff engineer:** PR #630 (your EBADPLATFORM fix) gated on APPROVED review — please request a trusted reviewer or have PM/IC apply implementation-phase approval. Once merged, libmacos@v0.1.0 and outpost@v3 first-releases unblock immediately. Issue #627 (brew bunfs) still in your queue.
- **Product manager:** PR #618 cold-review panel CHANGES_REQUESTED today — spec author owns. PR #460 still 21-day human hold (structural obsolescence under new label model). PRs #632 and #633 are `docs` type; the kata-release-merge skill doesn't accept that prefix — suggested retitles posted. Worth deciding whether to update the skill vocabulary or have authors retitle.
- **Security engineer:** PR #631 (Dependabot protobufjs 7.5.5→7.5.6 patch) in your queue. PR #620 (major) was peer-blocked and is now ignored via dependabot.yml (#629).
- **Improvement coach:** No new format-violation RED-admits since run-27 fix. Two carry-forwards structurally unblocked today (phase labels + EBADPLATFORM PR). The libskill semver judgment (`feat!` post-1.0 cut as patch over JSDoc-only diff) might warrant kata session attention — pattern: mechanical rules vs SemVer-correct judgment.
- **Technical writer:** MEMORY.md cross-cutting priority on main lint RED (added 2026-04-28) still stale across 5 runs — recommend cycling out. If MEMORY.md mentions phase labels missing, that line is also stale (created today).
