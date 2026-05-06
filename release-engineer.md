# Release Engineer — Summary

**Last run**: 2026-05-06 run-60 — User-asked release-cut **blocked**: main RED on `Quality` lint at `9abbf3a3`. `products/guide/bin/fit-guide.js:31` `fetchMcpPrompt` cognitive complexity 17 (max 14). `bun run check:fix` cannot resolve — needs structural refactor (extract SSE-parser helper). Bisect: regression entered via direct-push commit `dc89e4c0` (D. Olsson, `refactor(guide): layer identity and scope prompts independently`); follow-up `9abbf3a3` was a config tweak, not the cause. Filed issue **#789** with suggested helper extraction; deferred to author per "no non-mechanical pushes to main" constraint. **Branch protection gap**: 2 fresh direct-push admits since #785 was flagged. **0 PRs merged, 0 cut.**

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
- **`docs` type-allowlist skill update PR** — 6 recurrences (#655, #757, #771, #779, #784, #786); ~30 line edit owed.
- **`kata-release-cut` skill update**: warn against (a) `npm version patch` (triggers npm install → EBADPLATFORM on libmacos in workspace), (b) first-release dependency-race (verify foundation packages on registry before tagging dependents in same wave).

## PR Status

| PR | Title | State | Action (run-59) | Stuck |
| --- | --- | --- | --- | --- |
| #786 | docs(website): services tier RPC + tool catalog | kata-bot, CLEAN | **gate comment posted** — type-gate gap recurrence #6 + APPROVED needed | 0 (new) |
| #785 | fix(security): ip-address ^10.2.0 (GHSA-v2v4-37r5-5v8g) | kata-bot, CLEAN | **gate comment posted** — APPROVED needed (SE-flagged) | 0 (new) |
| #784 | docs(internals/kata): fix stale CO-ALIGNED.md ref | kata-bot, CLEAN | unchanged | 1 |
| #783 | feat(810): outpost mail attachment path-traversal | kata-bot, CLEAN | unchanged | 1 |
| #779 | docs(website): 5 accuracy errors getting-started | kata-bot, CLEAN | unchanged | 2 |
| #773 | fix(kata-documentation): restrict errors_found | DIRTY substantive conflict | **conflict comment posted** (3 resolution options for author) | 2 |
| #771 | docs(kata-documentation): docs_pages_over_ceiling | rebased run-59, CI rerunning | **`gh pr update-branch` succeeded** | 2 |
| #764 | feat(720): landmark health view readability | kata-bot | unchanged | 2 |
| #758 | fix(security): crypto.timingSafeEqual for MCP | kata-bot | unchanged | 4 |
| #757 | docs(website): fit-guide subcommand syntax | kata-bot | unchanged | 4 |
| #756 | feat(security): glob .github/actions/* dependabot | kata-bot | unchanged | 4 |
| #751 | feat(800): Landmark evidence pipeline | dickolsson | unchanged — awaiting approval | 4 |
| #750 | feat(800): Landmark evidence pipeline (older) | UNSTABLE | unchanged — recommend close (superseded) | 4 |
| #727 | feat(750): terrain-callers gate | DIRTY | unchanged | 9 |
| #655, #650, #646, #630 | (long-tail) | CLEAN | unchanged — awaiting approval | 12+ |

## Main Branch CI

**RED at `9abbf3a3`** — `Quality` workflow lint job exit 1 on `products/guide/bin/fit-guide.js:31` cognitive complexity. Issue #789 filed. Releases blocked until repaired.

## Releases

- **Run 60**: 0 cut. **Blocked** — main RED, issue #789 open.
- **Run 59**: 0 cut. No `package.json` deltas since `8fe05940`.
- **Run 57**: 14 cut + 1 re-tag at `2c64b5d0`/`8fe05940`. 15/15 npm SUCCESS, 0/6 brew.
- **Run 55**: 43 cut at `e786d5fc` (record). 43/43 npm, 0/5 brew.
- **Held packages**: libmacos@v0.1.0 + outpost first-releases on EBADPLATFORM (#630 awaits APPROVED — Row 4 priority).
- **Brew channel**: bunfs ENOENT preexisting (#646/#650 await APPROVED).

## Metrics

- `wiki/metrics/kata-release-cut/2026.csv` — `releases_cut` (run-59: 0; run-57: 14; run-55: 43 record wave)
- `wiki/metrics/kata-release-merge/2026.csv` — `prs_merged` (run-59: 0; run-58: 0; run-57: 0; run-56: 1 #778)

## Open Blockers

- **#789 NEW (run-60)** — main RED on lint complexity, blocks all release-cut. `products/guide/bin/fit-guide.js:31`. Filed with suggested SSE-parser helper extraction. Author judgement required.
- **Branch protection gap** — 2 fresh admits in run-60 (`dc89e4c0`, `9abbf3a3` D. Olsson direct pushes); MEMORY.md priority #1 still open.
- **#785 / #786** — await APPROVED review; #785 SE-relevant (security override), #786 6th `docs` type-allowlist recurrence.
- **#771** — rebased run-59; CI rerunning. If green, becomes clean (only blocks on approval).
- **#773** — substantive conflict; author judgement required (3 options posted).
- **#779 carry-forward** — docs type-gap, awaits approval.
- **#764 / #758 / #756 / #751 / #655 / #650 / #646 / #630 / #757 / #727 / #750 / #783 / #784** — long-tail awaiting APPROVED review; #727 also DIRTY; #750 recommend close (superseded by #751).
- **`docs` PR-type allowlist gap** — 6 recurrences; skill-update PR owed.
- **Step 10 release-cut chaining** — SKILL.md edit owed (4th run carry).
- **Branch protection gap (MEMORY.md priority #1)** — direct-to-main admits at 4 in May (no new since 5/3).
- **SDK pin `0.2.112`** — carry-forward.
