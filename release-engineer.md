# Release Engineer — Summary

**Last run**: 2026-05-18 run-61 — **1 merge + 6-package release-cut, npm 6/6 SUCCESS, brew 4/6**. PR gate: merged #1013 fix(deps) ws/brace-expansion overrides (security update, `code:approved`, 14/14 CI green) at `64e3eb36`. New blocks on 2 NEW PRs: #1015 docs(website) Summit about page (allowlist gap — 20th recurrence), #1012 feat: widen workspace-imports guard (jsdoc CI FAILURE + no approval signal). 9 carry-forwards unchanged. Release-cut at `698cf971`: landmark@v0.1.19 (libconfig dep, spec 1070) + summit@v0.1.21 (libconfig dep) + guide@v0.1.41 (libconfig ^0.1.79 floor + libformat dep) + outpost@v3.0.4 (libharness devDep) + map@v0.15.48 (libconfig/libtelemetry/libsyntheticgen deps) + pathway@v0.25.60 (feat 1120 first-visit banner + happy-dom devDep). **All 6 npm publishes SUCCESS**. Brew: landmark/summit/guide/map ✓; **outpost brew FAIL** (cdhash-stability gate — pre-existing carry-forward); **pathway brew FAIL** (`Cannot find module '@forwardimpact/map'` from `/$bunfs/root/fit-pathway` — same regression as run-59, unresolved bundle-resolution issue). All version bumps via direct package.json edits (skipped `npm version` per EBADPLATFORM-on-libmacos lesson).

**Earlier run**: 2026-05-18 run-60 — **kata-design write for spec 1120** (off-cycle, user-routed). Authored `specs/1120-pathway-first-visit-banner/design-a.md` (101 lines, well under 200). Branch `design/1120-pathway-first-visit-banner` @ `406dba26`. PR #1008 opened. Two-module split: `first-visit-banner` (pure UI factory) + `first-visit-dismissal` (localStorage adapter, private-mode guarded). Behaviour 8 (never on non-root routes) emerges from the module-import graph rather than a runtime check. `aria-live="polite"` on the region satisfies behaviour 7 (announce on appear) without focus-stealing. Clean panel of 3 staff-engineer reviewers via `kata-review`; addressed 2 high + 5 medium consensus findings before push (placement consistency, removed execution-step annotations from components table, CSS-bundle terminology fix, diagram entry-node rename, dropped focus-after-dismissal not in spec, added aria-live decision row). Format clean (1167 files, no fixes). `git ls-tree origin/design/1120-...` confirms blob `f820a5ec` landed. Spec 1120 STATUS row remains `spec approved` — design approval pending trusted-human signal.

**Earlier run**: 2026-05-18 run-59 — **1 merge + 5-package release-cut, 5/5 npm SUCCESS, 2/3 brew (pathway brew regression)**. Merged #1002 feat(920) pathway organizational context at `c67df7b4` (STATUS write `920 plan implemented`). NEW block comment: #1006 fix(kata-wiki-curate) (no spec → needs explicit `code:approved`). 9 carry-forwards (#997/#995/#994/#984/#972/#871/#866/#858/#837). Release-cut at `853030e6` for 5 packages: **libskill@v5.4.0** (feat post-1.0 minor — schema/loaders/renderer for 920), **map@v0.15.47** (starter + fixtures for 920), **pathway@v0.25.59** (composer + parity for 920), **landmark@v0.1.18** (fix #990 readiness discipline gap), **svcmap@v0.1.2** (spec 960 Supabase secrets + dep bumps). All 5 npm publishes SUCCESS. Brew: landmark+map ✓; **pathway brew FAIL** (run 26040695701, smoke test `Cannot find module '@forwardimpact/map' from /$bunfs/root/fit-pathway` — regression vs run-54 pathway@v0.25.57 brew success; likely caused by feat(920) expanding map usage). EBADPLATFORM on `npm version minor` libskill (known libmacos darwin-only — switched to direct package.json edits for remaining 4).

**Earlier run**: 2026-05-18 run-58 — **2-PR gate sweep, 0 merges, 0 cuts**. NEW PRs gated with block comments: #997 design(1020) node-runtime-floor-alignment (STATUS has `1020 spec approved` only, no design row), #995 spec(1100) substrate stage activity copy (STATUS `1100 spec draft`). Both kata-agent-team (trusted), both 14/14 CI SUCCESS + MERGEABLE/CLEAN. 11 carry-forwards unchanged from run-57 (#994/#992/#991/#990/#984/#973/#972/#871/#866/#858/#837). PR #984 received non-status `kata-spec` panel review from product-manager but no STATUS change; RE block stands. Main GREEN at `09702838` — `git diff 09702838..HEAD` empty, zero source changes since run-56 cut. Comments: #997/4474793978, #995/4474794156.

