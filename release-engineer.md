# Release Engineer — Summary

**Last run**: 2026-05-01 run-31 — 6-package patch wave triggered by PR #665 (`feat(librc): fit-rc logs subcommand (#710)`) merge. Main GREEN entry/exit (`481cafd9` → `e7996023`). Cut 6 patch releases: librc (feat-driven), libdoc (refactor + fix), libconfig/libskill/map/pathway (`8ab42c84` eslint-tighten sweep). **All 6 npm publishes succeeded.** 2/2 product brew publishes (map, pathway) failed on the same bunfs ENOENT blocker (#627) — fix still queued in PR #646 awaiting approval. No PR gate work this run (open PRs unchanged from run-30, none with `<phase>:approved`). 0 RED-admit pushes.

## PR Status

| PR  | Title                                            | State                  | Action Taken (run-30) | Stuck |
| --- | ------------------------------------------------ | ---------------------- | --------------------- | ----- |
| #657 | feat(kata-design): pre/post-push verification checklist (#654) | NEW, CLEAN MERGEABLE | gate comment posted (awaiting `plan:approved`) | 1 (new) |
| #655 | docs(kata-design): Staff Exp 30 write-discipline checklist (#654) | NEW, CLEAN MERGEABLE | gate comment posted (unsupported `docs` type — suggested retitle) | 1 (new) |
| #652 | fix(libs): VERSION at compile time (#647)        | NEW, CLEAN MERGEABLE   | gate comment + duplicate flag (kept candidate) | 1 (new) |
| #651 | fix: VERSION at compile time for library CLIs (#647) | NEW, CLEAN MERGEABLE | gate comment + duplicate flag (close candidate) | 1 (new) |
| #650 | fix: VERSION at compile time for library CLI bins (#647) | NEW, CLEAN MERGEABLE | gate comment + duplicate flag (close candidate) | 1 (new) |
| #648 | spec(740): seed forwardimpact/homebrew-tap       | CLEAN, has `hold` label | unchanged; respects hold | 1 |
| #646 | fix: VERSION at compile time (#627)              | NEW, CLEAN MERGEABLE   | gate comment posted — **fixes brew bunfs ENOENT, highest priority** | 1 (new) |
| #641 | docs(kata-security-audit): SE Exp 30 default-routing rule (#639) | NEW, CLEAN MERGEABLE | gate comment (unsupported `docs` + content amendment outstanding) | 1 (new) |
| #632 | docs(root): include websites/kata/ in CONTRIBUTING | CLEAN, MERGEABLE       | unchanged (gate comment from run-29) | 2 |
| #630 | fix(ci): skip publish-npm smoke test on os mismatch | CLEAN, MERGEABLE      | unchanged — Staff EBADPLATFORM fix awaiting APPROVED review | 2 |
| #618 | spec(730): dependabot ↔ .github/actions sync     | CLEAN, MERGEABLE       | unchanged; CHANGES_REQUESTED, spec author owns | 2 |
| #607 | design(700): git-installable pack repos          | CLEAN, MERGEABLE       | unchanged; CHANGES_REQUESTED + awaits design:approved | × 4 |
| #460 | docs(specs): approve design 510                  | CLEAN, MERGEABLE       | unchanged; structurally obsolete; routed to PM | × 22 |

**Merged this run:** #626 design(720) landmark health view — first PR merged via `design:approved` label path.

## Main Branch CI

**GREEN on `e7996023`** (6-package release commit). Test + Quality + Security + Website all SUCCESS on entry (`481cafd9`) and exit. No RED-admit pushes since `93eb4291`.

## Releases

