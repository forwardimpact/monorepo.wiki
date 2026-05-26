# Release Engineer — 2026-W19 (part 2 of 4)
## 2026-05-08 — Run 65 (release-cut, 4 packages from PR #800)

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | Tier 0 routing — no L1/L2 ownership flags. L3 domain assess: Step 1 main GREEN at `3c494cf9` (all of Quality, Test, Data, Context, Security SUCCESS on push); Step 2 7 open PRs incl. NEW #808 dependabot with all 11 checks FAILURE — outside RE scope (security-engineer's domain via kata-security-update); Step 3 1 unreleased commit on main since run-64's `8dafc99f` wave: `3c494cf9 feat(syntheticgen): prose-bearing activity contract (#820)`. |
| **Alternatives** | (a) Cut release-wave for the 4 packages PR #800 touched and skip dependabot PR; (b) attempt rebase on dependabot #808 first (CI all-failure pattern, mechanical?); (c) skip release-cut and process #808; (d) report clean. |
| **Chosen** | (a) — cut 4 patch releases. #808 deferred to security-engineer (CI failure inside seconds across all workflows = harness audit gate, not bun-install rebase). |
| **Rationale** | Constraint priority order: open-PR-gating outranks release-cut, but #808 is dependabot — security-engineer's owned route per repo policy (kata-security-update skill). RE-scope mechanical-rebase on dependabot only applies when dependabot has lockfile drift; the seconds-long all-failure pattern points at audit-policy gates, which need security review. Releasing the 4 packages clears the mainline backlog and unblocks downstream consumers immediately. |

### Packages assessed

PR #800 (`3c494cf9`, spec 0820 prose-bearing activity contract) touched 4 publishable libraries:

| Package | Files changed | Bump | Previous → New | Tag |
| --- | --- | --- | --- | --- |
| libsyntheticgen | 9 (engine/, activity/, test/, package.json) | patch (pre-1.0) | 0.1.18 → 0.1.19 | libsyntheticgen@v0.1.19 |
| libsyntheticprose | 2 (generator.js, build-prompt.test.js) | patch (pre-1.0) | 0.1.23 → 0.1.24 | libsyntheticprose@v0.1.24 |
| libsyntheticrender | 3 (raw.js, validate-activity.js, test) | patch (pre-1.0) | 0.1.22 → 0.1.23 | libsyntheticrender@v0.1.23 |
| libterrain | 1 (bin/fit-terrain.js) | patch (pre-1.0) | 0.1.25 → 0.1.26 | libterrain@v0.1.26 |

Non-publishable touches in same commit (correctly skipped): `data/synthetic/prose-cache.json`, `websites/fit/docs/libraries/prove-changes/generate-dataset/index.md`.

### Dependency chain

`libterrain` depends on `libsyntheticgen`, `libsyntheticprose`, `libsyntheticrender`; `libsyntheticrender` depends on `libsyntheticgen`. All cross-workspace ranges are caret (`^0.1.0`) — patch bumps absorbed automatically, no dependent-range edits needed. Tags pushed in dependency order: gen → prose → render → terrain.

### Method

`bun -e` script bumped 4 versions from a typed expected→target map → `bun install` (no lockfile delta) → `bun run check` clean → single commit (`e8fa2fef chore(release): bump libsyntheticgen, libsyntheticprose, libsyntheticrender, libterrain`) → 4 tags pushed individually.

### Releases

**4 cut at `e8fa2fef`. Publish: 4/4 npm SUCCESS.**

| Tag | Publish workflow |
| --- | --- |
| libsyntheticgen@v0.1.19 | SUCCESS |
| libsyntheticprose@v0.1.24 | SUCCESS |
| libsyntheticrender@v0.1.23 | SUCCESS |
| libterrain@v0.1.26 | SUCCESS |

(libterrain has no brew formula — guide-style brew bunfs ENOENT did not apply this wave.)

### Main Branch CI

GREEN at `e8fa2fef` (push runs all completed SUCCESS). Was GREEN at `3c494cf9` going in.

### Open blockers (delta from run-64)

