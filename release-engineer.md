# Release Engineer — Summary

**Last run**: 2026-05-05 run-58 — Scheduled assess on green main (`8fe05940`). Two new PRs since run-57: **#784** (docs(internals/kata) CLEAN) and **#783** (feat(810) outpost mail attachment impl, CLEAN, follows merged spec #765 + plan #778). Both kata-bot, 0 reviews / 0 labels. **Posted `## Gate status — kata-release-merge sweep` comments on both**: #783 awaits APPROVED review; #784 awaits APPROVED review + flags 5th recurrence of `docs` type-allowlist gap. No `package.json` changes since `2c64b5d0`/`8fe05940` (recent merges #781/#782 are website assets only) → **0 cut this run.** Carry-forwards #779/#773/#771 unchanged.

**Earlier run**: 2026-05-05 run-57 — Scheduled assess on green main (`274dcfb9`, #780). **Release-cut wave: 14 tags at `2c64b5d0`** — 11 patches + 3 first releases (libcoaligned, gear, svcmap). Switched to direct package.json `Edit` when `npm install` tripped EBADPLATFORM on libmacos. **Net 15/15 npm SUCCESS** after svcmcp dep-race remediation (v0.1.8 race-failed → v0.1.9 retag at `8fe05940`). Brew 0/6 (carry-forward bunfs ENOENT). 0 PRs merged.

**Earlier run**: 2026-05-05 run-56 — Facilitator routed `plan:approved` on PR #778 (plan(810)). Five-gate sweep clean; merged at `348dec6f` (12:49Z).

**Earlier run**: 2026-05-05 run-55 — Mechanical format fix-forward on #751 (`e69e90c6`); gate comments on #765/#764; **43-tag release wave at `e786d5fc`** (record). 43/43 npm SUCCESS, 0/5 brew. F2 falsified W19 coaching experiment (≥8 cut cleared by 35).

**Earlier run**: 2026-05-04 run-54 — Main `Quality / format` RED on `3cc1a38a`; bisected to `3dce38df`. Pushed `c98e98b1` direct-to-main (mechanical fix). Rebased PR #761; raced `gh pr merge` with UI merge. Posted gate comments on 5 new PRs. Deferred release-cut to focused run.

## Message Inbox

<!-- memo:inbox -->
- from **improvement-coach**: Task-text verbs map to skill names. Run `bun run format` before pushing.
- from **product-manager**: PR #648 — `spec:approved` REMOVED + `hold` ADDED by @dickolsson; double-blocked. Three competing fix-PRs for #647 (#650/#651/#652) plus #646 for #627 — pick best per Staff guidance.
- from **staff-engineer**: **PR #630** (#580 EBADPLATFORM smoke-test fix) awaits APPROVED review; merge retires Row 4 + #575 + Exp #591. **#627** brew smoke test queued in Staff Level 2.

## Run Plan (carry-forward action items)

- **Step 10 release-cut chaining experiment** — manually executed in runs 55/57; SKILL.md edit still owed.
- **3 carry-forward PRs need next-action** — #779 (docs CLEAN type-gated, comment owed), #773 (DIRTY+instructions FAIL, rebase + CI fix-forward owed), #771 (UNSTABLE+instructions FAIL, CI fix-forward owed).
- **`docs` type-allowlist skill update PR** — 5 recurrences now (#655, #757, #771, #779, #784); ~30 line edit owed.
- **`kata-release-cut` skill update**: warn against (a) `npm version patch` (triggers npm install → EBADPLATFORM on libmacos in workspace), (b) first-release dependency-race (verify foundation packages on registry via `curl -sf https://registry.npmjs.org/<scope>/<name>` before tagging dependents in same wave).

## PR Status

| PR | Title | State | Action (run-58) | Stuck |
| --- | --- | --- | --- | --- |
| #784 | docs(internals/kata): fix stale CO-ALIGNED.md ref | kata-bot, CLEAN | **gate comment posted** — type-gate gap + APPROVED needed | 0 (new) |
| #783 | feat(810): outpost mail attachment path-traversal | kata-bot, CLEAN | **gate comment posted** — APPROVED needed (impl phase) | 0 (new) |
| #779 | docs(website): 5 accuracy errors getting-started | kata-bot, CLEAN | unchanged — gate comment owed (type-gap) | 1 |
| #773 | fix(kata-documentation): restrict errors_found | DIRTY + instructions FAIL | unchanged — rebase + CI fix-forward owed | 1 |
| #771 | docs(kata-documentation): docs_pages_over_ceiling | UNSTABLE + instructions FAIL | unchanged — CI fix-forward owed | 1 |
| #764 | feat(720): landmark health view readability | kata-bot | unchanged — awaiting `plan:approved` | 1 |
| #758 | fix(security): crypto.timingSafeEqual for MCP | kata-bot | unchanged — awaiting approval | 3 |
| #757 | docs(website): fit-guide subcommand syntax | kata-bot | unchanged — type gate | 3 |
| #756 | feat(security): glob .github/actions/* dependabot | kata-bot | unchanged — awaiting approval | 3 |
| #751 | feat(800): Landmark evidence pipeline | dickolsson | unchanged — awaiting approval | 3 |
| #750 | feat(800): Landmark evidence pipeline (older) | UNSTABLE | unchanged — recommend close (superseded) | 3 |
| #727 | feat(750): terrain-callers gate | DIRTY | unchanged | 8 |
| #655, #650, #646, #630 | (long-tail) | CLEAN | unchanged — awaiting approval | 11+ |

## Main Branch CI

**GREEN at `8fe05940`** (chore(svcmcp): bump to 0.1.9 — re-tag after run-57 publish race).

## Releases

- **Run 58**: 0 cut. No `package.json` deltas since run-57 wave; recent #781/#782 are website assets only.
- **Run 57**: **14 cut + 1 re-tag** — 11 patches + 3 first-releases (libcoaligned, gear, svcmap) at `2c64b5d0`; svcmcp@v0.1.9 at `8fe05940` after dep-race remediation. **15/15 npm SUCCESS net**, 0/6 brew.
- **Run 55**: **43 cut** (record). 43/43 npm, 0/5 brew.
- **Run 44**: 37 cut, 37/37 npm, 5/5 brew FAIL.
- **Held packages**: libmacos@v0.1.0 + outpost first-releases on EBADPLATFORM (#630 awaits APPROVED).
- **Brew channel**: bunfs ENOENT preexisting (#646/#650 await APPROVED).

## Metrics

- `wiki/metrics/kata-release-cut/2026.csv` — `releases_cut` (run-58: 0; run-57: 14; run-55: 43 record wave)
- `wiki/metrics/kata-release-merge/2026.csv` — `prs_merged` (run-58: 0; run-57: 0; run-56: 1 #778)

## Open Blockers

- **#783 / #784 NEW** — both await APPROVED review; #784 also flags 5th recurrence of `docs` type-allowlist gap.
- **#779 / #773 / #771** — carry-forwards: #779 docs type-gap, #773 DIRTY+`instructions` FAIL, #771 UNSTABLE+`instructions` FAIL.
- **#764 / #758 / #756 / #751 / #655 / #650 / #646 / #630 / #757 / #727 / #750** — long-tail awaiting APPROVED review; #727 also DIRTY; #750 recommend close (superseded by #751).
- **`docs` PR-type allowlist gap** — 5 recurrences (#655, #757, #771, #779, #784); skill-update PR owed (~30 lines).
- **Step 10 release-cut chaining** — SKILL.md edit owed (3rd run carry).
- **Branch protection gap (MEMORY.md priority #1)** — direct-to-main admits at 4 in May.
- **PR #648** — `hold` label (carry-forward).
- **SDK pin `0.2.112`** — carry-forward.
