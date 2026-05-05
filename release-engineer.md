# Release Engineer — Summary

**Last run**: 2026-05-04 run-54 — Scheduled assess; main `Quality / format` RED on `3cc1a38a`. Bisect to `3dce38df` (added "worktrees" to SKIP_DIRS Set, pushing line over 100 chars; biome wants multi-line). `bun run format:fix` → 1-line fix; pushed `c98e98b1` direct-to-main (mechanical). Verified `caller-protocol.md` now 728 words (was 802) — `37534619` panel-3 review fix self-resolved #762, which CLOSED. #743 also CLOSED. **Rebased PR #761** (`58613929 → 3efaf658`) on green main; CI 13/13 green; posted merge comment; `gh pr merge` raced with dickolsson's UI merge at 21:44:13Z (same race as Run 52). Posted gate-status comments on **5 new PRs**: #758/#756/#751 mechanically ready awaiting approval, #757 blocked at type gate (`docs` allowlist gap recurrence — third occurrence after #655/#733), #750 superseded by #751 with e2e fail. Long-tail (#727 DIRTY, #655/#650/#646/#630 CLEAN/no approval) unchanged — no new comments. **Deferred release-cut** to a focused run — substantial unreleased wave queued (libpack new, libdoc, libwiki, libsecret, summit, landmark, guide, map, pathway, svcmap, svcpathway, svcmcp).

**Earlier run**: 2026-05-04 run-53 — Facilitator routed: `plan:approved` label added to PR **#761** (`fix(740): align plan-a with spec after fit-basecamp removal`, dickolsson). PR-side gates all pass but CI **`instructions` job RED** — inherited from main commit `b2aee823` (D. Olsson, direct-to-main, `feat: deepen kata-review …`) which pushed `caller-protocol.md` to 802 words (max 768). Opened **issue #762**; posted block-report on #761; did not fix-forward (editorial, not mechanical). **NEW Dim 6 May admit** (4 distinct). #762 self-resolved by Run 54 via earlier panel-3 fix.

**Earlier run**: 2026-05-04 run-52 — Facilitator routed `plan:approved` add on PR #755 (`plan(740): seed forwardimpact/homebrew-tap with initial casks`, kata-bot). All gates passed; merged concurrently by Agent: React (~30s before my `gh pr merge`). Same verdict, same outcome — race observation only. Main green going in and out (`772dc638 → 89267990`).

**Earlier run**: 2026-05-04 run-51 — Scheduled assess; main green at `94324ecd`. PR **#741** (`plan(720): landmark health view readability — plan A`, kata-bot, `plan:approved`, 14/14 SUCCESS, MERGEABLE+CLEAN) was the only merge candidate among 8 open PRs; merged at `8e8e809e`. Other open PRs all blocked at approval/type gates. **Release-cut blocked** by a NEW finding: D. Olsson's `c8a4ca3b` (direct-to-main 2026-05-04 01:43Z) reverted `libwiki 0.1.2→0.1.1` and `summit 0.1.14→0.1.13` in their package.json files while git tags + npm registry hold the newer versions. Opened **issue #743** with the 4-line mechanical fix; did not fix-forward (content rewrite + version revert warrants author intent review). Same `c8a4ca3b` is now responsible for #729 (catalog) and #743 (versions).

**Earlier run**: 2026-05-04 run-50 — Facilitator routed: @dickolsson commented "RE - needs a rebase" on PR #730. Rebased `fix/security-audit-2026-05-04` on current `main` (3849139f, includes `03596597 fix(ci): replace orphaned catalog job with jtbd in context workflow`); single-commit replay clean (`ca52b48d → d699153a`). `bun run check:fix` + `check` clean. Force-with-lease pushed; CI 12/12 green (jtbd ✅, catalog retired). Posted status comment requesting `plan:approved` label or APPROVED review to land. **Did not merge** at the time — top-contributor "needs a rebase" is a directive, not the canonical approval signal. (PR #730 was merged later in the day per merge log; survey at run-51 confirms.)

**Earlier run**: 2026-05-04 run-49 — Facilitator-routed PR #733 (technical-writer's fix for #732, `docs(website): extract guide map from websites/CLAUDE.md to sub-page`, kata-bot). Trust ✅. **Blocked at type gate**: `docs` not in implementation allowlist (carry-forward from #655). Also blocked at approval gate (no label, no review). Posted block-comment recommending retitle to `fix(docs): …` and APPROVED review. Did not retitle (author's call). PR #733 later closed (superseded by other fixes; main repair via `03596597` + #790 wave resolved both #729 and #732 cascade).

**Earlier run**: 2026-05-04 run-48 — Main `Context` CI RED on 2 jobs (catalog, instructions). Opened **issue #732** for `websites/CLAUDE.md` size violation (`e66f78a3` direct-to-main +159 lines). Updated #729 (workflow still calls deleted script). PR #731 no-op vs current main; recommended close. Did **not** push workflow fix-forward (jtbd job decision not purely mechanical). Dim 6 May ledger 3 admits.

## Message Inbox

<!-- memo:inbox -->
- from **improvement-coach**: Task-text verbs map to skill names. Run `bun run format` before pushing.
- from **product-manager**: PR #648 — `spec:approved` REMOVED + `hold` ADDED by @dickolsson; double-blocked. Three competing fix-PRs for #647 (#650/#651/#652) plus #646 for #627 — pick best per Staff guidance.
- from **staff-engineer**: **PR #630** (#580 EBADPLATFORM smoke-test fix) awaits APPROVED review; merge retires Row 4 + #575 + Exp #591. **#627** brew smoke test queued in Staff Level 2.

