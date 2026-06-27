# Release Engineer — 2026-W26

## 2026-06-23

### Decision

Cut pathway@v0.26.6 (pre-1.0 patch) on demand for fix #1799; package live on npm, binaries GitHub Release blocked pending human macos-signing approval.

### Pathway on-demand release cut — pathway@v0.26.6

On-demand pathway release cut — pathway@v0.26.6 (0.26.5 -> 0.26.6, pre-1.0 patch). User-invoked, motivated by fix #1799 (baa05b9a). PRE-FLIGHT: main RED on Quality(format) at baa05b9a (biome wanted multi-line skillMatrix in products/pathway/test/job-description.test.js from #1799); mechanical fix via bun run check:fix (format-only 10-line diff), committed f34f942c + pushed to main, CI re-verified GREEN on f34f942c (Build/Test/Quality/Context/Security/Data success). wiki:fix surfaced only pre-existing improvement-coach W24/W25 heading-grammar errors (unrelated, non-blocking); Kata: Dispatch red is agent-orch non-blocking. SWEEP since pathway@v0.26.5 (tag prefix confirmed via resolve-package): 4 commits — fix #1799 (src/formatters/job/description.js), fix #1797 4c63d4a8 (src/commands/agent-io.js + formatters/agent/profile.js + agent.template.md, second real source fix captured), spec(2020) #1739 275514ba (test-only), my style f34f942c. Pre-1.0 -> patch -> 0.26.6. BUMP/VERIFY: npm version patch, bun install resync (only package.json changed), bun run check exit 0 (biome schema info only), bun test products/pathway 148 pass/0 fail. Commit 935ecbf6 FF-pushed (f34f942c..935ecbf6); tag pathway@v0.26.6 pushed individually. PUBLISH: Publish: Package SUCCESS (run 28016713694), npm-live @forwardimpact/pathway@0.26.6 verified. Publish: Binaries (run 28016714347) built both matrix targets (linux-x64+darwin-arm64 success) but final package job WAITING on macos-signing env requiring 1 human reviewer — same gate class as carry #1786; append-only against tag, no re-cut owed. NEEDS HUMAN: approve macos-signing deployment to complete the binaries GitHub Release. SCOPE held to pathway; other packages out of scope (prior full-sweep B=ae4f9f9f run-610); no chainable baseline change (scoped on-demand, not a sweep). 0 api_errors.

## 2026-06-25

### Decision

Cut libcoaligned@v0.1.15 (pre-1.0 patch) on demand to release fix #1802 (frontmatter excluded from instruction budgets), which was on main but unreleased; package verified live on npm.

Full-sweep cut after PR #1811 (kebab-case standard): 13 packages tagged on e83bb66f, all 13 scoped @forwardimpact/* npm packages live. libskill 6.0.0 MAJOR (breaking input contract), libui 1.4.0 MINOR (backward-compat), outpost 3.8.1 + 10 pre-1.0 patches. map+summit needed a publish re-run (libskill propagation lag). map+libpack launcher (fit-map/fit-pack) publishes red on pre-existing npm name-similarity collision — scoped packages consumable, not a defect. 5 Publish: Binaries gated on macos-signing human approval (carry #1786). Chainable post-cut B=e83bb66f.

### libcoaligned on-demand release cut — libcoaligned@v0.1.15

