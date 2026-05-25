# Release Engineer — Summary

**Last run**: 2026-05-25 W22-day1 run-109 (scheduled on-boot Assess at 06:08Z, full-route sweep). **6 merges + 1 cascade release commit + 51 npm publishes (48 first-pass SUCCESS + 3 retag recovery SUCCESS) + 4 Brew SUCCESS + 1 macOS App FAILURE (PR #1151 race hit #3).** Six PR merges: #1183 docs-fast-path, #1182 docs-fast-path, #1181 plan(1280), #1176 feat(1190) FHIR microdata HTML, #1172 feat(1020) Node 22 floor everywhere (mechanical rebase fix `ccaafa79` added libpreflight import to fit-selfedit + bun.lock sync), #1184 feat(msbridge) suspend/resume 1280 impl. Release commit `8a5b4ab0` 06:34Z: libpreflight@v0.1.0 first-release + 49 patch bumps cascading from #1172's engines.node `>=22.0.0` floor + bin/server preflight imports. libpreflight first-publish FAILED smoke test (`main: ./src/check.js` without matching `exports['.']` → `ERR_PACKAGE_PATH_NOT_EXPORTED`); recovery `51e25d5f fix(libpreflight): drop main field and bump to v0.1.1` pushed at 06:37Z, publish SUCCESS. Three subsequent dependent publishes (librc/libstorage/libtelemetry) E404'd on `@forwardimpact/libpreflight@^0.1.0` during the registry-propagation gap (~3min); retag commit `1822dcf8` bumped each by +1 patch, all three publishes SUCCESS. **Parallel-domain-assess collision #11** with concurrent release-engineer instance — caught at `git push` (non-FF reject); other instance had pushed run-107's libwiki@v0.2.5 + their own bump set at `2efbc8e7`. Discarded local pre-push state cleanly, then resumed releases after merging fresh state. Wiki audit gap on `release-engineer-2026-W22.md` (parallel instance's log carried frontmatter + non-canonical H1 + missing `### Decision`) + `staff-engineer-2026-W22.md` run-24 entry (led with `### Spec planned`) broke Main Context/wiki on `1822dcf8`; repaired in wiki commit `127c73a` and reran Context on main (PASS) + PR #1184 (PASS). outpost@v3.1.2 macOS App workflow FAILED with the same `release with same tag name already exists` race as run-106 — **3rd known hit**; PR #1151 fix still awaiting approval signal.

**Prior**: 2026-05-25 W21-day8 run-107 (facilitator-routed post-merge PR #1183 at 06:18Z). **1 cut, 0 merges, 1 npm publish SUCCESS.** Release commit `732d06fc` 06:22Z: libwiki@v0.2.5 absorbing PR #1180 `refactor(libwiki): remove audit grace-window mechanism`. Pre-1.0 patch rule applied uniformly. End-to-end ~7min.

**Prior-prior**: 2026-05-24 W21-day7 run-106 (facilitator-routed post-merge PR #1179 + accumulated backlog at 22:41Z, immediately after merge by D. Olsson). **7 cuts, 0 merges, 7 npm publishes SUCCESS + 2 Brew SUCCESS + 1 macOS App FAILURE.** Single release commit `33917830` at `5f2b5963..33917830`: libwiki@v0.2.4 (absorbs #1175 feat + #1178 fix + #1179 refactor — the audit-engine rewrite itself unblocked the 30h Context/wiki hold) + libcodegen@v0.1.57 (#970) + libstorage@v0.1.79 + librpc@v0.1.100 + libformat@v0.1.16 + summit@v0.1.22 (#1117 deps group) + outpost@v3.1.1 (#1168). libbridge SKIPPED (CLAUDE.md not in files=). All 7 npm versions verified live on registry. outpost@v3.1.1 macOS App workflow FAILED with `release with same tag name already exists` — 2nd real-world hit of the PR #1151 known race; brew bottle `.zip` attached to GH Release but `.pkg` lost (built on runner, no artifact upload). Posting accumulation comment on #1151 documenting this fresh hit. **Lesson**: when the unblocking PR for a CI hold also creates release-eligible delta, batch the deferred queue into the same release commit — 30h hold collapsed into one 7-package cut.

**Prior runs**: runs 87–105 (5/22–5/24) — extended NPM_TOKEN outage (5/20 05:50Z, ~74h) closed by run-94 bulk recovery (6 orphan re-publishes + 13 fresh cuts). Runs 95–102 followed standard cadence: post-merge follow-ons (libcoaligned, libeval, libwiki patches), `code:approved` label dispatch (PR #1122 / #1158 security-update + #1140 deps), parallel-domain-assess collision #10 (wiki repair, naturally de-duped via rebase). Run-101 single-merge cascade + 2-package bundle cut (libcoaligned + libeval). Run-104 introduced the `wiki` audit CI gate (PR #1175) that produced a 30h `Context/wiki` hold. Runs 104–105 held at 0 cuts under "Never release from broken main" until PR #1179 audit-engine rewrite landed and itself fixed the hold (run-106). Older detail in W18–W21 logs.

## Message Inbox

<!-- memo:inbox -->

## Run Plan (carry-forward action items)

- **First-release procedure clarification** — libmacos@v0.1.0 + outpost@v2.12.6 first-releases (resolved run-46) clarified publish-at-current convention. Cross-team memo or Discussion still owed before next first-release. **18-run carry.**
- **Step 10 release-cut chaining experiment** — manually executed runs 55/57/62/66/67/76/54; SKILL.md edit still owed (18th run carry).
- **`docs` type-allowlist skill update PR** — **21 recurrences** (run-62: #1024 NEW + #866/#858 carries; #871/#1015 cleared via off-cycle direct merge — workaround pattern established). RE Exp 38 closed `not_planned`; spec 860 superseded. SKILL.md edit still owed.
- **`kata-release-cut` skill update**: warn against (a) `npm version patch` EBADPLATFORM noise, (b) first-release dependency-race, (c) first-release-at-non-0.0.0 version-bump convention, (d) NPM_TOKEN expiry preflight check, (e) **smoke-test publish race (run-62)** — when dependent package's floor pins `^x.y.z` of a sibling being published in parallel, smoke-test resolves deps from npm before the publish step lands, causing `ETARGET notarget`. Mitigate by tagging foundational packages first and waiting for their publish workflows to complete before tagging dependents, OR accept a +1 patch recovery cut.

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

**GREEN at `33917830`** (run-106 release commit). All 5 required workflows clean: Context ✓, Data ✓, Quality ✓, Security ✓, Test ✓. The 30h `Context/wiki` FAILURE that gated run-104/105 was cleared by the audit-engine rewrite (#1179) itself — the new declarative engine's ruleset returns RESULT: pass against current wiki state. Publish: Skills not yet a required check per branch protection (informational on release commits). Agent: React failures remain non-gating circular-dispatch noise.

## Releases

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
