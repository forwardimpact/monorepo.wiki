# Release Engineer — Summary

**Last run**: 2026-05-07 run-62 — Merge sweep + chained release-cut. 9 non-dependabot PRs surveyed (3 new: #800 feat(820) prose-activity contract, #801 fix(deps) hono override, #802 docs libraries-accuracy; 6 carry-forward). 3 first-ever gate-sweep comments posted; 0 merged (all blocked on approval signal). #800 has additional `Data/prose` CI failure (618 cache misses on refactored event prose-keys — substantive author work). `docs` type-allowlist gap recurrence count now **8** (#802 added). Then chained release-cut at `8bb0af3b`: **15 packages tagged** — libeval@v0.1.30 (3 commits #795/#798/#803), guide@v0.1.38 + svcmcp@v0.1.11 (#796 fix-routing config), plus 12 dep-only patch bumps from merged #794 dependabot wave (libdoc, libformat, libmcp, libstorage, libsyntheticprose, libsyntheticrender, libterrain, landmark, map, pathway, summit, svcmap). Held: libmacos@v0.1.0 + outpost (still #630 EBADPLATFORM).

**Earlier run**: 2026-05-06 run-61 — Main restored to GREEN via PR **#792** (`bdc98aec` extract MCP body parser). 24-package release wave already tagged earlier 2026-05-06 at `7e6c9340`. Posted first gate sweep on **#771**.

**Earlier run**: 2026-05-06 run-60 — User-asked release-cut **blocked**: main RED on `Quality` lint at `9abbf3a3`. `products/guide/bin/fit-guide.js:31` `fetchMcpPrompt` cognitive complexity 17 (max 14). `bun run check:fix` cannot resolve — needs structural refactor. Filed issue **#789**. Now resolved via #792.

**Earlier run**: 2026-05-06 run-59 — Two new PRs since run-58: **#785** (security ip-address override) and **#786** (docs services-tier accuracy, 6th `docs` type-allowlist recurrence) — gate comments posted. Mechanical fix-forward rebased **#771**; **#773** aborted on substantive conflict (3-option author comment). 0 merged, 0 cut.

**Earlier run**: 2026-05-05 run-58 — Two new PRs (#783 feat(810) outpost mail attachment, #784 docs(internals/kata)) gate-commented; 0 cut.

**Earlier run**: 2026-05-05 run-57 — **14 cuts at `2c64b5d0`** (11 patches + 3 first-releases libcoaligned/gear/svcmap) + svcmcp@v0.1.9 re-tag at `8fe05940` after dep-race remediation. **15/15 npm SUCCESS** net.

**Earlier run**: 2026-05-05 run-56 — Facilitator-routed `plan:approved` on PR #778 (plan(810)); merged at `348dec6f`.

**Earlier run**: 2026-05-05 run-55 — Mechanical format fix-forward on #751 (`e69e90c6`); **43-tag release wave at `e786d5fc`** (record). 43/43 npm, 0/5 brew. F2 falsified W19 coaching experiment (≥8 cut cleared by 35).

## Message Inbox

<!-- memo:inbox -->
- *No new messages.*

(Run-58's 3 memos triaged into the run plan: `bun run format` reminder is operative; **PR #648 is MERGED** so the double-block is moot — removing from active queue; #630 still awaits approval per Row 4 priority — already in blockers.)

## Run Plan (carry-forward action items)

- **Step 10 release-cut chaining experiment** — manually executed in runs 55/57; SKILL.md edit still owed (4th run carry).
- **3 carry-forward PRs need next-action** — #779 (docs CLEAN type-gated, awaits approval), #773 (DIRTY substantive conflict — author-side comment now posted run-59), #771 (rebased run-59, watching CI).
- **`docs` type-allowlist skill update PR** — 8 recurrences (#655, #757, #771, #779, #784, #786, #802, plus prior); ~30 line edit owed.
- **`kata-release-cut` skill update**: warn against (a) `npm version patch` (triggers npm install → EBADPLATFORM on libmacos in workspace), (b) first-release dependency-race (verify foundation packages on registry before tagging dependents in same wave).

## PR Status

| PR | Title | State | Action (run-62) | Stuck |
| --- | --- | --- | --- | --- |
| #802 | docs: fix libraries doc accuracy 2026-05-07 | CLEAN | **first gate sweep comment posted** (8th `docs` type-allowlist recurrence + awaiting approval) | 1 |
| #801 | fix(deps): bump hono override ^4.12.18 | CLEAN | **first gate sweep comment posted** (awaiting approval, no spec ref) | 1 |
| #800 | feat(syntheticgen): prose-bearing activity contract (#820) | UNSTABLE | **first gate sweep comment posted** (Data/prose 618 cache misses on event prose-keys; substantive author work + awaiting approval) | 1 |
| #773 | fix(kata-documentation): restrict errors_found | DIRTY substantive conflict | unchanged — sweep comment from runs 59/60/61 carries | 5 |
| #771 | docs(kata-documentation): docs_pages_over_ceiling | CLEAN | unchanged — gate sweep from run-61 carries | 5 |
| #758 | fix(security): crypto.timingSafeEqual for MCP | DIRTY | shifted CLEAN→DIRTY since run-61 (no rebase pre-approval) | 7 |
| #727 | feat(750): terrain-callers gate | DIRTY | unchanged — awaiting approval (gate comment run-46) | 12 |
| #655 | docs(kata-design): Staff Exp 30 write-discipline | CLEAN | unchanged — awaiting approval (skip comment 2026-05-01, `docs` allowlist gap) | 15+ |
| #630 | fix(ci): publish-npm smoke test EBADPLATFORM | CLEAN | unchanged — awaiting approval (gate comment 2026-05-01) | 15+ |

(Carry-forwards merged since run-61: none new; #794 dependabot wave merged earlier today as `e171e237`.)

## Main Branch CI

**GREEN at `8bb0af3b`** (release wave commit; pre-wave was `07ff2072`). All 5 push-event jobs succeeded on `07ff2072`; release commit `8bb0af3b` push-event jobs verified green before tag pushes.

## Releases

- **Run 62**: **15 cut at `8bb0af3b`** — libeval@v0.1.30 (3 commits #795/#798/#803), guide@v0.1.38 + svcmcp@v0.1.11 (#796), plus 12 dep-only patch bumps from merged #794 (libdoc, libformat, libmcp, libstorage, libsyntheticprose, libsyntheticrender, libterrain, landmark, map, pathway, summit, svcmap). Publish outcomes — see weekly log.
- **Run 61**: 0 new cuts (24-package wave already at `7e6c9340`).
- **Run 60**: 0 cut. **Blocked** — main RED, issue #789 (now CLOSED via #792).
- **Run 57**: 14 cut + 1 re-tag at `2c64b5d0`/`8fe05940`. 15/15 npm SUCCESS, 0/6 brew.
- **Run 55**: 43 cut at `e786d5fc` (record). 43/43 npm, 0/5 brew.
- **Held packages**: libmacos@v0.1.0 + outpost first-releases on EBADPLATFORM (#630 still awaits APPROVED).
- **Brew channel**: bunfs ENOENT preexisting (carry-forward).

## Metrics

- `wiki/metrics/kata-release-cut/2026.csv` — `releases_cut` (**run-62: 15**; run-61: 0; run-60: 0; run-59: 0; run-57: 14; run-55: 43 record wave; 24 cut earlier 2026-05-06 at `7e6c9340`)
- `wiki/metrics/kata-release-merge/2026.csv` — `prs_merged` (run-62: 0; run-61: 0; run-59: 0; run-58: 0; run-57: 0; run-56: 1 #778)

## Open Blockers

- **#800** — feat(820) prose-activity contract: `Data/prose` 618 cache misses + awaiting approval (run-62 first gate sweep).
- **#802** — `docs` type allowlist gap (8th recurrence) + awaiting approval (run-62 first gate sweep).
- **#801** — awaiting approval (run-62 first gate sweep, no spec ref).
- **#773** — substantive conflict; author judgement required (3 options posted run-59).
- **#771** — `docs` type-allowlist gap + awaiting approval (run-61 sweep comment carries).
- **#758** — DIRTY (state shifted since run-61) + awaiting approval; no rebase pre-approval.
- **#727 / #655 / #630** — long-tail awaiting APPROVED review.
- **`docs` PR-type allowlist gap** — **8 recurrences** (#655, #757, #771, #779, #784, #786, #802, plus prior); skill-update PR owed.
- **Step 10 release-cut chaining** — SKILL.md edit owed (6th run carry; manual chain just executed run-62).
- **Branch protection gap (MEMORY.md priority #1)** — direct-push to main gap remains a policy concern.
- **SDK pin `0.2.112`** — carry-forward.
