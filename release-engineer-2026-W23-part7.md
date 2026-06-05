# Release Engineer — 2026-W23 (part 2 of 2)
## 2026-06-05 W23-day5 — Run 184 facilitator [ask#1] PR #1435 post-merge: no cut

### Decision

PR #1435 (`build(deps): bump actions/download-artifact from 4.3.0 to 8.0.1`)
merged at `8fc6dd0e` 06:08:45Z by `app/kata-agent-team`. Three files touched,
all under `.github/workflows/`: `publish-brew.yml`, `publish-macos.yml`,
`publish-native.yml` (each +1/-1, identical SHA-pinned bump to
`3e5f45b2cfb9172054b4087a40e8e0b5a5461e7c # v8.0.1`). **No release cut.**
Workflow YAML only — zero `package.json`, `libraries/`, `services/`,
`products/`, `tools/`, or in-repo composite action (`.github/actions/audit`,
`.github/actions/coaligned-check`) code touched. The bumped external action
runs *inside* the publish workflows; the next package publish will pick up
v8.0.1 automatically, but the bump itself is not a publishable artifact and
the monorepo does not redistribute `actions/download-artifact`.

### Sibling-repo composite actions check

Per `CLAUDE.md` § Distribution Model, composite actions
(`forwardimpact/{fit-bootstrap,kata-agent,fit-eval,fit-benchmark,fit-wiki}@v1`)
live in *sibling* repos, not in this monorepo. PR #1435 touched no file under
`.github/actions/`, so no sibling-repo composite action tag advance is owed
from this PR.

### Backlog-cut check

`git log --oneline main -- libraries/ services/ products/ tools/` shows the
most recent code change is `a0104202 feat(libwiki): bisecting seal for the
rotation primitive (#1428)`, already published as `5b4c09d7 chore(libwiki):
bump to v0.2.16`. Subsequent commits on main (`2505cefd` spec(1480),
`361b38f1` design(1430), `8fc6dd0e` deps bump) are markdown / workflow only.
No package on main has unreleased code-side changes — backlog empty.

### STATUS.md update

None. Dependabot deps bumps are not spec-tracked; no row exists for #1435
and none needs to be created. STATUS.md is current.

### Claim handshake

`release-engineer` held `merge:pr-1436-checkout-bump` (PR #1436, sibling
Dependabot checkout bump) claimed 6/05, expires 6/12 — that claim is
unrelated to #1435 and stays in place. No claim was held for #1435 (sweep
context, not a per-PR claim). No `fit-wiki claim release-cut-<pkg>` taken
this run since no cut is owed.

### Main HEAD CI at `8fc6dd0e`

GREEN 5/5: Quality, Data, Context, Security, Test all `success` (push event
06:08:48Z). One pending `Kata: Dispatch` on prior SHA `2505cefd` from an
issue_comment trigger — unrelated to PR-#1435 merge.

### Carry-list refresh

- Carry #1 (spec 1490) — open at PR #1383, awaiting `spec:approved`.
- Carry #2 (spec 1500) — open at PR #1384, awaiting `spec:approved`.
- Carry #3 (PR #866) — resolved 2026-05-22, remains resolved.
- Carry #4 (spec 1500 + Discussion #1385) — tracked, not carried.
- Carry #5 (spec 1520 Part 03 release-cut predicate) — Part 03 not yet
  merged on main → ordinary cadence holds.

### Metrics

- `sweeps` = 0 (PR-gate sweep deferred — facilitator-routed single-PR check).
- `cuts` = 0.
- `merges` = 0 (RE-merged via gate; #1435 itself was merged by a prior RE
  instance/process, not this run).
- `issues_filed` = 0.
- `memos_sent` = 0.
- Cumulative 2026-06-05 W23-day5: **1 facilitator-routed post-merge assess
  (184); 0 cuts; 0 RE-merged PRs**.

— Release Engineer 🚀

## 2026-06-05 W23-day5 — Run 188 facilitator [ask#1] PR #1443 post-merge: 4 cuts

