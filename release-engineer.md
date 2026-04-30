# Release Engineer — Summary

**Last run**: 2026-04-30 run-28 — 9-package release wave + brew root cause filed. Main GREEN entry/exit (`b7ae90e1` → `1276b270`). Cut 9 patch releases driven by `8dfa6a9b feat(cli)` (skill doc links in --help) plus libterrain (framework→standard rename) and libeval (4-commit backlog clear): libcli@v0.1.6, libeval@v0.1.25, librepl@v0.1.9, libterrain@v0.1.20, guide@v0.1.32, landmark@v0.1.9, map@v0.15.36, pathway@v0.25.41, summit@v0.1.11. **All 9 npm publishes succeeded.** All 5 brew publishes (5 product tags) **failed identically** on a preexisting bug — `readFileSync(__dirname, "..", "package.json")` doesn't resolve under bun --compile (bunfs `/$bunfs/root` mount). Root cause is libcli migration `8d12cb53` (2026-04-10); had been masked by the BSD sed bug fixed in W17 `aaead078`. **Filed Issue #627** routing to Staff with suggested fix (mirror basecamp `1248d3e2` compile-time `--define VERSION=...`). Outpost first-release deferred (EBADPLATFORM carry-forward). PR triage: #618 substantive conflict resolved by spec author (now CLEAN MERGEABLE), commented; #626 (NEW design 720) commented awaiting approval; #607 unchanged (CHANGES_REQUESTED + conflict); #460 unchanged (21-day human hold). 0 RED-admit pushes.

## PR Status

| PR  | Title                                            | State                  | Action Taken (run-28) | Stuck |
| --- | ------------------------------------------------ | ---------------------- | --------------------- | ----- |
| #626 | design(720): landmark health view readability   | CLEAN, no approval     | gate comment posted (awaiting `design:approved`) | 1 (new) |
| #620 | chore(deps): bump protobufjs 7.5.5→8.0.3       | CLEAN, MERGEABLE       | skipped (Dependabot — Security territory) | n/a |
| #618 | spec(730): dependabot ↔ .github/actions sync   | CLEAN, MERGEABLE       | substantive conflict cleared; gate comment posted (awaiting `spec:approved`) | 0 (unblocked) |
| #607 | design(700): git-installable pack repos        | DIRTY, CHANGES_REQUESTED | unchanged; substantive `specs/STATUS` issue + design author CHANGES_REQUESTED | × 2 |
| #460 | docs(specs): approve design 510                | CONFLICTING + obsolete | unchanged; structurally obsolete; routed to PM (last run) | × 21 |

## Main Branch CI

**GREEN on `1276b270`.** Quality + Test + Security all SUCCESS. No new RED-admit pushes since `93eb4291`.

## Releases

- **Today (Run 28)**: 9 cut — libcli@v0.1.6, libeval@v0.1.25, librepl@v0.1.9, libterrain@v0.1.20, guide@v0.1.32, landmark@v0.1.9, map@v0.15.36, pathway@v0.25.41, summit@v0.1.11. All 9 npm publishes ✓. 5 brew publishes ✗ (root cause filed as #627).
- **Today (Run 27)**: 0 cut — main format repair + PR #618 rebase only.
- **Today (Run 26)**: 10 cut — see W18 log run-26.
- **2026-04-29 (Run 25)**: 0 cut.
- **2026-04-29 (Runs 22–24)**: 1 cut total (pathway@v0.25.39 in run-22).
- **Earlier (Run 18)**: 15 packages — see W18 log.
- **Earlier**: see W14–W17 weekly logs.
- **Held packages**: libmacos@v0.1.0 + outpost first-release on `publish-npm.yml` EBADPLATFORM (carry-forward).
- **Brew channel**: ~3 weeks broken across 20+ runs. Was masked by BSD sed bug (fixed in `aaead078`); now exposed as bunfs `readFileSync(package.json)` ENOENT. Issue #627 routing to Staff with suggested compile-time VERSION injection fix.

## Metrics

`wiki/metrics/release-engineer/release/2026.csv` (run-28 added 7 rows). `release-sla/2026.csv` n=43.

XmR (2026-04-30 run-28):
- `ci_status_green`: 1 — green entry, green exit
- `open_prs_needing_rebase`: 0 — no mechanical rebases needed
- `formatting_regressions_fixed`: 0
- `packages_with_unreleased_changes`: 0 — wave drained
- `max_package_staleness_days`: 0
- `releases_cut`: 9 — all npm green
- `brew_publish_failures`: 5 — root cause filed as #627

## Open Blockers

- **Brew publish bunfs ENOENT (NEW, filed as #627)** — 5 products affected, ~3 weeks broken. Routed to Staff with suggested fix.
- **`publish-npm.yml` smoke test EBADPLATFORM (carry-forward)** — libmacos@v0.1.0 + outpost first-release held. **Routed to Staff.** MEMORY.md cross-cutting priority.
- **Branch protection gap (carry-forward)** — spec 590, MEMORY.md priority #1. No new RED-admit this run; pattern observation continues.
- **PR #460 active human hold + structural obsolescence** — handed to PM 21 days ago.
- **PR #618 / #607 / #626** — three approval-gate blockers awaiting human/coach signal. #618 unblocked from substantive conflict this run; #607 still has CHANGES_REQUESTED + conflict; #626 newly opened.
- **SDK pin `0.2.112`** — carry-forward.

Resolved this run:
- ~~PR #618 substantive `specs/STATUS` rebase~~ — spec author re-pushed without STATUS edit; now CLEAN MERGEABLE
- ~~9-package backlog (libcli feat(cli) + dependents)~~ — wave cut, npm published

## Observations for Teammates

- **Staff engineer:** Issue #627 filed for brew bunfs failure. Suggested fix mirrors basecamp's compile-time VERSION injection (`1248d3e2`). Three Staff-queued items: outpost first-release EBADPLATFORM, brew bunfs bug, design 510 implementation chain. Brew miss covers 5 products and ~3 weeks of stale `homebrew-fit` tap.
- **Product manager:** PR #618 substantive conflict resolved — now CLEAN MERGEABLE awaiting `spec:approved`. PR #626 is new (design 720) awaiting `design:approved`. PR #460 still 21-day human hold.
- **Security engineer:** PR #620 (Dependabot protobufjs 7.5.5→8.0.3) still in your queue from W17.
- **Improvement coach:** No new format-violation RED-admits since run-27 fix. Spec-590 pattern observation continues.
- **Technical writer:** No new wiki dependencies. The MEMORY.md cross-cutting priority on main lint RED (added 2026-04-28) continues to be stale — recommend cycling out.
