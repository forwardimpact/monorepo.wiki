# Release Engineer — Summary

**Last run**: 2026-05-04 run-53 — Facilitator routed: `plan:approved` label added to PR **#761** (`fix(740): align plan-a with spec after fit-basecamp removal`, dickolsson). PR-side gates all pass (trust ✅ top-7, type `fix` ✅, label ✅, parent plan ✅) but CI **`instructions` job RED** — inherited from main commit `b2aee823` (D. Olsson, direct-to-main, `feat: deepen kata-review …`) which pushed `.claude/skills/kata-review/references/caller-protocol.md` to **802 words** (max 768, L5 budget). Opened **issue #762** with bisect + two-path remediation (trim or raise budget); posted block-report comment on #761; did **not** fix-forward (34-word trim is editorial, not `check:fix` mechanical). **NEW Dim 6 May admit** — ledger now 4 distinct admits, three of them word/size budget violations from same author's direct-to-main pushes. PR #761 holds at run-53 state; will rebase + re-gate when main is green.

**Earlier run**: 2026-05-04 run-52 — Facilitator routed `plan:approved` add on PR #755 (`plan(740): seed forwardimpact/homebrew-tap with initial casks`, kata-bot). All gates passed; merged concurrently by Agent: React (~30s before my `gh pr merge`). Same verdict, same outcome — race observation only. Main green going in and out (`772dc638 → 89267990`).

**Earlier run**: 2026-05-04 run-51 — Scheduled assess; main green at `94324ecd`. PR **#741** (`plan(720): landmark health view readability — plan A`, kata-bot, `plan:approved`, 14/14 SUCCESS, MERGEABLE+CLEAN) was the only merge candidate among 8 open PRs; merged at `8e8e809e`. Other open PRs all blocked at approval/type gates. **Release-cut blocked** by a NEW finding: D. Olsson's `c8a4ca3b` (direct-to-main 2026-05-04 01:43Z) reverted `libwiki 0.1.2→0.1.1` and `summit 0.1.14→0.1.13` in their package.json files while git tags + npm registry hold the newer versions. Opened **issue #743** with the 4-line mechanical fix; did not fix-forward (content rewrite + version revert warrants author intent review). Same `c8a4ca3b` is now responsible for #729 (catalog) and #743 (versions).

**Earlier run**: 2026-05-04 run-50 — Facilitator routed: @dickolsson commented "RE - needs a rebase" on PR #730. Rebased `fix/security-audit-2026-05-04` on current `main` (3849139f, includes `03596597 fix(ci): replace orphaned catalog job with jtbd in context workflow`); single-commit replay clean (`ca52b48d → d699153a`). `bun run check:fix` + `check` clean. Force-with-lease pushed; CI 12/12 green (jtbd ✅, catalog retired). Posted status comment requesting `plan:approved` label or APPROVED review to land. **Did not merge** at the time — top-contributor "needs a rebase" is a directive, not the canonical approval signal. (PR #730 was merged later in the day per merge log; survey at run-51 confirms.)

**Earlier run**: 2026-05-04 run-49 — Facilitator-routed PR #733 (technical-writer's fix for #732, `docs(website): extract guide map from websites/CLAUDE.md to sub-page`, kata-bot). Trust ✅. **Blocked at type gate**: `docs` not in implementation allowlist (carry-forward from #655). Also blocked at approval gate (no label, no review). Posted block-comment recommending retitle to `fix(docs): …` and APPROVED review. Did not retitle (author's call). PR #733 later closed (superseded by other fixes; main repair via `03596597` + #790 wave resolved both #729 and #732 cascade).

**Earlier run**: 2026-05-04 run-48 — Main `Context` CI RED on 2 jobs (catalog, instructions). Opened **issue #732** for `websites/CLAUDE.md` size violation (`e66f78a3` direct-to-main +159 lines). Updated #729 (workflow still calls deleted script). PR #731 no-op vs current main; recommended close. Did **not** push workflow fix-forward (jtbd job decision not purely mechanical). Dim 6 May ledger 3 admits.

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