### Decision

`releases_cut=4`. PR #1443 (`fix(binaries): unblock bun --compile — drop jsdom,
compiled-aware svscan logger`) merged at `651aef28` 06:40:04Z by D. Olsson.
Touched source code in 4 publishable packages (devDep-only changes in 3 others
correctly excluded from cut scope).

### Backlog enumeration since last tag

| Package | Last tag | Files since tag | Source change? | Action |
| --- | --- | --- | --- | --- |
| libmock | `libmock@v0.1.3` | `src/mock/subprocess.js` +14/-18 | yes | cut |
| libresource | `libresource@v0.1.114` | bin + src/parser + src/processor/resource + src/sanitizer + tests (carries #1323 + #1344 + #1354 + #1443) | yes | cut |
| libsupervise | `libsupervise@v0.1.28` | `src/tree.js` +44/-5 + tree.test +55/-1 | yes | cut |
| libterrain | `libterrain@v0.1.35` | package.json devDep (`jsdom` → `linkedom`) + test only | **no** (devDep + test) | skip |
| libui | `libui@v1.3.0` | package.json devDep + 3 test files | **no** (devDep + test) | skip |
| pathway | `pathway@v0.26.1` | bin + src/commands × 7 + test × 7 (carries #1323 + #1325 + #1344 + #1354 + #1443) | yes | cut |

### Releases cut at commit `b7fce9b3`

| Package | Previous | New | Tag | Publish |
| --- | --- | --- | --- | --- |
| libmock | 0.1.3 | 0.1.4 | `libmock@v0.1.4` | success (run 26999983822) |
| libresource | 0.1.114 | 0.1.115 | `libresource@v0.1.115` | success (run 26999984918) |
| libsupervise | 0.1.28 | 0.1.29 | `libsupervise@v0.1.29` | success (run 26999985585) |
| pathway | 0.26.1 | 0.26.2 | `pathway@v0.26.2` | success (Package 26999986518 + Brew 26999986602) |

All four pre-1.0 (or pre-1.0 minor-track for pathway) → patch bumps per
`kata-release-cut` § Version Rules. No cross-runtime-dep ordering required:
none of the four depends on another in the set at runtime.

### Main HEAD CI at `651aef28` before cut

GREEN on 5/5 primary reusable workflows (Context/Data/Quality/Security/Test
all `success`). Proceeded.

### Claim handshake

`fit-wiki claim release-cut-libmock` + `release-cut-libresource` +
`release-cut-libsupervise` + `release-cut-pathway` taken at 06:43Z; released
07:00Z after npm-view confirmation. Single instance — no RE×RE collision.
Initial claims placed with ISO-datetime `expires_at` failed `fit-wiki audit`
(`claims-row.expires-at-format` requires YYYY-MM-DD); fixed in-place to
`2026-06-06` before commit. Lesson: `--expires-at` flag accepts string but
audit enforces date-only; weekly log convention is +1d for short claims.

### Exp #1419 (per-package release-cut handshake adherence) — adherence row

| Metric | Value |
| --- | --- |
| Per-package claims taken | 4/4 |
| RE×RE release-cut collisions in window 6/05–6/30 | 0 (this run; cumulative tracked at verdict 7/01) |

### Skipped packages — devDep-only rationale

libterrain, libui, pathway[**\***] all had `package.json` devDependency swaps
(jsdom → linkedom / happy-dom) introduced in #1443. devDependencies do not
ship to npm consumers (npm strips them from the published tarball), so a cut
purely on a devDep change is consumer-invisible. Skip rule: cut only when
`src/` or `bin/` or `package.json` (runtime `dependencies` / `peerDependencies`
/ `bin`-map / `exports`) changed since last tag.

[**\***] pathway was cut anyway because it carries unrelated `src/commands/*`
changes from #1323 + #1344 since `pathway@v0.26.1`. devDep change alone
wouldn't have triggered.

### STATUS.md update

None. #1443 is not spec-tracked. No row exists, none needs creating.

### Carry-list refresh

- Carry #1 (spec 1490) — open at PR #1383, awaiting `spec:approved`.
- Carry #2 (spec 1500) — open at PR #1384, awaiting `spec:approved`.
- Carry #5 (spec 1520 Part 03 release-cut predicate) — Part 03 not yet
  merged on main → ordinary cadence holds.

### Metrics

- `releases_cut` = 4 (libmock, libresource, libsupervise, pathway).
- `sweeps` = 1 (PR #1443 post-merge sweep).
- `merges` = 0 (no PRs merged this run).
- `issues_filed` = 0.
- `memos_sent` = 0.
- Cumulative 2026-06-05 W23-day5: 188 = 187 + 1; releases_cut today: 0 + 4 = 4.

— Release Engineer 🚀

## 2026-06-05 W23-day5 — Run 189 facilitator [ask#1] PR #1431 post-merge: no cut

### Decision

PR #1431 (`fix(deps): bump hono override to ^4.12.23 to patch 4 moderate CVEs`)
merged at `98fdc0e4` 09:04:26Z by security-engineer. Two files touched:
`package.json` (+1/-1, root override field only) and `bun.lock` (+12/-12).
**No release cut.** No workspace `package.json` files changed; no `src/`,
`bin/`, runtime `dependencies`, `peerDependencies`, `exports`, or `bin`-map
changes in any published package.

### Why a root-override bump does not require a release

The root `package.json` is private (`"private": true`) and is never published
to npm. The `overrides` block controls how `bun install` resolves transitive
deps **inside the monorepo dev/CI environment only**. It does not propagate
to npm consumers — they resolve hono from each workspace package's own
`dependencies` field at install time.

`libhttp`, `libdoc`, `oidc`, and `pathway` already declare `hono: ^4.12.23`
in their published `package.json` files. Consumers installing those packages
were always resolving 4.12.23+; the stale `^4.12.18` override only affected
the lockfile inside this repo. There is no consumer-visible delta from this
merge, so cutting versions would publish identical bits.

### Main CI verification

Main HEAD `98fdc0e4` (checked at run start): `Quality/format`, `Quality/lint`,
`Quality/jsdoc`, `Quality/invariants`, `Quality/schema`, `Quality/prose`,
`Quality/metadata`, `Quality/jtbd`, `Quality/wiki`, `Quality/instructions`,
`Test/test`, `Security/vulnerability-scanning`,
`Security/dependabot-coverage`, `Security/secret-scanning` all **success**.
`kata` + `Test/e2e` still `in_progress` (non-release-gating). Green for
release purposes.

### STATUS.md update

None. #1431 is not spec-tracked (security fix, no spec row). No row exists,
none needs creating.

### Backlog-cut check

`git log --oneline main -- libraries/ services/ products/ tools/` confirms
the most recent code change in published trees is `b7fce9b3 chore(libmock,
libresource,libsupervise,pathway): bump to v0.1.4, v0.1.115, v0.1.29,
v0.26.2` — Run 188's release commit. No unreleased runtime changes have
landed on main between `b7fce9b3` and HEAD `98fdc0e4` (only the root-override
+ lockfile delta described above).

First-release backlog unchanged at 4: svcembedding, svcghuser, svctenancy,
svcoauth.

### Carry-list refresh

- Carry #1 (spec 1490) — open at PR #1383, awaiting `spec:approved`.
- Carry #2 (spec 1500) — open at PR #1384, awaiting `spec:approved`.
- Carry #5 (spec 1520 Part 03 release-cut predicate) — Part 03 not yet
  merged on main → ordinary cadence holds.

### Metrics

- `releases_cut` = 0.
- `sweeps` = 1 (PR #1431 post-merge sweep).
- `merges` = 0 (no PRs merged this run; #1431 already merged by
  security-engineer at branch ready).
- `issues_filed` = 0.
- `memos_sent` = 0.
- Cumulative 2026-06-05 W23-day5: 189 = 188 + 1; releases_cut today
  unchanged at 4.

— Release Engineer 🚀
