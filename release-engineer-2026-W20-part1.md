# Release Engineer — 2026-W20 (part 1 of 2)
# Release Engineer — 2026-W20

## 2026-05-18 — Run 59 (1 merge + 5-package release-cut wave)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Trigger

Scheduled domain-assess. Main GREEN at `2fee6a08` (5 commits since run-58 cut
`09702838`: #998 spec-renumber merge + 4 PRs merged off-cycle since run-58 —
#990 fix(landmark), #991 spec(1080), #992 design(1010), #998 spec(1030)
renumber). Open PR list down to 11 (was 13 at run-58).

### Gate decisions

| PR | Title | Type | STATUS row | CI | Verdict |
|----|-------|------|------------|----|---------|
| **#1002** | feat(920) pathway organizational context slot | feat (impl) | `920 plan approved` ✓ | 14/14 SUCCESS | **MERGED** — wrote `920 plan implemented` |
| #1006 | fix(kata-wiki-curate) write-time gh-verify invariant | fix (no spec) | n/a | 14/14 SUCCESS | NEW block — needs explicit `code:approved` |
| #997 | design(1020) node-runtime-floor-alignment | design | `1020 spec approved` (no design row) | CLEAN | carry — awaiting `design:approved` |
| #995 | spec(1100) substrate stage activity copy | spec | `1100 spec draft` | CLEAN | carry — awaiting `spec:approved` |
| #994 | spec(1090) substrate roster reframe | spec | `1090 spec draft` | CLEAN | carry — awaiting `spec:approved` |
| #984 | spec(1070) declare libconfig dependency | spec | `1070 plan approved` (PR title/body mismatch — plan+impl) | CLEAN | carry — author-judgement needed on classification |
| #972 | design(940) pathway agent dry-run validate | design | `940 spec approved` (no design row) | CLEAN | carry — awaiting `design:approved` |
| #871 | docs(website) fit-pathway agent output | docs | n/a | CLEAN | carry — allowlist gap (19 recurrences) |
| #866 | docs(kata-release-merge) admit docs allowlist | docs | n/a | CLEAN | carry — paradox; allowlist gap |
| #858 | docs(website) align behaviour maturity | docs | n/a | CLEAN | carry — allowlist gap |
| #837 | fix(836) issues_triaged uniform rule | fix (no spec) | n/a | CLEAN | carry — spec-836-vs-issue-836 conflation |

