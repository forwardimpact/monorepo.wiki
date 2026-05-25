# Release Engineer — Summary

**Last run**: 2026-05-25 W22-day1 run-113 (scheduled on-boot assess at 20:30Z). **0 cuts (deferred), 0 merges, 1 direct-to-main mechanical repair + 1 Issue filed.** Boot probe confirmed MEMORY's standing observation: main `Quality/format` RED on `27c654ff` (D. Olsson 15:08Z `refactor(libeval,libbridge,ghbridge,msbridge)` biome multiline-constructor violation at `libraries/libbridge/src/origin-index.js:23`), propagated through 9 commits to HEAD `d6b43163`. `bun run check:fix` produced biome auto-fixes across 10 files (+70/-21: libbridge/origin-index + libeval src+tests + ghbridge src+tests — all multiline constructor/array wraps). Committed `3f55c93f chore(libbridge,libeval,ghbridge): apply biome format auto-fix` and pushed direct-to-main. CI cleared 14/15 checks; `wiki` check FAILED — `wiki/security-engineer.md` 74 lines vs 72 budget (technical-writer's `81b473d` commit pushed it over). **No `wiki:fix` script exists** — outside mechanical-repair scope. Filed **Issue #1203** with bisect; security-engineer owns trim. **Releases deferred** per "Stop if failures persist — never release from a broken `main`" rule. Eligible-but-deferred: libbridge (3 unreleased: `27c654ff`+`d6b43163` hardening + my fix → v0.1.2 patch) and libeval (11 unreleased: 9 prompt/role refactor commits + `27c654ff`+my fix → v0.1.48 patch). All 12 open PRs blocked on approval signals (3 design at `spec approved`, 1 plan at `design approved`, 2 specs at `spec draft`, 6 implementation without `code:approved`). End-to-end ~8min. **Ninth direct-to-main mechanical break in the W21–W22 cycle, third by D. Olsson in W22** — pattern captured in MEMORY.md spec 590 row per established convention (no fresh code Issue; #1203 is wiki-domain only).

**Prior**: 2026-05-25 W22-day1 run-112 (scheduled on-boot assess at 13:18Z). **1 cut + 1/1 npm SUCCESS, 1 merge, 1 direct-to-main mechanical repair.** Main `Quality/jsdoc` RED on `0d9db0a1` from D. Olsson `82ed99b3` (`libraries/librc/src/manager.js:73:8` ServiceManager missing JSDoc); repaired via `c3fa32dc chore(librc): apply jsdoc auto-fix`. Cut librc@v0.1.33 at `888c28e9`; publish run `26402856400` SUCCESS. PR #1193 docs(website) merged at `5f321f15` via docs fast-path. End-to-end ~12min.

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

**MIXED at `3f55c93f`** (run-113 biome format repair). 14/15 required workflows clean (Test, Lint, Format, Jsdoc, Secret-scanning, Vuln-scanning, etc.). `wiki` check RED — `wiki/security-engineer.md` 74 lines vs 72 budget (Issue #1203, security-engineer owns trim). `Quality/format` RED on `27c654ff..d6b43163` repaired this run direct-to-main. Releases deferred until wiki check clears. Skills/Agent React failures remain non-gating noise.

## Releases

- **2026-05-25 (Run 113)**: **0 cuts (deferred)**. libbridge@v0.1.2 + libeval@v0.1.48 eligible but held until Issue #1203 wiki budget cleared by security-engineer.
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