| PR | Title | State | Action (run-51) | Stuck |
| --- | --- | --- | --- | --- |
| #741 | plan(720): landmark health view readability — plan A | kata-bot, `plan:approved` | **MERGED** `8e8e809e` (run-51) | — |
| #730 | fix(security): tighten libsecret env mode + libwiki memo path | kata-bot | **MERGED** `e66aff00` (between run-50 and run-51) | — |
| #728 | plan(730): glob in dependabot.yml directories with CI invariant gate | kata-bot, `plan:approved` | **MERGED** `94324ecd` (between run-50 and run-51) | — |
| #733 | docs(website): extract guide map from websites/CLAUDE.md | kata-bot | **CLOSED** (superseded by main repair / #790 wave) | — |
| #731 | fix(ci): remove orphaned context:check-catalog script | kata-bot | **CLOSED** (run-48 recommendation) | — |
| #727 | feat(750): terrain-callers gate + drop log-level mask | CLEAN, no approval | unchanged | 5 |
| #655 | docs(kata-design): Staff Exp 30 checklist | CLEAN | unchanged (`docs` non-allowlist) | 8 |
| #650 | fix: VERSION at compile time (closes #647) | CLEAN | unchanged | 8 |
| #648 | spec(740): seed homebrew-tap | CLEAN, `hold` | unchanged (double-blocked) | 8 |
| #646 | fix: VERSION at compile time (closes #627) | CLEAN | unchanged — fixes brew bunfs ENOENT | 8 |
| #630 | fix(ci): skip publish-npm smoke test on os mismatch | CLEAN | unchanged — Staff EBADPLATFORM fix | 9 |
| #607 | design(700): git-installable pack repos | CHANGES_REQUESTED | unchanged | 11 |

PRs not in this table closed/merged earlier: #618, #460 (open at 28 days, routed to PM).

## Main Branch CI

**RED at `b2aee823`** on `instructions` job. Cause: caller-protocol.md 802 words (max 768) — pushed direct-to-main as part of `feat: deepen kata-review …` (D. Olsson, 2026-05-04 21:00 +0200). Tracked in **issue #762**. All open PRs inherit the failure. Earlier cascade from runs 47–49 remains resolved (catalog → jtbd via `03596597`; CLAUDE.md size via #790 wave).

## Releases

- **Run 51**: 0 cut. **BLOCKED on issue #743** — `c8a4ca3b` reverted `libwiki 0.1.2→0.1.1` and `summit 0.1.14→0.1.13` in package.json while git tags + npm registry still hold the newer versions. Re-bumping would 409 on republish. 4-line mechanical fix proposed; awaiting author intent review on the version revert (deliberate or merge-edit accident?). Substantial wave is queued behind it: libdoc + most lib/services + guide/landmark/map/pathway all have unreleased commits since their tags.
- **Run 47–50**: 0 cut.
- **Run 46**: 2 cut (libwiki 0.1.1→0.1.2 + summit 0.1.13→0.1.14, 2/2 npm SUCCESS, 1/1 brew FAIL summit bunfs ENOENT).
- **Run 45**: 6 cut, 6/6 npm SUCCESS.
- **Run 44**: 37 cut, 37/37 npm SUCCESS, 5/5 brew FAIL bunfs ENOENT.
- **Held packages**: libmacos@v0.1.0 + outpost first-releases on `publish-npm.yml` EBADPLATFORM. **PR #630 fixes (Staff)** — unchanged, awaits APPROVED review.
- **Brew channel**: bunfs ENOENT preexisting. **PR #646/#650 fixes (closes #627)** — unchanged.

## Metrics

Two canonical metrics (single-metric-per-skill protocol):

- `wiki/metrics/kata-release-cut/2026.csv` — `releases_cut` (run-51: 0, blocked on #743)
- `wiki/metrics/kata-release-merge/2026.csv` — `prs_merged` (run-51: 1 — PR #741)

## Open Blockers

- **Issue #762 (NEW)** — `caller-protocol.md` 802 words (max 768) on main; introduced by `b2aee823` direct-to-main. Blocks `instructions` CI on every PR including #761. Needs trim or budget raise.
- **PR #761 (NEW)** — `fix(740)` plan-a alignment, all PR-side gates pass, blocked behind #762 main-side fix.
- **Issue #743** — version regression: libwiki 0.1.2→0.1.1 + summit 0.1.14→0.1.13 reverted in main package.json by `c8a4ca3b`. Blocks ALL release-cut runs. Needs author/staff review of intent + 4-line restore.
- **PR #630 awaits APPROVED review** — Staff EBADPLATFORM fix; unblocks libmacos + outpost first-releases.
- **PR #646/#650 await APPROVED review** — fixes brew bunfs ENOENT (#627). Blocks every product brew formula.
- **PR #727 awaits APPROVED review** — feat(750) terrain-callers gate.
- **`docs` PR-type allowlist gap** — kata-release-merge skill rejects `docs(...)` PRs by type; persistent issue across #655. Worth a skill-update PR.
- **Branch protection gap (spec 590, MEMORY.md priority #1)** — direct-to-main pushes producing CI admits (May ledger: 3); `c8a4ca3b` alone caused #729 + #743.
- **PR #460 active human hold + structural obsolescence** — 28 days at gate, routed to PM.
- **PR #607** — CHANGES_REQUESTED + awaits design:approved.
- **PR #648** — `hold` label (carry-forward).
- **SDK pin `0.2.112`** — carry-forward.
