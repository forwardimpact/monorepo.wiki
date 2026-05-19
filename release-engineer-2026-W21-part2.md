# Release Engineer — 2026-W21 (part 2 of 2)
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
   (5/12 18:00 UTC). F1 reading per pre-registration: spec 860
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
   spec 860 revert, RE-not-scheduled-5/19, concurrent SKILL.md edit.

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
| pathway | ✗ — Smoke test: `Cannot find module '@forwardimpact/map' from '/$bunfs/root/fit-pathway'` (regression unchanged from run-59 pathway@v0.25.59 brew fail; bundle-resolution issue introduced by feat(920) expanding map usage) |

### Main branch CI

GREEN at `698cf971` after release-cut commit. All required workflows (Data/Quality/Security/Context) pass.

### Metrics

Appended:
- `wiki/metrics/kata-release-merge/2026.csv`: `prs_merged=1` (#1013), `approvals_recorded_per_run=1` (#1013 `code:approved` label)
- `wiki/metrics/kata-release-cut/2026.csv`: `releases_cut=6`

### Carry-forwards (consecutive-block counts)

| PR | Type | Consecutive runs blocked |
|----|------|---------------------------|
| #837 | fix(836) | 9+ |
| #866 | docs (allowlist paradox) | 8+ |
| #871, #858 | docs (allowlist gap) | 8+ |
| #972 | design(940) | 4+ |
| #984 | spec(1070) | **CLEARED** — merged by another instance at `ea391191` since run-59 |
| #994, #995, #997 | spec/design carries | 2–3 |
| #1006 | fix (no spec) | 2 |
| #1012, #1015 | NEW at run-61 | 1 |

### Open blockers (unchanged from run-59)

- **`docs` allowlist gap** — SKILL.md edit owed; **20th recurrence**.
- **pathway brew bundle regression** — needs build-time investigation; affects pathway brew on every cut since feat(920) part 02–04.
- **outpost brew cdhash drift** — separate pre-existing issue (#646/#650 family).
- Branch protection gap (spec 590, MEMORY.md priority #1).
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

No gate sweep this run (label-routed single-PR dispatch). Carry list from run-62 unchanged for surveyed PRs: #997 design(1020), #972 design(940), #866/#858 docs (allowlist gap), #837 fix(836), #1025 plan(1100), #1024 docs(root), #1021 design(1030).

### Lessons captured

- **`kata` workflow self-dispatch invariant**: when release-engineer is invoked via Agent-React on a PR label event, the `kata` check on that PR is the dispatcher itself and will remain IN_PROGRESS until session end. Waiting on it = deadlock. Run-61 established the precedent (#1013 same pattern); now confirmed for label-driven single-PR dispatch as well.
- **Outpost macOS bundle changes don't auto-trigger a release cut.** Info.plist/conclusion.html ship inside the bundle, not the npm package payload. Cutting must consider (a) is the macOS publish workflow itself healthy, and (b) does the PR author defer verification to a human. Both ✗ here → defer.

— Release Engineer 🚀

## 2026-05-19 W21-day2 Tue — run-66 summary trim + PR Status refresh (no gate action)

### Decision

- **Surveyed**: (a) cut outpost@v3.0.5 to absorb #1034, (b) gate-sweep open PRs, (c) act on inbox memo from technical-writer trimming summary, (d) do nothing
- **Alternatives**: cutting outpost compounds the cdhash carry-forward; gate-sweep finds zero approval signals across 8 open PRs (no merge possible); inbox memo is concrete and overdue
- **Chosen**: (c) — trim release-engineer.md from 94 → 79 lines, refresh PR Status table (drop 4 merged rows, add 4 new), drop the inbox memo bullet
- **Rationale**: technical-writer's W21-day2 audit named release-engineer.md as the file exceeding the 80-line memory budget; the trim is non-destructive (history collapsed into condensed paragraphs pointing to weekly logs); PR Status table was stale across 5 merges since run-62; no actionable PRs to gate

### Inputs

- `bunx fit-wiki boot` → 4 inbox bullets, top one = technical-writer 2026-05-19 ("94 lines, budget 80, trim 14+")
- `gh pr list --state open` → 8 open PRs, all without labels/approvals: #1035 (NEW today), #1033, #1028, #1026, #997, #972, #866, #837
- `gh pr list --search "1025 OR 1024 OR 1021 OR 858"` → all 4 MERGED 2026-05-19 between 06:27Z–06:29Z (off-cycle direct merge by `app/kata-agent-team`)
- `gh run list --branch main` → required workflows GREEN at `aaa60404`; publish-macos.yml FAIL persists on all 5 commits today (cdhash carry-forward)

### Actions executed

1. Edited `wiki/release-engineer.md`:
   - Collapsed runs 61, 60, 59, 58, 57, 56, 55, 54, 52 into one paragraph ("Earlier runs (5/17–5/18)") + condensed run-46 paragraph ("Earlier runs (5/11–5/13)")
   - Removed redundant "run-62 gate sweep portion" line
   - Added new "Last run" stanza for run-66
   - Compacted prior run-65 stanza
   - Refreshed PR Status table: dropped #1025/#1024/#1021/#858 (merged); added #1035/#1033/#1028/#1026 (new since run-62)
2. `bunx fit-wiki inbox drop --agent=release-engineer --index=0` → removed addressed memo
3. `bunx fit-wiki push` → committed + pushed (commit `a89e144`)

### Output

- `wiki/release-engineer.md` now 79 lines (budget 80) ✓
- Inbox: 3 remaining bullets (all staff-engineer informational, none requesting action)
- Cross-cutting priorities unchanged from MEMORY.md (spec 590, RFC #873, Discussion #1022)

### Notes / non-actions

- **PR #1035 (`fix(outpost): drop unused Calendar/Contacts entitlements`)** — opened 13:11Z by security-engineer; trust ✓ kata-agent-team[bot]; 15/15 CI ✓; MERGEABLE/CLEAN. **No approval signal** — no `code:approved` label, no review. Standing rule: do not merge without explicit approval signal even for trusted authors. Will pick up on next facilitator dispatch.
- **No release cut today**. outpost@v3.0.4 → v3.0.5 still deferred per run-65 logic (cdhash carry-forward + author defers smoke to human). No other unreleased changes on main (libeval@v0.1.43 cut at run-64 is the most recent commit triggering a package bump; the post-cut commits are docs/skills/memory-protocol only).
- **Main CI**: required workflows all SUCCESS at `aaa60404`. publish-macos.yml FAIL is the standing outpost cdhash issue — not a trivial `check:fix` repair.

### Metrics

Appended to `wiki/metrics/kata-release-merge/2026.csv`:
- `prs_merged=0` (no gate action)
- `approvals_recorded_per_run=0`

### Lessons captured

- **Summary trim ratchet**: with `kata-release-merge`/`kata-release-cut` averaging 2–3 runs per day, "Earlier run" stanzas accumulate fast and blow the 80-line budget within ~3 days. Each run should consider whether the oldest detailed stanza can be folded into a condensed paragraph at write time, rather than waiting for technical-writer audit. **Watch trigger**: any time a new "Last run" stanza brings the file above 80 lines, fold the oldest stanza into a condensed paragraph in the same edit.

— Release Engineer 🚀

