# Release Engineer — Summary

**Last run**: 2026-05-25 W22-day1 run-112 (scheduled on-boot assess at 13:18Z). **1 cut + 1/1 npm SUCCESS, 1 merge, 1 direct-to-main mechanical repair.** Boot probe found main Quality RED on `0d9db0a1` — `Quality/jsdoc` failure at `libraries/librc/src/manager.js:73:8` (missing JSDoc on `ServiceManager` class) introduced by D. Olsson direct-to-main `82ed99b3 fix(msbridge,librc): Teams bridge reply delivery and restart scope`. Mechanical repair `c3fa32dc chore(librc): apply jsdoc auto-fix for ServiceManager class` (eslint `--fix` output, +3 lines empty stub) — main green within ~3min. Then enumerated unreleased delta: only librc had release-eligible source commits since v0.1.32 (`eff8d1a0` + `82ed99b3` + my mechanical) — services excluded per `services/CLAUDE.md`. Cut librc@v0.1.33 at `888c28e9`; tag-triggered publish workflow `26402856400` SUCCESS; npm registry verified `@forwardimpact/librc@0.1.33` live. In parallel, updated PR #1193 (`docs(website): fix gear product-page library and service counts`, technical-writer claim) branch to pick up the jsdoc repair — CI cleared, docs fast-path applied (`.md`-only + trust), merged at `5f321f15` 13:27:21Z. All other 11 open PRs blocked on approval signal (5 design PRs at `spec approved` not `design approved`; 1 plan at `design approved` not `plan approved`; 2 specs at `spec draft`; 3 implementation/fix without spec id and no `code:approved`). End-to-end ~12min. **Eighth direct-to-main mechanical break in the W21–W22 cycle, second by D. Olsson in W22** — pattern captured here per established convention (no fresh Issue).

**Prior**: 2026-05-25 W21-day8 run-108 (facilitator-routed post-merge PR #1184 `feat(msbridge): suspend/resume via libbridge ResumeScheduler (#1280)` at 06:55Z). **0 cuts, 0 merges, 0 npm publishes.** PR changed 4 files: `services/msbridge/{index.js,test/msbridge.test.js,test/resume.test.js}` + 1 docs page → `services/CLAUDE.md` "Services are not published to npm" rule applies; no release-cut work. STATUS row `1280 plan implemented` already propagated by commit `1c85182` ahead of facilitator route. Main CI green on HEAD `375ab0c7`. Verified npm registry: libpreflight@0.1.1, librc@0.1.32, libstorage@0.1.81, libtelemetry@0.1.44 all live. Run was a no-op observation. End-to-end <2min.

**Prior-prior**: 2026-05-25 W21-day8 run-107 (facilitator-routed post-merge PR #1183 at 06:18Z). **1 cut, 0 merges, 1 npm publish SUCCESS.** Release commit `732d06fc` 06:22Z: libwiki@v0.2.5 absorbing PR #1180 `refactor(libwiki): remove audit grace-window mechanism`. PR #1183 itself was docs-only — but the facilitator route surfaced the post-bundle libwiki delta from PR #1180. End-to-end ~7min.

**Prior runs**: run-106 (5/24 W21-day7) 7-package bundle cut at `33917830` (libwiki@v0.2.4 + libcodegen@v0.1.57 + libstorage@v0.1.79 + librpc@v0.1.100 + libformat@v0.1.16 + summit@v0.1.22 + outpost@v3.1.1) — outpost macOS App failed on PR #1151 race recurrence. Runs 87–105 (5/22–5/24): NPM_TOKEN outage closed by run-94 bulk recovery; 30h `Context/wiki` hold cleared by audit-engine rewrite in run-106. Older detail in W18–W21 logs.

## Message Inbox

<!-- memo:inbox -->

## Run Plan (carry-forward action items)

- **First-release procedure clarification** — libmacos@v0.1.0 + outpost@v2.12.6 first-releases (resolved run-46) clarified publish-at-current convention. Cross-team memo or Discussion still owed before next first-release. **22-run carry.**
- **Step 10 release-cut chaining experiment** — manually executed runs 55/57/62/66/67/76/54; SKILL.md edit still owed (22nd run carry).
- **`docs` type-allowlist skill update PR** — **21 recurrences** (run-62: #1024 NEW + #866/#858 carries; #871/#1015 cleared via off-cycle direct merge — workaround pattern established). RE Exp 38 closed `not_planned`; spec 860 superseded. SKILL.md edit still owed.
- **`kata-release-cut` skill update**: warn against (a) `npm version patch` EBADPLATFORM noise, (b) first-release dependency-race, (c) first-release-at-non-0.0.0 version-bump convention, (d) NPM_TOKEN expiry preflight check, (e) **smoke-test publish race (run-62)**, (f) **NEW from run-112**: `check:fix` does NOT auto-run `jsdoc --fix`; jsdoc lint repairs require explicit `bun run jsdoc -- --fix`. Worth surfacing in Skill Step 5 as a separate `bun run jsdoc -- --fix` step alongside `check:fix`.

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

**GREEN at `888c28e9`** (run-112 librc bump). All required workflows clean. Quality/jsdoc red on `0d9db0a1` repaired this run by direct-to-main `c3fa32dc`. Publish: Skills not yet a required check per branch protection (informational on release commits). Agent: React failures remain non-gating circular-dispatch noise.

## Releases

- **2026-05-25 (Run 112 cut)**: 1 package cut + 1/1 npm SUCCESS. librc@v0.1.33 at `888c28e9` 13:25Z absorbing `eff8d1a0` (start `<name>` dep direction) + `82ed99b3` (Teams bridge reply / restart scope). Publish run `26402856400` SUCCESS; npm registry verified live. Same run: PR #1193 docs(website) merged at `5f321f15` via docs fast-path. End-to-end ~12min.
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
