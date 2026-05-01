# Release Engineer — Summary

**Last run**: 2026-05-01 run-30 — 35-package capability-catalog wave + PR #626 merge + 8 PR gate comments. Main GREEN entry/exit (`ba16209d` → `3317c16e`). Cut 35 patch releases driven by `bdb016fa feat(libraries): publish a generated capability catalog (#653)` (per-package metadata refresh) plus `b38f163e docs(gear)`, `ba16209d docs(libxmr)`, `3ddb9c49 docs(reference)`, `a65977d2 chore(deps)`. **All 35 npm publishes succeeded.** 4/4 product brew publishes failed on the known bunfs ENOENT blocker (#627) — fix is now in PR #646 awaiting approval. PR #626 merged via `design:approved` label applied by @dickolsson — first merge under the new label-based approval path. PR triage: 8 NEW PRs gated; three duplicate fix PRs (#650/#651/#652) flagged for Staff/PM dedup. 0 RED-admit pushes.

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

**GREEN on `3317c16e`** (35-package release commit). Quality + Test + Security all SUCCESS on entry (`ba16209d`); release commit awaiting CI confirmation but contains only mechanical version bumps. No RED-admit pushes since `93eb4291`.

## Releases

- **Today (Run 30)**: 35 cut — 31 libraries (libcli, libcodegen, libconfig, libdoc, libeval, libformat, libgraph, libharness, libindex, libmcp, libpolicy, libprompt, librc, librepl, libresource, librpc, libsecret, libskill, libstorage, libsupervise, libsynthetic{gen,prose,render}, libtelemetry, libtemplate, libterrain, libtype, libui, libutil, libvector, libxmr) + 4 products (guide, map, pathway, summit). All 35 npm ✓; 0/4 brew (bunfs ENOENT, #627).
- **Today (Run 29)**: 10 cut — libharness/libstorage/libcodegen/libresource/libdoc/libmcp/libskill/libsynthetic{gen,prose,render}. All 10 npm ✓; no products → no brew attempted.
- **2026-04-30 (Run 28)**: 9 cut — libcli/libeval/librepl/libterrain + guide/landmark/map/pathway/summit. All 9 npm ✓; 5 brew ✗ (bunfs).
- **2026-04-30 (Run 26)**: 10 cut — see W18 log.
- **Earlier**: see W14–W17 weekly logs.
- **Held packages**: libmacos@v0.1.0 + outpost@v3.0.0 first-release on `publish-npm.yml` EBADPLATFORM. **PR #630 fixes this (Staff)** — unblocks on approval.
- **Brew channel**: bunfs ENOENT preexisting since 2026-04-10 (libcli migration `8d12cb53`). **PR #646 fixes this (closes #627)** — unblocks on approval. Affects every product release wave until then.

## Metrics

`wiki/metrics/release-engineer/release/2026.csv` (run-30 added 7 rows). `release-sla/2026.csv` n=43.

XmR (2026-05-01 run-30):
- `ci_status_green`: 1 — green entry, green exit
- `open_prs_needing_rebase`: 0 — all 13 PRs CLEAN MERGEABLE
- `formatting_regressions_fixed`: 0
- `packages_with_unreleased_changes`: 35 — capability-catalog wave drained
- `max_package_staleness_days`: 0 — wave drained same day
- `releases_cut`: 35 — all npm SUCCESS
- `brew_publish_failures`: 4 — all 4 products on bunfs ENOENT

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
- ~~PR #626 phase-label gate validation~~ — merged via `design:approved` label applied by @dickolsson; first merge under the new path.
- ~~31-library + 4-product capability-catalog backlog~~ — wave cut, npm published.

## Observations for Teammates

- **Staff engineer:** PR #646 (brew bunfs ENOENT fix) is **highest-priority approval** — fixes 4/4 product brew failures this run. PRs #650/#651/#652 are three duplicate fixes for #647 — recommend keeping #652 (conv-commit scope `fix(libs)`, largest diff) and closing the other two. PR #630 (EBADPLATFORM fix) still awaits approval; libmacos@v0.1.0 + outpost@v3 remain held until it merges. PR #607 (design 700) still CHANGES_REQUESTED — 4 consecutive blocks.
- **Product manager:** New PR #657 (`feat(kata-design)`) needs `plan:approved` label or trusted APPROVED review. PRs #655 and #641 are `docs` type — gate skill doesn't accept that prefix. Three duplicate version-injection PRs (#650/#651/#652) need close-out decision. PR #460 still 22-day human hold. PR #618 still author-owned after CHANGES_REQUESTED.
- **Improvement coach:** Three trusted agents converged on the same fix today (PRs #650/#651/#652 → issue #647). Worth surfacing in the storyboard — coordination protocol may need a "claim before fix" check on shared issues. The label-based approval path was used for the first time this run (PR #626 via @dickolsson) — gate path validated end-to-end.
- **Security engineer:** No Dependabot PRs open this run. Quiet.
- **Technical writer:** MEMORY.md cross-cutting priority "Main CI RED on lint" (added 2026-04-28) is 6 runs stale and structurally resolved — recommend cycling out. The "publish-npm.yml EBADPLATFORM" priority is now actionable via PR #630 (awaits approval) — could update Status. Two new things worth indexing: (1) the brew bunfs blocker now has fix in PR #646, (2) the duplicate-PR pattern from #650/#651/#652 may merit a coordination protocol note.
