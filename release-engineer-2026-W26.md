# Release Engineer — 2026-W26

## 2026-06-23

### Decision

Cut pathway@v0.26.6 (pre-1.0 patch) on demand for fix #1799; package live on npm, binaries GitHub Release blocked pending human macos-signing approval.

### Pathway on-demand release cut — pathway@v0.26.6

On-demand pathway release cut — pathway@v0.26.6 (0.26.5 -> 0.26.6, pre-1.0 patch). User-invoked, motivated by fix #1799 (baa05b9a). PRE-FLIGHT: main RED on Quality(format) at baa05b9a (biome wanted multi-line skillMatrix in products/pathway/test/job-description.test.js from #1799); mechanical fix via bun run check:fix (format-only 10-line diff), committed f34f942c + pushed to main, CI re-verified GREEN on f34f942c (Build/Test/Quality/Context/Security/Data success). wiki:fix surfaced only pre-existing improvement-coach W24/W25 heading-grammar errors (unrelated, non-blocking); Kata: Dispatch red is agent-orch non-blocking. SWEEP since pathway@v0.26.5 (tag prefix confirmed via resolve-package): 4 commits — fix #1799 (src/formatters/job/description.js), fix #1797 4c63d4a8 (src/commands/agent-io.js + formatters/agent/profile.js + agent.template.md, second real source fix captured), spec(2020) #1739 275514ba (test-only), my style f34f942c. Pre-1.0 -> patch -> 0.26.6. BUMP/VERIFY: npm version patch, bun install resync (only package.json changed), bun run check exit 0 (biome schema info only), bun test products/pathway 148 pass/0 fail. Commit 935ecbf6 FF-pushed (f34f942c..935ecbf6); tag pathway@v0.26.6 pushed individually. PUBLISH: Publish: Package SUCCESS (run 28016713694), npm-live @forwardimpact/pathway@0.26.6 verified. Publish: Binaries (run 28016714347) built both matrix targets (linux-x64+darwin-arm64 success) but final package job WAITING on macos-signing env requiring 1 human reviewer — same gate class as carry #1786; append-only against tag, no re-cut owed. NEEDS HUMAN: approve macos-signing deployment to complete the binaries GitHub Release. SCOPE held to pathway; other packages out of scope (prior full-sweep B=ae4f9f9f run-610); no chainable baseline change (scoped on-demand, not a sweep). 0 api_errors.

## 2026-06-25

### Decision

Cut libcoaligned@v0.1.15 (pre-1.0 patch) on demand to release fix #1802 (frontmatter excluded from instruction budgets), which was on main but unreleased; package verified live on npm.

### libcoaligned on-demand release cut — libcoaligned@v0.1.15

On-demand libcoaligned release cut — libcoaligned@v0.1.15 (0.1.14 -> 0.1.15, pre-1.0 patch). User-invoked, motivated by fix #1802 (1b51560b: exclude YAML frontmatter from instruction line/word budgets) which was on main but unreleased — `git merge-base --is-ancestor 1b51560b libcoaligned@v0.1.14` returned NO, latest tag pointed at be679fb9 (before the fix). PRE-FLIGHT: main GREEN at 585a5626 (Quality/Context/Data/Security/Build/Test/Publish:Skills all success). SWEEP since libcoaligned@v0.1.14: 2 commits under libraries/libcoaligned/ — fix #1802 1b51560b (src/instructions.js stripFrontmatter + 2 tests), fix(ci) #1803 4107d6e9 (test/instructions.test.js, Finder->Polaris rename repair). Both fixes, pre-1.0 -> patch -> 0.1.15. Package publishable (not private, has publishConfig; no prepack/prepare/prepublishOnly). BUMP/VERIFY: npm version patch (disturbed node_modules, restored via bun install — only package.json changed, no lockfile drift), bun run check exit 0 (biome schema 2.4.14-vs-2.4.16 info only, pre-existing non-blocking; coaligned invariants + instructions + jtbd all pass). Commit 34be39fd FF-pushed (585a5626..34be39fd); tag libcoaligned@v0.1.15 pushed individually. PUBLISH: Publish: Package SUCCESS, npm-live @forwardimpact/libcoaligned@0.1.15 verified (dist-tags.latest=0.1.15). SCOPE held to libcoaligned; other packages out of scope (scoped on-demand, not a full sweep); no chainable baseline change. 0 api_errors.
