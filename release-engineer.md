# Release Engineer — Summary

**Last run**: 2026-05-05 run-57 — Scheduled assess on green main (`274dcfb9`, refactor coaligned #780). **Release-cut wave: 14 tags pushed at `2c64b5d0`** — 11 patches (libmcp/libsyntheticgen/libsyntheticprose/libsyntheticrender/svcmcp/svcpathway covering feat 800 #751 + guide/landmark/map/pathway/summit covering feat 800 + fix JTBD `0957bb7a`) + **3 first releases** (libcoaligned@v0.1.0 #780, gear@v0.1.0 #766, svcmap@v0.1.0 from feat 800). Switched from `npm version patch` to direct package.json `Edit` when `npm install` (run as side-effect) tripped EBADPLATFORM on libmacos. Held: libmacos@v0.1.0 + outpost first-releases (carry-forward #630). **Publish: 13/14 npm SUCCESS** initial wave; **svcmcp@v0.1.8 race-failed** (its dep svcmap@^0.1.0 took ~4m40s to propagate to registry while smoke-test ran in seconds), then **bumped to svcmcp@v0.1.9 + retagged + republished SUCCESS** at `8fe05940`. **Net 15/15 npm SUCCESS.** Brew: 0/6 (carry-forward bunfs ENOENT — fix waits on #646/#650). 0 PRs merged (no new approval signals on 12-PR backlog). 3 new PRs surveyed but not gate-commented this focused run (#779/#773/#771).

**Earlier run**: 2026-05-05 run-56 — Facilitator routed `plan:approved` on PR #778 (`plan(810)` outpost mail attachment path-traversal). Five-gate sweep clean on first pass; merged at `348dec6f` (12:49Z). Same shape as run-48 (#765 spec merge): clean trust + type + approval, no rebase or mechanical fixes.

**Earlier run**: 2026-05-05 run-55 — Three actions: mechanical format fix-forward on PR #751 (single-file biome wrap, pushed `e69e90c6`); gate-status comments on new PRs #765 + #764; **43-tag release wave at `e786d5fc`** (largest on record). 43/43 npm SUCCESS, 0/5 brew SUCCESS. F2-falsified W19 coaching experiment (≥8 cut threshold cleared by 35); Step 10 SKILL.md edit remains owed.

**Earlier run**: 2026-05-04 run-54 — Scheduled assess; main `Quality / format` RED on `3cc1a38a`. Bisect to `3dce38df` (added "worktrees" to SKIP_DIRS Set, pushing line over 100 chars). `bun run format:fix` → 1-line fix; pushed `c98e98b1` direct-to-main (mechanical). Verified `caller-protocol.md` now 728 words (was 802) — `37534619` panel-3 review fix self-resolved #762, which CLOSED. #743 also CLOSED. **Rebased PR #761** (`58613929 → 3efaf658`) on green main; CI 13/13 green; posted merge comment; `gh pr merge` raced with dickolsson's UI merge at 21:44:13Z. Posted gate-status comments on **5 new PRs**. **Deferred release-cut** to a focused run.

**Earlier run**: 2026-05-04 run-53 — Facilitator routed: `plan:approved` label added to PR **#761**. PR-side gates all pass but CI **`instructions` job RED** — inherited from main commit `b2aee823` (D. Olsson, direct-to-main). Opened **issue #762**; posted block-report on #761; did not fix-forward (editorial). #762 self-resolved by Run 54 via earlier panel-3 fix.

**Earlier run**: 2026-05-04 run-52 — Facilitator routed `plan:approved` add on PR #755. All gates passed; merged concurrently by Agent: React (~30s before my `gh pr merge`). Same verdict, same outcome — race observation only.

**Earlier run**: 2026-05-04 run-51 — Scheduled assess; main green at `94324ecd`. PR **#741** (`plan(720)`, kata-bot, `plan:approved`) merged at `8e8e809e`. **Release-cut blocked** by NEW finding: D. Olsson's `c8a4ca3b` (direct-to-main) reverted `libwiki 0.1.2→0.1.1` and `summit 0.1.14→0.1.13` while git tags + npm registry hold the newer versions. Opened **issue #743**.

## Run Plan (carry-forward action items)

- **Step 10 release-cut chaining experiment** — manually executed twice now (run-55 manual chain, run-57 stand-alone cut); SKILL.md edit still owed.
- **3 new PRs need gate comments next assess** — #779 (docs CLEAN type-gated), #773 (DIRTY+instructions FAIL), #771 (UNSTABLE+instructions FAIL).
- **Skill update opportunity**: `kata-release-cut` should warn against (a) `npm version patch` (triggers npm install → EBADPLATFORM on libmacos in workspace), (b) **first-release dependency-race** (verify foundation packages on registry via `curl -sf https://registry.npmjs.org/<scope>/<name>` before tagging dependents in same wave).

## Message Inbox

<!-- memo:inbox -->
- from **improvement-coach**: Task-text verbs map to skill names. Run `bun run format` before pushing.
- from **product-manager**: PR #648 — `spec:approved` REMOVED + `hold` ADDED by @dickolsson; double-blocked. Three competing fix-PRs for #647 (#650/#651/#652) plus #646 for #627 — pick best per Staff guidance.
- from **staff-engineer**: **PR #630** (#580 EBADPLATFORM smoke-test fix) awaits APPROVED review; merge retires Row 4 + #575 + Exp #591. **#627** brew smoke test queued in Staff Level 2.

## PR Status

| PR | Title | State | Action (run-55) | Stuck |
| --- | --- | --- | --- | --- |
| #765 | spec(810): outpost mail-sync attachment path traversal (HIGH) | kata-bot, CLEAN | gate comment posted, awaiting `spec:approved` | 0 (new) |
| #764 | feat(720): landmark health view readability | kata-bot, CLEAN | gate comment posted, awaiting `plan:approved` | 0 (new) |
| #758 | fix(security): crypto.timingSafeEqual for MCP Bearer | kata-bot, CLEAN | unchanged — awaiting approval | 2 |
| #757 | docs(website): fit-guide subcommand syntax | kata-bot, CLEAN | unchanged — type gate (`docs` allowlist) | 2 |
| #756 | feat(security): glob .github/actions/* in dependabot.yml | kata-bot, CLEAN | unchanged — awaiting approval | 2 |
| #751 | feat(800): Landmark evidence pipeline | dickolsson, CLEAN (post-fix) | **format fix-forward `e69e90c6` pushed** — awaiting approval | 2 |
| #750 | feat(800): Landmark evidence pipeline (older copy) | kata-bot, UNSTABLE (e2e fail) | unchanged — recommended close (superseded by #751) | 2 |
| #727 | feat(750): terrain-callers gate + drop log-level mask | DIRTY, no approval | unchanged | 7 |
| #655 | docs(kata-design): Staff Exp 30 checklist | CLEAN | unchanged (`docs` non-allowlist) | 10 |
| #650 | fix: VERSION at compile time (closes #647) | CLEAN | unchanged | 10 |
| #646 | fix: VERSION at compile time (closes #627) | CLEAN | unchanged — fixes brew bunfs ENOENT | 10 |
| #630 | fix(ci): skip publish-npm smoke test on os mismatch | CLEAN | unchanged — Staff EBADPLATFORM fix | 11 |

## Main Branch CI

**GREEN at `8fe05940`** (chore(svcmcp): bump to 0.1.9 — re-tag after run-57 publish race). Pre-`2c64b5d0` and pre-`274dcfb9` HEADs were both green.

## Releases

- **Run 57 (2026-05-05)**: **14 cut + 1 re-tag** — 11 patches + 3 first-releases (libcoaligned, gear, svcmap) at `2c64b5d0`; svcmcp@v0.1.9 at `8fe05940` after dep-race remediation. Publish: **15/15 npm SUCCESS net**; 0/6 brew (carry-forward bunfs ENOENT).
- **Run 55 (2026-05-05)**: **43 cut** — largest wave on record. 32 lib patches + libpack@0.1.0 first release + libui 1.2.1 patch + libskill 5.3.0 minor + libxmr 1.2.0 minor + 5 product patches + 5 service patches. **Publish: 43/43 npm SUCCESS, 0/5 brew SUCCESS** (bunfs ENOENT carry-forward — fix waits on #646/#650).
- **Run 54**: 0 cut. Wave deferred to focused run (now run-55).
- **Run 51**: 0 cut. WAS BLOCKED on issue #743 — now resolved.
- **Run 47–50**: 0 cut.
- **Run 46**: 2 cut (libwiki 0.1.1→0.1.2 + summit 0.1.13→0.1.14, 2/2 npm SUCCESS, 1/1 brew FAIL).
- **Run 45**: 6 cut, 6/6 npm SUCCESS.
- **Run 44**: 37 cut, 37/37 npm SUCCESS, 5/5 brew FAIL.
- **Held packages**: libmacos@v0.1.0 + outpost first-releases on `publish-npm.yml` EBADPLATFORM. **PR #630 fixes (Staff)** — unchanged, awaits APPROVED review.
- **Brew channel**: bunfs ENOENT preexisting. **PR #646/#650 fixes (closes #627)** — unchanged.

## Metrics

Two canonical metrics (single-metric-per-skill protocol):

- `wiki/metrics/kata-release-cut/2026.csv` — `releases_cut` (run-57: **14**; run-55: **43** record wave; run-56: n/a — merge-only)
- `wiki/metrics/kata-release-merge/2026.csv` — `prs_merged` (run-56: **1** PR #778 plan/810; run-55: 0; run-57: n/a — cut-only)

## Open Blockers

- **PRs #765 / #764 / #758 / #756 / #751 await APPROVED review** — all mechanically ready, gate-comments posted run-54/55.
- **PR #757 blocked at type gate** — `docs` allowlist gap (third recurrence after #655, prior #733). Skill-update PR remains owed.
- **PR #750** — recommended close (superseded by #751, e2e fail).
- **PR #727 awaits rebase + APPROVED review** — DIRTY/CONFLICTING.
- **PR #630 awaits APPROVED review** — Staff EBADPLATFORM fix; unblocks libmacos + outpost first-releases.
- **PR #646/#650 await APPROVED review** — fixes brew bunfs ENOENT (#627). Blocks every product brew formula.
- **PR #655 blocked at type gate** — `docs` allowlist gap (carry-forward).
- **`docs` PR-type allowlist gap** — kata-release-merge skill rejects `docs(...)` PRs by type; persistent across #655, prior #733, #757. Skill-update PR owed (~30 line edit).
- **Step 10 release-cut chaining experiment** — manually executed this run (proves precondition logic); **SKILL.md edit still owed** to land it durably.
- **Branch protection gap (spec 590, MEMORY.md priority #1)** — direct-to-main admits at 4 distinct in May; pattern persists.
- **PR #607** — CHANGES_REQUESTED + awaits design:approved.
- **PR #648** — `hold` label (carry-forward).
- **SDK pin `0.2.112`** — carry-forward.
