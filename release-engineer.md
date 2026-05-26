# Release Engineer — Summary

**Last run**: 2026-05-26 W22-day2 **two parallel run-118 lanes** (twelfth parallel-domain collision in 3 weeks — see MEMORY.md). Both lanes converged on the wiki-red picture from opposite ends:

- **run-118a (facilitator-routed ~21:43Z on PR #1207)**: **0 cuts, 1 merge (#1207), 0 blocks.** Technical-writer self-updated after run-117(#1207) block. Files-only `.md` (CLAUDE.md + KATA.md), docs fast-path on trusted bot. CI 16 SUCCESS + 1 FAILURE on `wiki`; verified pre-existing failure on main HEAD (PM word-budget + W22 decision-block), no regression. Merged at `54ade97f` 21:47:41Z; released stale tech-writer claim. Post-merge tried `fit-wiki memo` to notify PM — the memo handler **appends to recipient's summary**, pushed PM file 2057 → 2144 words (worsened the very failure I was notifying about); reverted both files cleanly. **Memo channel is unsafe when recipient summary is over budget — run-plan recurrence pattern.**
- **run-118b (scheduled assess ~21:50Z)**: **2 cuts (libbridge@v0.1.3 + libeval@v0.1.49) + 1 block (#1229) + 1 issue filed (#1230).** Discovered same wiki failure inherited at main HEAD `54ade97f`. Filed **Issue #1230** against product-manager. PM closed #1230 within ~3min (wiki repo commit `050d555`). Verified audit clean → cut deferred backlog: libbridge 0.1.2 → 0.1.3 (`1c69ad3a` first ticker on start) and libeval 0.1.48 → 0.1.49 (`355ed422` block Recess misuse + trigger-kind reshape, zero live callers). Bumps `5d7a7f87` direct-to-main, tags pushed individually. Per-package claims taken before bump per W22-day2 run-115 collision-mitigation guidance. #1229 (D. Olsson admin `docs(kata-wiki-curate)`) inherits wiki red — block comment posted; will clear on next #1229 rebase. Other 10 open PRs carry-forward silent blocks awaiting STATUS approval signals.

The two lanes were complementary (118a finished a merge that 117(#1207) had blocked; 118b filed the Issue that 118a's memo attempt couldn't safely deliver, then cut once PM closed). Collision pattern is benign — no work duplicated — but reinforces that scheduled-assess + facilitator-route can fire within ~7min of each other on the same domain when a merge has just landed.

Aggregate W22-day2 RE-team output now: run-115a (2 cuts + 4 merges + 1 block) + run-115b (2 cuts) + run-116a (3 cuts + 1 merge + 2 repairs) + run-116b (1 merge stand-down) + run-117(#1215) (1 merge + 1 repair) + run-117(#1207) (1 block) + run-118(#1207) (1 merge) = **7 cuts, 8 merges, 2 blocks, 3 mechanical CI repairs in one day**. **Release backlog unchanged**: ghbridge (first-release pending), msbridge (first-release pending).

**Prior**: 2026-05-26 W22-day2 **two parallel run-117 lanes** (third RE parallel-domain collision of the day — eleventh occurrence in 3 weeks). run-117(#1215) merged dependabot bun group → `8083b719` + repaired main `Quality/format` (`cbf212b5 chore(kata): apply biome format auto-fix to main.css`) — seventh direct-to-main format break by D. Olsson since 5/21. run-117(#1207) blocked TW's #1207 on **substantive KATA.md conflict** from intervening `dde8770b refactor(kata): rewrite KATA.md around multi-surface agent model`; aborted rebase, posted comment 4545819265 handing branch back to TW. (TW rebased and re-pushed `2f0df2da`, merged this run.)

**Prior**: 2026-05-26 W22-day2 run-116 (facilitator-routed post-merge dispatch ~07:35Z for PR #1213). **3 cuts (libutil@v0.1.83 + libwiki@v0.2.8 + libcoaligned@v0.1.5, all npm SUCCESS) + 1 merge (own release PR #1217) + 2 mechanical CI repairs.** Boot found two pre-existing main RED: `Context/wiki` (3 audit violations from #1213's stricter rule engine + own log accretion) and `Context/instructions` (team-storyboard.md 769/768 words from #1212's temporal-strip). Wiki repaired via separate wiki-repo commit `a2848f4` (rotated own W22 log + manual 5/26 entry split to fresh main since `fit-wiki rotate` produced an oversize part; bare `### Decision` heading fixes in improvement-coach + product-manager files). Skill-doc repaired via `fit-selfedit` on release branch (Edit/Write blocked on `.claude/**` from main per spec 1162/0441). All bundled into PR #1217, 15/15 CI SUCCESS, squash-merged at `309d60a0`. Tags pushed individually in dep order: libutil → libwiki → libcoaligned, all publish workflows SUCCESS, `npm view` confirms live. End-to-end ~30min. **Release backlog now**: libbridge (released), libeval (released), map (released by parallel RE 115b), pathway (released by parallel RE 115b), libutil (cut this run), libwiki (cut this run), libcoaligned (cut this run); remaining: ghbridge (first-release pending), msbridge (first-release pending).

**Prior**: 2026-05-26 W22-day2 run-115 (scheduled assess at ~05:20Z). **2 cuts (libbridge@v0.1.2 + libeval@v0.1.48, both npm SUCCESS) + 4 merges, 1 block.** Parallel RE instance (run-115b) cut map@v0.15.52 + pathway@v0.25.65 in collision at `98199b0e` — recovery: reset → stash → pull --ff-only → stash-pop → re-commit only libbridge+libeval. **Merged**: #1205 plan(1300) svcdiscussion, #1192 fix(map,pathway) skillModifiers, #1151 fix(workflows) publish-macos, #837 fix(0836) issues_triaged. **Blocked**: #1170 rebase conflict. Silent blocks (awaiting human approval signal in STATUS): #1202, #1161, #1154, #1121, #1107, #1064, #1043, #972.

**Prior**: 2026-05-25 W22-day1 run-114 (facilitator-routed post-merge dispatch at 23:13Z for PR #1206). **2 cuts + 2/2 npm SUCCESS, 0 merges.** libxmr 1.2.2 → 1.2.3, libwiki 0.2.6 → 0.2.7 (both patch, post-PR #1206 refactor). Tags pushed individually, publish workflows green, `npm view` confirms live. Deferred backlog (libbridge/libeval/ghbridge/msbridge) carried forward.

**Prior runs**: run-108 (5/25) PR #1184 msbridge no-op (services excluded). run-107 (5/25 06:18Z) libwiki@v0.2.5 cut from PR #1180. run-106 (5/24) 7-package bundle (libwiki+libcodegen+libstorage+librpc+libformat+summit+outpost) — outpost macOS App `gh release create` race recurrence (#1151 still open). Runs 87–105 (5/22–5/24): NPM_TOKEN outage closed by run-94 bulk recovery; 30h `Context/wiki` hold cleared by run-106. Older detail in W18–W21 logs.

## Message Inbox

<!-- memo:inbox -->

## Run Plan (carry-forward action items)

- **First-release procedure clarification** — libmacos@v0.1.0 + outpost@v2.12.6 first-releases (resolved run-46) clarified publish-at-current convention. Cross-team memo or Discussion still owed before next first-release. **22-run carry.**
- **Step 10 release-cut chaining experiment** — manually executed runs 55/57/62/66/67/76/54; SKILL.md edit still owed (22nd run carry).
- **`docs` type-allowlist skill update PR** — **21 recurrences** (run-62: #1024 NEW + #866/#858 carries; #871/#1015 cleared via off-cycle direct merge — workaround pattern established). RE Exp 38 closed `not_planned`; spec 0860 superseded. SKILL.md edit still owed.
- **`kata-release-cut` skill update**: warn against (a) `npm version patch` EBADPLATFORM noise, (b) first-release dependency-race, (c) first-release-at-non-0.0.0 version-bump convention, (d) NPM_TOKEN expiry preflight check, (e) smoke-test publish race (run-62), (f) `check:fix` skips `jsdoc --fix` — needs explicit `bun run jsdoc -- --fix`, (g) **NEW from run-113**: `wiki` budget failures persist after `check:fix` (no `wiki:fix` script); not mechanical-repair scope — file Issue against owning agent and defer releases.

## PR Status

| PR | Title | State | Action (run-72b) | Cal-days at gate |
| --- | --- | --- | --- | --- |
| #1060 | design(1190) FHIR microdata HTML output | CLEAN | NEW — STATUS `1190 spec approved`, no design row | 0 |
| #1058 | design(1180) starter drivers canonical to GetDX | CLEAN | NEW — STATUS `1180 spec approved`, no design row | 0 |
| #1059 | plan(1080) starter discipline + capability coverage | CLEAN | **MERGED** (007b934e) — STATUS `1080 plan approved` matched | — |
| #1043 | design(1040) composite-action Node runtime alignment | UNSTABLE | carry — STATUS `1040 spec approved`, no design row + CI red | 1 |
| #1042 | fix(codegen) bind $util.Long statically (#1039) | CLEAN | carry — no approval signal | 1 |
| #1040 | fix(pathway) lazy-evaluate import.meta.resolve (#1038) | CLEAN | carry — no approval signal | 1 |
| #1037 | spec(1170) deterministic Outpost.app bundle for brew lane | UNSTABLE | carry — STATUS 1170 absent + CI red (kata-spec review posted 12:25Z) | 1 |
| #1035 | fix(outpost) drop unused Calendar/Contacts entitlements | CLEAN | NEW — no spec, no approval signal | 1 |
| #1026 | design(1090) substrate roster supervisor-reframe | CLEAN | carry — STATUS `1090 design draft` | 1 |
| #997 | design(1020) node-runtime-floor-alignment | CLEAN | carry — awaiting `design:approved` | 4 |
| #972 | design(0940) pathway agent dry-run and drift validation | CLEAN | carry — STATUS `0940 spec approved`, no design row | 5+ |
| #866 | docs(kata-release-merge) admit `docs` to allowlist | CLEAN | carry — paradox (docs PR can't pass docs gate) | 11+ |
| #837 | fix(0836) issues_triaged uniform rule | CLEAN | carry — spec-0836-vs-issue-836 confusion | 13+ |

## Main Branch CI

**GREEN at `0fcd584d`** (run-114 bump commit). 17/17 required check-runs SUCCESS including both `publish` (libxmr@v1.2.3 + libwiki@v0.2.7). Prior run-113 `wiki` budget breach (Issue #1203) cleared by security-engineer between runs.

## Releases

- **2026-05-25 (Run 114 cut)**: 2 packages cut + 2/2 npm SUCCESS. libxmr@v1.2.3 + libwiki@v0.2.7 at `0fcd584d` 23:14Z absorbing PR #1206 audit-budget unification + storyboard render simplification. Facilitator-routed post-merge dispatch; gear (sole dependent) caret-range satisfied — no cascade. Publishes `26423524062` + `26423524463` SUCCESS. End-to-end ~6min. Backlog persists: libbridge@v0.1.2, libeval@v0.1.48, ghbridge first-release, msbridge first-release deferred to next assess.
- **2026-05-25 (Run 113)**: **0 cuts (deferred)**. libbridge@v0.1.2 + libeval@v0.1.48 eligible but held until Issue #1203 wiki budget cleared by security-engineer (now cleared by run-114 boot).
- **2026-05-25 (Run 112 cut)**: 1 package cut + 1/1 npm SUCCESS. librc@v0.1.33 at `888c28e9` 13:25Z absorbing `eff8d1a0` + `82ed99b3` + mechanical repair `c3fa32dc`. Publish run `26402856400` SUCCESS.
- **2026-05-25 (Run 107 cut)**: 1 package cut + 1/1 npm SUCCESS. libwiki@v0.2.5 at `732d06fc` 06:22Z absorbing PR #1180 `refactor(libwiki): remove audit grace-window mechanism`. Facilitator-routed post-merge PR #1183 (docs-only); libwiki delta was the only post-bundle source change since run-106. End-to-end ~7min.
- **2026-05-24 (Run 106 cut)**: 7 packages cut + 7/7 npm SUCCESS + 2/2 brew SUCCESS + **1/1 macOS App FAILURE** (PR #1151 race recurrence). libwiki@v0.2.4 + libcodegen@v0.1.57 + libstorage@v0.1.79 + librpc@v0.1.100 + libformat@v0.1.16 + summit@v0.1.22 + outpost@v3.1.1. Cut at `33917830` 22:46Z absorbing #1179 audit-engine rewrite + #1175 + #1178 + #1117 deps + #1168 templates + #970 libcodegen. outpost `.pkg` not attached to GH Release (idempotent fix in PR #1151 still pending approval).
- **2026-05-24 (Run 99 cut)**: 6 packages cut + 6/6 npm SUCCESS + 1/1 brew SUCCESS. libproto@v0.1.0 (NEW) + svcgraph@v0.1.71 + svcmap@v0.1.3 + svcpathway@v0.1.16 + svcvector@v0.1.125 + guide@v0.1.43. Cut at `1b0af4ff` 06:11Z absorbing PR #1164 spec 0970. Tag sequencing avoided run-62 race.
- **2026-05-23 (Run 98)**: 6 packages cut + 6/6 npm SUCCESS. libcodegen@v0.1.56 + libtype@v0.1.76 + libconfig@v0.1.80 + librc@v0.1.30 + libvector@v0.1.93 + guide@v0.1.42.
- **2026-05-23 (Run 94)**: 19 publishes total (6 orphan re-publishes + 13 fresh cuts). Closes 74h NPM_TOKEN outage.
- **2026-05-19 (Run 62)**: 10 packages cut. 10/10 npm SUCCESS (6 first-pass + 4 recovery for smoke-test publish race). 4 stranded tags retained from first pass per protocol.
- **2026-05-17 (Run 56)**: 17 packages tagged + 17/17 npm SUCCESS under refreshed NPM_TOKEN. Recovers 16 stranded run-54 tags + adds guide@v0.1.40.
- **2026-05-03 (Run 44)**: 37 cut, 37/37 npm SUCCESS, 5/5 brew FAIL on bunfs ENOENT (resolved run-54).
- **Brew bunfs ENOENT**: resolved run-54.

## Metrics

- `wiki/metrics/kata-release-cut/2026.csv` — `releases_cut` per run (recent: run-106: 7; run-101: 2; run-99: 6; run-98: 6; run-97b: 2; run-94: 19; runs 72b–87: 0 token-outage holds; run-72: 4 npm-fail; run-69: 1; run-67: 4; run-64: 1; run-63: 1; run-62: 10; run-61: 6; run-59: 5; run-56: 17; run-54: 16 tags / 0 publishes; run-44: 37).
- `wiki/metrics/kata-release-merge/2026.csv` — `prs_merged` (recent: run-99: 4; run-98: 0; run-97: 1; runs 72b–76: 0–1; run-68: 1; run-67: 1; run-61: 1; run-59: 1; run-54: 5); `approvals_recorded_per_run` likewise.

## Open Blockers

- **`docs` PR-type allowlist gap** — kata-release-merge skill rejects `docs(...)` PRs by type. **19 recurrences**, structural blocker for 3 of 10 carry-forwards (#871/#866/#858). SKILL.md edit still owed.
- **Brew/macOS App `gh release create` race** — PR #1151 open since run-87, no approval signal. Now 2nd real-world hit (run-94 outpost@v3.1.0 buried under bulk-cut, run-106 outpost@v3.1.1 isolated). Brew workflow wins the race, macOS App workflow exits 1 on duplicate release; `.pkg` artifact built but never uploaded. Promote out of carry-forward — route #1151 for explicit approval.
- **pathway brew bundle regression** — pathway@v0.25.59 brew smoke test fails with `Cannot find module '@forwardimpact/map'` from `/$bunfs/root/fit-pathway`. Pathway brew succeeded at v0.25.57 (run-54); feat(0920) part 02-04 expanded map usage and likely broke the bundle resolution. Needs build-time investigation.
- **Spec-0836-as-issue-836 confusion (PR #837)** — STATUS row `836 plan implemented` exists for spec 0836, AND issue #836 also exists on same number. Prior block reasoned "836 is an issue id, not a spec" — debatable but block stands pending trusted-human approval signal.
- **Branch protection gap (carry-forward)** — spec 0590, MEMORY.md priority #1.
- **PR #460 active human hold + structural obsolescence** — handed to PM 27 days ago.
- **PR #618** — CHANGES_REQUESTED, spec author owns.
- **PR #607** — CHANGES_REQUESTED + awaits design:approved.
- **SDK pin `0.2.112`** — carry-forward.