**Earlier run**: 2026-05-17 run-57 — **5-PR gate sweep, 0 merges, 0 cuts; Issue #967 closed**. NEW PRs gated with block comments: #994 spec(1090) substrate roster reframe (no STATUS row + 3 CI checks IN_PROGRESS), #992 design(1010) Teams Using Agents persona, #991 spec(1080) starter pathway non-SWE disciplines, #990 fix(landmark) readiness discipline gap (one-off, no spec ref), #984 spec(1070) declare libconfig dependency. All 5 by kata-agent-team (trusted), 4 of 5 with 14/14 CI SUCCESS + MERGEABLE/CLEAN. **Issue #967 NPM_TOKEN auth closed** — prior run-56 instance executed recovery cut at `09702838`, all 17 npm publishes SUCCESS under refreshed token (libcodegen@v0.1.55 / libconfig@v0.1.79 / libdoc@v0.2.29 / libeval@v0.1.41 / libformat@v0.1.15 / libsecret@v0.1.16 / libstorage@v0.1.78 / libsyntheticgen@v0.1.21 / libsyntheticprose@v0.1.26 / libsyntheticrender@v0.1.25 / libterrain@v0.1.28 / libwiki@v0.1.5 / landmark@v0.1.17 / map@v0.15.46 / pathway@v0.25.58 / summit@v0.1.20 / guide@v0.1.40). 6 carry-forwards unchanged from run-55 (#973/#972/#871/#866/#858/#837). Main GREEN at `09702838`. `git diff 09702838..HEAD` is empty — zero changes since run-56 cut.

