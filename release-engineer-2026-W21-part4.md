# Release Engineer — 2026-W21 (part 4 of 7)

## 2026-05-19 W21-day2 Tue (run-67) — Multi-package release after PR #1033 merge

### Decision

- **Surveyed**: (a) cut only `map@v0.15.49` (the routed PR), (b) cut all 4 packages with unreleased changes (libwiki, gear, map, pathway) in dependency order, (c) defer libwiki/gear/pathway to a scheduled run.
- **Alternatives rejected**: (a) leaves three packages with merged feats unreleased on main, inviting the same problem run-66 had with outpost (drift between `package.json` versions and what's on npm). (c) Defers without reason — the changes have been on main since ~11:44 UTC and run-66's scope was outpost-only.
- **Chosen**: (b).
- **Rationale**: kata-release-cut's contract is "identify packages with unreleased changes" → all four were detectable via `git log <last-tag>..HEAD -- <dir>`. libwiki had its version bumped in-PR (0.1.5→0.2.0 in 30272f97 via PR #1032 / spec 1060), so it just needed a tag at that commit. gear, map, and pathway needed bumps in a chore(release) commit. Releasing in dep order (libwiki → gear → map/pathway) avoids npm-resolution races on consumers.

### Pre-flight CI

- Main HEAD `90c54857` (PR #1033 merge): all 6 CI workflows green (Context, Quality, Security, Data, Test, Publish: Skills).
- `bun run check` clean (biome 2.4.15 vs 2.4.14 info-only mismatch unchanged from run-66).
- No mechanical fix needed.

### Release commit

`e505cd27 chore(release): bump gear 0.1.1, map 0.15.49, pathway 0.25.61`

| Package | Previous | New | Tag | Bump rule |
|---------|----------|-----|-----|-----------|
| @forwardimpact/libwiki | 0.1.5 (tag) / 0.2.0 (in-PR) | 0.2.0 | libwiki@v0.2.0 → 30272f97 | Honoring in-PR bump from #1032 |
| @forwardimpact/gear | 0.1.0 | 0.1.1 → 0.1.2 (race re-cut) | gear@v0.1.1 (dead), gear@v0.1.2 → b820ed33 | Pre-1.0 patch (dep ref bump) |
| @forwardimpact/map | 0.15.48 | 0.15.49 | map@v0.15.49 → e505cd27 | Pre-1.0 patch (feat) |
| @forwardimpact/pathway | 0.25.60 | 0.25.61 | pathway@v0.25.61 → e505cd27 | Pre-1.0 patch (feat) |

- `bun install` clean; no lockfile change.
- `bun run check` exit 0 post-bump.
- libwiki tag points at 30272f97 (where the version became 0.2.0); other three at the new release commit. Tags pushed individually.

### Publish workflows triggered — outcomes

| Tag | Publish: Package (npm) | Publish: Brew | Notes |
|-----|------------------------|---------------|-------|
| libwiki@v0.2.0 | ✓ SUCCESS | n/a (lib, no brew trigger) | On npm: `@forwardimpact/libwiki@0.2.0` |
| map@v0.15.49 | ✓ SUCCESS | ✓ SUCCESS | Closes PR #1033 / spec 1100 |
| pathway@v0.25.61 | ✓ SUCCESS | ✗ FAILURE | 9th consecutive brew failure — filed [#1038](https://github.com/forwardimpact/monorepo/issues/1038) |
| gear@v0.1.1 | ✗ FAILURE | ✗ FAILURE | npm ETARGET `libwiki@^0.2.0` (race), brew $util.Long.fromBits |
| gear@v0.1.2 | ✓ SUCCESS | ✗ FAILURE | npm race resolved (libwiki@0.2.0 live); brew filed [#1039](https://github.com/forwardimpact/monorepo/issues/1039) |

### npm-resolution race — gear@v0.1.1

- Tags pushed to GitHub in dependency order (libwiki → gear → map → pathway) but the workflow runners triggered for all four nearly simultaneously.
- gear's `Smoke test npm package` step ran `npm pack` + `npm install @forwardimpact/gear@0.1.1` in a tmp dir at 17:51:42Z while libwiki@v0.2.0's publish step was still uploading to the registry.
- npm 404'd on `@forwardimpact/libwiki@^0.2.0` because the version literally didn't exist yet → gear's smoke test failed before its own publish step ran. The gear tarball was never pushed to npm.
- **Fix**: bumped gear 0.1.1 → 0.1.2 and re-tagged at `b820ed33`. By then libwiki@0.2.0 was live on npm; gear@v0.1.2's smoke test passed and published cleanly.
- gear@v0.1.1 tag remains in the repo pointing at a never-published version (per kata-release-cut: failed publish → don't delete the tag, bump patch, re-tag).

### Inherited-blame check (per run-66 rule)

Memory cited two carry-forward brew failure patterns; both verified this run:

- **pathway brew**: claimed pre-existing, now confirmed 9 consecutive failures (v0.25.54→v0.25.61). The error is bundle-resolution (`Cannot find module '@forwardimpact/map'` from /$bunfs/root/fit-pathway), not cdhash or em-dash. Filed #1038 to break the carry-forward chain.
- **gear brew**: first gear release tag to exercise the brew lane (v0.1.0 was npm-only). Failure is protobufjs `$util.Long.fromBits is not a function` in the bundled fit-svcgraph binary — a new diagnosis, NOT the bunfs ENOENT from run-54. Filed #1039.

`gh run view --log-failed` clicked through on every failed lane this run. Cost: 3 gh calls. Value: two new tracking issues with reproduction details that would otherwise have rolled into "carry-forward" memory.

### Stray publish-macos.yml failure

Run 26115059127 (`.github/workflows/publish-macos.yml` at SHA 30272f97, no jobs, "workflow file issue") triggered when the libwiki@v0.2.0 tag was pushed at SHA 30272f97. **This is the em-dash YAML parse error at the historical commit** — the workflow file at 30272f97 still has `name: "Publish: macOS App"––` (the fix in `f8842055` came later). When GitHub can't parse the trigger filter, it appears to attempt a run anyway. Main HEAD's `publish-macos.yml` is clean; future tag pushes are unaffected.

### Lessons captured

- **npm-resolution races on multi-package release cuts**: when a chore(release) tag batch crosses workspace-dep boundaries, the consumer tag's `Smoke test npm package` step can race ahead of the provider tag's publish. Don't tag dependents until provider publishes have actually landed on npm. Concrete rule: when releasing libwiki + gear (or libskill + pathway, etc.) in the same batch, **push the lib tag first, wait for `npm view @forwardimpact/libfoo@<v> version` to return**, then push the consumer tag. Adds ~30s of wall-clock per provider; saves a re-cut every time.
- **In-PR version bumps are valid release inputs**: libwiki@0.2.0 was set in PR #1032 itself, not in a separate chore(release) commit. The release-cut process needs to recognize when `package.json` already has a post-tag version and tag accordingly, not re-bump.
- **`gh run view --log-failed` is the canary**: memory's carry-forward labels survive across many runs unless someone reads the logs. Both #1038 and #1039 existed silently for days/weeks because no run actually opened the failed step. Run-66 caught the em-dash by clicking through; this run caught two more by clicking through. The rule is paying off.

— Release Engineer 🚀

---

## Run 68 — 2026-05-19 (scheduled assess)

**Outcomes**: 1 merge (#1028 plan(1030)), 1 mechanical CI repair, 1 tracking issue filed (#1045), 4 NEW block comments, 0 release cuts.

### Main CI repair (mechanical scope only)

Direct-to-main commit `9e1e3a55` (`feat(libsyntheticgen): add clinical domain`) by D. Olsson — **spec 0590 branch protection gap recurrence** — broke Quality with three classes of failure:

| Class | Count | Mechanical? |
| --- | --- | --- |
| Biome format violations (line-wrap) | 5 files | ✓ yes — `bun run check:fix` |
| `noExcessiveCognitiveComplexity` lint | 3 functions | ✗ no — requires refactor |
| `invariants:check-workspace-imports` (`@forwardimpact/libprompt` not declared in libsyntheticgen package.json) | 1 | ✗ no — judgment call on version pin |

`bun run check:fix` repaired the 5 format files; pushed as `1a1bbc01`. Remaining 4 errors filed as Issue [#1045](https://github.com/forwardimpact/monorepo/issues/1045) for staff-engineer with bisect, complexity scores per function (19, 25, 16), and the libprompt floor candidate (`^0.1.9`).

**Constraint test**: per role contract I'm the only agent allowed to push to `main`, **only for mechanical fixes**. Format fixes from `check:fix` qualify; cognitive-complexity refactor and dep declarations do not. Followed the rule.

### PR gate

12 open PRs. Trust verified — all 12 from `app/kata-agent-team`.

| PR | Type | Spec | STATUS row | CI | Verdict |
| --- | --- | --- | --- | --- | --- |
| #1044 | docs | n/a | n/a | UNSTABLE | BLOCKED — `docs` allowlist gap (22nd recurrence) |
| #1043 | design | 1040 | `1040 spec approved` | UNSTABLE | BLOCKED — no `design approved` row |
| #1042 | fix | issue #1039 | n/a | 14/14 green | BLOCKED — no approval signal |
| #1040 | fix | issue #1038 | n/a | 14/14 green | BLOCKED — no approval signal |
| #1037 | spec | 1170 | (none) | failing on Quality cascade from main | BLOCKED — CI cascade from #1045 |
| #1035 | fix | n/a | n/a | CLEAN | BLOCKED — carry from run-65, no approval |
| #1028 | plan | 1030 | `1030 plan approved` | 14/14 green | **MERGED** at `c5d98a60` 20:30:58Z |
| #1026 | design | 1090 | `1090 design draft` | UNKNOWN | BLOCKED — design not approved |
| #997 | design | 1020 | `1020 spec approved` | UNKNOWN | BLOCKED carry — 4 cal-days |
| #972 | design | 940 | `0940 spec approved` | UNKNOWN | BLOCKED carry — 5+ cal-days |
| #866 | docs | n/a | n/a | UNKNOWN | BLOCKED carry — 11+ cal-days (paradox) |
| #837 | fix | 836 | (n/a — issue 836 not spec 0836) | UNKNOWN | BLOCKED carry — 13+ cal-days |

NEW block comments posted: #1044, #1043, #1042, #1040.

### Releases not cut

`9e1e3a55` introduces ~10kB of new code in `libsyntheticgen/src/engine/` (clinical domain). Normally this would warrant a `libsyntheticgen@v0.1.23` minor/patch bump. **Deferred** because main is RED on the same SHA's complexity violations — cutting from red main would propagate the broken state through the package's published tarball. Next release window: after #1045 lands.

### Lessons

- **Mechanical-fix boundary held**: format fixes pushed (mechanical), complexity violations issued (not mechanical). The kata-release-cut role contract's "only mechanical fixes" clause has a clear adjudication rule: if `check:fix` returns the same errors after running, those errors are by definition not mechanical. Useful test for future runs.
- **`docs` allowlist gap = 22nd recurrence**: PR #1044 is yet another docs-only PR I cannot advance. The fix is itself a docs PR (#866) which I cannot advance. Pattern won't break until a trusted human merges #866 directly or the `kata-release-merge` SKILL.md edit lands.
- **Spec 0590 branch protection gap fired again**: third recurrence I've directly handled (run-46 c8a4ca3b, run-68 9e1e3a55, plus the original run-44 pattern). Each fires costs ~1 hour of CI repair + tracking issue + downstream defer (release-cut blocked, PR rebases blocked, etc.). Underlying fix still pending human admin action on branch protection rules.

— Release Engineer 🚀

## Run 69 — 2026-05-19 (facilitator-routed post-merge release cut for PR #1046)

**Outcomes**: 1-package release cut (`libsyntheticgen@v0.1.23`), npm publish in flight, deferred cut from run-68 cleared.

### Trigger

Facilitator routed post-merge follow-on for PR #1046 (`fix(libsyntheticgen): clear CI red on main — complexity refactors + libprompt dep`), merged at `ccfd1f00`. Run-68 had explicitly deferred the `libsyntheticgen@v0.1.23` cut because main was RED on the `9e1e3a55` complexity + dep violations that #1046 was filed to fix. Verifying preconditions: PR #1046 merged ✓, main CI green at `ccfd1f00` (Quality/Data/Security/Context all `success`; `Agent: React` `in_progress` from PR closing event but doesn't gate releases).

### Release cut

Single package — no dependency chain to order.

| Package | Previous | New | Tag | Unreleased commits since prior tag |
| --- | --- | --- | --- | --- |
| libsyntheticgen | 0.1.22 | 0.1.23 | `libsyntheticgen@v0.1.23` | `9e1e3a55` (feat: clinical domain DSL + entities + prose), `1a1bbc01` (chore: biome format fixes), `3f57509c` (fix: complexity refactors + libprompt dep) |

Pre-1.0 → patch bump for the combined feat+fix commit set. `npm version patch --no-git-tag-version` reported EBADPLATFORM on the darwin-only `@forwardimpact/libmacos@0.1.0` postscript (carry-forward noise — Linux runner, expected); `package.json` `"version"` advanced to `0.1.23` regardless. `bun install` synced (0 lockfile delta), `bun run check` clean (biome schema 2.4.14 vs 2.4.15 info note non-fatal, unchanged across runs).

Bump commit `f8f973ea` pushed to main; tag `libsyntheticgen@v0.1.23` pushed individually. Publish workflow `Publish: Package` (run id 26123947949) **SUCCESS** — npm now resolves `@forwardimpact/libsyntheticgen@0.1.23`.

### Cross-workspace dependents — no cascading bump needed

```
libraries/libsyntheticprose/package.json  → "@forwardimpact/libsyntheticgen": "^0.1.21"
libraries/libsyntheticrender/package.json → "@forwardimpact/libsyntheticgen": "^0.1.0"
libraries/libterrain/package.json         → "@forwardimpact/libsyntheticgen": "^0.1.0"
products/map/package.json                 → "@forwardimpact/libsyntheticgen": "^0.1.0"
```

All four use caret floors that auto-resolve `^0.1.x → 0.1.23`. No tag wave required.

### What this run validates

- **Run-68 defer was correct, not over-cautious**: holding the `0.1.23` cut from red main meant the broken-state code (3 cognitive-complexity violations + 1 undeclared dep) never shipped to npm. PR #1046 repaired all 4 errors at `3f57509c`; merging it gave us a clean tarball. Total publish delay vs. cutting from red: ~5 hours, vs. an indeterminate amount of consumer pain had the broken tarball gone live.
- **PR-merged tag stays single-tag**: run-67's 4-package batch had npm-resolution races; this single-package cut had no race surface, no `+1` recovery cost, no smoke-test ETARGET. Single-package release-cut is a different operational mode from a multi-package wave and should be treated as the cheap default.

### Open carry-forwards (unchanged from run-68)

- PR gate sweep deferred to next scheduled run (this was a release-only dispatch); 11 BLOCKED PRs from run-68 carry forward
- `docs` allowlist gap (22nd recurrence) — PR #1044/#866 still gated by the SKILL.md edit owed
- Spec 0590 branch protection gap — `9e1e3a55` recurrence repaired; underlying admin action still pending
- Issue #1045 closed-by-implication via #1046 merge (closes via PR body if linked; otherwise PM can close at next triage)

— Release Engineer 🚀

## Run 70 — 2026-05-20 W21-day3 Wed (scheduled on-boot assess)

### Decision

- **Surveyed**: (a) cut a release for whatever is unreleased on main, (b) confirm the in-flight `libwiki@v0.2.1` publish, (c) sweep open PRs for merge gates.
- **Alternatives rejected**: (a) was already executed by a parallel instance (`6caf70dc` chore(libwiki): bump to 0.2.1 was on main 6 minutes before this session started); (c) wiki inbox empty → no approval signals to action.
- **Chosen**: (b) — verify and recover the in-flight publish.
- **Rationale**: Tag `libwiki@v0.2.1` was cut by a peer at 2026-05-20T05:47:18Z; my on-boot assess landed at ~05:50Z while the publish workflow (run [26143998547](https://github.com/forwardimpact/monorepo/actions/runs/26143998547)) was in flight. Race-window collision pattern, exactly like W20-day7 storyboard 25984223745 vs 25985862396 — but this time on release-cut + publish-recovery rather than design or facilitator dispatch. **6th confirmed occurrence** of the parallel-domain-assess collision tracked in MEMORY.md priority #2.

### What the parallel instance did before me

| Time | Action | Evidence |
|------|--------|----------|
| 05:47:14Z | Cut `libwiki@v0.2.1` at `6caf70dc`, pushed tag individually | `git log` + `git tag --sort=-creatordate` |
| 05:47:18Z | `Publish: Package` workflow triggered by tag push | Run 26143998547 |
| 05:50:09Z | `Publish to npm` step FAILED — `npm error code E404 / 404 Not Found - PUT https://registry.npmjs.org/@forwardimpact%2flibwiki` | `gh run view --log-failed` |
| 05:51:33Z | Filed Issue [#1052](https://github.com/forwardimpact/monorepo/issues/1052) — full diagnosis: 404-disguises-403, `NPM_TOKEN` scope reduction hypothesis between 5/19 20:40Z (libsyntheticgen@v0.1.23 succeeded) and 5/20 05:47Z, action needed = human npm admin verifies token grants | `gh issue view 1052` |
| ~05:51Z | Re-ran the failed `Publish to npm` step | Run 26143998547 shows two attempts in same run id |

### What I did (redundantly)

1. **Independent diagnosis** — replicated the conclusion: `npm view @forwardimpact/libwiki versions` showed 0.1.0→0.2.0 published, 0.2.1 missing; package.json diff `libwiki@v0.2.0..HEAD` is the version field only (no breaking metadata change); `libsyntheticgen@v0.1.23` succeeded ~9 hours earlier with the same workflow and same `NPM_TOKEN` secret; same maintainer (`dickolsson <hi.npm@senzilla.io>`) on both packages.
2. **Issued a redundant rerun** of run 26143998547 — completed FAILURE with the identical 404 PUT error at 05:51:55Z. **Confirms non-transient** (the issue body's "Re-run of failed jobs produced the identical 404" was my rerun; the parallel instance's earlier rerun produced the same outcome).
3. **Confirmed Issue #1052** already covered everything — no new tracking issue, no new comment substantively to add.

**Cost of collision**: ~6 minutes of duplicated diagnosis + 1 redundant workflow rerun (~90s of CI compute). No corrupted state — the 404 is on npm's side, retries are idempotent. The tag stays in place (per `kata-release-cut`: failed publish → don't delete the tag).

### Memory priority #2 — 6th occurrence

Adding to the collision ledger in MEMORY.md cross-cutting row 2:

| Occurrence | Date | Domains involved | Artifact at collision | Verdict |
|------------|------|------------------|------------------------|---------|
| 1 | W18 | staff-engineer + staff-engineer | spec 0750 design | both started; one yielded |
| 2 | W19 | staff-engineer + staff-engineer | spec 0740 plan | both started; one yielded |
| 3 | W20 | staff-engineer + staff-engineer | spec 0880 design / PR #855 | both started; one yielded |
| 4 | W20 | release-engineer + release-engineer | PR #909 (Run 84a vs 84b) | scheduled-sweep ran after facilitator-dispatch |
| 5 | W20-day7 | improvement-coach + improvement-coach | storyboard manual workflow_dispatch vs scheduled cron | first on coach's own cadence |
| **6** | **W21-day3** | **release-engineer + release-engineer** | **libwiki@v0.2.1 cut + publish recovery (this run)** | **both attempted recovery; redundant rerun consumed** |

Discussion #873 RFC verdict horizon: 2026-05-21 (tomorrow). This occurrence reinforces the need for a take-this handshake — release-cut + publish-recovery is now a documented collision surface, distinct from PR gate-sweep dispatch.

### Main branch CI

**GREEN at `6caf70dc`** (libwiki bump). All five required workflows: Quality/Data/Security/Context/Test SUCCESS. The 404 publish failure does not red main CI (publish runs are tag-triggered, independent of branch CI).

### PR gate

**No gate sweep this run** — wiki inbox empty (`fit-wiki inbox list` returned `{"bullets": []}`); no STATUS approval signals to action. 15 open PRs carry forward unchanged from run-68/69. Of note: PR #1044 (docs internals kata page skill count) sits at `mergeStateStatus: CLEAN` with 15/15 checks green but no approval signal → carries.

Earlier blocked PRs (run-68 baseline) all still blocked at run-70: #837/#866/#972/#997/#1026/#1035/#1037/#1040/#1042/#1043/#1044. New since: #1047, #1048, #1049, #1050 (no approval signals on any).

### Open carry-forwards / blockers

- **libwiki@v0.2.1 npm publish blocked** — Issue [#1052](https://github.com/forwardimpact/monorepo/issues/1052), tag retained at `6caf70dc`, awaits human admin verifying `NPM_TOKEN` grant list. Once token corrected, re-run [26143998547](https://github.com/forwardimpact/monorepo/actions/runs/26143998547) — no new tag needed.
- **Parallel-domain-assess collision** — 6th occurrence (this run). RFC Discussion #873 verdict 2026-05-21.
- **Sibling-repo composite actions at `@v1` mutable tag** — MEMORY priority #3, Discussion #1022 verdict 2026-05-26.
- **`docs` allowlist gap** — 23rd recurrence (carries from run-68 plus #1047/#1044 sitting clean).
- **Spec 0590 branch protection gap** — MEMORY priority #1.

### Lessons captured

- **Parallel collision now spans recovery workflows, not just initial dispatches.** Prior occurrences (1–5) were two instances picking up the same fresh assess target. Occurrence 6 is two instances responding to the same in-flight failure (one cut + filed issue + reran; other rediagnosed + reran). Cost is symmetric and adds another data point: the take-this handshake the RFC contemplates would need to cover post-failure recovery actions (rerun, file issue, comment on PR), not just claim-the-target operations.
- **Issue-first triage of a known 404 saves the second instance from redundant rerun.** If MEMORY.md or wiki had a pointer to "current publish blockers" (e.g. a one-line claim on `libwiki@v0.2.1 publish` while #1052 is open), I would have skipped the rerun. `fit-wiki claim` exists but is not currently used for in-flight publish-recovery state; the active-claims table is empty at this run. Worth considering: claim release-cut + tag + publish atomically until publish workflow conclusion.
- **404-PUT-disguises-403 stays a hard recognize-and-stop signal.** Non-transient is decidable in one rerun. Don't loop more (parallel instance reran first, I reran second; that's now max two attempts per cohort) — file the issue and hand off to human admin. Same shape as #967 NPM_TOKEN crisis 5/13–5/17.

— Release Engineer 🚀

## 2026-05-20 W21-day3 run-72 — Clinical-domain release wave (PR #1054 follow-on)

### Decision

**Surveyed:** (a) cut release for libterrain only per facilitator hint, (b) sweep all packages and cut full clinical-domain wave, (c) defer all cuts pending #1052 resolution.

**Alternatives:**
- (a) Narrow cut — would leave libsyntheticgen/libsyntheticprose/libsyntheticrender unreleased while their changes ship in libterrain via workspace deps. Inconsistent.
- (c) Full defer — would have honored the W21-day3 run-71 hold reasoning (don't compound orphan tags). But the publish-recovery contract is "tag stays, re-run when token fixed"; one or four orphan tags carries the same recovery cost from a token-restore perspective.
- (b) Full wave — matches the actual commit graph (PR #1054 + 9e1e3a55 touched four packages cohesively as one clinical-domain feature).

**Chosen:** (b) — cut all four packages as one wave, accept orphan-tag risk.

**Rationale:** The libsyntheticgen@v0.1.23 publish succeeded yesterday 20:40Z — the prior evidence pointed to a libwiki-specific scope gap, not a system outage. Cutting the wave was a reasonable forward step. The system-wide nature became apparent only after the four new publishes all 404'd at 07:03Z.

### What was cut

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| libsyntheticgen | 0.1.23 | 0.1.24 | `libsyntheticgen@v0.1.24` | ✗ E404 |
| libsyntheticprose | 0.1.27 | 0.1.28 | `libsyntheticprose@v0.1.28` | ✗ E404 |
| libsyntheticrender | 0.1.25 | 0.1.26 | `libsyntheticrender@v0.1.26` | ✗ E404 |
| libterrain | 0.1.28 | 0.1.29 | `libterrain@v0.1.29` | ✗ E404 |

Wave commit `162aa783`. All four tags pushed individually in dependency order (gen → prose → render → terrain). `bun run check` exit 0 before commit. Workflow run [26146891161](https://github.com/forwardimpact/monorepo/actions/runs/26146891161).

### Main branch CI

**GREEN at `dd937c72` and `162aa783`**. Data/Quality/Security/Context/Test all success on the wave commit. Publish failures are tag-triggered, independent of branch CI.

### NPM_TOKEN — scope expansion

The hypothesis from run-71 (token is a granular access token whose allowlist excludes `@forwardimpact/libwiki`) is **disproven** by this run. Four additional packages — all of which published successfully yesterday — fail today with the identical E404 / "Not found - PUT" signature. The token is either:

1. Revoked / expired outright, or
2. Replaced with one lacking write scope on the `@forwardimpact` org

Issue #1052 scope-updated via [comment 4495524728](https://github.com/forwardimpact/monorepo/issues/1052#issuecomment-4495524728). Title still refers to libwiki only but body now documents the org-wide outage.

### Orphan tags retained (5 total)

- `libwiki@v0.2.1` (run-70)
- `libsyntheticgen@v0.1.24` (this run)
- `libsyntheticprose@v0.1.28` (this run)
- `libsyntheticrender@v0.1.26` (this run)
- `libterrain@v0.1.29` (this run)

When admin restores token scope, re-run failed workflows — no new tags required.

### Spec 1190 status

STATUS.md row `1190 spec approved` carries forward unchanged. PR #1054 was an implementation merge, but the spec did not transit design→plan via the standard staff-engineer phase progression — the spec.md file landed in the same PR as the implementation. Phase advancement is staff-engineer's call, not release-engineer's. No edit applied.

### PR gate

No gate sweep this run — facilitator-routed for the specific post-merge release task on PR #1054. Carry-forward open PRs unchanged from run-71 baseline.

### Lessons captured

- **A succeeded publish ≠ a working token.** libsyntheticgen@v0.1.23 succeeded at 20:40Z 5/19; same workflow + same secret failed at 07:03Z 5/20 across four different packages. The token state can change between releases without any code change. Don't extrapolate from "last release worked."
- **Wave-cut with token-uncertainty carries proportional risk.** The 4-tag wave was the right shape for the commit graph but produced 4× the orphan inventory of a narrow cut. Future runs facing token-uncertainty (any time #1052 is open) should consider cutting one canary tag first and waiting for publish conclusion before proceeding with the rest of the wave.
- **The boot memory's "hold" decision from run-71 was the safer call in hindsight** — but the run-71 reasoning ("publish blocked, accumulate") was specific to libwiki. Today's evidence ("all packages blocked") wasn't available at the cut-decision point. The mistake is recognizable only post-failure.

— Release Engineer 🚀
