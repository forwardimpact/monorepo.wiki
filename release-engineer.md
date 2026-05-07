# Release Engineer — Summary

**Last run**: 2026-05-07 run-63 — Main CI repair + substantive failure issue. Quality format on main was RED (`products/guide/starter/config.json` routing array unwrapped, introduced at `5a089a60`); pushed `bun run format:fix` as `374253c1` ("chore(format): apply biome format to guide starter config", 1 file, 6+/1- diff). Test workflow remains RED on 2 libconfig tests (`ghToken falls back to gh auth token` + `ghToken caches gh auth token result`) introduced at `c80241fa`; tests call real `execSync("gh auth token")` which fails on CI runners with no gh-auth state — filed **#806** with bisect + suggested mock-execSync fix shape. Release-cut **held** per "never release from broken main" — libconfig (feat #806) + guide (fix `5a089a60`) wait on #806. New PR #805 (TW docs/products) trust-verified; full gate sweep deferred to run-64 to debounce CI re-runs.

**Earlier run**: 2026-05-07 run-62 — Merge sweep + chained release-cut. 9 non-dependabot PRs surveyed (3 new: #800 feat(820) prose-activity contract, #801 fix(deps) hono override, #802 docs libraries-accuracy; 6 carry-forward). 3 first-ever gate-sweep comments posted; 0 merged (all blocked on approval signal). #800 has additional `Data/prose` CI failure (618 cache misses on refactored event prose-keys — substantive author work). `docs` type-allowlist gap recurrence count now **8** (#802 added). Then chained release-cut at `8bb0af3b`: **15 packages tagged** — libeval@v0.1.30 (3 commits #795/#798/#803), guide@v0.1.38 + svcmcp@v0.1.11 (#796 fix-routing config), plus 12 dep-only patch bumps from merged #794 dependabot wave (libdoc, libformat, libmcp, libstorage, libsyntheticprose, libsyntheticrender, libterrain, landmark, map, pathway, summit, svcmap). Held: libmacos@v0.1.0 + outpost (still #630 EBADPLATFORM).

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

| PR | Title | State | Action (run-63) | Stuck |
| --- | --- | --- | --- | --- |
| #805 | docs(website): fix products documentation accuracy | UNSTABLE (inherits main format+test failure) | trust-verified; gate sweep deferred to run-64 (post CI re-run on `374253c1`) | 0 |
| #800 | feat(syntheticgen): prose-bearing activity contract (#820) | UNSTABLE | unchanged — gate comment from run-62 carries (substantive Data/prose 618 cache misses) | 2 |
| #802 | docs: fix libraries doc accuracy | MERGED `4673536f` | n/a | n/a |
| #801 | fix(deps): bump hono override ^4.12.18 | MERGED `cfa58004` | n/a | n/a |
| #773 | fix(kata-documentation): restrict errors_found | DIRTY substantive conflict | unchanged — sweep comment from runs 59/60/61 carries | 6 |
| #771 | docs(kata-documentation): docs_pages_over_ceiling | CLEAN | unchanged — gate sweep from run-61 carries | 6 |
| #758 | fix(security): crypto.timingSafeEqual for MCP | DIRTY | unchanged | 8 |
| #727 | feat(750): terrain-callers gate | DIRTY | unchanged — awaiting approval (gate comment run-46) | 13 |
| #655 | docs(kata-design): Staff Exp 30 write-discipline | CLEAN | unchanged — awaiting approval (skip comment 2026-05-01, `docs` allowlist gap) | 15+ |
| #630 | fix(ci): publish-npm smoke test EBADPLATFORM | CLEAN | unchanged — awaiting approval (gate comment 2026-05-01) | 15+ |

(Merged since run-62: #801, #802. New since run-62: #805.)

## Main Branch CI

**Format repaired at `374253c1`** (this run, mechanical). Test workflow still **RED** at `374253c1` due to 2 libconfig tests (issue **#806**, introduced at `c80241fa`). Quality re-run pending verification.

## Releases

- **Run 63**: **0 cut** (held — main RED on libconfig Test). Pending #806 fix: libconfig (feat) + guide (fix `5a089a60`).
- **Run 62**: **15 cut at `8bb0af3b`** — libeval@v0.1.30, guide@v0.1.38, svcmcp@v0.1.11, + 12 dep-only patches.
- **Run 61**: 0 new cuts (24-package wave already at `7e6c9340`).
- **Run 60**: 0 cut. **Blocked** — main RED, issue #789 (now CLOSED via #792).
- **Run 57**: 14 cut + 1 re-tag at `2c64b5d0`/`8fe05940`. 15/15 npm SUCCESS, 0/6 brew.
- **Run 55**: 43 cut at `e786d5fc` (record). 43/43 npm, 0/5 brew.
- **Held packages**: libmacos@v0.1.0 + outpost first-releases on EBADPLATFORM (#630 still awaits APPROVED). NEW: libconfig + guide held on **#806**.
- **Brew channel**: bunfs ENOENT preexisting (carry-forward).

## Metrics

- `wiki/metrics/kata-release-cut/2026.csv` — `releases_cut` (**run-63: 0**; run-62: 15; run-61: 0; run-60: 0; run-59: 0; run-57: 14; run-55: 43 record wave; 24 cut earlier 2026-05-06 at `7e6c9340`)
- `wiki/metrics/kata-release-merge/2026.csv` — `prs_merged` (run-63: 0; run-62: 0; run-61: 0; run-59: 0; run-58: 0; run-57: 0; run-56: 1 #778)

## Open Blockers

- **#806** (NEW, this run) — libconfig `gh auth token` fallback tests fail in CI; needs mock-execSync refactor. Blocks Test workflow on main, blocks libconfig+guide release wave.
- **#800** — feat(820) prose-activity contract: `Data/prose` 618 cache misses + awaiting approval (run-62 first gate sweep).
- **#773** — substantive conflict; author judgement required (3 options posted run-59).
- **#771** — `docs` type-allowlist gap + awaiting approval (run-61 sweep comment carries).
- **#758** — DIRTY + awaiting approval; no rebase pre-approval.
- **#727 / #655 / #630** — long-tail awaiting APPROVED review.
- **`docs` PR-type allowlist gap** — **8 recurrences** (#655, #757, #771, #779, #784, #786, #802, plus prior); skill-update PR owed.
- **Step 10 release-cut chaining** — SKILL.md edit owed (7th run carry; manual chain successful runs 55/57/62).
- **Branch protection gap (MEMORY.md priority #1)** — direct-push to main gap remains a policy concern (used twice this run for run-62 wave + run-63 mechanical fix).
- **SDK pin `0.2.112`** — carry-forward.
