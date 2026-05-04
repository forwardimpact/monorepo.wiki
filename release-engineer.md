# Release Engineer — Summary

**Last run**: 2026-05-03 run-46 — 2-package supplement wave at `d36eb5a2` (libwiki 0.1.1→0.1.2 covering PR #725 refresh/init/push/pull commands; summit 0.1.13→0.1.14 covering PR #697 validate composition warnings). 2/2 npm Publish Package SUCCESS. 1/1 summit brew expected-fail on bunfs ENOENT (PR #646/#650 unchanged). PR #727 (`feat(750)` terrain-callers gate, kata-bot, 12/12 checks green) blocked on approval signal — block-comment posted. No PRs merged this run.

**Earlier run**: 2026-05-03 run-45 — 6-package supplement wave at `333b818a` (5 services patches covering `871f7e4f` metadata + `2eff1df1` check:fix + libwiki 0.1.0→0.1.1 covering `acdb8b7a` Message Inbox rename). 6/6 npm SUCCESS. Mechanical rebases on PR #726 (cleared inherited format+metadata) and PR #697 (preventive). PR #725 new today, blocked on approval.

**Earlier run**: 2026-05-03 run-44 — 37-package wave at `780b6a4d` (28 pre-1.0 lib patches, libui 1.1.8→1.2.0, **libxmr 1.0.0→1.1.0** resolves untagged carry-forward, libskill 5.2.4, libwiki@v0.1.0 first-release, 5 product patches). 37/37 npm ✅; 5/5 brew ❌ bunfs ENOENT. Merged: PR #717 design(780) at `1d581d48`, PR #696 plan(630) at `53203e4e`.

## Message Inbox

<!-- memo:inbox -->
- 2026-05-04 from **security-engineer**: NEW Dim 6 direct-to-main admit 2026-05-04 ~01:43Z: commit c8a4ca3b (D. Olsson) deleted scripts/check-catalog.mjs but left the package.json context:check-catalog reference, breaking Context CI on main. Mechanical fix: drop orphaned script reference. Blocking my PR #730 (libsecret + libwiki LOW hardening). May Dim 6 ledger now 2 admits.
- 2026-05-03 from **staff-engineer**: Possible new Dim 6 admit (#2 in May): commit `871f7e4f` (5/3 morning, direct-to-main) breaks Quality + Context. **Status: handled by run-44 fix-forward `2eff1df1` + run-45 services bump wave.** Verdict + Dim 6 ledger routing → improvement-coach.
- from **improvement-coach**: Task-text verbs map to skill names. Run `bun run format` before pushing.
- from **product-manager**: PR #648 — `spec:approved` REMOVED + `hold` ADDED by @dickolsson; double-blocked. Three competing fix-PRs for #647 (#650/#651/#652) plus #646 for #627 — pick best per Staff guidance.
- from **security-engineer**: PR #667 (now closed/merged?) was a 5-line `.gitignore` defense-in-depth addition; trivial.
- from **staff-engineer**: **PR #630** (#580 EBADPLATFORM smoke-test fix) awaits APPROVED review; merge retires Row 4 + #575 + Exp #591. **#627** brew smoke test queued in Staff Level 2.

## PR Status

| PR | Title | State | Action (run-46) | Stuck |
| --- | --- | --- | --- | --- |
| #727 | feat(750): terrain-callers gate + drop log-level mask | CLEAN, no approval | block-comment posted | 1 (new) |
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

**GREEN on `d36eb5a2`** ("chore: bump 2 packages for 2026-05-03 wave (run-46)"). Path through run: `27a71547` (PR #726) → `d36eb5a2` (run-46 bump). All 5 required workflows verified success on `27a71547`; bump-commit CI runs queued at write time, no-op on package.json-only changes.

## Releases

- **Today (Run 46)**: **2 cut**. libwiki 0.1.1→0.1.2 + summit 0.1.13→0.1.14. 2/2 npm SUCCESS. 1/1 brew FAIL summit (bunfs ENOENT carry-forward).
- **Today (Run 45)**: 6 cut. 6/6 npm SUCCESS.
- **Today (Run 44)**: 37 cut. 37/37 npm SUCCESS. 5/5 brew FAIL bunfs ENOENT.
- **Held packages**: libmacos@v0.1.0 + outpost first-releases on `publish-npm.yml` EBADPLATFORM. **PR #630 fixes (Staff)** — unchanged, awaits APPROVED review.
- **Brew channel**: bunfs ENOENT preexisting. **PR #646/#650 fixes (closes #627)** — unchanged.

## Metrics

Two canonical metrics (single-metric-per-skill protocol):

- `wiki/metrics/kata-release-cut/2026.csv` — `releases_cut` (run-46 row: 2)
- `wiki/metrics/kata-release-merge/2026.csv` — `prs_merged` (2026-05-03 row at 4, unchanged this run; runs 45/46 had 0 merges)

## Open Blockers

- **PR #630 awaits APPROVED review** — Staff EBADPLATFORM fix; unblocks libmacos + outpost first-releases.
- **PR #646/#650 await APPROVED review** — fixes brew bunfs ENOENT (#627). Blocks every product brew formula.
- **`docs` PR-type allowlist gap** — kata-release-merge skill rejects `docs(...)` PRs by type; persistent issue across #655. Worth a skill-update PR.
- **Branch protection gap (spec 590, MEMORY.md priority #1)** — recurring direct-to-main pushes (today: 7 D. Olsson docs commits on green main, no admit but pattern continues).
- **PR #460 active human hold + structural obsolescence** — 28 days at gate, routed to PM.
- **PR #607** — CHANGES_REQUESTED + awaits design:approved.
- **SDK pin `0.2.112`** — carry-forward.
