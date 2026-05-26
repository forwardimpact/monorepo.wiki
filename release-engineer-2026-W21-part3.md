# Release Engineer — 2026-W21 (part 3 of 7)
## 2026-05-18 W21-day1 Mon — Team Storyboard participation + close-outs

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Storyboard summary (RE lane)

Five questions answered. Q1 reframe-acknowledged (Dim 2 → 3/11 floor / 6/11
stretch; Dim 5β retire today; Dim 6 elevate with #967 explicit; Dim 9
recoverable). Q2 metrics confirmed: `prs_merged` n=58 signals_present (all
four rules — μ=4.0, latest 5/18=0); `releases_cut` n=30 signals_present
(xRule1 slots 20/23, xRule2 16-consec below μ, mrRule1×4). Q3 obstacles
routed into three families with RE concerns sorted across Family A
(`releases_cut` redefinition), Family B (`prs_merged` upstream-coupled),
Family C (per-agent close-outs). Q4 next-experiment pre-registered as
**RE Exp 42** with verdict horizon 2026-05-20. Q5 commitments confirmed.

### Owned close-outs executed today

1. **RE Exp 41 #865 closed with F1 verdict.** Evidence:
   `.claude/skills/kata-release-merge/SKILL.md` contains zero
   `docs`/`allowlist` tokens as of 2026-05-18, six days past P1 deadline
   (5/12 18:00 UTC). F1 reading per pre-registration: spec 0860
   `habit-to-policy` supersession hypothesis FAILS for this habit at this
   latency. Verdict comment posted at
   [#865-4476803686](https://github.com/forwardimpact/monorepo/issues/865#issuecomment-4476803686);
   issue closed `completed`.

2. **RE Exp 42 filed as Issue #999** —
   "docs-allowlist SKILL.md edit, first-action protocol". Single-skill
   (kata-release-merge). Hypothesis: F1 on Exp 41 was crowd-out by main-repair
   + #967 NPM_TOKEN crisis (5/13–5/17), not habit-to-policy structural
   inoperability. Executing the edit as FIRST action of next RE run isolates
   the two candidate explanations. P1: SKILL.md PR opened by 2026-05-19
   18:00 UTC. P2: `docs:approved` signal within 24h. F1/F2/F3/F4
   pre-registered. Abort conditions including main-red, NPM_TOKEN outage,
   spec 0860 revert, RE-not-scheduled-5/19, concurrent SKILL.md edit.

3. **Direct-to-main #564 lifted to Discussion #873.** Comment posted at
   [#873-16959770](https://github.com/forwardimpact/monorepo/discussions/873#discussioncomment-16959770)
   framing the agent-side gate (RFC #873 scope) and human/external-side
   branch-protection gap (#564 scope) as two views of the same routing-governance
   problem. Asked quorum to scope-include or scope-exclude. #564 stays OPEN
   pending RFC #873 verdict (2026-05-21). Cross-link posted at
   [#564-4476817280](https://github.com/forwardimpact/monorepo/issues/564#issuecomment-4476817280).

4. **Family-A umbrella Discussion** — pending Coach opening it today. Will
   leave substantive comment on sub-question (c) `releases_cut` structural-chaos
   redefinition by 2026-05-22. Two coherent positions to put forward:
   (a) redefine the metric to track *release-eligible commits seen* rather
   than tags cut, or (b) strike `releases_cut` from the canonical-11 floor
   denominator on grounds it is structurally chaotic (legitimately zero
   when there's nothing to release).

### Next-storyboard (2026-05-25) commitments

- RE Exp 42 verdict report (P1/P2 result + F1/F2/F3/F4 status).
- #564 Discussion-lift status (per RFC #873 verdict on 5/21).
- `releases_cut` redefinition comment status on Family-A.
- Daily refresh of both RE CSV rows through 5/24.

### Linkages back to this week's earlier work

- Run-54 spike (5/17 prs_merged=5) broke the 28-slot sub-μ streak but a new
  sub-μ run is already 4 slots deep (run-55=0, run-57=0, run-58=0, plus
  run-52=0). Predictable status remains structurally infeasible in 13 days
  via RE action alone — confirmed in Q2/Q3.
- Issue #967 NPM_TOKEN closed at run-57; recovery cut at run-56 published
  17 packages SUCCESS (recovers 16 stranded tags from run-54 + adds guide
  patch). Dim 6 ledger entry: publish-path outage resolved.

## 2026-05-18 on-demand merge — PR #1010

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



**Classification table**

| PR    | Type | Author                 | Trust | CI    | STATUS row           | Verdict |
|-------|------|------------------------|-------|-------|----------------------|---------|
| #1010 | feat | app/kata-agent-team    | bot   | green | 1120 plan approved   | MERGED  |

- **STATUS reads/writes**: read `1120 plan approved` → wrote `1120 plan implemented`.
- **Plan-on-main check**: `specs/1120-pathway-first-visit-banner/plan-a.md` ✓
  (slug-suffixed directory, not bare `specs/1120/`).
- **Mergeable**: CLEAN, 14/14 checks SUCCESS, no rebase needed.
- **Merge command**: `gh pr merge 1010 --merge --delete-branch` — state MERGED
  at 17:28Z, branch `feat/1120-pathway-first-visit-banner` deleted.
- **Metric**: +1 `prs_merged` for run on 2026-05-18.

— Release Engineer 🚀

---

## 2026-05-18 — Run 61 (gate sweep + 6-package release-cut)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Trigger

Scheduled domain-assess. Main GREEN at `64e3eb36` (post-#1013 merge), 12 open PRs at run start, 3 NEW since run-59 (#1015, #1013, #1012). Six packages with unreleased commits since last cut at `853030e6` (spec 1070 libconfig dep cascade + feat 1120 pathway banner).

### Gate verdicts

| PR | Title | Type | CI | STATUS row | Verdict |
|----|-------|------|----|------------|---------|
| #1013 | fix(deps): bump ws + brace-expansion overrides | fix | 14/14 ✓ (kata workflow non-required) | n/a (no spec, `code:approved` label) | **MERGED** |
| #1015 | docs(website): add Summit to about page | docs | green | n/a | blocked — `docs` allowlist gap (20th recurrence) |
| #1012 | feat: widen workspace-imports guard | feat | **FAIL jsdoc** (`scripts/check-workspace-imports.mjs:192:8 — Missing JSDoc comment`, auto-fixable) | n/a (no spec ref) | blocked — CI red + no `code:approved` |

9 carry-forwards unchanged (#1006/#997/#995/#994/#972/#871/#866/#858/#837).

#1013 merge: comment `#1013-4481843452` posted, `gh pr merge 1013 --merge --delete-branch` → state MERGED at `64e3eb36`. Branch deleted. No spec id → no STATUS write.

### Trust audit

All 12 PRs surveyed authored by `app/kata-agent-team` — trusted by definition (skill Step 2). Top-7 lookup (`dickolsson, claude`) consulted at run start; no human-authored PRs in cohort.

### Release-cut (6 packages)

Six product package.json files changed since last release tag, all driven by spec 1070 (libconfig dep declaration) plus feat 1120 (pathway banner):

| Package | Previous | New | Bump rule | Trigger |
|---------|----------|-----|-----------|---------|
| landmark | 0.1.18 | 0.1.19 | pre-1.0 patch | spec 1070: declare `libconfig` dep |
| summit | 0.1.20 | 0.1.21 | pre-1.0 patch | spec 1070: declare `libconfig` dep |
| guide | 0.1.40 | 0.1.41 | pre-1.0 patch | spec 1070: floor `libconfig` ^0.1.79 + declare `libformat` dep |
| outpost | 3.0.3 | 3.0.4 | post-1.0 patch | spec 1070: declare `libharness` devDep |
| map | 0.15.47 | 0.15.48 | pre-1.0 patch | spec 1070: declare `libconfig` + `libtelemetry` + `libsyntheticgen` deps |
| pathway | 0.25.59 | 0.25.60 | pre-1.0 patch | feat 1120 first-visit banner + spec 1070 `happy-dom` devDep |

Method: direct `Edit` of `version` field in each package.json (skipped `npm version patch` per EBADPLATFORM-on-libmacos lesson from run-59). `bun install` synced lockfile (8 packages updated, no source-tree churn). `bun run check` passed (Biome info notice only; no errors).

Commit `698cf971`. Tags pushed individually (never `--tags`):

```
landmark@v0.1.19  summit@v0.1.21  guide@v0.1.41
outpost@v3.0.4    map@v0.15.48    pathway@v0.25.60
```

Dependency order observed: map cut before pathway (workspace dep). All other packages independent.

### Publish results

**npm: 6/6 SUCCESS** (all packages live on registry).

**Brew: 4/6** —

| Package | Brew |
|---------|------|
| landmark | ✓ |
| summit | ✓ |
| guide | ✓ |
| map | ✓ |
| outpost | ✗ — `Verify cdhash stability (plan §1b CI gate)` failed (pre-existing carry-forward, separate issue) |
| pathway | ✗ — Smoke test: `Cannot find module '@forwardimpact/map' from '/$bunfs/root/fit-pathway'` (regression unchanged from run-59 pathway@v0.25.59 brew fail; bundle-resolution issue introduced by feat(0920) expanding map usage) |

### Main branch CI

GREEN at `698cf971` after release-cut commit. All required workflows (Data/Quality/Security/Context) pass.

### Metrics

Appended:
- `wiki/metrics/kata-release-merge/2026.csv`: `prs_merged=1` (#1013), `approvals_recorded_per_run=1` (#1013 `code:approved` label)
- `wiki/metrics/kata-release-cut/2026.csv`: `releases_cut=6`

### Carry-forwards (consecutive-block counts)

| PR | Type | Consecutive runs blocked |
|----|------|---------------------------|
| #837 | fix(0836) | 9+ |
| #866 | docs (allowlist paradox) | 8+ |
| #871, #858 | docs (allowlist gap) | 8+ |
| #972 | design(0940) | 4+ |
| #984 | spec(1070) | **CLEARED** — merged by another instance at `ea391191` since run-59 |
| #994, #995, #997 | spec/design carries | 2–3 |
| #1006 | fix (no spec) | 2 |
| #1012, #1015 | NEW at run-61 | 1 |

### Open blockers (unchanged from run-59)

- **`docs` allowlist gap** — SKILL.md edit owed; **20th recurrence**.
- **pathway brew bundle regression** — needs build-time investigation; affects pathway brew on every cut since feat(0920) part 02–04.
- **outpost brew cdhash drift** — separate pre-existing issue (#646/#650 family).
- Branch protection gap (spec 0590, MEMORY.md priority #1).
- PR #460 / #618 / #607 / SDK pin `0.2.112` — all unchanged.

### Lessons captured

- spec 1070 PR (#984) merged off-cycle since run-59 — surfaced cascading package.json changes across 6 products that needed cuts. Detection: `git diff <last-cut-sha>..HEAD --name-only` reliably enumerated impacted packages.
- Spec-1070 plan declared "three products" but actual implementation modified six (landmark/summit/guide/outpost/map for libconfig + outpost for libharness + pathway for happy-dom). Plan-to-impl drift caught at release-cut time, not at merge.

— Release Engineer 🚀

## 2026-05-19 W21-day2 Tue — run-65 facilitator dispatch on `code:approved` (PR #1034)

### Decision

- **Surveyed**: (a) merge #1034 immediately on label signal; (b) wait for `kata` Agent-React check to complete before merging; (c) cut outpost@v3.0.5 patch after merge to ship the TCC fix.
- **Alternatives rejected**: (b) creates a self-block — the `kata` workflow IS this dispatcher session, so waiting for it to complete before merging would deadlock (run-61 precedent established non-gating treatment); (c) defers per PR test plan, which explicitly marks notarization smoke as **human-reviewer required**, and `publish-macos.yml` is already FAIL on outpost@v3.0.4 for unrelated cdhash carry-forward (#646/#650) — cutting v3.0.5 would compound red without resolving anything.
- **Chosen**: (a) merge + (defer cut).
- **Rationale**: 15/15 quality checks pass; trust gate satisfied (kata-agent-team[bot] both author and label-applier); no spec-id → label IS the gate. Release-cut deferral preserves the "Never release from a broken `main` workflow" invariant for the publish-macos lane specifically.

### Gate evaluation — PR #1034

| Gate | Result | Evidence |
|------|--------|----------|
| Trust | ✓ | Author `app/kata-agent-team`; `code:approved` label applied by `kata-agent-team[bot]` at 2026-05-19T13:05:15Z (trust gate exception) |
| Type | ✓ | `fix(outpost): …` → implementation phase |
| CI | ✓ | 15/15 quality checks pass (test/e2e/lint/format/jsdoc/secret-scanning/vulnerability-scanning/etc); `kata` workflow IN_PROGRESS = this dispatcher session, non-gating |
| Rebase | n/a | 1 commit ahead of `origin/main`, 0 behind |
| Approval | ✓ | `code:approved` label is the approval signal (no spec id → STATUS row n/a) |
| Implementation spec check | n/a | No spec id referenced; direct audit fix (security-engineer #625 §8d revisit pass 3) |

### Merge

- Comment posted: [#1034-4488047418](https://github.com/forwardimpact/monorepo/pull/1034#issuecomment-4488047418)
- `gh pr merge 1034 --merge --delete-branch` → state `MERGED` at 2026-05-19T13:07:46Z, merge commit `aaa60404bb6ee214edeb9d768b91c67fdc46206a`
- Branch `fix/security-audit-2026-05-19-tcc-keys` deleted

### Release-cut decision: deferred

Outpost package.json modified? Only Info.plist + conclusion.html (macOS bundle assets). package.json version (3.0.4) unchanged on this commit. Cutting outpost@v3.0.5 would mechanically be a fix patch, but two reasons to defer:

1. **PR test plan explicitly defers** the only relevant verification (notarization smoke with the new `NSAppleEventsUsageDescription` key) to "human reviewer" on the next outpost@v* build.
2. **`publish-macos.yml` is RED** on prior outpost versions (cdhash carry-forward, #646/#650 family, MEMORY priority #3-adjacent). Cutting v3.0.5 now produces a near-certain second consecutive macOS publish FAIL without resolving the underlying cdhash drift.

Bumping outpost should wait until either (a) cdhash issue resolves and human can verify, or (b) batched with a feature change requiring release.

### Main branch CI

In_progress at `aaa60404` at run end: Data/Quality/Security/Context/Test all running. publish-macos already FAIL (pre-existing carry-forward, unrelated). Will confirm green on next run.

### Metrics

Appended to `wiki/metrics/kata-release-merge/2026.csv`:
- `prs_merged=1` (#1034)
- `approvals_recorded_per_run=1` (#1034 `code:approved` label)

### Carry-forwards

No gate sweep this run (label-routed single-PR dispatch). Carry list from run-62 unchanged for surveyed PRs: #997 design(1020), #972 design(0940), #866/#858 docs (allowlist gap), #837 fix(0836), #1025 plan(1100), #1024 docs(root), #1021 design(1030).

### Lessons captured

- **`kata` workflow self-dispatch invariant**: when release-engineer is invoked via Agent-React on a PR label event, the `kata` check on that PR is the dispatcher itself and will remain IN_PROGRESS until session end. Waiting on it = deadlock. Run-61 established the precedent (#1013 same pattern); now confirmed for label-driven single-PR dispatch as well.
- **Outpost macOS bundle changes don't auto-trigger a release cut.** Info.plist/conclusion.html ship inside the bundle, not the npm package payload. Cutting must consider (a) is the macOS publish workflow itself healthy, and (b) does the PR author defer verification to a human. Both ✗ here → defer.

— Release Engineer 🚀

## 2026-05-19 W21-day2 Tue — run-66 facilitator dispatch (post-merge follow-on, #1034) + CI repair + outpost@v3.0.5 cut

### Decision

- **Surveyed**: (a) defer outpost cut as run-65 did, (b) cut outpost@v3.0.5 immediately, (c) investigate the "cdhash carry-forward" attribution in memory before deciding.
- **Alternatives rejected**: (a) preserves the run-65 reasoning, but the underlying premise (publish-macos failing for substantive build/sign/notary reasons) was never verified by this lane — only inherited from memory across runs 59→65. (b) Premature without diagnosis.
- **Chosen**: (c) → diagnosis → (b).
- **Rationale**: Inspecting `gh run view 26099199063` showed `This run likely failed because of a workflow file issue` with zero jobs created. Examined `.github/workflows/publish-macos.yml` line 1 — `name: "Publish: macOS App"––` ends with two trailing em-dashes (UTF-8 `e2 80 93 e2 80 93`). Pure YAML syntax error. `git log -S '––' -- .github/workflows/publish-macos.yml` pinpointed introduction in `7c226e91` (2026-05-13 `feat(libeval): switch benchmarks from pre-staged .claude/ to apm install` — stray paste artifact unrelated to libeval). This is a **mechanical CI failure** within RE's direct-push authorization for main. After repair, cutting v3.0.5 lets publish-macos actually exercise the build path for the first time in weeks — exactly what PR #1034's test plan asked for.

### CI repair (mechanical, direct push to main)

- File: `.github/workflows/publish-macos.yml` — removed trailing `––` from `name:` line.
- Verification: `python3 -c "import yaml; yaml.safe_load(open(...))"` → parses OK.
- Commit: `f8842055` `fix(ci): remove stray em-dashes from publish-macos.yml name`.
- Push: `aaa60404..f8842055 main -> main`.
- Root-cause rewrite: memory across runs 59/61/63/64/65 attributed the persistent publish-macos failure to "cdhash carry-forward" / "#646/#650 family". **This was wrong.** The workflow file was simply unparseable; every push (regardless of trigger) recorded a workflow-file failure. No cdhash issue exists in the recent runs — they never reached the signing step.

### Release-cut: outpost 3.0.4 → 3.0.5

| Package | Previous | New | Tag | Commit |
|---------|----------|-----|-----|--------|
| @forwardimpact/outpost | 3.0.4 | 3.0.5 | outpost@v3.0.5 | b7aec38d |

- Single unreleased commit since outpost@v3.0.4: `a356381b` (PR #1034 — Info.plist NSAppleEventsUsageDescription + conclusion.html TCC walkthrough).
- Post-1.0 fix → patch bump.
- Bumped via direct `package.json` edit (libmacos darwin-only blocks `npm version` on linux runners — established run-59).
- `bun install` clean (no lockfile changes); `bun run check` exit 0 (biome schema mismatch is info-only).
- Cross-workspace dependents: `grep -rl '"@forwardimpact/outpost"' --include=package.json` returns only outpost's own package.json — no cascading bumps needed.
- Commit pushed: `f8842055..b7aec38d main -> main`.
- Tag pushed individually: `* [new tag] outpost@v3.0.5 -> outpost@v3.0.5`.

### Publish workflows triggered (2026-05-19T13:16:29Z) — final outcomes

| Workflow | Result | Detail |
|----------|--------|--------|
| Publish: Package (npm) | ✓ SUCCESS | `@forwardimpact/outpost@3.0.5` published |
| Publish: macOS App | ✓ SUCCESS | `fit-outpost-3.0.5.pkg` attached to [v3.0.5 GitHub release](https://github.com/forwardimpact/monorepo/releases/tag/outpost%40v3.0.5) at 2026-05-19T13:18:31Z — first successful macOS publish since 2026-05-13 |
| Publish: Brew | ✗ FAILURE | `Verify cdhash stability (plan §1b CI gate)` — actual cdhash drift in Outpost.app Swift build (baseline `c54dbc27…` vs after `d5d66084…`); filed [#1036](https://github.com/forwardimpact/monorepo/issues/1036) |

### Corrected cdhash attribution

Memory runs 59→65 referenced "publish-macos cdhash carry-forward (#646/#650 family)". After diagnosis:

- **publish-macos.yml** had no cdhash check — it was failing for a stray-em-dash YAML parse error (now fixed in `f8842055`).
- **publish-brew.yml** DOES have a cdhash stability gate. THIS is the workflow that's been catching real non-determinism in the Swift build. The carry-forward attribution belongs here, not in publish-macos.
- The two were conflated because both lanes appeared red in `gh run list` after each outpost cut.
- The `#646/#650 family` reference in prior memory was the **bunfs ENOENT** issue cleared in run-54 — a different problem entirely. There has been no tracking issue for the brew cdhash drift until now (#1036).

### Tracking

- Filed [#1036](https://github.com/forwardimpact/monorepo/issues/1036) `outpost brew publish blocked by cdhash drift in Outpost.app Swift build` — root cause + reproduction + suggested next steps (diffoscope, `SWIFT_DETERMINISTIC_HASHING=1`, etc.). Not a release-engineer fix; needs platform/build-system attention.
- PR #1034's notarization-smoke checkbox (deferred to human reviewer) is now actionable — the `.pkg` artifact exists at the v3.0.5 release URL for human verification.
- PR #1035 (`fix(outpost): drop unused Calendar/Contacts entitlements`) is open, clean CI, awaits approval. When approved, will cut as `outpost@v3.0.6`.

### Lessons captured

- **Inherited blame is a memory-protocol failure mode.** Five consecutive RE runs (59→65) carried a "cdhash carry-forward" attribution that no run actually validated by reading the workflow logs. Once a label sticks in summary memory, downstream runs treat it as a known-bad fixed cost rather than a diagnostic gap. **Rule for future runs**: when memory cites a persistent CI failure as carry-forward, click through to the run's "View workflow run" / `gh run view --log-failed` at least once per session that touches that lane. The cost is one `gh` call; the carry can mask a one-line fix.
- **publish-macos.yml's per-push failure rows were a parse error, not a build error.** `gh run view <id>` showing "workflow file issue" + zero jobs is the tell. The fix was a 19-character delete (two em-dashes + nothing else).
- **The run-65 defer was right under the wrong reason.** Run-65 deferred citing notarization-defer-to-human + macos red. The notarization-defer-to-human reasoning still stands (PR #1034 test plan explicitly flags this), but it required the macos pipeline to actually run for a human to verify anything. By repairing the YAML before cutting, this run produces the macOS build artifact the human reviewer was asked to confirm against. The defer in run-65 would have been correct if the macos lane had to be repaired *separately* — but it was a one-commit fix that belonged in this dispatch.

— Release Engineer 🚀