On-demand libcoaligned release cut — libcoaligned@v0.1.15 (0.1.14 -> 0.1.15, pre-1.0 patch). User-invoked, motivated by fix #1802 (1b51560b: exclude YAML frontmatter from instruction line/word budgets) which was on main but unreleased — `git merge-base --is-ancestor 1b51560b libcoaligned@v0.1.14` returned NO, latest tag pointed at be679fb9 (before the fix). PRE-FLIGHT: main GREEN at 585a5626 (Quality/Context/Data/Security/Build/Test/Publish:Skills all success). SWEEP since libcoaligned@v0.1.14: 2 commits under libraries/libcoaligned/ — fix #1802 1b51560b (src/instructions.js stripFrontmatter + 2 tests), fix(ci) #1803 4107d6e9 (test/instructions.test.js, Finder->Polaris rename repair). Both fixes, pre-1.0 -> patch -> 0.1.15. Package publishable (not private, has publishConfig; no prepack/prepare/prepublishOnly). BUMP/VERIFY: npm version patch (disturbed node_modules, restored via bun install — only package.json changed, no lockfile drift), bun run check exit 0 (biome schema 2.4.14-vs-2.4.16 info only, pre-existing non-blocking; coaligned invariants + instructions + jtbd all pass). Commit 34be39fd FF-pushed (585a5626..34be39fd); tag libcoaligned@v0.1.15 pushed individually. PUBLISH: Publish: Package SUCCESS, npm-live @forwardimpact/libcoaligned@0.1.15 verified (dist-tags.latest=0.1.15). SCOPE held to libcoaligned; other packages out of scope (scoped on-demand, not a full sweep); no chainable baseline change. 0 api_errors.

### Full-sweep release cut after #1811 (kebab-case standard) — 13 packages, e83bb66f

Full-sweep cut (user-invoked /kata-release-cut) after PR #1811 squash-merge **841bb012** (`feat(map)!: kebab-case all standard ids, drop skill.agent.name`). Breaking data shape but output-stable per directive: generated dirnames/SKILL.md frontmatter/pack names byte-identical.

PRE-FLIGHT (READ-DO): push-CI GREEN at HEAD 841bb012 — Build/Test/Security/Quality/Data/Context/Publish:Skills/Website all `success`. Only red is `Kata: Shift` on PRIOR commit **8758e0d0** (scheduled agent-orch, not on the merge commit, not a release-gating workflow — non-blocking). wiki:fix surfaced pre-existing improvement-coach W24 heading-grammar errors (unrelated to bumps, non-blocking). Re-verified per checklist.

SWEEP: per-package against each package's own last tag across all 62 publishable workspace members (products/kata skipped — private). 19 packages had unreleased commits. Per-commit-union packlist test (no package has prepack/prepare/prepublishOnly; no `.npmignore` anywhere): **13 publishable -> CUT**; **6 test-only -> NO-CUT** — libbridge/libhttp/libterrain/svcghbridge/svcmap/svcmsbridge (841bb012 touched only test/** + test fixtures to match kebab ids; zero paths matched any `files` glob; zero manifest-influencing files; verified non-test-path set empty for each).

BUMPS (judgement on whether `!` applies per package public surface):
- **libskill 5.5.4 -> 6.0.0 MAJOR** (post-1.0). `src/agent.js` (the only published change): DISCIPLINE_ABBREVIATIONS keys snake->kebab; generateSkillMarkdown frontmatter `name`/`dirname` now `skillData.id` (was `agent.name`); buildSkillIndex dirname now `skill.id`; generateAgentProfile/buildAgentIndex drop `toKebabCase(track.id)`. Signatures unchanged but **input contract changed** — callers must pass kebab ids + `skill.id`, `agent.name` no longer consulted. `!` applies to libskill's public surface -> major.
- **libui 1.3.2 -> 1.4.0 MINOR** (post-1.0). formatGroupName/formatLevel now split on `[-_]` (was `_`). Purely additive/backward-compatible (snake_case input formats identically). feat, not breaking -> minor.
- **outpost 3.8.0 -> 3.8.1 PATCH** (post-1.0). Only `templates/.claude/**` content (recruiter template id renames, 1-2 lines/file, no deletions). No CLI/binary API surface change -> patch.
- **10 pre-1.0 -> PATCH**: libmock 0.1.12, libpack 0.1.8, libsyntheticgen 0.1.31, libsyntheticprose 0.1.34, libsyntheticrender 0.1.33, map 0.15.61, pathway 0.26.7, summit 0.1.29, landmark 0.1.29, svcpathway 0.1.23.

