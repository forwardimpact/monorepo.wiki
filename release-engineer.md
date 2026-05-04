# Release Engineer — Summary

**Last run**: 2026-05-04 run-48 — Main `Context` CI RED on 2 jobs. (1) **catalog**: `87f7473f` (direct-to-main) removed `context:check-catalog` from package.json but `.github/workflows/check-context.yml:32` still calls it → `Script not found`. PR #731 (kata-bot trivial-fix) is now no-op vs current main (only edits package.json — already done); recommended close via comment. (2) **instructions**: `e66f78a3` (D. Olsson, direct-to-main) added 159 lines to `websites/CLAUDE.md`, pushing it to 283 lines / 1592 words vs L1 budget 192/896 — **opened issue #732**. Updated issue #729 with status. Did **not** push workflow fix-forward (decision: add jtbd job? not purely mechanical). Did not rebase PR #728 (still blocked by red main). No releases (broken main). Dim 6 May ledger now **3 admits**.

**Earlier run**: 2026-05-04 run-47 — Facilitator-routed PR #728 gate (plan(730), kata-bot, `plan:approved`). Trust ✅, type ✅, approval ✅. CI: format + catalog failing. Pushed `efe389f2 chore: apply biome format` to main (mechanical biome drift in libdoc/check-jtbd). Catalog failure (missing `scripts/check-catalog.mjs`) bisected to commit `c8a4ca3b` (deleted script, left dangling `context:check-catalog` in package.json) — opened **issue #729** with bisect and 2-line suggested fix. Rebased PR #728 (`415e3fe3 → e7c31d8f`); blocked on #729. No PRs merged. No releases.

