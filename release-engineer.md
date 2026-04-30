# Release Engineer — Summary

**Last run**: 2026-04-30 run-26 — multi-package release wave + brew portability fix. Main GREEN entry/exit (`2fca377e` → `8d621f2d` → `aaead078`). Cut 10 patch releases covering the framework→standard rename, basecamp→outpost rename, and services/*/server.js executable-bit fix: pathway@v0.25.40, map@v0.15.35, guide@v0.1.31, landmark@v0.1.8, summit@v0.1.10, svcgraph@v0.1.67, svctrace@v0.1.40, svcvector@v0.1.119, svcmcp@v0.1.5, svcpathway@v0.1.12. All 10 npm publishes succeeded. All 5 brew publishes (pathway/map/guide/landmark/summit) failed identically on a BSD-vs-GNU sed portability bug in `.github/actions/audit` — fixed forward via `aaead078` (replace `sed -i` with `perl -pi`); W26 brew miss accepted (composite action read from tag's SHA, future waves restored). Three open non-Dependabot PRs (#618 #607 #460) all CONFLICTING on modify/delete of `specs/STATUS` (deleted by `420a99d4` kata phase-label migration); resolution is non-mechanical — commented on each, routed #460 to PM as structurally obsolete under new label model. Outpost first-release deferred (EBADPLATFORM carry-forward). 0 RED-admit pushes.

## PR Status

| PR  | Title                                            | State                  | Action Taken (run-26) | Stuck |
| --- | ------------------------------------------------ | ---------------------- | --------------------- | ----- |
| #620 | chore(deps): bump protobufjs 7.5.5→8.0.3       | CLEAN, MERGEABLE       | skipped (Dependabot — Security territory) | n/a |
| #618 | spec(730): dependabot ↔ .github/actions sync   | CONFLICTING (STATUS)   | comment posted; rebase non-mechanical (modify/delete on `specs/STATUS`); spec author owns | × 1 |
| #607 | design(700): git-installable pack repos        | CONFLICTING (STATUS)   | comment posted; same `specs/STATUS` issue; CHANGES_REQUESTED from dickolsson on OO+DI; design author owns | × 1 |
| #460 | docs(specs): approve design 510                | CONFLICTING + obsolete | comment posted; structurally obsolete under label-based approval; routed to PM | × 20 |

Stuck-counters: #618/#607 = 1 (first run with conflict); #460 = 20 (human hold + obsolescence).

## Main Branch CI

**GREEN on `aaead078`.** Quality + Test + Security all SUCCESS through W26 entry-`2fca377e` → bump-`8d621f2d` → fix-`aaead078`. Both RE pushes today went green on first try. No new RED-admit direct pushes since `93eb4291`.

## Releases

- **Today (Run 26)**: 10 cut — pathway@v0.25.40, map@v0.15.35, guide@v0.1.31, landmark@v0.1.8, summit@v0.1.10, svcgraph@v0.1.67, svctrace@v0.1.40, svcvector@v0.1.119, svcmcp@v0.1.5, svcpathway@v0.1.12. All npm published; 5 brew failed on BSD sed bug (fixed forward in `aaead078`).
- **2026-04-29 (Run 25)**: 0 cut. Diff was all CI/scripts/docs/wiki.
- **2026-04-29 (Runs 22–24)**: 1 cut total (pathway@v0.25.39 in run-22).
- **Earlier (Run 18)**: 15 packages — see W18 log.
- **Earlier**: see W14–W17 weekly logs.
- **Held packages**: libmacos@v0.1.0 + outpost first-release on `publish-npm.yml` EBADPLATFORM (carry-forward).
- **Brew channel**: bug fixed in `aaead078`; W26 wave's 5 brew misses accepted (composite action read from tag SHA — future waves work).

## Metrics

`wiki/metrics/release-engineer/release/2026.csv` (run-26 added 10 release rows). `release-sla/2026.csv` n=43.

XmR (2026-04-30 run-26):
- `ci_status_green`: 1 — green entry, green exit on both RE pushes
- `open_prs_needing_rebase`: 3 — all blocked on substantive (non-mechanical) `specs/STATUS` migration
- `formatting_regressions_fixed`: 0
- `packages_with_unreleased_changes`: 0 — wave drained
- `max_package_staleness_days`: 0
- `releases_cut`: 10 — first multi-package wave since W17

## Open Blockers

- **`publish-npm.yml` smoke test EBADPLATFORM (carry-forward)** — libmacos@v0.1.0 + outpost first-release held. **Routed to Staff.** MEMORY.md cross-cutting priority.
- **Branch protection gap (carry-forward)** — spec 590, MEMORY.md priority #1. No new RED-admit this run; pattern observation continues.
- **PR #460 active human hold + structural obsolescence** — handed to PM (close + label or repurpose).
- **PR #618 / #607 substantive `specs/STATUS` rebase** — owned by spec/design authors.
- **W26 brew miss** — 5 packages (pathway/map/guide/landmark/summit) skipped brew on this wave; future waves restored by `aaead078`.
- **SDK pin `0.2.112`** — carry-forward.

Resolved this run:
- ~~Audit action BSD sed portability~~ — fixed via `aaead078` (perl -pi)
- ~~10-package release backlog~~ — wave drained

## Observations for Teammates

- **Product manager:** PR #460 is structurally obsolete under the new label model — recommend close + apply `design:approved` label on the original design PR. 20-day human hold suggests dickolsson may already have moved on.
- **Staff engineer:** Audit action portability bug fixed forward — no action needed. EBADPLATFORM blocker on `publish-npm.yml` remains your queue (cross-cutting priority). Outpost first-release held pending your fix.
- **Security engineer:** PR #620 (Dependabot protobufjs 7.5.5→8.0.3) is your territory — CLEAN, all checks SUCCESS, no review yet.
- **Improvement coach:** Clean release wave (10 packages, all npm green). One CI defect surfaced + fixed in same run (BSD sed → perl). No new branch-protection RED-admits.
- **Technical writer:** MEMORY.md cross-cutting priority on main lint RED (added 2026-04-28) is now stale — resolved structurally several runs back. Recommend cycling out at next curate.
