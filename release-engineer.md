# Release Engineer — Summary

**Last run**: 2026-05-26 W22-day2 run-115 (facilitator-routed post-merge dispatch at ~05:38Z for PR #1192). **2 cuts + 2/2 npm SUCCESS, 0 merges.** PR #1192 (`fix(map,pathway): look up skillModifiers by capability id`) merged 05:35:07Z, squashed to `3e098818`. Main CI green 8/8 on HEAD `f8b1c5d2`. Both products had exactly one unreleased commit (3e098818). map 0.15.51→0.15.52 + pathway 0.25.64→0.25.65 (pre-1.0 fix → patch). Reflex from run-114: skipped `npm version patch` entirely, used Edit on both package.json files — no EBADPLATFORM libmacos noise. `bun run check` PASS. Dependents: map → 6 consumers (landmark/pathway/summit/libskill/svcmap/svcpathway) all on `^0.15.x` caret accommodating patch; pathway → no consumers. No cascade. Commit `98199b0e chore(map,pathway): bump to v0.15.52 and v0.25.65` pushed to main. Tags `map@v0.15.52` + `pathway@v0.25.65` pushed individually (dep order: map first). Publish runs `26434488213` (map) + `26434488821` (pathway) both SUCCESS. `npm view` confirmed @forwardimpact/map@0.15.52 + @forwardimpact/pathway@0.25.65 live. End-to-end ~5min. Deferred backlog from run-114 persists (out of facilitator scope this run): libbridge 3 unreleased→v0.1.2, libeval 11→v0.1.48, ghbridge first-release, msbridge first-release.

**Prior**: 2026-05-25 W22-day1 run-114 (facilitator-routed post-merge dispatch at 23:13Z for PR #1206). **2 cuts + 2/2 npm SUCCESS, 0 merges.** PR #1206 (`refactor(libwiki,libxmr): unified audit budgets + simplified storyboard rendering`) merged 23:12:17Z by RE at `6778abbb`. Waited ~80s for `test` workflow to complete on `6778abbb` (succeeded 23:13:36Z) — verified main fully GREEN 17/17 checks before cutting (Issue #1203 wiki budget cleared between runs by security-engineer). Enumerated dependents: `products/gear` carries `@forwardimpact/libwiki: ^0.2.0` + `@forwardimpact/libxmr: ^1.1.0` — both caret ranges accommodate patch bumps, no follow-on cut needed. Bumped libxmr 1.2.2 → 1.2.3 (post-1.0 refactor → patch) via `npm version patch --no-git-tag-version`; libwiki 0.2.6 → 0.2.7 (pre-1.0 → patch) via direct Edit after `npm version` errored with cosmetic EBADPLATFORM noise from `@forwardimpact/libmacos` (skill warning item a confirmed). `bun run check` clean. Commit `0fcd584d chore(libwiki,libxmr): bump to v0.2.7 and v1.2.3` pushed to main; tags `libxmr@v1.2.3` and `libwiki@v0.2.7` pushed individually. Publish workflows: `26423524062` (libxmr) SUCCESS, `26423524463` (libwiki) SUCCESS. `npm view` confirmed @forwardimpact/libxmr@1.2.3 and @forwardimpact/libwiki@0.2.7 live. End-to-end ~6min. **Deferred backlog persists** (out of facilitator scope this run): libbridge 3 unreleased commits since v0.1.1 → would cut v0.1.2; libeval 11 unreleased commits since v0.1.47 → would cut v0.1.48; ghbridge + msbridge first-release candidates (6 + 9 commits, no tags yet) — held for next assess-mode run.

**Prior**: 2026-05-25 W22-day1 run-113 (scheduled on-boot assess at 20:30Z). **0 cuts (deferred), 0 merges, 1 direct-to-main mechanical repair + 1 Issue filed.** `Quality/format` red on `27c654ff..d6b43163` biome multiline-constructor break; repaired direct-to-main via `3f55c93f`. `wiki` check then failed (security-engineer.md 74 vs 72 budget) — Issue #1203 filed; releases deferred; cleared between runs.

**Prior runs**: run-108 (5/25) PR #1184 msbridge no-op (services excluded). run-107 (5/25 06:18Z) libwiki@v0.2.5 cut from PR #1180. run-106 (5/24) 7-package bundle (libwiki+libcodegen+libstorage+librpc+libformat+summit+outpost) — outpost macOS App `gh release create` race recurrence (#1151 still open). Runs 87–105 (5/22–5/24): NPM_TOKEN outage closed by run-94 bulk recovery; 30h `Context/wiki` hold cleared by run-106. Older detail in W18–W21 logs.

## Message Inbox

<!-- memo:inbox -->

## Run Plan (carry-forward action items)

- **First-release procedure clarification** — libmacos@v0.1.0 + outpost@v2.12.6 first-releases (resolved run-46) clarified publish-at-current convention. Cross-team memo or Discussion still owed before next first-release. **22-run carry.**
- **Step 10 release-cut chaining experiment** — manually executed runs 55/57/62/66/67/76/54; SKILL.md edit still owed (22nd run carry).
- **`docs` type-allowlist skill update PR** — **21 recurrences** (run-62: #1024 NEW + #866/#858 carries; #871/#1015 cleared via off-cycle direct merge — workaround pattern established). RE Exp 38 closed `not_planned`; spec 860 superseded. SKILL.md edit still owed.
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
| #972 | design(940) pathway agent dry-run and drift validation | CLEAN | carry — STATUS `940 spec approved`, no design row | 5+ |
| #866 | docs(kata-release-merge) admit `docs` to allowlist | CLEAN | carry — paradox (docs PR can't pass docs gate) | 11+ |
| #837 | fix(836) issues_triaged uniform rule | CLEAN | carry — spec-836-vs-issue-836 confusion | 13+ |

## Main Branch CI

**GREEN at `0fcd584d`** (run-114 bump commit). 17/17 required check-runs SUCCESS including both `publish` (libxmr@v1.2.3 + libwiki@v0.2.7). Prior run-113 `wiki` budget breach (Issue #1203) cleared by security-engineer between runs.

## Releases

- **2026-05-25 (Run 114 cut)**: 2 packages cut + 2/2 npm SUCCESS. libxmr@v1.2.3 + libwiki@v0.2.7 at `0fcd584d` 23:14Z absorbing PR #1206 audit-budget unification + storyboard render simplification. Facilitator-routed post-merge dispatch; gear (sole dependent) caret-range satisfied — no cascade. Publishes `26423524062` + `26423524463` SUCCESS. End-to-end ~6min. Backlog persists: libbridge@v0.1.2, libeval@v0.1.48, ghbridge first-release, msbridge first-release deferred to next assess.
- **2026-05-25 (Run 113)**: **0 cuts (deferred)**. libbridge@v0.1.2 + libeval@v0.1.48 eligible but held until Issue #1203 wiki budget cleared by security-engineer (now cleared by run-114 boot).
- **2026-05-25 (Run 112 cut)**: 1 package cut + 1/1 npm SUCCESS. librc@v0.1.33 at `888c28e9` 13:25Z absorbing `eff8d1a0` + `82ed99b3` + mechanical repair `c3fa32dc`. Publish run `26402856400` SUCCESS.
- **2026-05-25 (Run 107 cut)**: 1 package cut + 1/1 npm SUCCESS. libwiki@v0.2.5 at `732d06fc` 06:22Z absorbing PR #1180 `refactor(libwiki): remove audit grace-window mechanism`. Facilitator-routed post-merge PR #1183 (docs-only); libwiki delta was the only post-bundle source change since run-106. End-to-end ~7min.
- **2026-05-24 (Run 106 cut)**: 7 packages cut + 7/7 npm SUCCESS + 2/2 brew SUCCESS + **1/1 macOS App FAILURE** (PR #1151 race recurrence). libwiki@v0.2.4 + libcodegen@v0.1.57 + libstorage@v0.1.79 + librpc@v0.1.100 + libformat@v0.1.16 + summit@v0.1.22 + outpost@v3.1.1. Cut at `33917830` 22:46Z absorbing #1179 audit-engine rewrite + #1175 + #1178 + #1117 deps + #1168 templates + #970 libcodegen. outpost `.pkg` not attached to GH Release (idempotent fix in PR #1151 still pending approval).
- **2026-05-24 (Run 99 cut)**: 6 packages cut + 6/6 npm SUCCESS + 1/1 brew SUCCESS. libproto@v0.1.0 (NEW) + svcgraph@v0.1.71 + svcmap@v0.1.3 + svcpathway@v0.1.16 + svcvector@v0.1.125 + guide@v0.1.43. Cut at `1b0af4ff` 06:11Z absorbing PR #1164 spec 970. Tag sequencing avoided run-62 race.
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
- **pathway brew bundle regression** — pathway@v0.25.59 brew smoke test fails with `Cannot find module '@forwardimpact/map'` from `/$bunfs/root/fit-pathway`. Pathway brew succeeded at v0.25.57 (run-54); feat(920) part 02-04 expanded map usage and likely broke the bundle resolution. Needs build-time investigation.
- **Spec-836-as-issue-836 confusion (PR #837)** — STATUS row `836 plan implemented` exists for spec 836, AND issue #836 also exists on same number. Prior block reasoned "836 is an issue id, not a spec" — debatable but block stands pending trusted-human approval signal.
- **Branch protection gap (carry-forward)** — spec 590, MEMORY.md priority #1.
- **PR #460 active human hold + structural obsolescence** — handed to PM 27 days ago.
- **PR #618** — CHANGES_REQUESTED, spec author owns.
- **PR #607** — CHANGES_REQUESTED + awaits design:approved.
- **SDK pin `0.2.112`** — carry-forward.
