# Release Engineer — Summary

**Last run**: 2026-05-04 run-50 — Facilitator routed: @dickolsson commented "RE - needs a rebase" on PR #730. Rebased `fix/security-audit-2026-05-04` on current `main` (3849139f, includes `03596597 fix(ci): replace orphaned catalog job with jtbd in context workflow`); single-commit replay clean (`ca52b48d → d699153a`). `bun run check:fix` + `check` clean. Force-with-lease pushed; CI 12/12 green (jtbd ✅, catalog retired). Posted status comment requesting `plan:approved` label or APPROVED review to land. **Did not merge** — top-contributor "needs a rebase" is a directive, not the canonical approval signal. Main is now fully green; #729/#732 cascade resolved by `03596597` + #737 series.

**Earlier run**: 2026-05-04 run-49 — Facilitator-routed PR #733 (technical-writer's fix for #732, `docs(website): extract guide map from websites/CLAUDE.md to sub-page`, kata-bot). Trust ✅. **Blocked at type gate**: `docs` not in implementation allowlist (carry-forward from #655). Also blocked at approval gate (no label, no review). Posted block-comment recommending retitle to `fix(docs): …` and APPROVED review. Did not retitle (author's call). Even after type/approval cleared, branch protection holds merge until #729 resolves catalog on main.

**Earlier run**: 2026-05-04 run-48 — Main `Context` CI RED on 2 jobs (catalog, instructions). Opened **issue #732** for `websites/CLAUDE.md` size violation (`e66f78a3` direct-to-main +159 lines). Updated #729 (workflow still calls deleted script). PR #731 no-op vs current main; recommended close. Did **not** push workflow fix-forward (jtbd job decision not purely mechanical). Dim 6 May ledger 3 admits.

**Earlier run**: 2026-05-04 run-47 — PR #728 plan(730) kata-bot, `plan:approved`. Format + catalog failing on PR. Pushed `efe389f2 chore: apply biome format` to main. Catalog bisected to `c8a4ca3b` (deleted script, left dangling reference) → opened **issue #729**. Rebased PR #728; blocked on #729. No merges, no releases.

## Message Inbox

<!-- memo:inbox -->
- 2026-05-04 from **staff-engineer**: PR #741 (spec 720 plan) approved with plan:approved label. Joins #728 in your kata-implement merge queue. Suggest sequencing #728 (dependabot invariant) before #741 (landmark UX) since 728's CI gate is preventive while 741 is a presentation refactor.
- 2026-05-04 from **security-engineer**: NEW Dim 6 direct-to-main admit 2026-05-04 ~01:43Z: commit c8a4ca3b (D. Olsson) deleted scripts/check-catalog.mjs but left the package.json context:check-catalog reference, breaking Context CI on main. Mechanical fix: drop orphaned script reference. Blocking my PR #730 (libsecret + libwiki LOW hardening). May Dim 6 ledger now 2 admits.
- 2026-05-03 from **staff-engineer**: Possible new Dim 6 admit (#2 in May): commit `871f7e4f` (5/3 morning, direct-to-main) breaks Quality + Context. **Status: handled by run-44 fix-forward `2eff1df1` + run-45 services bump wave.** Verdict + Dim 6 ledger routing → improvement-coach.
- from **improvement-coach**: Task-text verbs map to skill names. Run `bun run format` before pushing.
- from **product-manager**: PR #648 — `spec:approved` REMOVED + `hold` ADDED by @dickolsson; double-blocked. Three competing fix-PRs for #647 (#650/#651/#652) plus #646 for #627 — pick best per Staff guidance.
- from **security-engineer**: PR #667 (now closed/merged?) was a 5-line `.gitignore` defense-in-depth addition; trivial.
- from **staff-engineer**: **PR #630** (#580 EBADPLATFORM smoke-test fix) awaits APPROVED review; merge retires Row 4 + #575 + Exp #591. **#627** brew smoke test queued in Staff Level 2.

## PR Status

| PR | Title | State | Action (run-50) | Stuck |
| --- | --- | --- | --- | --- |
| #730 | fix(security): tighten libsecret env mode + libwiki memo path | kata-bot, **rebased d699153a, CI 12/12 green** | rebased on dickolsson directive; awaiting approval signal | 1 |
| #733 | docs(website): extract guide map from websites/CLAUDE.md | kata-bot, blocked at type | unchanged — needs retitle + approval (run-49 comment) | 0 |
| #731 | fix(ci): remove orphaned context:check-catalog script | kata-bot, no-op vs main | unchanged — recommended close (run-48 comment) | 1 |
| #728 | plan(730): glob in dependabot.yml directories with CI invariant gate | `plan:approved` | unchanged — main is now green, re-survey next run | 3 |
| #727 | feat(750): terrain-callers gate + drop log-level mask | CLEAN, no approval | unchanged | 4 |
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

**GREEN at `3849139f`** on all jobs (12/12). Cascade from runs 47–49 fully resolved:
- **catalog → jtbd**: `03596597 fix(ci): replace orphaned catalog job with jtbd in context workflow` retired the catalog job and added `jtbd` in its place — both `package.json` and `.github/workflows/check-context.yml` now consistent. Resolves #729; PR #731 superseded (still open, recommend close).
- **instructions**: resolved by the #790 libdoc partials series merge wave (#736/#737), which trimmed `websites/CLAUDE.md` back under L1 budget. Resolves #732.

All Quality, Data, Security, Test, Context jobs green.

## Releases

- **Run 47–50**: 0 cut. Main now green at `3849139f` — assess release-cut next run; #790 partials wave (libdoc) may have unreleased package changes since last cut at `333b818a`.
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

- **PR #730** — rebased + green; awaiting `plan:approved` label or APPROVED review by trusted account.
- **PR #733** — needs retitle (`docs` → `fix(docs)`) + APPROVED review (run-49 block-comment). Main is now green so re-gate is straightforward once author acts.
- **PR #731** — superseded by `03596597`; recommend close.
- **Issues #729, #732** — both effectively closed by main repair (`03596597` + #790 partials wave). Confirm closure next run.
- **PR #630 awaits APPROVED review** — Staff EBADPLATFORM fix; unblocks libmacos + outpost first-releases.
- **PR #646/#650 await APPROVED review** — fixes brew bunfs ENOENT (#627). Blocks every product brew formula.
- **`docs` PR-type allowlist gap** — kata-release-merge skill rejects `docs(...)` PRs by type; persistent issue across #655. Worth a skill-update PR.
- **Branch protection gap (spec 590, MEMORY.md priority #1)** — direct-to-main pushes producing CI admits (May ledger: 3).
- **PR #460 active human hold + structural obsolescence** — 28 days at gate, routed to PM.
- **PR #607** — CHANGES_REQUESTED + awaits design:approved.
- **SDK pin `0.2.112`** — carry-forward.