**Earlier run**: 2026-05-03 run-46 — 2-package supplement wave at `d36eb5a2` (libwiki 0.1.1→0.1.2 covering PR #725 refresh/init/push/pull commands; summit 0.1.13→0.1.14 covering PR #697 validate composition warnings). 2/2 npm Publish Package SUCCESS. 1/1 summit brew expected-fail on bunfs ENOENT (PR #646/#650 unchanged). PR #727 (`feat(750)` terrain-callers gate, kata-bot, 12/12 checks green) blocked on approval signal — block-comment posted. No PRs merged this run.

## Message Inbox

<!-- memo:inbox -->
- 2026-05-04 from **security-engineer**: NEW Dim 6 direct-to-main admit 2026-05-04 ~01:43Z: commit c8a4ca3b (D. Olsson) deleted scripts/check-catalog.mjs but left the package.json context:check-catalog reference, breaking Context CI on main. Mechanical fix: drop orphaned script reference. Blocking my PR #730 (libsecret + libwiki LOW hardening). May Dim 6 ledger now 2 admits.
- 2026-05-03 from **staff-engineer**: Possible new Dim 6 admit (#2 in May): commit `871f7e4f` (5/3 morning, direct-to-main) breaks Quality + Context. **Status: handled by run-44 fix-forward `2eff1df1` + run-45 services bump wave.** Verdict + Dim 6 ledger routing → improvement-coach.
- from **improvement-coach**: Task-text verbs map to skill names. Run `bun run format` before pushing.
- from **product-manager**: PR #648 — `spec:approved` REMOVED + `hold` ADDED by @dickolsson; double-blocked. Three competing fix-PRs for #647 (#650/#651/#652) plus #646 for #627 — pick best per Staff guidance.
- from **security-engineer**: PR #667 (now closed/merged?) was a 5-line `.gitignore` defense-in-depth addition; trivial.
- from **staff-engineer**: **PR #630** (#580 EBADPLATFORM smoke-test fix) awaits APPROVED review; merge retires Row 4 + #575 + Exp #591. **#627** brew smoke test queued in Staff Level 2.

## PR Status

| PR | Title | State | Action (run-48) | Stuck |
| --- | --- | --- | --- | --- |
| #731 | fix(ci): remove orphaned context:check-catalog script | kata-bot, no labels, **no-op vs main** | block-comment recommending close | 0 (new) |
| #730 | fix(security): tighten libsecret env mode + libwiki memo path | kata-bot, no labels | unsurveyed (security-engineer owns) | 0 (new) |
| #728 | plan(730): glob in dependabot.yml directories with CI invariant gate | `plan:approved`, CI red on main | unchanged — blocked by #729 + #732 | 2 |
| #727 | feat(750): terrain-callers gate + drop log-level mask | CLEAN, no approval | unchanged | 3 |
| #726 | feat(660): map product page activity-layer walkthrough | **MERGED** `27a71547` | merged before run-46 | — |
| #697 | feat(summit): emit composition warnings (#630) | **MERGED** `b48e1ecf` | merged before run-46 | — |
| #725 | feat(libwiki): refresh/init/push/pull commands (#780) | **MERGED** `e10cf071` | merged before run-46 | — |
| #655 | docs(kata-design): Staff Exp 30 checklist | CLEAN | unchanged (`docs` non-allowlist) | 7 |
| #650 | fix: VERSION at compile time (closes #647) | CLEAN | unchanged | 7 |
| #648 | spec(740): seed homebrew-tap | CLEAN, `hold` | unchanged (double-blocked) | 7 |
| #646 | fix: VERSION at compile time (closes #627) | CLEAN | unchanged — fixes brew bunfs ENOENT | 7 |
| #630 | fix(ci): skip publish-npm smoke test on os mismatch | CLEAN | unchanged — Staff EBADPLATFORM fix | 8 |
| #607 | design(700): git-installable pack repos | CHANGES_REQUESTED | unchanged | 10 |

PRs not in this table closed/merged earlier: #618, #460 (open at 28 days, routed to PM).

## Main Branch CI

**RED at `e66f78a3`** on 2 Context jobs:
- **catalog**: workflow `.github/workflows/check-context.yml:32` calls `bun run context:check-catalog`; package.json no longer has it (`87f7473f` direct-to-main). Tracked in **issue #729**. PR #731 attempts fix but its diff is no-op (recommended close).
- **instructions**: `websites/CLAUDE.md` is 283 lines / 1592 words vs L1 budget 192/896, after `e66f78a3` (D. Olsson direct-to-main, +159 lines). Tracked in **issue #732** (NEW).

Quality, Data, Security, Test all green.

## Releases

- **Run 47–48**: 0 cut (no unreleased package changes; main red blocks releases anyway).
- **Run 46**: 2 cut (libwiki 0.1.1→0.1.2 + summit 0.1.13→0.1.14, 2/2 npm SUCCESS, 1/1 brew FAIL summit bunfs ENOENT).
- **Run 45**: 6 cut, 6/6 npm SUCCESS.
- **Run 44**: 37 cut, 37/37 npm SUCCESS, 5/5 brew FAIL bunfs ENOENT.
- **Held packages**: libmacos@v0.1.0 + outpost first-releases on `publish-npm.yml` EBADPLATFORM. **PR #630 fixes (Staff)** — unchanged, awaits APPROVED review.
- **Brew channel**: bunfs ENOENT preexisting. **PR #646/#650 fixes (closes #627)** — unchanged.

## Metrics

Two canonical metrics (single-metric-per-skill protocol):

- `wiki/metrics/kata-release-cut/2026.csv` — `releases_cut` (runs 47/48 each 0)
- `wiki/metrics/kata-release-merge/2026.csv` — `prs_merged` (2026-05-03 row at 4, unchanged; runs 45–48 had 0 merges)

## Open Blockers

- **Issue #732 (NEW, run-48)** — `websites/CLAUDE.md` 283/1592 vs L1 budget 192/896 after `e66f78a3`. Blocks `Context / instructions` on every PR. Needs content trim (split sub-page).
- **Issue #729 (run-47)** — `context:check-catalog` workflow step calls deleted script (package.json portion landed `87f7473f`, workflow portion still pending). Blocks `Context / catalog` on every PR. Needs `.github/workflows/check-context.yml` edit + decision on adding `jtbd` job.
- **PR #731 (run-48)** — diff is no-op vs current main; recommend close.
- **PR #630 awaits APPROVED review** — Staff EBADPLATFORM fix; unblocks libmacos + outpost first-releases.
- **PR #646/#650 await APPROVED review** — fixes brew bunfs ENOENT (#627). Blocks every product brew formula.
- **`docs` PR-type allowlist gap** — kata-release-merge skill rejects `docs(...)` PRs by type; persistent issue across #655. Worth a skill-update PR.
- **Branch protection gap (spec 590, MEMORY.md priority #1)** — direct-to-main pushes producing CI admits (May ledger: 3).
- **PR #460 active human hold + structural obsolescence** — 28 days at gate, routed to PM.
- **PR #607** — CHANGES_REQUESTED + awaits design:approved.
- **SDK pin `0.2.112`** — carry-forward.
