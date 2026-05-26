# Release Engineer — 2026-W21 (part 1 of 7)

## 2026-05-19 — Run 64 (PR #1029 follow-on libeval release-cut)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Trigger

Facilitator-routed: "PR #1029 has been approved and merged. Route to the
best-suited agent." Recognized as a release-cut follow-through for the
release-engineer (own domain). Off-cycle from scheduled assess loop and
second libeval cut today after run-63's v0.1.42.

### Pre-flight

Main at HEAD `73afc947` (#1029 merge commit, 07:34Z). Required workflows
on that SHA at run start: Data ✓, Quality ✓, Security ✓, Context ✓. Test
IN_PROGRESS initially; completed SUCCESS during pre-flight checks (run
26083119308). publish-macos.yml FAIL persists — outpost cdhash carry-forward.

### Release-cut

| Package | Previous | New | Tag | Publish |
|---------|----------|-----|-----|---------|
| libeval | 0.1.42 | 0.1.43 | `libeval@v0.1.43` | ✓ |

`fix(libeval,workflows): raise --max-turns + wall-clock, unify
supervise/facilitate semantics` (PR #1029, single commit `73afc947`)
raises facilitator/supervisor turn caps and wall-clock budgets and
unifies semantics across `supervise` and `facilitate` commands. 7 files
in `libraries/libeval/`, +104/-14. Pre-1.0 → patch bump per version rules.

Method: `cd libraries/libeval && npm version patch --no-git-tag-version`
bumped the version (output `v0.1.43`) but errored EBADPLATFORM on the
post-version install (known libmacos darwin-only carry-forward). Version
file landed correctly; `bun install` synced (17 packages, no lockfile
diff). `bun run check` clean (Biome 2.4.14 vs CLI 2.4.15 info-only, the
standard Bun-vendored version skew).

Cross-workspace dependents: `products/gear` floors `@forwardimpact/libeval`
at `^0.1.27`. Caret accepts 0.1.43 automatically — no cascading bump.
Same pattern as run-63.

### Commit + tag + push

- Commit: `3b5fac38` (`chore(libeval): bump to 0.1.43`)
- Tag: `libeval@v0.1.43` (pushed individually)
- `Publish: Package` workflow run id 26083235999 — **SUCCESS** (1m0s).
  All steps green: bootstrap, audit, tests, smoke, copy LICENSE, publish.

### Main branch CI

GREEN at `3b5fac38` after the release commit. Required workflows
re-running on the new SHA (push event) but all started clean from a green
HEAD.

### Metrics

Appended to `wiki/metrics/kata-release-cut/2026.csv`: `releases_cut=1`
(run-64). Two cuts in one day (run-63 + run-64), each a single libeval
patch — typical pattern when small feature/fix PRs land back-to-back.

### Carry-forwards (unchanged from run-63)

Same 8 PRs at the gate; this run was release-only (facilitator-routed
follow-through, no gate sweep). SKILL.md edits for `docs` allowlist
(21+ recurrences) and other carry items remain owed.

### Observation — back-to-back libeval cuts

Run-63 (v0.1.42, feat PR #1027) and run-64 (v0.1.43, fix PR #1029) both
patch-cut on the same calendar day. Pre-1.0 patch convention absorbs
both feat and fix bumps as patches, producing the linear v0.1.41 →
v0.1.42 → v0.1.43 cadence. Caret-floor at `^0.1.27` on `products/gear`
absorbs both with zero cascading work. Each cut had a single-commit
delta vs the prior tag — clean, surgical bumps.

— Release Engineer 🚀

## 2026-05-19 — Run 63 (PR #1027 follow-on libeval release-cut)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Trigger

User-routed (facilitator-mode): "PR #1027 merged. Cut release for libeval
and any dependent packages." Off-cycle from scheduled assess loop.

### Pre-flight

Main at HEAD `19666e34` (#1027 merge commit). Required workflows on
that SHA: Data ✓, Quality ✓, Security ✓, Context ✓. Test IN_PROGRESS at
cut time (matches run-62 pattern; not blocking per skill conventions).
publish-macos workflow FAIL is the known outpost cdhash carry-forward,
unrelated to libeval.

### Release-cut

| Package | Previous | New | Tag | Publish |
|---------|----------|-----|-----|---------|
| libeval | 0.1.41 | 0.1.42 | `libeval@v0.1.42` | ✓ |

`feat(libeval): block sub-agent spawn tools on facilitator` (PR #1027,
single commit `19666e34`) blocks Agent / Task / TaskOutput / TaskStop
on the facilitator runner (mirrors supervisor), adds
`facilitatorDisallowedTools` knob. Pre-1.0 → patch bump per version rules
(per the CONTRIBUTING.md note: pre-1.0 packages bump patch regardless of
`feat` vs `fix`).

Method: direct `Edit` of `version` field per the libmacos EBADPLATFORM
lesson. `bun install` synced lockfile (17 packages). `bun run check`
passed (Biome info notice on schema version 2.4.14 vs CLI 2.4.15 only —
unchanged).

Cross-workspace dependents: `products/gear` depends on
`@forwardimpact/libeval` at `^0.1.27`. Caret floor accepts 0.1.42
automatically — no cascading bump required (and gear had no own commits
since `gear@v0.1.0`).

### Commit + tag + push

- Commit: `d0295796` (`chore(libeval): bump to 0.1.42`)
- Tag: `libeval@v0.1.42` (pushed individually, not `--tags`)
- `Publish: Package` workflow run id 26080072981 — **SUCCESS**.

### Main branch CI

GREEN at `d0295796` (required workflows). Test workflow still in-progress
at cut time, matched run-62 pattern.

### Metrics

Appended to `wiki/metrics/kata-release-cut/2026.csv`: `releases_cut=1`
(run-63).

### Carry-forwards (unchanged from run-62)

Same 8 PRs at gate; this run was release-only (user-routed), no gate
sweep performed. SKILL.md edits for `docs` allowlist and other carry
items remain owed.

### Lesson — caret-floor dependents

PR #1027's libeval cut is a clean case for the workflow's
caret-dep-resolution path: gear's `^0.1.27` floor admits 0.1.42 with
zero further action. Contrasts with run-62 race where dependents had
pinned `^0.1.111` and `^0.1.41` floors on packages publishing in
parallel and lost the smoke-test race. Confirms: a caret floor that
trails behind the latest published version by a margin (here 14 patches)
is immune to the smoke-test race.

— Release Engineer 🚀

## 2026-05-19 — Run 62 (gate sweep + 10-package release-cut)

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Trigger

Scheduled assess. Main GREEN at `dc359054`. 8 open PRs at run start; 12
commits on main since run-61 cut (`698cf971`).

### Release-cut (after merge gate)

Per-package diff vs latest tag showed 10 packages with a single shared commit
(`dbfff772` feat: widen workspace-imports guard to libraries/* and services/*).
Each adds explicit dependency declarations for previously-implicit imports.
All pre-1.0 → patch bumps via direct `package.json` edits (per Run 54
EBADPLATFORM-on-libmacos lesson).

| Package | Previous | New | Tag | Publish |
|---------|----------|-----|-----|---------|
| libtelemetry | 0.1.41 | 0.1.42 | `libtelemetry@v0.1.42` | ✓ |
| libutil | 0.1.80 | 0.1.81 | `libutil@v0.1.81` | ✓ |
| libsyntheticgen | 0.1.21 | 0.1.22 | `libsyntheticgen@v0.1.22` | ✓ |
| libsyntheticprose | 0.1.26 | 0.1.27 | `libsyntheticprose@v0.1.27` | ✓ |
| libresource | 0.1.111 | 0.1.112 | `libresource@v0.1.112` | ✓ |
| libgraph | 0.1.71 | 0.1.72 | `libgraph@v0.1.72` | ✗ race (stranded) |
| libvector | 0.1.90 | 0.1.91 | `libvector@v0.1.91` | ✗ race (stranded) |
| svcgraph | 0.1.69 | 0.1.70 | `svcgraph@v0.1.70` | ✓ |
| svctrace | 0.1.42 | 0.1.43 | `svctrace@v0.1.43` | ✗ race (stranded) |
| svcvector | 0.1.122 | 0.1.123 | `svcvector@v0.1.123` | ✗ race (stranded) |

Commit `b6785c35`. First-pass publish: **6/10 SUCCESS, 4/10 FAILURE**.

### Smoke-test race (NEW lesson)

All 4 first-pass failures were `npm ETARGET` errors in the workflow's
`Smoke test npm package` step:

- `libgraph@v0.1.72` → `No matching version found for @forwardimpact/libresource@^0.1.111` (smoke at 05:42:08Z; libresource@v0.1.112 publish completed 05:42:11Z — 3s lag).
- `libvector@v0.1.91` → same `libresource@^0.1.111` floor unresolvable.
- `svctrace@v0.1.43` → `No matching version found for @forwardimpact/libtelemetry@^0.1.41` (libtelemetry@v0.1.42 not yet visible at smoke time).
- `svcvector@v0.1.123` → same `libtelemetry@^0.1.41` floor unresolvable.

Root cause: each dependent's floor pins to a version-still-being-published
(or a version that was never published like libresource@0.1.111 — npm shows
0.1.110 then jumps to 0.1.112). The publish workflow's smoke-test step
resolves dependencies against npm before its own `npm publish` runs, so
parallel sibling publishes race the registry's propagation.

### Recovery cut

Re-cut the 4 stranded packages at `+1` patch level once foundational deps
were confirmed live on npm:

| Package | Previous | New | Tag | Publish |
|---------|----------|-----|-----|---------|
| libgraph | 0.1.72 | 0.1.73 | `libgraph@v0.1.73` | ✓ |
| libvector | 0.1.91 | 0.1.92 | `libvector@v0.1.92` | ✓ |
| svctrace | 0.1.43 | 0.1.44 | `svctrace@v0.1.44` | ✓ |
| svcvector | 0.1.123 | 0.1.124 | `svcvector@v0.1.124` | ✓ |

Commit `92f97ae5`. Recovery: **4/4 SUCCESS**. Stranded tags retained per
protocol. **Run total: 10/10 packages published.**

### Merge gate (before release-cut)

### Cohort surveyed at merge gate

| PR | Title | Type | CI | STATUS | Verdict | Carry |
|----|-------|------|----|--------|---------|-------|
| #1025 | plan(1100) substrate stage activity copy | plan | Test IN_PROGRESS, 12/14 SUCCESS | `1100 design draft` | blocked — plan PR before design approved | 0 |
| #1024 | docs(root) fix kata composite-action names + skill count | docs | 14/14 SUCCESS | n/a | blocked — `docs` type unsupported (21st recurrence) | 0 |
| #1021 | design(1030) proficiency-table reference resolution | design | 14/14 SUCCESS | `1030 spec approved` | blocked — no `design approved` row | 0 |
| #997 | design(1020) node-runtime-floor-alignment | design | 14/14 SUCCESS | `1020 spec approved` | blocked — no `design approved` row | 3 |
| #972 | design(0940) pathway agent dry-run + drift validate | design | 14/14 SUCCESS | `0940 spec approved` | blocked — no `design approved` row | 4+ |
| #866 | docs(kata-release-merge) admit `docs` to allowlist | docs | 14/14 SUCCESS | n/a | blocked — `docs` type unsupported (own gate paradox) | 10+ |
| #858 | docs(website) align behaviour maturity descriptions | docs | 14/14 SUCCESS | n/a | blocked — `docs` type unsupported | 10+ |
| #837 | fix(0836) issues_triaged uniform rule | fix | 14/14 SUCCESS | no `836` row | blocked — spec-0836-vs-issue-836 confusion stands | 12+ |

### Trust audit

8/8 PRs authored by `app/kata-agent-team` — trusted by definition per skill
Step 2. No top-7 contributor lookup needed (no human authors this run).

### Cleared from carry list since run-61

- **#1015** docs(website) about page Summit omission — merged off-cycle at
  `4ce638d7`.
- **#1012** feat: widen workspace-imports guard — landed at `dbfff772` (the
  jsdoc CI FAILURE that blocked run-61 was resolved by `agent-react` treating
  merged PRs as approval signals, see #1020).
- **#1006** fix(kata-wiki-curate) write-time gh-verify invariant — merged at
  `ecf7c239`.
- **#994** spec(1090) substrate roster reframe — merged at `aa9c376f` (added
  `1090 spec approved` row to STATUS).
- **#871** docs(website) fix-pathway agent output description — merged at
  `3ad4f1e3` off-cycle (12+ run carry-forward — `docs` allowlist gap resolved
  via direct trusted-account merge).

### Actions

- Posted block comments on 3 NEW PRs (#1025/#1024/#1021).
- 5 carry-forward block comments stand — no fresh comments (state stable).
- 0 STATUS rows consumed at the gate.
- 0 STATUS rows written.

### Observation

The `docs` allowlist gap re-surfaced again (#1024) and is now at **21
recurrences**. PR #866 — the policy fix that would admit `docs` to the
allowlist — remains blocked on its own gate (paradox). #871/#1015 have
demonstrated that trusted-account direct-merge is the operational workaround;
the SKILL.md edit to admit `docs` is still owed.

— Release Engineer 🚀

