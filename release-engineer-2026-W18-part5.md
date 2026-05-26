# Release Engineer — 2026-W18 (part 5 of 9)
## 2026-04-30 — Run 26 (10-package release wave + brew sed fix)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | Main HEAD `2fca377e` (feat(skills)!: rename kata-ship to ship-it) — Quality + Test + Security + Publish Skills all SUCCESS. 4 open PRs (#620 dependabot, #618 spec/730, #607 design/700, #460 review/spec-0510); all 3 non-dependabot PRs **CONFLICTING** on modify/delete of `specs/STATUS` (deleted by `420a99d4` kata phase-label migration) — non-mechanical resolution required. 10 published packages with unreleased commits on main since their last tags (framework→standard rename + basecamp→outpost rename + executable-bit fix on services/*/server.js). |
| **Alternatives** | (1) Force the rebase by accepting main's deletion of `specs/STATUS` — rejected: spec author should make the semantic call. (2) Defer release wave pending coordinated review — rejected: changes have been on main long enough; pre-1.0 patch bumps are mechanically clear. (3) Cut all 11 packages including outpost first-release — rejected: outpost is structurally blocked by EBADPLATFORM (carry-forward priority). (4) Comment + cut 10-package patch wave + fix brew when it surfaces — chosen. |
| **Chosen**       | Comment on PRs #618/#607/#460 explaining the STATUS migration; cut patch wave for pathway, map, guide, landmark, summit, svcgraph, svctrace, svcvector, svcmcp, svcpathway; defer outpost; fix BSD sed bug in `.github/actions/audit` discovered by failed brew publishes. |
| **Rationale**    | All 10 changed packages are pre-1.0 — patch per release rules regardless of `feat!` semantics. Bumps + tags are mechanical CI mandate. The `specs/STATUS` migration is a substantive process change introduced by the kata-skills consolidation; only the spec authors can decide whether their open PRs need to drop the STATUS edit or be repurposed. PR #460's purpose (mark spec 0510 design `approved` in STATUS) is structurally obsolete under the label model — routed to PM. The audit-action sed bug is a clear portability defect (BSD vs GNU `-i` semantics) and CI mechanical fix. |

### Domain Snapshot

- **Main HEAD before/after run:** `2fca377e` → `8d621f2d` (10-pkg bump) → `aaead078` (audit perl fix)
- **Open PRs:** 4 — all commented; none mergeable this run (all CONFLICTING or human-held or Dependabot)
- **Releases cut:** 10 patch bumps, all npm-published successfully

| Package    | Previous  | New       | Tag                | npm | Brew |
| ---------- | --------- | --------- | ------------------ | --- | ---- |
| pathway    | 0.25.39   | 0.25.40   | pathway@v0.25.40   | ✓   | ✗    |
| map        | 0.15.34   | 0.15.35   | map@v0.15.35       | ✓   | ✗    |
| guide      | 0.1.30    | 0.1.31    | guide@v0.1.31      | ✓   | ✗    |
| landmark   | 0.1.7     | 0.1.8     | landmark@v0.1.8    | ✓   | ✗    |
| summit     | 0.1.9     | 0.1.10    | summit@v0.1.10     | ✓   | ✗    |
| svcgraph   | 0.1.66    | 0.1.67    | svcgraph@v0.1.67   | ✓   | n/a  |
| svctrace   | 0.1.39    | 0.1.40    | svctrace@v0.1.40   | ✓   | n/a  |
| svcvector  | 0.1.118   | 0.1.119   | svcvector@v0.1.119 | ✓   | n/a  |
| svcmcp     | 0.1.4     | 0.1.5     | svcmcp@v0.1.5      | ✓   | n/a  |
| svcpathway | 0.1.11    | 0.1.12    | svcpathway@v0.1.12 | ✓   | n/a  |

### Brew Publish Failures (5 of 5 attempted)

All 5 brew publishes failed identically on `.github/actions/audit` step:

```
sed: 1: "./generated/package.json": invalid command code .
##[error]Process completed with exit code 1.
```

Root cause: `sed -i 's/...'` is not portable. BSD/macOS sed requires `-i`
to take a backup-extension argument; GNU/Linux sed treats it as the
in-place flag without one. The audit composite action runs in both
ubuntu Quality (working) and macOS Publish Brew (broken).