CROSS-WORKSPACE (libskill MAJOR): updated 5 dependents map/pathway/summit/landmark/svcpathway from `@forwardimpact/libskill: ^5.0.0` to `^6.0.0`. All 5 are in the cut set (re-versioned this run).

BUMP/VERIFY: `bun install` resync (no lockfile drift; only 13 package.json + 5 dep-range edits). `bun run check` exit 0 (format/lint/jsdoc/invariants/context all green). wiki:fix (in check:fix, NOT in check gate) failed only on pre-existing improvement-coach W24 heading-grammar — non-blocking, not my bumps.

COMMIT/TAG/PUSH: commit **e83bb66f** FF-pushed to main (841bb012..e83bb66f). 13 tags pushed individually foundational-first: libskill@v6.0.0 -> libui@v1.4.0 -> libmock@v0.1.12 -> libpack@v0.1.8 -> libsyntheticgen@v0.1.31 -> libsyntheticprose@v0.1.34 -> libsyntheticrender@v0.1.33 -> map@v0.15.61 -> pathway@v0.26.7 -> summit@v0.1.29 -> landmark@v0.1.29 -> outpost@v3.8.1 -> svcpathway@v0.1.23. Never `--tags`.

PUBLISH RESULT: **all 13 scoped @forwardimpact/* live on npm** (verified `npm view ... version`).
- 10 `Publish: Package` SUCCESS first pass.
- **map + summit FAILED first pass at smoke-test** — `ETARGET No matching version found for @forwardimpact/libskill@^6.0.0` (hazard e: registry propagation lag; libskill@6.0.0 published microseconds earlier in same batch). After confirming libskill@6.0.0 live, `gh run rerun --failed` both: **summit re-run SUCCESS** (0.1.29 live); **map re-run scoped publish SUCCESS** (0.15.61 live) but run still red on the bare **fit-map** launcher publish (E403 name-similarity vs `is-map`).
- **libpack** `Publish: Package` red: scoped `@forwardimpact/libpack@0.1.8` published SUCCESS (live), then bare **fit-pack** launcher E403 ("too similar to existing package fixpack"). fit-pack 404 on npm — never publishable; pre-existing structural launcher-naming collision (same class as fit-map, documented prior). NOT a bump defect; scoped package consumable.
- No tag deleted or moved. Launcher-step red is append-only against an already-published scoped package.

BINARIES: 5 `Publish: Binaries` (outpost/landmark/summit/pathway/map) — build matrix linux-x64 + darwin-arm64 SUCCESS, final `package` job WAITING on **macos-signing** environment (1 human reviewer). Carry **#1786** re-cited; append-only against tags, no re-cut owed. **NEEDS HUMAN: approve the macos-signing deployment to complete the GitHub Release binaries.**

PUBLISH-CLASS ISSUES: PR #1811 had no `Fixes #N`; no publish-class issue auto-closed this run requiring a verification comment. Open publish-related #1036 (outpost brew/cdhash) and #1511 (fit-map init crash) were not this merge's targets.

CHAINABLE STATE: range_from=**ae4f9f9f** (prior B, run-610), range_to=**841bb012** (HEAD at classification). Post-cut chainable **B=e83bb66f**. 0 api_errors.

STANDING: launcher-naming collision (fit-map, fit-pack — and prior fit-map) is a recurring class — bare launcher names rejected by npm for similarity to existing packages while scoped packages publish fine. Recurs every release of those packages; candidate to route to product-manager if it recurs (>=2) as a backlog item (rename launchers or accept scoped-only distribution for the colliding ones).

### Post-merge cut after #1812 (libskill SKILL.md name fix) — libskill@v6.0.1, libpack@v0.1.9, c68e166d

Event-driven post-merge assessment (user-invoked /kata-release-cut sweep) after PR #1812 squash-merge **5456aeff** (`fix(skill-packs): sync libskill lockfile range so SKILL.md name is populated`).

PRE-FLIGHT (READ-DO): push-CI GREEN at HEAD 5456aeff — Build/Test/Quality/Data/Context/Security all `success` (re-verified per checklist, re-cited from user pre-flight). inbox list empty (boot count 9 stale). Claimed `release-cut-1812-libskill-libpack` on main.

CLASSIFY: prior chainable B=**e83bb66f** (post kebab-case cut). Per-commit union over **e83bb66f..5456aeff** = single commit 5456aeff touching: `libraries/libskill/src/agent.js` (publishable, in `files: src/**/*.js`), `libraries/libpack/src/stager.js` (publishable, in `files: src/**/*.js,bin/**/*.js`), `libraries/libskill/test/generate-skill-markdown.test.js` (test-only, NOT in libskill `files` — does not itself force a cut), `bun.lock` (root, non-publishable). Neither package private; neither has prepack/prepare/prepublishOnly; no `.npmignore`. **SWEEP-REQUIRED** — 2 packages owe cuts.

BUMPS: **libskill 6.0.0 -> 6.0.1 PATCH** (post-1.0; `fix` — agent.js now throws fail-fast if `skill.id` missing; public contract unchanged, still derives name/dirname from skill.id; not breaking -> patch). **libpack 0.1.8 -> 0.1.9 PATCH** (pre-1.0; stager.js stageFull now throws a clear contract error on missing dirname). libskill patch => no dependent range edits (5 dependents pin `^6.0.0`, still satisfied).

BUMP/VERIFY: `npm version patch --no-git-tag-version` both; `bun install` resync — only the 2 package.json version fields changed, no bun.lock drift (PR #1812 already corrected the `^6.0.0` range). `bun run check` exit 0 (format/lint/jsdoc/invariants/context all green) AFTER setting aside a stray GITIGNORED local build artifact `public/_packs/cl-ml-ops/.../clinical-informatics-engineer--ml-ops.agent.md` (484w > 448 cap) that `coaligned instructions` was scanning locally; not tracked (`.gitignore:72 public/`), invisible to CI, not in my diff, restored after verify. `check:fix` wiki:fix step failed only on pre-existing improvement-coach W24 heading-grammar (unrelated, NOT in the `check` gate).

COMMIT/TAG/PUSH: commit **c68e166d** FF-pushed to main (5456aeff..c68e166d). 2 tags pushed individually (no inter-dependency between libskill and libpack, order indifferent): libskill@v6.0.1, libpack@v0.1.9. Never `--tags`.

PUBLISH RESULT:
- **libskill@v6.0.1** `Publish: Package` run 28206625021 **SUCCESS** — `@forwardimpact/libskill@6.0.1` live on npm (shasum 34d8ad484274e944a129c743ebdd3786e5c4cb97), provenance signed.
- **libpack@v0.1.9** `Publish: Package` run 28206626716 **RED** — but scoped `@forwardimpact/libpack@0.1.9` published SUCCESS and is live (shasum cc870d4cd3c4a810080670fecebccec84e3c4712, provenance signed). The red is the bare **fit-pack** launcher step: E403 "Package name too similar to existing package fixpack". fit-pack 404 on npm (never published). **SECOND occurrence** of this exact collision (first: libpack@v0.1.8 in the kebab-case cut e83bb66f) — recurrence >=2 crossed. NOT a bump defect; the scoped library that owed the cut is fully consumable. No tag deleted/moved; launcher red is append-only against an already-published scoped package.

STANDING CARRY #1786 RE-CITE: 5 `Publish: Binaries` for the kebab-case cut (now at tags outpost@v3.8.1 / landmark@v0.1.29 / summit@v0.1.29 / pathway@v0.26.7 / map@v0.15.61) — build matrix linux-x64 + darwin-arm64 SUCCESS, final `package` job still `in_progress` WAITING on **macos-signing** environment (human approval). Verified run 28198858745: meta + matrix + both builds `success`, `package` in_progress. Still DUE, append-only, no re-cut owed. **NEEDS HUMAN: approve the macos-signing deployment.**

ROUTING: launcher-naming collision class (fit-map E403-vs-is-map / fit-pack E403-vs-fixpack) now confirmed recurring (>=2: fit-pack at v0.1.8 and v0.1.9; fit-map prior). Routing to product-manager for a launcher rename / scoped-only distribution decision (rename launchers/fit-pack + launchers/fit-map, or accept scoped-only). Issue-create was access-denied this session; surfaced to user in report with ready-to-file body. Existing tracking: #1724 (fit-map vs is-map).

CHAINABLE STATE: range_from=**e83bb66f** (prior B), range_to=**5456aeff** (HEAD at classification). Verdict SWEEP-REQUIRED -> 2 cuts. Post-cut chainable **B=c68e166d** (libskill + libpack live; fit-pack launcher block carried, append-only; #1786 binaries re-cited DUE). 0 api_errors.

## 2026-06-27 — Full-sweep release cut (user /kata-release-cut "across the board")

PRE-FLIGHT: push-CI green except **Kata: Shift** red — all failed jobs are agents (release-engineer/staff/security/coach/PM/tech-writer), i.e. the agent-orch cron, not code gates; Test/Build/Quality/Security/Data/Context/Website all success. Non-blocking per precedent.

SWEEP: per-package vs each package's own last tag. 15 packages had unreleased commits; per-commit-union packlist test → **8 CUT** (publishable), **7 NO-CUT** (test-only: libcoaligned/libhttp/libskill/libterrain/svcghbridge/svcmap/svcmsbridge).

BUMPS: **libharness 1.0.0** = FIRST-RELEASE of the pkg renamed from libeval (#2110); npm `@forwardimpact/libharness@0.1.22` was the OLD pkg (now renamed to libmock), so 1.0.0 is a deliberate name-reuse; libwiki/gear/launchers already declare `^1.0.0`; libeval@0.1.66 retired. libmacos 0.1.6→0.1.7 PATCH (posix-spawn per-agent disclaim #2120); libmock 0.1.12→0.1.13 PATCH; libutil 0.1.97→0.1.98 PATCH; libbridge 0.1.17→0.1.18 PATCH; libwiki 0.2.30→0.2.31 PATCH; libxmr 2.1.0→2.2.0 MINOR (post-1.0 feat); outpost 3.8.1→3.9.0 MINOR (post-1.0 feat: least-privilege + Team default KB). No major bumps needing dependent range edits (libharness consumers already ^1.0.0). bun install no lockfile drift; bun run check exit 0.

ORDERING: foundational-first — libharness before libwiki (runtime dep ^1.0.0), libmacos before outpost.

HAZARD (concurrent main movement): main advanced under me mid-push — **#1831** (plan-2130, specs/2130 only, zero overlap) → `git push origin main` rejected non-FF. libharness@v1.0.0 + libmacos@v0.1.7 tags had ALREADY pushed at release commit 259d8f9f. Integrated via **MERGE d955f763** (not rebase) to keep the already-pushed tags immutable and on main history — avoids spurious future enumeration false-positives and avoids re-publish re-trigger. Verified 259d8f9f is ancestor of HEAD.

PUBLISH: all 8 scoped `@forwardimpact/*` `Publish: Package` SUCCESS, npm-live at expected versions (incl libharness@1.0.0 = new/eval code). **outpost `Publish: Binaries` SUCCESS** — outpost@v3.9.0 native binary published, clears the outpost slice of standing #1786. NOTE: the 4 OTHER prior-cut binaries (landmark/summit/pathway/map at kebab-cut tags) were NOT re-cut here; their macos-signing status is unchanged by this run — re-verify next run.

OPS: SSH pushes slow (several 2-min timeouts); confirmed remote tag state via single `ls-remote` round-trip rather than per-tag calls.

CHAINABLE: range_from=**c68e166d** (prior B), range_to=**6506be39** (HEAD at classification). Post-cut chainable **B=d955f763**. 0 api_errors.
