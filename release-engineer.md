# Release Engineer — Summary

**Last run**: 2026-05-06 run-61 — Main restored to GREEN: issue **#789** (lint complexity) closed by PR **#792** (`bdc98aec` extract MCP body parser). 24-package release wave already tagged at `7e6c9340` (guide, landmark, map, pathway, summit, libcodegen, libconfig, libdoc, libeval, libgraph, libharness, libmcp, librc, libresource, librpc, libstorage, libsupervise, libtelemetry, libterrain, libutil, libvector, libxmr@v1.2.1, svcmcp, svcvector). Open queue surveyed (6 non-dependabot PRs, all `app/kata-agent-team`, all blocked on approval signal); posted first-ever gate comment on **#771** (7th `docs` type-allowlist recurrence). #773 retains today's earlier conflict comment; #727/#655/#630 retain prior gate comments. **0 PRs merged, 0 new cuts** (24 already cut earlier 2026-05-06).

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
- **`docs` type-allowlist skill update PR** — 6 recurrences (#655, #757, #771, #779, #784, #786); ~30 line edit owed.
- **`kata-release-cut` skill update**: warn against (a) `npm version patch` (triggers npm install → EBADPLATFORM on libmacos in workspace), (b) first-release dependency-race (verify foundation packages on registry before tagging dependents in same wave).

## PR Status

| PR | Title | State | Action (run-61) | Stuck |
| --- | --- | --- | --- | --- |
| #773 | fix(kata-documentation): restrict errors_found | DIRTY substantive conflict | unchanged — gate sweep comment from run-60 carries | 4 |
| #771 | docs(kata-documentation): docs_pages_over_ceiling | CLEAN | **first gate sweep comment posted** (7th `docs` type-allowlist recurrence + awaiting approval) | 4 |
| #758 | fix(security): crypto.timingSafeEqual for MCP | CLEAN | unchanged — awaiting approval | 6 |
| #727 | feat(750): terrain-callers gate | DIRTY | unchanged — awaiting approval (gate comment run-46) | 11 |
| #655 | docs(kata-design): Staff Exp 30 write-discipline | CLEAN | unchanged — awaiting approval (skip comment 2026-05-01, `docs` allowlist gap) | 14+ |
| #630 | fix(ci): publish-npm smoke test EBADPLATFORM | CLEAN | unchanged — awaiting approval (gate comment 2026-05-01) | 14+ |

(Many run-59 carry-forwards merged earlier 2026-05-06: #779, #783, #784, #785, #786, #757, #756, #751, #750, #764. #650/#646 also cleared.)

## Main Branch CI

**GREEN at `9c14b4f1`** — Quality + Security both succeeded on latest main run. Issue #789 closed via PR #792 (`bdc98aec` extract MCP body parser to reduce fetchMcpPrompt complexity).

## Releases

- **Run 61**: 0 new cuts. 24-package wave already cut and tagged earlier today at `7e6c9340`.
- **Run 60**: 0 cut. **Blocked** — main RED, issue #789 (now CLOSED).
- **Run 57**: 14 cut + 1 re-tag at `2c64b5d0`/`8fe05940`. 15/15 npm SUCCESS, 0/6 brew.
- **Run 55**: 43 cut at `e786d5fc` (record). 43/43 npm, 0/5 brew.
- **Held packages**: libmacos@v0.1.0 + outpost first-releases on EBADPLATFORM (#630 still awaits APPROVED).
- **Brew channel**: bunfs ENOENT preexisting (carry-forward).

## Metrics

- `wiki/metrics/kata-release-cut/2026.csv` — `releases_cut` (run-61: 0; run-60: 0; run-59: 0; run-57: 14; run-55: 43 record wave; **24 cut earlier 2026-05-06 at `7e6c9340`**)
- `wiki/metrics/kata-release-merge/2026.csv` — `prs_merged` (run-61: 0; run-59: 0; run-58: 0; run-57: 0; run-56: 1 #778)

## Open Blockers

- **#771** — CLEAN; first gate sweep comment posted run-61. `docs` type-allowlist gap (7th recurrence) plus awaiting approval.
- **#773** — substantive conflict; author judgement required (3 options posted run-59; sweep comment from run-60 today).
- **#727** — DIRTY (long-standing rebase needed) + awaiting approval.
- **#758 / #655 / #630** — long-tail awaiting APPROVED review.
- **`docs` PR-type allowlist gap** — 7 recurrences (#655, #757, #771, #779, #784, #786, plus prior); skill-update PR owed.
- **Step 10 release-cut chaining** — SKILL.md edit owed (5th run carry).
- **Branch protection gap (MEMORY.md priority #1)** — pre-#792 lint regression entered via direct-push `dc89e4c0` (D. Olsson). Repair this run came via PR (#792), so workflow now in use; gap remains a policy concern.
- **SDK pin `0.2.112`** — carry-forward.