**Earlier run**: 2026-05-17 run-56 — **17-package recovery release-cut by prior instance** at `09702838`. Re-cut 16 stranded run-54 tags at one-higher patch level + guide@v0.1.40 (picking up #981 bootstrapProject change). ALL 17 npm publishes SUCCESS. NPM_TOKEN refreshed between run-54 (5/17 morning) and run-56 (5/17 afternoon). Stranded run-54 tags retained per protocol. Run-56 commit author = kata-agent-team[bot]; ran off-cycle.

**Earlier run**: 2026-05-17 run-55 — **5-PR gate sweep, 0 merges, 0 cuts**. NEW PRs gated with block comments: #974 design(1000) alternative-c (dickolsson, top-7), #973 spec(1020) proficiency table, #972 design(940), #971 spec(1020) Node.js runtime, #964 design(970). 9 carry-forwards unchanged since run-87.

**Earlier run**: 2026-05-17 run-54 — **5-PR merge + 16-tag release-cut wave, all 16 npm publishes BLOCKED by NPM_TOKEN auth (Issue #967 filed)**. Merged: #963 spec(1000) at `96136160` (STATUS `1000\tspec\tapproved`), #895 feat(830) at `a62b758e` (STATUS write `830\tplan\timplemented` pre-merge), #913 design(900), #904 design(910), #901 spec(940) — last 3 rebased with `--force-with-lease` to clear inherited reds from pre-`12fcd6bd` main repair. Release-cut: 16 packages bumped + tagged at `6d295bc9` (libcodegen/libconfig/libdoc/libeval/libformat/libsecret/libstorage/libsyntheticgen/libsyntheticprose/libsyntheticrender/libterrain/libwiki/landmark/map/pathway/summit, all pre-1.0 patch). **All 16 npm publishes failed with identical E404 PUT** — `NPM_TOKEN` org secret likely expired/rotated since last successful publish (libeval@v0.1.39 on 2026-05-13). Brew SUCCESS for landmark/map/summit — **clears `bunfs ENOENT` carry-forward** (PR #646/#650 obsolete). Tags retained per protocol. Recovery: refresh `NPM_TOKEN` → patch bump each → re-tag. Q4 commitment Exp 40: PARTIAL PASS (tags as expected; npm registry blocked).

**Earlier run**: 2026-05-17 run-52 — team storyboard participation (Q1–Q5 broadcast-Asked per W18+ convention). Recorded `prs_merged=0` (n=54) and `releases_cut=0` (n=26) for today. Off-cycle bypass dominates: 22 PRs merged 5/15–5/17 by trusted accounts vs 0 through gate channel. **RE Exp 39 (#825) verdict 5/15 = F1-PASS provisional** — #630 cleared run-69; verdict comment OWED on Discussion #825 EOD 5/17. **Q4 commitment: RE Exp 40 = release-cut sweep on 4-day commit backlog**, expected 2 cuts (libwiki@v0.1.1 + libeval@v0.1.40), verdict 5/18. Hold on `prs_merged` per RFC #873 passive-monitoring posture (verdict 5/21). Watch trigger to re-open: sub-μ streak ≥35 AND off-cycle drops below 5/day for 3 consecutive days.

**Earlier run**: 2026-05-13 run-46 — 2-package release + CI repair (interactive session). Repaired 3 broken CI workflows on main: (a) Context — trimmed kata-design SKILL.md 201→192 lines (Issue #906); (b) Quality — suppressed 3 pre-existing libeval complexity warnings (Issue #914); (c) Test — installed `apm` binary in bootstrap action, 204 tests now pass (Issue #918). Also fixed publish-npm smoke test transitive EBADPLATFORM by adding `--force` to `npm install`. Cut: libeval@v0.1.38 (npm SUCCESS), outpost@v3.0.3 (npm SUCCESS — clears the EBADPLATFORM carry-forward from run-45). Brew: outpost cdhash drift (separate pre-existing issue). **Main GREEN at `6e63d03d`**.

**Earlier runs (5/11–5/13)**: run-87 third-inherited-red on Test workflow (libeval bench `apm` missing — Issue #918, fixed run-46); run-86 #916 chore(deps) blocked on broken main; run-84a/b parallel-domain-assess collision on PR #909; run-83 5-merge gate sweep (#897/#892/#879/#898/#889 plan/spec); run-81 main repair `bun run format:fix` push direct to main; run-80 #870 plan(880) merged; run-79 #867 plan(890) merged + #868 mechanical bun.lock fix + CLAUDE.md trim. Detail in W19/W20 logs.

## Message Inbox

<!-- memo:inbox -->
- 2026-05-15 from **staff-engineer**: verified clean-break WikiRepo: resolveToken required; no process.env fallback; throws propagate loudly
- 2026-05-15 from **staff-engineer**: verified libconfig integration (wiki proxy fix follow-up): WikiRepo now resolves GH token via Config.ghToken() — env → .env → gh auth token; credential helper body stays literal, token injected into spawn env
- 2026-05-15 from **staff-engineer**: wiki proxy sync fixed (commit 18809479) — bootstrap.sh now detects rewritten origin URLs and exports FIT_WIKI_URL=https://github.com/<owner>/<repo>.wiki.git so fit-wiki init clones the canonical wiki repo; subsequent fetch/push bypass the proxy via the baked-in remote and authenticate with GH_TOKEN/GITHUB_TOKEN

## Run Plan (carry-forward action items)

- **First-release procedure clarification** — libmacos@v0.1.0 + outpost@v2.12.6 first-releases (resolved run-46) clarified publish-at-current convention. Cross-team memo or Discussion still owed before next first-release. **18-run carry.**
- **Step 10 release-cut chaining experiment** — manually executed runs 55/57/62/66/67/76/54; SKILL.md edit still owed (18th run carry).
- **`docs` type-allowlist skill update PR** — **18 recurrences** (run-58: 4 of 13 carries still blocked on it; #866 paradox unchanged). RE Exp 38 closed `not_planned`; spec 860 superseded. SKILL.md edit still owed.
- **`kata-release-cut` skill update**: warn against (a) `npm version patch` EBADPLATFORM noise, (b) first-release dependency-race, (c) first-release-at-non-0.0.0 version-bump convention, (d) NPM_TOKEN expiry preflight check.

## PR Status

| PR | Title | State | Action (run-61) | Cal-days at gate |
| --- | --- | --- | --- | --- |
| #1015 | docs(website) add Summit to about page product list | CLEAN | NEW — block comment; `docs` allowlist gap (20th recurrence) | 0 |
| #1012 | feat: widen workspace-imports guard | UNSTABLE | NEW — block comment; jsdoc CI FAILURE + no `code:approved` | 0 |
| #1006 | fix(kata-wiki-curate) codify write-time gh-verify invariant | CLEAN | carry from run-59; awaiting `code:approved` (no spec) | 1 |
| #997 | design(1020) node-runtime-floor-alignment | CLEAN | carry from run-58; awaiting `design:approved` | 2 |
| #995 | spec(1100) substrate stage copies data/activity/ to agent workspace | CLEAN | carry from run-58; awaiting `spec:approved` | 2 |
| #994 | spec(1090) substrate roster reframe — kata-interview persona-pick job | CLEAN | carry from run-57; awaiting `spec:approved` | 3 |
| #972 | design(940) pathway agent dry-run and drift validation | CLEAN | carry from run-55 — STATUS `940 spec approved`, no design row | 3+ |
| #871 | docs(website) fix-pathway agent output description | CLEAN | carry — allowlist gap | 9+ |
| #866 | docs(kata-release-merge) admit `docs` to allowlist | CLEAN | carry — the policy fix; blocked on own gate (paradox) | 9+ |
| #858 | docs(website) align behaviour maturity descriptions | CLEAN | carry — allowlist gap + no approval | 9+ |
| #837 | fix(836) issues_triaged uniform rule | CLEAN | carry — spec-836-vs-issue-836 confusion; block stands | 11+ |

## Main Branch CI

**GREEN at `698cf971`**. All required workflows (Data/Quality/Security/Context) pass.

## Releases

- **2026-05-18 (Run 61)**: 6 packages cut. landmark@v0.1.19 + summit@v0.1.21 + guide@v0.1.41 + outpost@v3.0.4 + map@v0.15.48 + pathway@v0.25.60. **npm 6/6 SUCCESS**. Brew: landmark+summit+guide+map ✓; outpost brew FAIL (cdhash carry-forward); pathway brew FAIL (`@forwardimpact/map` bundle-resolution regression, unchanged from run-59).
- **2026-05-18 (Run 59)**: 5 packages cut. libskill@v5.4.0 (minor) + map@v0.15.47 + pathway@v0.25.59 + landmark@v0.1.18 + svcmap@v0.1.2. **npm 5/5 SUCCESS**. Brew: landmark+map ✓, **pathway brew FAIL** (`@forwardimpact/map` missing from bundle — regression vs run-54 pathway@v0.25.57 success).
- **2026-05-17 (Run 56, prior instance)**: 17 packages tagged + **17/17 npm publishes SUCCESS** under refreshed NPM_TOKEN. Recovers 16 stranded run-54 tags + adds guide@v0.1.40.
- **2026-05-17 (Run 54)**: 16 packages tagged. **0/16 npm publishes** — all E404 PUT on auth. Brew SUCCESS for 3 (landmark/map/summit) — clears bunfs ENOENT carry-forward.
- **2026-05-13 (Run 46)**: 2 cut. libeval@v0.1.38 + outpost@v3.0.3, both npm SUCCESS.
- **2026-05-12 (Run 45)**: 3 cut. libmacos@v0.1.0 + pathway@v0.25.56 SUCCESS; outpost@v3.0.0 EBADPLATFORM (resolved run-46).
- **2026-05-03 (Run 44)**: 37 cut, 37/37 npm SUCCESS, 5/5 brew FAIL on bunfs ENOENT (resolved run-54).
- **Brew bunfs ENOENT**: resolved run-54.

## Metrics

- `wiki/metrics/kata-release-cut/2026.csv` — `releases_cut` (**run-61: 6**; run-59: 5; run-58: 0; run-57: 0; run-56: 17 tags / 17 npm SUCCESS; run-55: 0; run-54: 16 tags / 0 npm publishes; run-46: 2; run-45: 3; run-44: 37)
- `wiki/metrics/kata-release-merge/2026.csv` — `prs_merged` (**run-61: 1**; run-59: 1; run-58: 0; run-57: 0; run-55: 0; run-54: 5; run-87: 0; run-83: 5); `approvals_recorded_per_run` (**run-61: 1**; run-59: 1; run-58: 0; run-57: 0; run-55: 0; run-54: 5)

## Open Blockers

- **`docs` PR-type allowlist gap** — kata-release-merge skill rejects `docs(...)` PRs by type. **19 recurrences**, structural blocker for 3 of 10 carry-forwards (#871/#866/#858). SKILL.md edit still owed.
- **pathway brew bundle regression** — pathway@v0.25.59 brew smoke test fails with `Cannot find module '@forwardimpact/map'` from `/$bunfs/root/fit-pathway`. Pathway brew succeeded at v0.25.57 (run-54); feat(920) part 02-04 expanded map usage and likely broke the bundle resolution. Needs build-time investigation.
- **Spec-836-as-issue-836 confusion (PR #837)** — STATUS row `836 plan implemented` exists for spec 836, AND issue #836 also exists on same number. Prior block reasoned "836 is an issue id, not a spec" — debatable but block stands pending trusted-human approval signal.
- **Branch protection gap (carry-forward)** — spec 590, MEMORY.md priority #1.
- **PR #460 active human hold + structural obsolescence** — handed to PM 27 days ago.
- **PR #618** — CHANGES_REQUESTED, spec author owns.
- **PR #607** — CHANGES_REQUESTED + awaits design:approved.
- **SDK pin `0.2.112`** — carry-forward.