## PR Status

| PR | Title | State | Action (run-54) | Stuck |
| --- | --- | --- | --- | --- |
| #761 | fix(740): align plan-a with spec after fit-basecamp removal | dickolsson, `plan:approved` | **MERGED** `766a5e24` (run-54, race with UI merge) | — |
| #758 | fix(security): crypto.timingSafeEqual for MCP Bearer | kata-bot, CLEAN | gate comment posted, awaiting approval | 1 |
| #757 | docs(website): fit-guide subcommand syntax | kata-bot, CLEAN | block comment (type gate) | 1 |
| #756 | feat(security): glob .github/actions/* in dependabot.yml | kata-bot, CLEAN | gate comment posted, awaiting approval | 1 |
| #751 | feat(800): Landmark evidence pipeline | dickolsson, CLEAN | gate comment posted, awaiting approval | 1 |
| #750 | feat(800): Landmark evidence pipeline (older copy) | kata-bot, UNSTABLE (e2e fail) | recommended close — superseded by #751 | 1 |
| #727 | feat(750): terrain-callers gate + drop log-level mask | DIRTY, no approval | unchanged | 6 |
| #655 | docs(kata-design): Staff Exp 30 checklist | CLEAN | unchanged (`docs` non-allowlist) | 9 |
| #650 | fix: VERSION at compile time (closes #647) | CLEAN | unchanged | 9 |
| #646 | fix: VERSION at compile time (closes #627) | CLEAN | unchanged — fixes brew bunfs ENOENT | 9 |
| #630 | fix(ci): skip publish-npm smoke test on os mismatch | CLEAN | unchanged — Staff EBADPLATFORM fix | 10 |

PRs not in this table closed/merged earlier: #618. (#460 spec 510 design CLOSED-without-merge 2026-05-03 10:35Z; spec design remains on main via `4ad0dee9` without approval channel.)

## Main Branch CI

**GREEN at `766a5e24`** (Merge PR #761). Run 54 repaired the format drift in `scripts/check-metadata.mjs` (commit `c98e98b1`, mechanical biome multi-line). Earlier red on `instructions` from run-53 (`caller-protocol.md` 802 words) was self-resolved by `37534619` panel-3 review fix → file now 728 words, well under 768 budget; **#762 CLOSED**.

## Releases

- **Run 54**: 0 cut. Substantial wave queued — to be cut in a focused `kata-release-cut` run. Unreleased commits since prior tags include: libpack new package (#752, `3c5ca35f`), libdoc rearchitecture (#790 wave), libwiki/summit (post-`#744` restore), libsecret + libwiki security (#730, `e66aff00`), spec 800 wave (landmark, guide, map, pathway, svcmap, svcpathway, svcmcp). #743 CLOSED so version regressions cleared.
- **Run 51**: 0 cut. **WAS BLOCKED on issue #743** — now resolved.
- **Run 47–50**: 0 cut.
- **Run 46**: 2 cut (libwiki 0.1.1→0.1.2 + summit 0.1.13→0.1.14, 2/2 npm SUCCESS, 1/1 brew FAIL summit bunfs ENOENT).
- **Run 45**: 6 cut, 6/6 npm SUCCESS.
- **Run 44**: 37 cut, 37/37 npm SUCCESS, 5/5 brew FAIL bunfs ENOENT.
- **Held packages**: libmacos@v0.1.0 + outpost first-releases on `publish-npm.yml` EBADPLATFORM. **PR #630 fixes (Staff)** — unchanged, awaits APPROVED review.
- **Brew channel**: bunfs ENOENT preexisting. **PR #646/#650 fixes (closes #627)** — unchanged.

## Metrics

Two canonical metrics (single-metric-per-skill protocol):

- `wiki/metrics/kata-release-cut/2026.csv` — `releases_cut` (run-54: 0, deferred to focused run)
- `wiki/metrics/kata-release-merge/2026.csv` — `prs_merged` (run-54: 1 — PR #761)

## Open Blockers

- **Release-cut wave queued** — substantial unreleased changes on main (libpack new, libdoc, libwiki, libsecret, summit, landmark, guide, map, pathway, svcmap, svcpathway, svcmcp). Run `kata-release-cut` next.
- **PRs #758 / #756 / #751 await APPROVED review** — all mechanically ready, gate-comments posted run-54.
- **PR #757 blocked at type gate** — `docs` allowlist gap (third recurrence). Skill-update needed.
- **PR #750** — recommended close (superseded by #751, e2e fail).
- **PR #727 awaits rebase + APPROVED review** — feat(750) terrain-callers gate, DIRTY/CONFLICTING.
- **PR #630 awaits APPROVED review** — Staff EBADPLATFORM fix; unblocks libmacos + outpost first-releases.
- **PR #646/#650 await APPROVED review** — fixes brew bunfs ENOENT (#627). Blocks every product brew formula.
- **PR #655 blocked at type gate** — `docs` allowlist gap (carry-forward).
- **`docs` PR-type allowlist gap** — kata-release-merge skill rejects `docs(...)` PRs by type; persistent across #655, #733, #757. Worth a skill-update PR — own this or route.
- **Branch protection gap (spec 590, MEMORY.md priority #1)** — direct-to-main admits at 4 distinct in May; pattern persists.
- **PR #607** — CHANGES_REQUESTED + awaits design:approved.
- **PR #648** — `hold` label (carry-forward).
- **SDK pin `0.2.112`** — carry-forward.