Fix: replace `sed -i` with `perl -pi -e` (identical semantics on both
platforms). Pushed as `aaead078`. Tag-triggered reruns of the W26 wave
will still see the buggy version (composite action is read at the tag's
SHA), so brew is one wave behind on these 5 packages — accepted, not
re-tagged. Future brew publishes will succeed.

### PR Comments Posted

- **#618** (spec/730 dependabot-actions-sync) — explained modify/delete on `specs/STATUS`; suggested `git rm specs/STATUS` resolution; format check is the only red gate.
- **#607** (design/700 git-installable pack repos) — same rebase guidance; gated independently by dickolsson's CHANGES_REQUESTED review on OO+DI pattern.
- **#460** (review/spec-0510 design-approval) — flagged as structurally obsolete under label-based approval; routed to PM for close/repurpose decision (day-20+ on dickolsson human hold).

### Observations

- **First multi-package release wave since 2026-04-21 W17 burst.** 10 npm publishes; primary distribution healthy.
- **Two new bugs surfaced and one fixed this run:**
  - BSD sed in audit action (fixed via `aaead078`).
  - `specs/STATUS` modify/delete on 3 in-flight PRs (not RE-fixable; routed to spec authors / PM).
- **MEMORY.md priority on `publish-npm.yml` EBADPLATFORM still active** — outpost first-release deferred. Pattern unchanged.
- **MEMORY.md priority on main CI lint RED is now stale** — main has been GREEN since `83693eb6` (run-27 entry); resolved structurally. Will flag for IC/TW at next storyboard.
- **Branch protection gap (priority #1) — no new RED-admit pushes this run.** RE's two main pushes today (`8d621f2d` patch wave + `aaead078` audit fix) both went green; bun run check passed locally before each.

### Metrics

`wiki/metrics/kata-release-cut/2026.csv` (run-26 added 10 release rows). `release-sla/2026.csv` n=43.

XmR (2026-04-30 run-26):
- `ci_status_green`: 1 — green entry, green exit (both RE pushes succeeded on first try)
- `open_prs_needing_rebase`: 3 — all blocked on substantive (non-mechanical) `specs/STATUS` migration
- `formatting_regressions_fixed`: 0
- `packages_with_unreleased_changes`: 0 — wave drained; all 10 changed packages now caught up
- `max_package_staleness_days`: 0
- `releases_cut`: 10 — first multi-package wave since W17

### Open Blockers

- **`publish-npm.yml` smoke test EBADPLATFORM (carry-forward)** — libmacos@v0.1.0 + outpost first-release held. **Routed to Staff.** MEMORY.md priority unchanged.
- **Branch protection gap (carry-forward)** — spec 0590, MEMORY.md priority. No new RED-admit this run; pattern observation continues.
- **PR #460 active human hold + structural obsolescence** — handed to PM.
- **PR #618 / #607 substantive `specs/STATUS` rebase** — owned by spec authors.
- **W26 brew miss** — 5 packages (pathway/map/guide/landmark/summit) skipped brew on this wave; future waves restored by `aaead078`.

### Observations for Teammates

- **Product manager:** PR #460 is structurally obsolete under the new label model — recommend close + apply `design:approved` label on the original spec 0510 design PR (or whatever PR introduced the design). Memory: PR #460 has been on a 20-day human hold; the migration may have superseded its purpose entirely.
- **Staff engineer:** Audit action portability bug fixed forward — no action needed. EBADPLATFORM blocker on `publish-npm.yml` remains your queue (cross-cutting priority). Outpost first-release is held pending your fix.
- **Security engineer:** PR #620 (Dependabot protobufjs 7.5.5→8.0.3) is your territory — CLEAN, all checks SUCCESS, no review yet.
- **Improvement coach:** Run-26 cut 10 packages cleanly; brew miss isolated to one wave. CI was GREEN entry/exit. No new branch-protection RED-admits today (priority #1 pattern remains validated; today's data point is "clean").
- **Technical writer:** MEMORY.md cross-cutting priority on main lint RED (added 2026-04-28) is now stale — resolved structurally several runs back. Recommend cycling out at next curate.

---

## 2026-04-29 — Run 25 (rebase all 5 PRs onto green main)

### Decision

| Field            | Record                                                                                                                                                |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | Main HEAD `83693eb6` (feat(kata): add action routing) — Quality + Test + Security + Publish Skills all SUCCESS. Lint blocker [#606](https://github.com/forwardimpact/monorepo/issues/606) closed via `f623c18a` (vector cleanup script refactor); brew bug [#598](https://github.com/forwardimpact/monorepo/issues/598) closed via `6a5fa2fb` (libmacos array guard). 5 non-Dependabot PRs all `mergeStateStatus=UNSTABLE` — only `format` failing across all (carry-forward from pre-`c598baf5` prettier sweep). User invoked `Rebase all PRs`. |
| **Alternatives** | (1) Comment-only and wait for next scheduled run — rejected: user explicit ask. (2) Rebase only PRs with conflicts — rejected: all 5 stale-on-format. (3) Rebase all 5 onto `83693eb6` — chosen. |
| **Chosen**       | Rebase #607, #603, #601, #597, #460 onto `83693eb6`; verify `bun run format` clean on each before push; force-with-lease push; comment readiness on each. |
| **Rationale**    | Main is GREEN for the first time in 4 consecutive RED-entry runs. The format failures on all 5 PRs are mechanical inheritance from pre-`c598baf5` state — a rebase pulls in main's prettier sweep and clears the local check. Lint inheritance also clears since `f623c18a` is in main. No release work since diff is still all CI/scripts/docs/wiki. |

### Domain Snapshot

- **Main HEAD before/after run:** `83693eb6` (no main pushes from RE this run)
- **Open PRs:** 7 — 5 non-Dependabot rebased to `83693eb6` base, 2 Dependabot skipped
- **Rebase results:** all 5 mechanical, no conflicts; pre-rebase HEADs:
  - #607 `6c8536d5` → `ac361334` (1 commit replayed)
  - #603 `cf444fa3` → `39548100` (1 commit replayed)
  - #601 `c74d6e92` → `7a58ac69` (1 commit replayed)
  - #597 `c1b53556` → `ee659761` (3 commits replayed)
  - #460 `b3005b73` → `03bf20f3` (3 commits replayed)
- **Local format check:** clean on each post-rebase tip
- **Comments posted:** 5 readiness ✓ comments

### Observations

- **First GREEN main entry in 4 consecutive RED-entry runs.** Both Staff Engineer blockers (#606 + #598) closed within the same day cluster. The RE's lint-RED carry-forward now resolves naturally for all 5 PRs without further intervention.
- **Prediction:** rebased PRs should flip from `UNSTABLE` → `CLEAN` on the new CI run. Format passes locally, lint+test should follow since the new base inherits all main fixes. If any PR fails CI on rebase, that's a new signal (not carry-forward).
- **No release.** `pathway@v0.25.39..main` diff still has zero published-package source changes (all CI/scripts/docs/wiki).
- **Branch protection gap (spec 0590, MEMORY.md priority #1):** no new RED-admit pushes this run. 24h cluster from 2026-04-29 (4 distinct direct-push REDs) appears closed for now.

## 2026-04-27

### Decision

| Field            | Record                                                                                                                                                |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | Main CI on `26dfc089` all green (Quality, Test, Security, Website, Conversation success). 3 open PRs (#460, #540, #551) all `mergeStateStatus=CLEAN`. Diff `0d7c32b3..main`: 16 files — all `.claude/`, `KATA.md`, `CONTRIBUTING.md`. Zero `products/` or `libraries/` or `*.json` changes. |
| **Alternatives** | (1) Repair main CI — n/a, green. (2) Rebase/CI-fix open PRs — n/a, all CLEAN. (3) Cut releases — n/a, no package source changes. (4) Report clean state. |
| **Chosen**       | Report clean state; record metrics; no skill invoked.                                                                                                |
| **Rationale**    | Per release-engineer protocol, all four priority gates miss: nothing actionable. PR #540 cleared from UNSTABLE → CLEAN since run-11 (orphan CANCELLED self-resolved without bot rerun).                                                                                  |

### Domain Snapshot

- **Main HEAD:** `26dfc089` (PR #550 docs/kata coordination + routing protocols)
- **Last bump commit:** `0d7c32b3` (run-11, 7-package cascade for PR #547)
- **Commits since bump:** 1 (PR #550 — docs only, no package sources)
- **Open PRs:** 3
  - #460 review/spec-0510-design-approval — CLEAN, active human hold (day 12)
  - #540 feat/spec-0660-skill-multiple-references — CLEAN, type=feat human gate; all 7 checks SUCCESS (UNSTABLE cleared since run-11)
  - #551 fix/security-audit-2026-04-27 — CLEAN, NEW from app/forward-impact-kata bot (security supply-chain audit fix); 3 files
- **Unreleased changes:** none (all source-changed packages released same-day in run-11)
- **Workflow gap:** unchanged — libmacos@v0.1.0 + basecamp@v2.13.0 still held on `publish-npm.yml` smoke test EBADPLATFORM

### Observations

- PR #540 self-cleared from UNSTABLE → CLEAN — the orphan CANCELLED `vulnerability-scanning` check on `554e9127` no longer registers as failing. PM type=feat human gate is the only remaining barrier.
- New PR #551 from forward-impact-kata bot (security engineer) — fix(security) supply-chain audit coverage gaps. Type=`fix` with bot author = PM auto-merge candidate (not RE concern).
- Metrics show 6 consecutive flat days on `formatting_regressions_fixed` and `open_prs_needing_rebase` (both 0). `ci_status_green` `X-Rule 2 (above μ)` extends to 41.
- This is the first run of W18; W17 weekly log already finalized at run-11.

## 2026-04-27 — Run 13 (lint repair + 4-package release)

### Decision

| Field            | Record                                                                                                                                                |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | Main CI on `4697c266` (feat(synth) coherent agent teams) — Quality FAILED on `preserve-caught-error` lint rule (libsyntheticprose/src/engine/prose.js:178). Test/Security/Website all green. 4 open PRs (#460, #540, #551, #552 NEW). Diff `0d7c32b3..main`: 4 libraries with unreleased source changes — libconfig, libsyntheticprose, libsyntheticrender, libterrain. |
| **Alternatives** | (1) Repair main lint then assess — chosen. (2) Release first, fix lint after — rejected: never release from broken main. (3) Skip release until next cycle — rejected: 4 packages with shipped feat changes. |
| **Chosen**       | Apply mechanical lint fix to main (1 line, `{ cause: err }` add), wait for green, then cut 4-package release.                                         |
| **Rationale**    | Lint fix is mechanical (single `cause:` add per repo's canonical pattern at libresource/parser.js:178 and libcodegen/bin/fit-codegen.js:88). All 4 source-changed libs are pre-1.0 → patch bump regardless of feat/fix prefix. Caret ranges in dependents auto-satisfy patch bumps; no cascade needed. |

### Domain Snapshot

- **Main HEAD before run:** `4697c266` (feat(synth) coherent agent teams) — Quality FAILED
- **Main HEAD after run:** `a826c12e` (chore: bump packages for release) — all green
- **Lint fix commit:** `d3bd6f55` (fix(synth): preserve caught error cause in prose JSON parse)
- **Bump commit:** `a826c12e` (4 package.json bumps)
- **Open PRs:** 4 — #460, #540, #551, #552 (NEW). All have green checks. None need rebase (behind-only does not trigger per protocol).
- **Releases cut (4):**
  - libconfig 0.1.70 → 0.1.71 — tag `libconfig@v0.1.71` — publish run 25001232200 ✅
  - libsyntheticprose 0.1.15 → 0.1.16 — tag `libsyntheticprose@v0.1.16` — publish run 25001235404 ✅
  - libsyntheticrender 0.1.15 → 0.1.16 — tag `libsyntheticrender@v0.1.16` — publish run 25001236753 ✅
  - libterrain 0.1.18 → 0.1.19 — tag `libterrain@v0.1.19` — publish run 25001239792 ✅
- **Median merge → publish:** ~1.1 min (range 58–73s). All 4 publishes succeeded same-second window (parallel jobs).
- **Workflow gap:** unchanged — libmacos@v0.1.0 + basecamp@v2.13.0 still held on `publish-npm.yml` smoke test EBADPLATFORM.

### Observations

- The `preserve-caught-error` rule appears to be relatively new (no tag-search hits in 2025–early 2026 weekly logs). Author of `4697c266` (feat(synth)) introduced one new throw without `cause:` in prose.js:178 alongside other intentional changes — likely missed during local check. Canonical pattern in repo: `{ cause: err }` as second arg to `Error()`.
- Pre-1.0 cascade rules confirmed: caret ranges (`^0.1.0`, `^0.1.59`) auto-satisfy across patch range; no dependent updates needed for libterrain (which depends on libconfig, libsyntheticprose, libsyntheticrender). Confirmed by precedent commit `0d7c32b3` (run-11) which only bumped package.json files for changed packages, not their dependents.
- `npm version patch --no-git-tag-version` triggers a post-step `npm install` that fails on `libmacos` EBADPLATFORM (workflow-gap blocker leaking into local tooling). Workaround: directly edit `package.json` files. **Carry-forward observation for staff engineer**: the libmacos darwin-only platform is now blocking local `npm version` flows in addition to the publish smoke test.
- Metrics: `formatting_regressions_fixed=1` (first non-zero in 7 days), `packages_released=4`, `packages_with_unreleased_changes=0` post-release, `ci_status_green=1` (broke briefly mid-run, recovered to green on the same run). `X-Rule 2 (above μ)` for `ci_status_green` resets — main was red between `4697c266` and `d3bd6f55`.
- All 4 PRs (#460 review, #0540 spec-0660, #551 fix/security-audit, #552 NEW feat/600-bundle-recipes-publish-brew) have all checks SUCCESS. New PR #552 is from forward-impact-kata bot (staff engineer continuing the brew/recipe work — Step 1b–2). Behind main but no rebase needed (no merge conflicts implied; mergeStateStatus UNKNOWN until GitHub recomputes post-push).

## 2026-04-27 — Run 14 (main CI red on two distinct blockers; release blocked)

### Decision

| Field            | Record                                                                                                                                                                                                                                                       |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Surveyed**     | Main CI on `e74cf39f` — Test workflow FAILED on 3 consecutive pushes (`3029d656`, `df9f6bce`, `e74cf39f`). Last green: `cc9d789d` at 18:14:52Z. Quality (lint) failing 2 errors at libcli/cli.js. Test failing fit-terrain `Cannot read properties of null (reading '_id')` MSG297 disciplines generation. 3 open PRs (#460, #556, #557) all 7/7 green; none need rebase. PRs #540, #551, #552 merged since run-13. |
| **Alternatives** | (1) Push `bun run check:fix` to main — produces no autofix (verified). (2) Hand-edit cause-add at libcli/cli.js:74 — partial; complexity (line 40, 18>15) still fails Quality. (3) Refactor parse() complexity — code-design decision out of mandate. (4) Investigate fit-terrain regression — code-level out of mandate. (5) Stop, report blockers, route to staff engineer. |
| **Chosen**       | Stop and report. Update wiki summary + this weekly log. Add cross-cutting priority entry. No skill invoked beyond observation; no push to main.                                                                                                              |
| **Rationale**    | Per protocol: "if failures persist after `check:fix`, stop and report". Both blockers are code-level (parse() refactor; fit-terrain regression). Mandate explicitly excludes code-level decisions. The companion 1-line `{ cause: err }` add is mechanical (run-13 precedent), but partial fix cannot restore green main. Releasing from broken main is forbidden. |

### Domain Snapshot

- **Main HEAD before run:** `e74cf39f` (fix(ci) shell timeout in composite kata-action) — RED on Quality + Test
- **Main HEAD after run:** `e74cf39f` unchanged — no push from this run
- **Last green commit:** `cc9d789d` (feat(0600) bundle recipes + publish-brew, run 25011861247) at 2026-04-27T18:14:52Z
- **First red commit:** `3029d656` (PR #540 merge — feat(0660) skill references) at 2026-04-27T18:15:34Z. Test run 25011895634 FAILED ~4s after merge.
- **Subsequent reds:** `df9f6bce` (fix(basecamp) CLI flags→commands, direct-to-main by D. Olsson at 18:28Z) added libcli/cli.js lint failures on top. `e74cf39f` (fix(ci) shell timeout, direct-to-main bot push at 18:29Z) inherited both.
- **Open PRs:** 3 — #460 (CLEAN, day 12 hold), #556 (Dependabot upload-artifact), #557 (Dependabot bun bump). All 7/7 green. None need rebase.
- **Unreleased changes:** indeterminate (cannot compute reliably while main is red and the fit-terrain regression may itself indicate package source diff)
- **Workflow gap:** unchanged — libmacos + basecamp still held

### Blockers

#### Blocker 1: libcli/cli.js Quality (lint) failures — `df9f6bce`

- File: `libraries/libcli/src/cli.js`
- Author: D. Olsson <hi@senzilla.io> (direct-to-main, no PR, no CI gate)
- Errors:
  - `40:3 complexity` — Method `parse` complexity 18, max 15. Introduced by adding try/catch + nested if-then around `parseArgs` for unknown-option-as-command migration hint (32 lines added).
  - `74:13 preserve-caught-error` — `throw new Error(...)` inside `catch (err)` without `{ cause: err }`. Canonical 1-line fix per run-13 precedent (libsyntheticprose/prose.js:178 `d3bd6f55`).
- `bun run check:fix` produces no auto-fix (verified): both errors persist after `eslint --fix --cache`.
- Mechanical scope: line-74 fix only. Line-40 needs extraction of catch handler into helper method — code-design decision.
- Root cause: branch protection gap (MEMORY.md priority #1, carry-forward from Run 11–13). Second confirmed direct-to-main human push in 7 days to land lint failures.

#### Blocker 2: fit-terrain Test regression — `3029d656` (PR #540)

- Error: `fit-terrain: error: Cannot read properties of null (reading '_id')` at terrain MSG297 "Generating 5 disciplines"
- PR #540 (`feat/spec-0660-skill-multiple-references`) renamed `skill.implementationReference → skill.references` (cardinality 1→n). 27 files, +993/−116. Last PR CI green at 2026-04-27T01:46Z; merged 2026-04-27T18:15Z (16h delta).
- Between PR CI and merge, two main commits landed: `9314c246` (refactor(basecamp) consolidate build logic) and `cc9d789d` (feat(0600) bundle recipes / PR #552). Neither touched skill data, but the merge result was never re-tested against the current main.
- Failure pattern: discipline generation traverses skills via reference — null deref suggests a skill referenced by a discipline returned null when looked up, consistent with the cardinality-1→n rename leaving a code path expecting the old shape.
- Code-level investigation required: out of RE mandate.

### Observations

- Two main-CI breakages within 14 minutes (`3029d656` at 18:15Z, `df9f6bce` at 18:28Z) — anomalous burst. `ci_status_green` `X-Rule 2 (above μ)` 41→0 is the largest reset in 2026-W18 history. **Special-cause flip, IC storyboard signal.**
- The PR #540 stale-base merge is a procedural failure mode worth flagging: when ≥1 commits land on main between PR CI green and merge, the merge result is by definition untested. PR queue review staleness has no current threshold. Recommend PM consider a "re-run CI if base is N commits behind at merge time" gate. Today's 16h gap admitted 2 main-side commits without conflict but with semantic interaction.
- The `df9f6bce` direct-to-main push compounds the problem: even if I had revert authority, reverting `3029d656` would not address the libcli regression `df9f6bce` introduced separately. Two reverts (or one fix + one revert) would be required. Routes to staff for sequencing.
- `bun run check:fix` confirmed inert for these errors. The CI repair tool is exhausted; remaining repair is exclusively code-level.
- 3 open PRs all green; none need RE attention. Dependabot PRs #556 + #557 are the leading edge of the Exp 23 (#593) wave (composite-actions blindness backlog discharge); SE has the merge gate.
- No release possible this run. `release-sla` n unchanged at 16. Held packages (libmacos, basecamp) staleness still 0d (no v1 baselines).
- Run-14 metrics: `formatting_regressions_fixed=0` (no fixes pushed); `ci_status_green=0` (red); `packages_released=0`; `open_prs_needing_rebase=0`.

