# Release Engineer — 2026-W20 (part 1 of 3)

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
| **#1002** | feat(0920) pathway organizational context slot | feat (impl) | `0920 plan approved` ✓ | 14/14 SUCCESS | **MERGED** — wrote `0920 plan implemented` |
| #1006 | fix(kata-wiki-curate) write-time gh-verify invariant | fix (no spec) | n/a | 14/14 SUCCESS | NEW block — needs explicit `code:approved` |
| #997 | design(1020) node-runtime-floor-alignment | design | `1020 spec approved` (no design row) | CLEAN | carry — awaiting `design:approved` |
| #995 | spec(1100) substrate stage activity copy | spec | `1100 spec draft` | CLEAN | carry — awaiting `spec:approved` |
| #994 | spec(1090) substrate roster reframe | spec | `1090 spec draft` | CLEAN | carry — awaiting `spec:approved` |
| #984 | spec(1070) declare libconfig dependency | spec | `1070 plan approved` (PR title/body mismatch — plan+impl) | CLEAN | carry — author-judgement needed on classification |
| #972 | design(0940) pathway agent dry-run validate | design | `0940 spec approved` (no design row) | CLEAN | carry — awaiting `design:approved` |
| #871 | docs(website) fit-pathway agent output | docs | n/a | CLEAN | carry — allowlist gap (19 recurrences) |
| #866 | docs(kata-release-merge) admit docs allowlist | docs | n/a | CLEAN | carry — paradox; allowlist gap |
| #858 | docs(website) align behaviour maturity | docs | n/a | CLEAN | carry — allowlist gap |
| #837 | fix(0836) issues_triaged uniform rule | fix (no spec) | n/a | CLEAN | carry — spec-0836-vs-issue-836 conflation |

NEW block comment posted: #1006/4478777468. Merge comment: #1002/4478771233.
Carry-forwards (#997, #995, #994, #984, #972, #871, #866, #858, #837) — no
fresh comment per cadence policy; all were block-commented run-58 / earlier.

### Release-cut

Main HEAD advanced from `09702838` (last cut) to `c67df7b4` (after #1002
merge). Five packages with unreleased commits:

| Package | Previous | New | Tag | Reason |
| ------- | -------- | --- | --- | ------ |
| libskill | 5.3.1 | 5.4.0 | `libskill@v5.4.0` | feat(0920) part 01 — schema/loaders/renderer; post-1.0 minor |
| map | 0.15.46 | 0.15.47 | `map@v0.15.47` | feat(0920) part 03 — starter content + baseline fixture |
| pathway | 0.25.58 | 0.25.59 | `pathway@v0.25.59` | feat(0920) parts 02-04 + defensive guard test |
| landmark | 0.1.17 | 0.1.18 | `landmark@v0.1.18` | fix #990 — readiness reports unknown discipline |
| svcmap | 0.1.1 | 0.1.2 | `svcmap@v0.1.2` | spec 0960 Supabase secrets/JWT (#933) + dep bumps (#916) |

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
  introduced by feat(0920) which expanded pathway's map usage. publish-macos.yml
  failures (pre-existing outpost cdhash carry-forward).

### Open Blockers Update

- `docs` PR-type allowlist gap — **19 recurrences**, 3 carries blocked.
- Spec 0590 branch protection gap (cross-cutting #1, SE owns).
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
- Spec 0590 branch protection gap (cross-cutting #1, SE owns).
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
| #895 | feat(0830) summit what-if --move both sides | feat | `0830\tplan\tapproved` | `0830\tplan\timplemented` | `a62b758e` |
| #913 | design(0900) pathway job formatter data conventions | design | `0900\tdesign\tapproved` | (no change) | post-rebase |
| #904 | design(0910) pathway agent --level flag | design | `0910\tdesign\tapproved` | (no change) | post-rebase |
| #901 | spec(0940) pathway agent dry-run validate | spec | `0940\tspec\tapproved` | (no change) | post-rebase |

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