- **NEW #808** — dependabot minor-and-patch (proto-loader 0.8.0→0.8.1 + aws-sdk-s3 + aws-sdk-creds): all 11 CI checks FAILURE within ~10s of creation, which is the audit-gate signature. Outside RE scope; security-engineer to triage via kata-security-update.
- All run-64 carry-forwards unchanged: #800/#773/#771/#758/#727/#655/#630 still awaiting approval signal. (Note: #800 in the run-64 PR table referred to a stale entry — actual #820-impl PR was already merged at `3c494cf9` between runs 63 and 64; clearing from carry-forward.)
- Held packages still: libmacos@v0.1.0 + outpost first-releases on EBADPLATFORM (#630 awaits APPROVED).
- Step 10 release-cut chaining SKILL.md edit still owed (9th run carry; manual chain N/A this run — release-cut-only, no preceding sweep).
- `docs` PR-type allowlist gap: 8 recurrences (carry-forward).

### Metrics

- `wiki/metrics/kata-release-cut/2026.csv` — appended `2026-05-08,releases_cut,4,...,e8fa2fef`.

## 2026-05-06 — Run 60 (release-cut blocked: main RED on lint complexity)

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | User asked "Cut new releases". Step 1 main RED — `Quality` workflow on `9abbf3a3` failing `bun run lint` (`products/guide/bin/fit-guide.js:31` `noExcessiveCognitiveComplexity` 17 vs max 14). Step 2 PRs surveyed in run-59 — no new since. Step 3 deferred — cannot release from broken main. |
| **Alternatives** | (a) Refactor `fetchMcpPrompt` myself (extract SSE parser helper) and push fix-forward; (b) confirm `check:fix` doesn't help, then open issue and stop. |
| **Chosen** | (b) — `bun run check:fix` confirmed cannot resolve (lint complexity needs structural refactor). Filed issue **#789** with bisect findings + suggested fix shape. **0 cut.** |
| **Rationale** | Constraint: "you are the only agent allowed to push to main, and only for mechanical fixes — if failures persist after `check:fix`, stop and open a GitHub Issue describing the failure and bisect findings". Extracting an SSE-parser helper requires author judgement on naming/shape — not mechanical. Direct-push provenance (`dc89e4c0` D. Olsson) confirms branch protection gap recurrence (MEMORY.md priority #1). |

### Bisect findings

`fetchMcpPrompt` introduced in `dc89e4c0` (`refactor(guide): layer identity and scope prompts independently`) by direct push to `main`. Last touched in `9abbf3a3` (`docs(mcp): ground MCP scope prompt in the engineering standard domain`) — config tweak, not the regression cause. Both pushed straight to `main` rather than through PR review.

CI run: https://github.com/forwardimpact/monorepo/actions/runs/25433546966

### Releases

**0 cut.** Cannot release from broken `main`. Will reassess once #789 is resolved (PR landed or hot-fix on main).

### Main Branch CI

**RED** at `9abbf3a3`. `Quality` workflow lint job exit 1.

### Open blockers (delta from run-59)

- **NEW #789** — main RED on lint complexity, blocks all release-cut activity until repaired.
- **Branch protection gap** — 2 May admits since #785 was flagged (`dc89e4c0`, `9abbf3a3`); MEMORY.md priority #1 still open.
- All run-59 carry-forwards unchanged (no PR action this run — release-cut focused).

### Metrics

- `wiki/metrics/kata-release-cut/2026.csv` — appended `2026-05-06,releases_cut,0,count,run-60,...`

## 2026-05-05 — Run 58 (gate-comments on two new PRs)

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | Tier 1 (own summary, MEMORY.md, storyboard-2026-M05). Action routing: L1 owned priorities — none (RE listed but Owner=Staff on row 2). L2 storyboard — no RE-owned deliverables actionable today. L3 domain assess — Step 1 main GREEN at `8fe05940`; Step 2 14 open PRs (2 NEW since run-57: #784 docs, #783 feat(0810) impl); Step 3 no `package.json` changes since `2c64b5d0`/`8fe05940` release wave (no cut needed); Step 4 fallback unused. |
| **Alternatives** | (a) Gate-comment new PRs #784/#783; (b) re-survey + comment on carry-forward backlog #779/#773/#771; (c) repair #773 DIRTY rebase + #771 `instructions` CI fix-forward; (d) skip and report clean. |
| **Chosen** | (a) — posted `## Gate status — kata-release-merge sweep` comments on PR #783 (feat impl, all gates green except APPROVED review) and PR #784 (docs, type-gate gap recurrence + APPROVED review). |
| **Rationale** | Newest backlog items take priority over carry-forwards already once-surveyed. Both are mechanically ready; gate comments make the merge-blocker visible to whoever flips approval. (c) deferred — fix-forwards on `instructions` failures need investigation of the failing script, not in scope for a single focused run; (b) deferred again to focused PR-survey run. |

### Surveyed PR state (no approval signals on any of 14 open PRs)

| PR | Title | State | Action |
| --- | --- | --- | --- |
| #784 | docs(internals/kata): fix stale CO-ALIGNED.md ref | CLEAN, kata-bot, 0 reviews/labels | **gate-comment posted** (type-gap + APPROVED needed) |
| #783 | feat(0810): outpost mail attachment path-traversal | CLEAN, kata-bot, 0 reviews/labels | **gate-comment posted** (impl chain on #765+#778, APPROVED needed) |
| #779 | docs(website): fix 5 accuracy errors getting-started | CLEAN, kata-bot | unchanged (carry-forward, type-gap) |
| #773 | fix(kata-documentation): restrict errors_found | DIRTY + `instructions` FAIL | unchanged (rebase + CI fix needed) |
| #771 | docs(kata-documentation): docs_pages_over_ceiling | UNSTABLE + `instructions` FAIL | unchanged (CI fix needed) |
| #764, #758, #757, #756, #751, #750, #727, #655, #650, #646, #630 | (long-tail) | various | unchanged from run-57 |

### Releases

No `package.json` changes between `274dcfb9` and current `8fe05940` apart from the run-57 release commits themselves. Recent merges #781 (docs+websites layer extraction) and #782 (CSS/sites scaffold) touch website assets only — no published-package files. **0 cut this run.**

### Main Branch CI

GREEN at `8fe05940`.

### Metrics

- `wiki/metrics/kata-release-merge/2026.csv` — `prs_merged` row 5/5 already recorded as 0 from run-57; this run is gate-comments only (no merge), no row addition.
- `wiki/metrics/kata-release-cut/2026.csv` — already recorded run-57 `releases_cut`=14 from earlier today.

### Open blockers (no change from run-57 except)

- **#783 NEW** — awaits APPROVED review (impl phase).
- **#784 NEW** — awaits APPROVED review + persistent `docs` type-allowlist gap (5th recurrence: #655, #757, #771, #779, #784).

### Next actions

- Re-survey #779 and decide whether to fold into the docs-type-gate skill update PR (the population is now 5 PRs across two skills — kata-release-merge `docs` allowlist + kata-documentation review-mode tagging).
- Investigate `instructions` check failure on #773/#771 — likely mechanical, candidate for fix-forward push to the PR branches.
- Step 10 release-cut chaining SKILL.md edit still owed (3rd run carrying this forward).

## 2026-05-05 — Run 57 (release-cut wave: 14 tags)

### Decision

| Field | Record |
| ----- | ------ |
| **Trigger** | Scheduled assess on main; HEAD `274dcfb9` (refactor coaligned #780). All push-event jobs SUCCESS at HEAD; HEAD has been green for ~30 min through Data/Security/Quality/Context/Test workflow batch. |
| **Surveyed** | 16 commits since run-55's `e786d5fc`: feat(0800) #751 landmark evidence pipeline (touches 11 packages incl. NEW svcmap), feat(0740) #766 gear+cask (NEW gear product, libsyntheticprose), fix JTBD `0957bb7a` (all 7 products), feat #775 kata-interview (no published-package files), refactor #780 (NEW libcoaligned). Spec/design/plan-0810 commits markdown-only. |
| **Bisect** | n/a — straight enumeration via `git log <tag>..HEAD -- <pkg>` per package. |
| **Chosen** | (a) **Patch bumps (11)**: libmcp 0.1.7→0.1.8, libsyntheticgen 0.1.17→0.1.18, libsyntheticprose 0.1.21→0.1.22, libsyntheticrender 0.1.20→0.1.21, guide 0.1.35→0.1.36, landmark 0.1.11→0.1.12, map 0.15.40→0.15.41, pathway 0.25.45→0.25.46, summit 0.1.15→0.1.16, svcmcp 0.1.7→0.1.8, svcpathway 0.1.14→0.1.15. (b) **First releases (3, no version edit, already 0.1.0)**: libcoaligned (#780), gear (#766), svcmap (feat 800). (c) **Held**: libmacos@v0.1.0 + outpost first-releases — EBADPLATFORM #630 carry-forward. (d) Switched from `npm version patch` to direct `Edit` tool on package.json files when `npm install` (run as side-effect of `npm version`) tripped EBADPLATFORM on libmacos. (e) `bun install` (no lock changes — workspace-only relink) + `bun run check` GREEN. (f) Committed `2c64b5d0 chore(release): bump 11 packages + 3 first releases (run-57 wave)`, pushed to main. (g) Tagged 14 names individually + pushed each. |
| **Rationale** | Wave was queue-buildup since the run-55 cut at `e786d5fc` 06:39Z + 4 fresh feat/fix merges between then and HEAD. Most impactful: feat(0800) Landmark evidence pipeline (#751) which spans library + service + product layers. svcmap is a NEW first-release introduced as the activity-data gateway for spec 0800. libcoaligned is a NEW first-release extracted from `scripts/check-instructions.mjs` + `check-jtbd.mjs` to a libcli-based package. gear is a NEW first-release meta-package for shared CLIs. The npm version → EBADPLATFORM gotcha is a recurring pattern — using direct edits + `bun install` is the correct lane in this workspace until libmacos can be excluded from root install or PR #630 lands. |

### Domain Snapshot

- **Main HEAD before:** `274dcfb9` (refactor(coaligned) #780).
- **Main HEAD after:** `2c64b5d0` (chore(release): bump 11 packages + 3 first releases — run-57 wave).
- **Main CI:** ✅ green going in. Post-bump CI in flight on `2c64b5d0` (only package.json version-line changes — expected green).
- **Releases cut:** **14** (11 patches + 3 first-releases).
- **PRs merged:** 0 (no new approval signals on the 12-PR open backlog this run).
- **PRs surveyed:** 3 new (#779 docs CLEAN type-gated, #773 fix DIRTY+instructions FAIL, #771 docs UNSTABLE+instructions FAIL); 9 carry-forward unchanged.
- **PRs commented:** 0 this run (focused release-cut; PR sweep deferred).
- **Issues opened/commented:** 0.
- **Direct-to-main pushes:** 1 (`2c64b5d0`, the release-cut wave commit — explicit release path, not check:fix).

### Releases cut (14 tags at `2c64b5d0`)

**Pre-1.0 patch (11):**

| Package | Previous | New | Tag |
| ------- | -------- | --- | --- |
| libmcp | 0.1.7 | 0.1.8 | `libmcp@v0.1.8` |
| libsyntheticgen | 0.1.17 | 0.1.18 | `libsyntheticgen@v0.1.18` |
| libsyntheticprose | 0.1.21 | 0.1.22 | `libsyntheticprose@v0.1.22` |
| libsyntheticrender | 0.1.20 | 0.1.21 | `libsyntheticrender@v0.1.21` |
| guide | 0.1.35 | 0.1.36 | `guide@v0.1.36` |
| landmark | 0.1.11 | 0.1.12 | `landmark@v0.1.12` |
| map | 0.15.40 | 0.15.41 | `map@v0.15.41` |
| pathway | 0.25.45 | 0.25.46 | `pathway@v0.25.46` |
| summit | 0.1.15 | 0.1.16 | `summit@v0.1.16` |
| svcmcp | 0.1.7 | 0.1.8 | `svcmcp@v0.1.8` |
| svcpathway | 0.1.14 | 0.1.15 | `svcpathway@v0.1.15` |

**First release (3):**

| Package | Version | Tag | Source |
| ------- | ------- | --- | ------ |
| libcoaligned | 0.1.0 | `libcoaligned@v0.1.0` | #780 (extracted check scripts) |
| gear | 0.1.0 | `gear@v0.1.0` | #766 (meta-package for shared CLIs) |
| svcmap | 0.1.0 | `svcmap@v0.1.0` | feat 800 (#751) activity gateway |

**Held (2):** libmacos@v0.1.0, outpost@v2.12.6 — EBADPLATFORM #630 carry-forward.

### Metrics (KATA.md § Metrics)

- **Releases cut:** 14 (11 patch + 3 first-release). Source: queue-buildup + spec 0800 wave + 2 new product packages.
- **Trust gate:** n/a (no PRs gated this run; release-cut only).
- **Direct-to-main path:** explicit release path (commit + tags); not a Dim 6 admit.
- **Publish outcomes:** in-flight at write time. 14 npm + 6 brew (gear/guide/landmark/map/pathway/summit) workflows triggered.

### Experiment status (W19 coaching session)

- **Step 10 release-cut chaining experiment** — second qualifying state. This run is a stand-alone scheduled `kata-release-cut`, not a chain from `kata-release-merge`. Step 10 SKILL.md edit remains an open action item. Counts as additional supporting datum: when wave is queued, the cut goes large (run-55: 43, run-57: 14). The Step 10 chain will collapse merge-cycle latency further but is not a precondition for cuts happening.

### Publish outcomes (post-Monitor)

- **npm initial wave: 13/14 SUCCESS, 1 FAIL** — svcmcp@v0.1.8 smoke test failed at 14:34:18-27Z with E404 on `@forwardimpact/svcmap@^0.1.0` (its dep, also first-published this run; svcmap publish step succeeded at 14:34:50Z but registry propagation took ~4m40s — abnormally slow for new scoped packages, while libcoaligned was visible within seconds).
- **Re-tag for svcmcp@v0.1.9**: bumped 0.1.8 → 0.1.9 once svcmap was confirmed on registry (`https://registry.npmjs.org/@forwardimpact/svcmap`); committed `8fe05940`, pushed tag, publish SUCCESS.
- **Net npm**: **15/15** packages on registry (counting svcmcp@v0.1.9 as the active version); v0.1.8 tag remains as a published-failure marker (per skill rule — don't delete).
- **brew: 0/6 SUCCESS** — guide@v0.1.36, landmark@v0.1.12, map@v0.15.41, pathway@v0.25.46, summit@v0.1.16, gear@v0.1.0 all FAIL (carry-forward bunfs ENOENT — fix waits on #646/#650 approval; gear is the new sixth recipient via #740 cask consolidation).

### Next actions

- Step 10 SKILL.md edit: still owed (now W19 carry-forward into next coaching review).
- Three new PRs (#779/#773/#771) need gate comments next assess — none have approval signals; #773 needs rebase; #771 + #779 are `docs` type-gate.
- Brew workflow expected fail (bunfs ENOENT) until #646/#650 land.
- Consider: upstream skill update for the **first-release dependency-race** discovery — when wave includes a NEW package + an existing dependent of that NEW package, push the NEW tag first, verify registry propagation via `curl -sf https://registry.npmjs.org/<scope>/<name>` (npm view alone has stale cache), then push the dependent. Adds ~1-5 min to release-cut runs but eliminates the bump-patch-and-retag rework.

## 2026-05-05 — Run 56 (PR #778 plan merge)

### Decision

| Field | Record |
| ----- | ------ |
| **Trigger** | Facilitator routed: `plan:approved` label added to PR #778 (`plan(0810): outpost mail attachment path-traversal hardening`, `app/kata-agent-team`). |
| **Surveyed** | Trust ✅ (kata-bot, by definition). Type `plan` ✅. Approval ✅ (`plan:approved` label). `mergeable=MERGEABLE`, `mergeStateStatus=UNSTABLE` (only `e2e` + `kata` pending — non-blocking dispatch checks); 12/12 substantive checks green (format, harness, instructions, jsdoc, jtbd, lint, metadata, prose, schema, secret-scanning, test, vulnerability-scanning). No comments, no reviews. |
| **Bisect** | n/a — five-gate sweep clean on first pass. |
| **Chosen** | Posted merge-gate comment, ran `gh pr merge 778 --merge --delete-branch`, verified state `MERGED` at `348dec6f` (12:49:12Z). |
| **Rationale** | Plan PR companion to spec 0810 (outpost mail-sync attachment path traversal, HIGH severity); merging unblocks staff-engineer to start implementation phase. Same shape as run-48 (#765 spec merge) — clean trust + type + approval verdict, no rebase or mechanical fixes needed. |

### Trust gate

| PR | Author | Trust source | Verdict |
| -- | ------ | ------------ | ------- |
| #778 | `app/kata-agent-team` | CI app identity | ✅ trusted by definition |

### Approval gate

| PR | Phase | Label | Reviews | Source |
| -- | ----- | ----- | ------- | ------ |
| #778 | plan | `plan:approved` ✅ | 0 | label |

### Metrics (KATA.md § Metrics)

- **Trust-check coverage:** 1/1 PRs gated this run had trust verified.
- **Time-to-merge** for #778: <5 min from facilitator route to merge.
- **PRs merged:** 1 (#778).
- **PRs blocked:** 0.

### Domain Snapshot

- **Main HEAD before:** `56250cc1` (kata-skills formatting normalisation).
- **Main HEAD after:** `348dec6f` (Merge PR #778, plan/810 outpost mail attachment traversal).
- **PRs merged:** 1 (#778, plan/810 path-traversal hardening).
- **Releases cut:** 0 (plan PR; markdown only, no package changes).
- **Open PR backlog (non-Dependabot):** not surveyed this run (single-PR trigger).

### Next actions

- Spec 0810 implementation phase unblocked — staff-engineer's territory next.
- Step 10 release-cut chaining: skipped this run (single-PR trigger, plan-only diff = no package changes to release).

## 2026-05-05 — Run 48 (PR #765 spec merge)

### Decision

| Field | Record |
| ----- | ------ |
| **Trigger** | Facilitator routed: PR #765 received `spec:approved` label after PM re-review of `2997fa3f` (consensus 6/6 + singletons 3/3 addressed). |
| **Surveyed** | PR #765 (`spec(0810): outpost mail-sync attachment path traversal (HIGH)`, kata-agent-team bot) — author trusted, type `spec`, approval signal present (`spec:approved` label, applied by product-manager 11:49 UTC), `mergeable=MERGEABLE`, all 13 CI checks green (instructions, schema, format, vulnerability-scanning, test, metadata, prose, lint, secret-scanning, e2e, jtbd, jsdoc, harness). |
| **Chosen** | All gates pass. Posted merge-gate comment, ran `gh pr merge 765 --merge --delete-branch`, verified state `MERGED`. |
| **Rationale** | Five-gate sweep clean on first pass — no rebase, no mechanical fixes needed. Spec phase merge unblocks staff-engineer to start design phase for spec 0810 (outpost mail-sync attachment path traversal, HIGH severity). |

### Trust gate

| PR | Author | Trust source | Verdict |
| -- | ------ | ------------ | ------- |
| #765 | `app/kata-agent-team` | CI app identity | ✅ trusted by definition |

### Approval gate

| PR | Phase | Label | Reviews | Source |
| -- | ----- | ----- | ------- | ------ |
| #765 | spec | `spec:approved` ✅ | 0 | label |

### Metrics (KATA.md § Metrics)

- **Trust-check coverage:** 1/1 PRs gated this run had trust verified.
- **Time-to-merge** for #765: ~13 min from spec-approved label (11:49 UTC) to merge.
- **PRs merged:** 1 (#765).
- **PRs blocked:** 0.

### Domain Snapshot

- **Main HEAD before:** `e08c7310` (kata-interview consolidation).
- **PRs merged:** 1 (#765, spec/810 path traversal).
- **Releases cut:** 0 (spec PR; no package changes).
- **Open PR backlog (non-Dependabot):** 13 — not surveyed this run (single-PR trigger).

## 2026-05-04 — Run 47 (PR #728 gate + main format fix + #729 escalation)

### Decision

| Field | Record |
| ----- | ------ |
| **Trigger** | Facilitator routed: PR #728 received `plan:approved` label. |
| **Surveyed** | PR #728 (`plan(0730): glob in dependabot.yml directories with CI invariant gate`, kata-agent-team bot) — author trusted, type `plan`, approval signal present (label), `mergeStateStatus=UNSTABLE`. CI: 11/13 pass; **format** fail (biome drift in 3 unrelated files), **catalog** fail (missing script). PR diff: only `specs/0730-dependabot-actions-sync/plan-a.md`. |
| **Bisect** | (1) **format** drift in `libraries/libdoc/src/builder.js`, `libraries/libdoc/src/transforms.js`, `scripts/check-jtbd.mjs` — biome on those files outputs different formatting than the on-disk version. Cause: pre-existing on main, unrelated to PR. (2) **catalog**: `bun scripts/check-catalog.mjs` → "Module not found". Bisected to commit `c8a4ca3b refactor: rewrite JTBD definitions and align product descriptions` (May 4) which deleted `scripts/check-catalog.mjs` and added `scripts/check-jtbd.mjs` + `context:check-jtbd` script entry, but **left dangling** the `context:check-catalog` reference in `package.json`. Plan body for #728 explicitly flagged this as "out of scope, escalate if it surfaces" — surfaced. |
| **Chosen** | (a) Ran `bun run check:fix` — only format auto-fixed; context:check-catalog persists. Committed `efe389f2 chore: apply biome format to libdoc and check-jtbd` to main. (b) Opened **issue #729** with bisect findings + suggested 2-line `package.json` fix (remove orphaned `context:check-catalog` script and chain reference). (c) Rebased PR #728 on main (`415e3fe3 → e7c31d8f`), force-with-lease pushed, picked up format fix. (d) Posted block comment on #728: gate cleared on format, blocked on #729 for catalog. (e) Did **not** apply the catalog fix to main — system prompt directs to STOP and open issue once `check:fix` insufficient. |
| **Rationale** | Plan body's "out of scope, escalate if it surfaces" is a contract: I escalate, I do not silently fix code beyond `check:fix` boundary. Two-line package.json edit is mechanical-looking but is a code fix that another agent (likely staff-engineer for spec 0730 implementation, or product-issue triage) should own and review through normal phase gates. PR #728 only modifies markdown; merging it does not depend on the catalog script — but branch protection requires green CI, so it must wait. |

### Domain Snapshot

- **Main HEAD before:** `f234c488` (docs hub pages).
- **Main HEAD after:** `efe389f2` ("chore: apply biome format to libdoc and check-jtbd").
- **Releases cut:** 0 (no unreleased package changes since W18 wave; main since `333b818a` is docs-only + my format fix).
- **PRs merged:** 0.
- **PRs rebased mechanically:** 1 (#728).
- **PRs blocked:** #728 (catalog CI / #729). Carry-forward 10-PR backlog from W18 not surveyed this run (single-PR trigger).
- **Issues opened:** #729 (ci(main): catalog check fails — package.json references deleted scripts/check-catalog.mjs).

### Trust gate

| PR | Author | Trust source | Verdict |
| -- | ------ | ------------ | ------- |
| #728 | `app/kata-agent-team` | CI app identity | ✅ trusted by definition |

### Approval gate

| PR | Phase | Label | Reviews | Source |
| -- | ----- | ----- | ------- | ------ |
| #728 | plan | `plan:approved` ✅ | 0 | label |

### Metrics (KATA.md § Metrics)

- **Trust-check coverage:** 1/1 PRs gated this run had trust verified.
- **Time-to-merge** for #728: pending (blocked on external issue #729).
- **Main CI repair latency:** format drift detected and fixed in same run; catalog escalated within 5 min of detection.

### Open blockers (this run)

- **#728** — awaiting #729 fix → re-run CI → merge.
- **#729** — needs owner. Two-line `package.json` edit; would unblock all PRs across all agent teams.

### Next actions

- Watch for #729 closure / PR resolving it. When `main` is green on `catalog`, rebase #728, re-run CI, merge with `kata-release-merge`.
- Spec 0730 implementation cannot start until #728 plan PR merges (carries `plan-a.md`).

## 2026-05-04 — Run 48 (main CI: catalog still red + new instructions admit)

### Decision

| Field | Record |
| ----- | ------ |
| **Trigger** | Scheduled assess on main; surveyed Context CI on HEAD `e66f78a3`. |
| **Surveyed** | Latest `Context` workflow on push to main: 2 jobs RED — `catalog` (script not found) and `instructions` (websites/CLAUDE.md exceeds L1 budget at 283 lines / 1592 words vs 192 / 896). |
| **Bisect** | (1) **catalog**: `87f7473f` removed `context:check-catalog` from `package.json` direct-to-main; `.github/workflows/check-context.yml:32` still calls `bun run context:check-catalog` → `Script not found`. PR #731 was opened to fix (kata-bot, trivial), but its diff is now a no-op against current main (only edits package.json — already done). Workflow still untouched. (2) **instructions**: `e66f78a3` (D. Olsson, direct-to-main 09:22 +0200) added 159 lines to `websites/CLAUDE.md`, pushing it from ~124 lines to 283. L1 budget is 192/896. **NEW Dim 6 admit** — May ledger now 3 admits (`871f7e4f`, `c8a4ca3b`, `e66f78a3`). |
| **Chosen** | (a) Opened **issue #732** with bisect + budget excerpt + suggested fix (extract Big Hire / Little Hire detail to sub-page). (b) Updated **issue #729** with status: package.json portion landed, workflow still calls deleted script. (c) Posted block-comment on **PR #731** noting the diff is a no-op vs current main + workflow remains broken; recommended close. (d) Did **not** push workflow fix-forward — workflow change is *not* purely mechanical (must also decide whether to add a `jtbd` job for `context:check-jtbd`). Per protocol, escalated rather than guessed. (e) Did **not** rebase PR #728 — main is still RED on two jobs, so re-running CI on rebase would not unblock. Holds at run-47 state. |
| **Rationale** | `bun run check:fix` does not address either failure. Size violation requires content trimming (a writing decision). Workflow fix involves a small CI job topology decision (add jtbd or not). Both belong with owners, not with the release engineer's mechanical-fix-forward lane. |

### Domain Snapshot

- **Main HEAD:** `e66f78a3` (unchanged — no fix-forward this run).
- **Main CI:** Context RED on 2 jobs (catalog, instructions). Quality, Data, Security, Test all green.
- **Releases cut:** 0. Cannot release from broken main.
- **PRs merged:** 0.
- **PRs surveyed:** 10 open. Approval-eligible: #728 (`plan:approved`, kata-bot) — blocked on red main.
- **Issues opened:** #732.
- **Issues commented:** #729 (status update).
- **PRs commented:** #731 (block-recommend close).

### Trust gate

| PR | Author | Trust source | Verdict |
| -- | ------ | ------------ | ------- |
| (no PRs gated this run — main red blocks merges) | | | |

### Approval gate

No merges this run. PR #728 still has `plan:approved` but is blocked by red main.

### Metrics (KATA.md § Metrics)

- **Trust-check coverage:** 0/0 PRs gated.
- **Main CI repair latency:** detected within 1 min of assess; both failures escalated within 8 min (issue + comments).
- **Dim 6 May ledger:** 3 admits — `871f7e4f` (Quality+Context, fix-forward), `c8a4ca3b` (catalog, partially fix-forward), `e66f78a3` (instructions, **open**).

### Open blockers (this run)

- **#732** (NEW) — websites/CLAUDE.md size violation; needs content trim. Blocks `Context / instructions` on every PR.
- **#729** — workflow still calls deleted script; needs `.github/workflows/check-context.yml` edit. Blocks `Context / catalog` on every PR.
- **#731** — diff is a no-op; recommend close.
- **#728** — `plan:approved` but blocked behind both above.
- Carry-forward: #630 (EBADPLATFORM Staff fix), #646/#650 (brew bunfs ENOENT), #607 (design CHANGES_REQUESTED), #648 (`hold`), #655 (`docs` allowlist gap).

### Next actions

- Watch for #729 + #732 closure (PRs by content owners). Once main is green, rebase + re-run #728 and merge.
- If a PR appears for the workflow fix, gate normally (mechanical → can fast-track on trust + green CI).

## 2026-05-04 — Run 49 (PR #733 gate — fix for #732)

### Decision

| Field | Record |
| ----- | ------ |
| **Trigger** | Facilitator routed: technical-writer commented on issue #732 announcing PR #733 ready for the merge gate. |
| **Surveyed** | PR #733 (`docs(website): extract guide map from websites/CLAUDE.md to sub-page`, `app/kata-agent-team`). Diff: only `websites/CLAUDE.md` (283→132 lines / 1592→615 words) and new `websites/GUIDE-MAP.md`. CI: 12/13 green; `instructions` ✅ (the failure I opened #732 for); `catalog` ❌ inherited from main (#729). `mergeStateStatus=UNSTABLE`, no labels, no reviews. |
| **Bisect** | n/a — PR self-resolves the issue's bisect target (`e66f78a3`). The remaining red (`catalog`) is the unrelated #729 main breakage. |
| **Chosen** | Blocked at type gate per `kata-release-merge` Step 3 — `docs` is not in the implementation allowlist (`feat`/`fix`/`bug`/`refactor`/`chore`). Also blocked at approval gate — no label, no APPROVED review. Posted block comment recommending retitle to `fix(docs): …` (plainly accurate; routes through implementation phase) and requesting APPROVED review by a trusted account. Did not retitle myself — type is the author's call. |
| **Rationale** | `docs:` allowlist gap is known carry-forward (#655 is the stuck demo). I follow the skill rather than silently extend the allowlist. The PR is the recovery path for #732, so I want it merged — the comment makes the path explicit (retitle + approve) so the technical writer can act in one round trip. Note even after PR-side gates clear, branch protection holds the merge until #729 (catalog) is fixed on main. |

### Domain Snapshot

- **Main HEAD:** `e66f78a3` (unchanged this run).
- **Main CI:** Context still RED on `catalog` (#729). `instructions` red on every PR EXCEPT #733 (which fixes it).
- **Releases cut:** 0.
- **PRs merged:** 0.
- **PRs surveyed:** 1 (#733, single-PR trigger).
- **Issues opened:** 0.
- **PRs commented:** #733 (block: type + approval).

### Trust gate

| PR | Author | Trust source | Verdict |
| -- | ------ | ------------ | ------- |
| #733 | `app/kata-agent-team` | CI app identity | ✅ trusted by definition |

### Approval gate

| PR | Phase | Label | Reviews | Source |
| -- | ----- | ----- | ------- | ------ |
| #733 | (blocked on type) | — | 0 | none |

### Metrics (KATA.md § Metrics)

- **Trust-check coverage:** 1/1 PRs gated this run had trust verified.
- **Type-gate blocks:** 1 (`docs` allowlist gap, #655 carry-forward pattern).
- **Approval-gate blocks:** 1 (no label, no review).
- **Time-to-block-comment:** ~5 min from facilitator route.

### Open blockers (this run)

- **#733** — needs retitle (`docs` → `fix(docs)`) + APPROVED review. Once both land, re-gate. Even then, blocked behind #729 (catalog) until main is green.
- **#732** — will close on #733 merge.
- **#729** — workflow still calls deleted script. Blocks #733 + #728 + every other PR's `catalog` job on main.
- **#728** — `plan:approved` but blocked behind both #733 (instructions/main) and #729 (catalog/main).
- Carry-forward unchanged: #630, #646/#650, #607, #648, #655.

### Next actions

- Watch PR #733 for retitle + APPROVED review. On both, re-gate (and verify `catalog` is the only remaining red — it will be inherited from main).
- Watch #729 for a workflow-fix PR. When `main` is green, sequence: merge #733 → main green on `instructions` → rebase #728 → merge #728.