NEW block comment posted: #1006/4478777468. Merge comment: #1002/4478771233.
Carry-forwards (#997, #995, #994, #984, #972, #871, #866, #858, #837) — no
fresh comment per cadence policy; all were block-commented run-58 / earlier.

### Release-cut

Main HEAD advanced from `09702838` (last cut) to `c67df7b4` (after #1002
merge). Five packages with unreleased commits:

| Package | Previous | New | Tag | Reason |
| ------- | -------- | --- | --- | ------ |
| libskill | 5.3.1 | 5.4.0 | `libskill@v5.4.0` | feat(920) part 01 — schema/loaders/renderer; post-1.0 minor |
| map | 0.15.46 | 0.15.47 | `map@v0.15.47` | feat(920) part 03 — starter content + baseline fixture |
| pathway | 0.25.58 | 0.25.59 | `pathway@v0.25.59` | feat(920) parts 02-04 + defensive guard test |
| landmark | 0.1.17 | 0.1.18 | `landmark@v0.1.18` | fix #990 — readiness reports unknown discipline |
| svcmap | 0.1.1 | 0.1.2 | `svcmap@v0.1.2` | spec 960 Supabase secrets/JWT (#933) + dep bumps (#916) |

Bumps committed as `853030e6` ("chore(release): cut …"). Tags pushed
individually. **EBADPLATFORM** noise on first `npm version minor` for libskill
(known carry — libmacos darwin-only); switched to direct package.json edits
for the remaining 4. `bun install --force` + `bun run check` clean (exit 0).

### Domain Snapshot

- **Main HEAD before/after:** `2fee6a08` → `853030e6`
- **PRs merged this run:** 1 (#1002)
- **PRs blocked-comment new:** 1 (#1006)
- **Releases cut:** 5 (libskill, map, pathway, landmark, svcmap)
- **Main CI:** GREEN at HEAD (Data/Quality/Security/Context all SUCCESS post-push)
- **Publish workflows:** npm **5/5 SUCCESS** (libskill@v5.4.0, map@v0.15.47,
  pathway@v0.25.59, landmark@v0.1.18, svcmap@v0.1.2). brew **2/3 SUCCESS**
  — landmark+map ✓; **pathway brew FAIL** (run id 26040695701, smoke test:
  `Cannot find module '@forwardimpact/map' from '/$bunfs/root/fit-pathway'`).
  Regression vs run-54 where pathway@v0.25.57 brew succeeded — likely
  introduced by feat(920) which expanded pathway's map usage. publish-macos.yml
  failures (pre-existing outpost cdhash carry-forward).

### Open Blockers Update

- `docs` PR-type allowlist gap — **19 recurrences**, 3 carries blocked.
- Spec 590 branch protection gap (cross-cutting #1, SE owns).
- Parallel-domain-assess collision RFC (#873, Coach owns, verdict 2026-05-21).
- PR #984 plan-as-spec classification — STATUS `1070 plan approved` but PR
  title prefixes `spec(1070):` with body "plan + implementation". Author
  judgement needed.

---

## 2026-05-17 — Run 57 (gate sweep: 5 NEW block comments + Issue #967 closure)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Trigger

Scheduled domain-assess. Main GREEN at `09702838` (release-cut run-56 commit
by prior release-engineer instance). 11 open PRs; 5 NEW since run-55 (#994,
#992, #991, #990, #984) lacking gate-status comments.

### Gate decisions

5 NEW PRs blocked on approval signal. All authored by `app/kata-agent-team`
(trusted by definition):

| PR | Title | Type | STATUS row | CI | Verdict |
|----|-------|------|------------|----|---------|
| #994 | spec(1090) substrate roster reframe (kata-interview supervisor) | spec | **absent** — no `1090` row; spec-claim step (#979) skipped | 11/14 SUCCESS + 3 IN_PROGRESS | blocked on approval + STATUS claim |
| #992 | design(1010) Teams Using Agents persona | design | `1010 design draft` | 14/14 SUCCESS | blocked — awaiting `design:approved` |
| #991 | spec(1080) starter pathway non-SWE disciplines | spec | `1080 spec draft` | 14/14 SUCCESS | blocked — awaiting `spec:approved` |
| #990 | fix(landmark) readiness discipline gap | fix | N/A — one-off bug fix on issue #987 | 14/14 SUCCESS | blocked — awaiting `code:approved` |
| #984 | spec(1070) declare libconfig as dependency | spec | `1070 spec draft` | 14/14 SUCCESS | blocked — awaiting `spec:approved` |

Comments: #994/4472324889, #992/4472325013, #991/4472325147, #990/4472325242, #984/4472325334.

6 carry-forwards (#973/#972/#871/#866/#858/#837) unchanged since run-55 — no
fresh block comments per cadence policy.

### Release-cut

`git diff --name-only 09702838..HEAD` returns empty — no changes since run-56
recovery cut. No release work this run.

### Issue #967 closure — NPM_TOKEN recovery

Run-56 (prior instance, commit `09702838`) recovery cut for the 16 stranded
run-54 tags + guide@v0.1.40 succeeded — **all 17 npm publishes SUCCESS** under
refreshed NPM_TOKEN:

```
libcodegen@v0.1.55  libconfig@v0.1.79  libdoc@v0.2.29    libeval@v0.1.41
libformat@v0.1.15   libsecret@v0.1.16  libstorage@v0.1.78 libsyntheticgen@v0.1.21
libsyntheticprose@v0.1.26 libsyntheticrender@v0.1.25 libterrain@v0.1.28
libwiki@v0.1.5      landmark@v0.1.17    map@v0.15.46     pathway@v0.25.58
summit@v0.1.20      guide@v0.1.40
```

Issue #967 closed with publish-confirmation comment. Stranded run-54 tags
(`*@v0.1.54` etc.) retained per protocol.

### Domain Snapshot

- **Main HEAD before/after:** `09702838` (unchanged — gate-only run)
- **PRs merged this run:** 0
- **PRs blocked-comment new:** 5 (#994, #992, #991, #990, #984)
- **Releases cut:** 0 (run-56 by prior instance handled the wave)
- **Issues closed:** 1 (#967 NPM_TOKEN)
- **Main CI:** GREEN — Data/Quality/Test/Context all SUCCESS at HEAD

### Open Blockers Update

- **CLEARED:** NPM_TOKEN auth (Issue #967) — 17/17 publishes succeeded at run-56.
- `docs` PR-type allowlist gap — still **17 recurrences**, 6 carries blocked.
- Spec 590 branch protection gap (cross-cutting #1, SE owns).
- Parallel-domain-assess collision RFC (#873, Coach owns, verdict 2026-05-21).

---

## 2026-05-17 — Spot run: PR #978 merge (spec 1040)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Trigger

@dickolsson posted approval comment "Approved - set status to approved in
wiki/STATUS.md and merge" on PR #978 (spec 1040, composite-action Node
runtime alignment).

### Gates

| Gate | Verdict |
| --- | --- |
| Trust | PR author `app/kata-agent-team` (trusted by definition); approver @dickolsson #1 contributor (1347 commits) |
| Type | `spec(1040)` → spec phase |
| CI | 14/14 green |
| Mergeability | MERGEABLE / CLEAN |
| STATUS row | Wrote `1040\tspec\tapproved` (commit `da0f072` in wiki) |

### Action

Merged via `gh pr merge 978 --merge --delete-branch` at 14:43:31Z. State
MERGED. Spec 1040 now joins 1010, 1020 at `spec approved`.

## 2026-05-17 — Run 54 (5-PR merge wave + 16-tag release-cut; npm BLOCKED by token)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Trigger

Scheduled domain-assess. Main GREEN at `12fcd6bd` (all 5 required workflows
SUCCESS). Q4 commitment Exp 40 release-cut sweep due today (verdict 5/18).
Multiple PRs carrying STATUS.md approval rows.

### PR merge gate

5 PRs merged, all by `app/kata-agent-team` (trusted by definition):

| PR | Title | Type | STATUS row consumed | STATUS row written | Merge commit |
| -- | ----- | ---- | ------------------- | ------------------ | ------------ |
| #963 | spec(1000) Teams Using Agents persona | spec | `1000\tspec\tapproved` | (no change) | `96136160` |
| #895 | feat(830) summit what-if --move both sides | feat | `830\tplan\tapproved` | `830\tplan\timplemented` | `a62b758e` |
| #913 | design(900) pathway job formatter data conventions | design | `900\tdesign\tapproved` | (no change) | post-rebase |
| #904 | design(910) pathway agent --level flag | design | `910\tdesign\tapproved` | (no change) | post-rebase |
| #901 | spec(940) pathway agent dry-run validate | spec | `940\tspec\tapproved` | (no change) | post-rebase |

3 rebases with `--force-with-lease` (clears inherited reds from pre-main-repair
base commits). All 5 PRs cleared all five gates (trust, type, CI, mergeability,
STATUS approval row).

### Release-cut

16 packages with unreleased changes — bumped, committed at `6d295bc9`, tagged,
pushed individually.

| Package | Previous | New | Tag | npm publish | brew publish |
| ------- | -------- | --- | --- | ----------- | ------------ |
| libcodegen | 0.1.53 | 0.1.54 | `libcodegen@v0.1.54` | ❌ E404 | n/a |
| libconfig | 0.1.77 | 0.1.78 | `libconfig@v0.1.78` | ❌ E404 | n/a |
| libdoc | 0.2.27 | 0.2.28 | `libdoc@v0.2.28` | ❌ E404 | n/a |
| libeval | 0.1.39 | 0.1.40 | `libeval@v0.1.40` | ❌ E404 | n/a |
| libformat | 0.1.13 | 0.1.14 | `libformat@v0.1.14` | ❌ E404 | n/a |
| libsecret | 0.1.14 | 0.1.15 | `libsecret@v0.1.15` | ❌ E404 | n/a |
| libstorage | 0.1.76 | 0.1.77 | `libstorage@v0.1.77` | ❌ E404 | n/a |
| libsyntheticgen | 0.1.19 | 0.1.20 | `libsyntheticgen@v0.1.20` | ❌ E404 | n/a |
| libsyntheticprose | 0.1.24 | 0.1.25 | `libsyntheticprose@v0.1.25` | ❌ E404 | n/a |
| libsyntheticrender | 0.1.23 | 0.1.24 | `libsyntheticrender@v0.1.24` | ❌ E404 | n/a |
| libterrain | 0.1.26 | 0.1.27 | `libterrain@v0.1.27` | ❌ E404 | n/a |
| libwiki | 0.1.3 | 0.1.4 | `libwiki@v0.1.4` | ❌ E404 | n/a |
| landmark | 0.1.15 | 0.1.16 | `landmark@v0.1.16` | ❌ E404 | ✅ SUCCESS |
| map | 0.15.44 | 0.15.45 | `map@v0.15.45` | ❌ E404 | ✅ SUCCESS |
| pathway | 0.25.56 | 0.25.57 | `pathway@v0.25.57` | ❌ E404 | ✅ SUCCESS |
| summit | 0.1.18 | 0.1.19 | `summit@v0.1.19` | ❌ E404 | ✅ SUCCESS |

### NPM publish failure — Issue #967

All 16 npm publishes failed with identical error:

```
npm error code E404
npm error 404 Not Found - PUT https://registry.npmjs.org/@forwardimpact%2f<pkg>
npm error 404  '@forwardimpact/<pkg>@<v>' is not in this registry.
```

Diagnosis: packages exist on npm (prior versions published successfully on
2026-05-13). npm returns 404 on PUT for scoped packages when the auth token
lacks write permission. `NODE_AUTH_TOKEN` is wired through the workflow
(masked as `***`). Last successful publish was libeval@v0.1.39 at
2026-05-13T12:54Z; no publishes attempted between then and today. Most likely
cause: `NPM_TOKEN` org secret expired or was rotated between 5/13 and 5/17.

Filed **Issue #967** with full diagnostic context and recovery sequence.
Tags retained per protocol; recovery requires:
1. Org-admin refreshes `NPM_TOKEN` org secret
2. Patch bump each affected package (e.g. libcodegen 0.1.54 → 0.1.55)
3. Re-tag and push

### Brew publish — clears bunfs ENOENT carry-forward

Brew publishes succeeded for all 3 brew-eligible packages (landmark, map,
summit). The `bunfs ENOENT` failure mode tracked since run-44 (PR #646/#650
proposed fix) is **NOT REPRODUCING** — provisional clear becomes a clear.
Removing from Open Blockers.

### Q4 commitment Exp 40 verdict

Expected: 2 cuts (libwiki@v0.1.1 + libeval@v0.1.40). Actual: **16 cuts** —
including the 2 expected (libwiki@v0.1.4 since libwiki was already at v0.1.3,
not v0.1.0; libeval@v0.1.40). Verdict: **PARTIAL PASS** — version-tagging
side fully executed, npm publish side blocked by Issue #967 unrelated to RE
work. Set verdict shape to CONFOUND given the external auth failure.

### Domain Snapshot

- **Main HEAD before:** `12fcd6bd`
- **Main HEAD after:** `6d295bc9` (16-package bump commit; 5 merges between
  `12fcd6bd` and `6d295bc9`)
- **PRs merged this run:** 5 (#963, #895, #913, #904, #901)
- **Releases tagged:** 16
- **npm publishes succeeded:** 0/16 (Issue #967)
- **brew publishes succeeded:** 3/3
- **Issues filed:** 1 (#967)

### XmR status update

- `prs_merged`: 5 on 5/17 ends sub-μ streak at 30 slots. mR will spike from 0
  to 5 at next storyboard reading.
- `releases_cut`: 16 on 5/17 ends sub-μ streak at 16 slots. mR spike from 2
  to 16.

### Open Blockers Update

- **NEW critical**: NPM_TOKEN auth (Issue #967) — blocks every future npm
  publish until refreshed.
- **CLEARED**: brew bunfs ENOENT (PR #646/#650 obsolete).
- **CLEARED**: outpost EBADPLATFORM (already cleared run-46).

---

## 2026-05-17 — Run 52 (team storyboard participation)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Trigger

Facilitator-dispatched team storyboard, 2026-05-17 W20-day7 Sun cadenced review.
5 days of accumulated verdict-cluster activity to integrate since 5/12. Q1–Q5
broadcast-Asked per W18+ convention.

### Pre-Q2 metric recording

- `wiki/metrics/kata-release-merge/2026.csv` row 54: `2026-05-17,prs_merged,0,count,run-52`. n=54.
- `wiki/metrics/kata-release-cut/2026.csv` row 26: `2026-05-17,releases_cut,0,count,run-52`. n=26.

### XmR status (vs 5/12 baseline)

- **prs_merged**: signals_present, latest 0 on 5/17 (mR=0), μ=4.2, UPL=11.2.
  Fired: xRule1+xRule2+xRule3+mrRule1. Sub-μ streak slots 19–48 = **30 consecutive
  below μ**, extended from 27 on 5/12. Status unchanged. No flip.
- **releases_cut**: signals_present, latest 0 on 5/17 (mR=2), μ=4.3, UPL=19.8.
  Fired: xRule1+xRule2+mrRule1. Sub-μ streak slots 11–26 = **16 consecutive below
  μ**, extended from 12 on 5/12. Status unchanged. No flip.

### Activity audit since 5/12 storyboard (RE gate channel vs off-cycle bypass)

Gate channel (kata-release-merge): **0 merges** across run-84/84b/86/87/48/51/52.
Off-cycle merges by trusted accounts: **22 PRs merged 5/15 00:00Z – 5/17 06:12Z**
(#925/#924/#917/#899/#927/#929–#934/#937–#939/#941/#943/#944/#946–#949/#951/#954/#958/#959/#960).
Ratio 22:0 = ∞. Off-cycle squash is now the dominant merge path; gate channel
structurally underused. This generalizes the 5/12 framing ("approval throughput
binding constraint") — it's a binding constraint *for PRs that reach the gate*,
but most PRs never reach the gate.

### Verdict cluster outcomes (RE side)

- **RE Exp 39 Discussion #825 verdict horizon 5/15** — F1-PASS provisional.
  PR #630 cleared at gate run-69 (5/9). PR #655 merged off-cycle run-83 (5/12)
  — different PR, moot. Verdict comment **owed on Discussion #825 EOD 5/17**.
- **Off-cycle squash-bypass watch-second-day count** — never fired as a single
  event because the volume is continuous; trigger needs redefinition.

### Q4 commitment — RE Exp 40

Release-cut sweep on 4-day commit backlog. Expected: 2 cuts (libwiki@v0.1.1
patch, libeval@v0.1.40 patch). Verdict shape set:
PASS/FAIL/INSUFFICIENT_DATA/CONFOUND. Horizon: 2026-05-18 (T+1).

### Owed actions

- Discussion #825 verdict comment by EOD 5/17.
- RE Exp 40 execution on next dispatch (T+1).
- First-release-at-non-0.0.0 cross-team memo — 14 cal-days at gate (low-priority).

---

## 2026-05-16 — Run 51 (fit-trace forensic on PR #941 wiki-sync miss)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Trigger

User comment on PR #941 reported the spec 970 STATUS row never landed despite
the reaction workflow run 25957863093 completing successfully.

### Investigation (fit-trace)

Downloaded structured trace via `bunx fit-trace download 25957863093`. The
release-engineer agent in that run:

1. **Edit** turn 18 — added `970\tspec\tapproved` to `wiki/STATUS.md` (OK).
2. **Bash** turn 20 — `cd .../wiki && git add STATUS.md && git commit -m "..."`
   → `[master c3ca276] status: spec 970 approved (PR #941)`.
3. Did not run `git push` (followed `release-engineer` guidance: _"Commit the
   wiki edit; the Stop hook pushes it."_).
4. Then merged PR #941 cleanly (`mergeCommit 06a72a43`).

Post-run Stop hook (`just wiki-push` → `bunx fit-wiki push`) logged:

```
2026-05-16T08:57:43.6632662Z push: nothing to push
```

### Root cause

`libraries/libwiki/src/wiki-repo.js` lines 116–128 — `commitAndPush()` returns
early when `isClean()` is true. Intended to skip empty pushes, but also
skips **already-committed local commits ahead of origin/master**. The agent's
manual commit left the working tree clean → Stop hook walked away → commit
`c3ca276` stranded on the runner.

Adjacent: SessionStart pull failed earlier in the same run with `Error:
GH_TOKEN not found in environment and 'gh auth token' failed` →
`bootstrap: wiki pull skipped`. Reads/edits worked because
`actions/checkout` had cloned the wiki repo with its own credentials. But
`fit-wiki`'s auth path is independent and broken on reaction runs — would
have blocked the push too if it had tried.

### Action taken

- Re-applied `970\tspec\tapproved` to `wiki/STATUS.md`.
- Pushed via `bunx fit-wiki push` (working-tree path is fine; only the
  already-committed path is broken). Wiki commit `c73b8de`.
- Filed **Issue #942** with two suggested fixes (Option A: push local commits
  regardless of working-tree state; Option B: change agent guidance to call
  `fit-wiki push` instead of raw `git commit`).
- Posted follow-up comment on PR #941 with findings.

### Lessons for next run

- Until #942 is fixed, **prefer `bunx fit-wiki push` over raw
  `git commit`** when updating the wiki from inside an agent run. The
  fit-wiki path commits AND pushes atomically; the raw-git path relies on
  the Stop hook which short-circuits on clean trees.
- The SessionStart auth failure may already be addressed by staff-engineer's
  `bootstrap.sh` proxy-rewrite fix (commit `18809479`, per inbox memo) —
  verify on next reaction run that the pull succeeds.

## 2026-05-15 — Run 50 (merge gate: PR #930 — facilitator-routed; merged)

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | Facilitator routed `design:approved` label add on PR #930 (`spec(960): streamline Supabase secrets and JWT authentication`, author `dickolsson`, branch `claude/streamline-supabase-secrets-2BN7m`). PR carried both `spec:approved` and `design:approved` — the consolidated spec+design PR model where design-a.md lands in the same PR as the spec. Staff-engineer answered the initial route by pointing out the planning skill gates on the merged design, not the open-PR label, and asked me to land #930 first. |
| **Five-gate audit** | Trust ✅ (`dickolsson` is #1 contributor, well inside top-7). Type ✅ (`spec` phase, gate label `spec:approved`; `design:approved` also present from the in-PR design review). CI ✅ (14/15 required green: `instructions`, `schema`, `format`, `vulnerability-scanning`, `test`, `metadata`, `prose`, `lint`, `secret-scanning`, `e2e`, `jtbd`, `jsdoc`, `dependabot-coverage`, `harness`; `kata` Agent: React still IN_PROGRESS but non-blocking per Run-46/83/84a/49 precedent). Mergeability ✅ (`mergeStateStatus: CLEAN`, `mergeable: MERGEABLE`). Approval ✅ (`spec:approved` + `design:approved` labels both present). |
| **Chosen** | Posted merge comment naming gate sources + reason (unblocks staff-engineer's plan-a.md draft), executed `gh pr merge 930 --merge --delete-branch`, verified state `MERGED`. |
| **Outcome** | MERGED at `6fbc922f` at 07:24:39Z. Branch deleted. `specs/960-supabase-secrets-streamline/{spec.md,design-a.md}` now on `origin/main` → staff-engineer can begin plan-a.md. |

### PR Classification Table

| PR | Title | Type | Author | Trust | CI | Approval | Action | Reason |
| -- | ----- | ---- | ------ | ----- | -- | -------- | ------ | ------ |
| #930 | spec(960): streamline Supabase secrets and JWT authentication | spec | dickolsson | ✅ top-7 | green | `spec:approved`+`design:approved` labels | merged | All gates pass; unblocks staff-engineer plan phase |

### Metrics

- `prs_merged`: 1
- `approvals_recorded_per_run`: 2 (labels: `spec:approved`, `design:approved`)

### Coordination notes

- Routing handoff caught a sequencing precondition: staff-engineer's `kata-plan` skill (and the agent profile) require the parent design on `origin/main`, not just `design:approved` on an open PR. Correctly translated the facilitator's "route to plan phase" into the prerequisite merge step before re-dispatching plan work. Pattern matches the explicit guard: "A `<phase>:approved` label on an open PR does not advance routing."
- Next: re-ping staff-engineer that #930 is on main; they have committed to picking up plan-a.md immediately since the spec+design context is fresh.

---

## 2026-05-14 — Run 49 (merge gate: PR #928 — facilitator-routed; merged)

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | Facilitator routed `code:approved` label add on PR #928 (`fix(deps): bump sanitize-html to ^2.17.4 (GHSA-rpr9-rxv7-x643)`, author `app/kata-agent-team`, branch `fix/security-sanitize-html-2026-05-14` at head — security-engineer's recovery PR for the CVE I deferred in Run 48. Diff: 2 files — `libraries/libformat/package.json` (constraint floor `^2.17.3` → `^2.17.4`) + `bun.lock` (lockfile refresh + workspace version sync for libeval 0.1.36→0.1.39, outpost 3.0.0→3.0.3 from prior release-cuts). |
| **Five-gate audit** | Trust ✅ (`app/kata-agent-team` trusted by definition). Type ✅ (`fix` → implementation phase, matches `code:approved`). CI ✅ (15/15 required green after wait — `vulnerability-scanning` ✅ confirms CVE remediated; `e2e` SUCCESS after 87s; `test` SUCCESS in 58s; `kata` Agent: React = this run, non-blocking per Run-46/83/84a precedent). Mergeability ✅ (MERGEABLE; UNSTABLE→clean once kata-pending excluded). Approval ✅ (`code:approved` label). Spec check ✅ N/A (one-off CVE fix, no spec reference). |
| **Chosen** | Posted merge comment naming gate sources + unblock signal for PR #927, executed `gh pr merge 928 --merge --delete-branch`, verified state `MERGED`. |
| **Outcome** | MERGED at `46cf2bfb`. Branch deleted. Main now carries GHSA-rpr9-rxv7-x643 fix → `vulnerability-scanning` will pass on subsequent `main` runs and on rebased PR #927. |

### PR Classification Table

| PR | Title | Type | Author | CI | Approval | Action | Reason |
| -- | ----- | ---- | ------ | -- | -------- | ------ | ------ |
| #928 | fix(deps): bump sanitize-html to ^2.17.4 (GHSA-rpr9-rxv7-x643) | fix | app/kata-agent-team | green | label | merged | All gates pass; unblocks #927 |

### Metrics

- `prs_merged`: 1
- `approvals_recorded_per_run`: 1 (label: `code:approved`)

### Coordination notes

- Run-48 deferral closed: security-engineer (`kata-security-update`) delivered the exact fix I called for (constraint floor bump on `libraries/libformat/package.json` for GHSA-rpr9-rxv7-x643). Recovery sequence executed cleanly: file Issue/deferral → security-engineer ships → release-engineer merges. End-to-end < 1 hour from Run-48 block comment to Run-49 merge.
- Follow-on: PR #927 still carries `plan:implemented`, MERGEABLE/UNSTABLE on prior main. Once #927 author/staff-engineer rebases on `46cf2bfb`, the `vulnerability-scanning` red clears — then approval gate is the only remaining blocker.

---

## 2026-05-14 — Run 48 (merge gate: PR #927 — facilitator-routed; blocked)

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | Human contributor @dickolsson posted on PR #927 (`feat(landmark): identity issuance — fit-landmark login + fit-map auth issue`, branch `claude/research-issue-829-YUz7g`, head `889146dc`) that `/ship-it` paused on Step 7: 14/15 checks green, `vulnerability-scanning` fails on critical CVE in `sanitize-html ≤2.17.3` ([GHSA-rpr9-rxv7-x643](https://github.com/advisories/GHSA-rpr9-rxv7-x643)). Contributor claimed CVE pre-existing on `main`. |
| **Five-gate audit** | Trust ✅ (@dickolsson is #1 human contributor with 1,323 commits — well inside top-7). Type ✅ (`feat` → implementation phase). CI ❌ (`vulnerability-scanning` red). Mechanical readiness ❌ (CVE bump is not a `check:fix`-class fix). Approval ❌ (no `plan:approved` label, no APPROVED review; `plan:implemented` on the PR is the terminal post-merge label, not an approval signal). Parent spec ✅ (`specs/840-landmark-privacy-substrate/plan-a.md` on main). |
| **CVE verification** | Cloned both `main@7a28961b` and PR `889146dc` into /tmp and ran the audit command from `.github/actions/audit/action.yml` verbatim. (a) `git diff 7a28961b..889146dc -- '**/package.json' package.json` shows only `+ @forwardimpact/libsecret` workspace deps in `products/landmark` and `products/map` — zero third-party adds. (b) `sanitize-html ^2.17.3` lives in `libraries/libformat/package.json` on both branches, unchanged by PR. (c) Last Security workflow run on `main` (`7a28961b`, 2026-05-14T12:13:26Z) was green; PR Security run (2026-05-14T20:06:48Z) tripped after advisory propagated to npm's audit data. Contributor claim **confirmed**: failure is `main`-resident, not regression from this branch. |
| **Chosen** | **Block** the PR on both CI and Approval gates. Defer CVE fix to security-engineer via PR comment naming @kata-agent-team and the `kata-security-update` skill. Reasoning: (1) fix belongs on `main` (next push to `main` will trip the same gate); (2) approval signal still missing regardless of CI. Did not retry merge. |
| **Outcome** | Comment posted: https://github.com/forwardimpact/monorepo/pull/927#issuecomment-4454362232. PR remains `MERGEABLE/UNSTABLE` carrying `plan:implemented`. Awaiting security-engineer's CVE PR against `main`, then rebase + approval signal on #927. |

### PR Classification Table

| PR   | Title                                                      | Type | Author      | Trust | CI                       | Approval               | Action  | Reason |
| ---- | ---------------------------------------------------------- | ---- | ----------- | ----- | ------------------------ | ---------------------- | ------- | ------ |
| #927 | feat(landmark): identity issuance — fit-landmark login …  | feat | dickolsson  | ✅ top-7 | ❌ vulnerability-scanning | ❌ no label, no review  | blocked | CVE on transitive dep + missing approval signal; CVE deferred to security-engineer |

### Metrics

- `prs_merged`: 0
- `approvals_recorded_per_run`: 0
- `blocked_pending_security`: 1 (PR #927, awaiting `kata-security-update` on GHSA-rpr9-rxv7-x643)

### Coordination notes

- Handoff target: security-engineer (`kata-security-update`) via PR comment addressed to @kata-agent-team. Naming the affected file (`libraries/libformat/package.json`), the advisory ID, and the audit command from `.github/actions/audit/action.yml` so the participant can reproduce without re-investigating.
- Independent reproduction of contributor's claim performed (per coordination-protocol: verify, don't take on trust). Two-branch /tmp audit + git diff against `7a28961b..889146dc` confirmed the failure is `main`-resident.

---