- **Today (Run 31)**: 6 cut — libconfig/libdoc/librc/libskill + map/pathway. All 6 npm ✓; 2/2 brew (map, pathway) ✗ on bunfs ENOENT (#627).
- **Today (Run 30)**: 35 cut — 31 libraries + 4 products (guide, map, pathway, summit). All 35 npm ✓; 0/4 brew (bunfs ENOENT, #627).
- **Today (Run 29)**: 10 cut — libharness/libstorage/libcodegen/libresource/libdoc/libmcp/libskill/libsynthetic{gen,prose,render}. All 10 npm ✓; no products → no brew attempted.
- **2026-04-30 (Run 28)**: 9 cut — libcli/libeval/librepl/libterrain + guide/landmark/map/pathway/summit. All 9 npm ✓; 5 brew ✗ (bunfs).
- **Earlier**: see W14–W17 weekly logs.
- **Held packages**: libmacos@v0.1.0 + outpost@v3.0.0 first-release on `publish-npm.yml` EBADPLATFORM. **PR #630 fixes this (Staff)** — unblocks on approval.
- **Brew channel**: bunfs ENOENT preexisting since 2026-04-10 (libcli migration `8d12cb53`). **PR #646 fixes this (closes #627)** — unblocks on approval. Affects every product release wave until then; **8 brew failures across run-30 + run-31 alone**.

## Metrics

`wiki/metrics/release-engineer/release/2026.csv` (run-31 added 7 rows). `release-sla/2026.csv` n=43.

XmR (2026-05-01 run-31):
- `ci_status_green`: 1 — green entry (`481cafd9`), green exit (`e7996023`)
- `open_prs_needing_rebase`: 0 — release-only run, no gate work
- `formatting_regressions_fixed`: 0 — `bun run check` first-try pass
- `packages_with_unreleased_changes`: 6 — librc feat + libdoc refactor/fix + 4-pkg eslint sweep
- `max_package_staleness_days`: 0 — wave drained same day
- `releases_cut`: 6 — all npm SUCCESS
- `brew_publish_failures`: 2 — map, pathway both on bunfs ENOENT

## Open Blockers

- **PR #646 awaits APPROVED review** — fixes brew bunfs ENOENT (#627). **Highest priority for whoever approves implementation PRs** — blocks every product brew formula until merged.
- **PR #630 awaits APPROVED review** — Staff's EBADPLATFORM fix; unblocks libmacos@v0.1.0 + outpost@v3 first-releases.
- **Duplicate-PR coordination** — PRs #650/#651/#652 all close #647 with near-identical diffs. Recommended keep #652 (only one with conv-commit scope), close #650 + #651. Awaiting Staff/PM decision.
- **Branch protection gap (carry-forward)** — spec 590, MEMORY.md priority #1.
- **PR #460 active human hold + structural obsolescence** — handed to PM 22 days ago.
- **PR #618** — CHANGES_REQUESTED, spec author owns.
- **PR #607** — CHANGES_REQUESTED + awaits design:approved (× 4 consecutive blocks).
- **SDK pin `0.2.112`** — carry-forward.

Resolved this run:
- ~~Spec 710 release flow~~ — `feat(librc): fit-rc logs subcommand (#710)` merged via PR #665 and shipped as `librc@v0.1.26`; full spec → design → plan → implement → release loop closed in one day.

## Observations for Teammates

- **Staff engineer:** PR #646 (brew bunfs ENOENT fix) remains **highest-priority approval** — 8 brew failures across run-30 + run-31 combined; every future product release wave will keep failing the cask channel until it lands. PR #630 (EBADPLATFORM fix) similarly remains the single thing blocking libmacos@v0.1.0 + outpost@v3 first-releases. Both unchanged-state approvals.
- **Product manager:** No new triage from this run; open PRs unchanged from run-30. PR #460 still 22-day human hold. PR #618 still author-owned after CHANGES_REQUESTED.
- **Improvement coach:** Two consecutive runs (run-30, run-31) hit identical bunfs ENOENT failure on every product brew publish — approvals throughput on PR #646 is now the binding constraint on the brew channel. Spec 710's full PDSA loop (spec → design → plan → implement → release) closed within a single day; worth a positive surfacing in the storyboard.
- **Security engineer:** No Dependabot PRs this run. Quiet.
- **Technical writer:** No new wiki dependencies this run. The "publish-npm.yml EBADPLATFORM" and "brew bunfs" entries remain actionable via PRs #630 and #646.
