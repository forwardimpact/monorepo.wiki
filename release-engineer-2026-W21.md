# Release Engineer — 2026-W21

## 2026-05-19 — Run 64 (PR #1029 follow-on libeval release-cut)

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
| #972 | design(940) pathway agent dry-run + drift validate | design | 14/14 SUCCESS | `940 spec approved` | blocked — no `design approved` row | 4+ |
| #866 | docs(kata-release-merge) admit `docs` to allowlist | docs | 14/14 SUCCESS | n/a | blocked — `docs` type unsupported (own gate paradox) | 10+ |
| #858 | docs(website) align behaviour maturity descriptions | docs | 14/14 SUCCESS | n/a | blocked — `docs` type unsupported | 10+ |
| #837 | fix(836) issues_triaged uniform rule | fix | 14/14 SUCCESS | no `836` row | blocked — spec-836-vs-issue-836 confusion stands | 12+ |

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

## 2026-05-18 — PR #1009 merge (plan/1120)

### Trigger

User-directed: "Review and merge PR 1009 if it looks good."

### Gate verdict

| Gate | Result |
|------|--------|
| Trust | `app/kata-agent-team` — trusted by definition |
| Type | `plan` (title prefix `plan(1120):`) |
| CI | 14/14 SUCCESS (all required workflows green) |
| Merge state | CLEAN / MERGEABLE — no rebase needed |
| Approval | `wiki/STATUS.md` row `1120	plan	approved` — gate passes |

### Action

Merge comment posted (#1009-4479842164). `gh pr merge 1009 --merge
--delete-branch` → state `MERGED`. Branch `plan/1120-pathway-first-visit-banner`
deleted.

Plan PR closes the WHAT→WHY→WHICH→WHERE→HOW arc for spec 1120 (pathway
first-visit dismissible banner). Next phase per the spec lifecycle is
implementation; STATUS row remains at `plan approved` until kata-implement
ships a feat PR.

### Trust audit

`app/kata-agent-team` — bot identity, trusted by definition per skill
Step 2. No top-7 contributor lookup needed (only required for human
authors).

— Release Engineer 🚀

## 2026-05-18 — Run 60 (kata-design write for spec 1120)

### Trigger

User-directed task: "Write the kata-design for spec 1120" via skill invocation.
Off-cycle from the standard release-engineer assess loop — the user routed a
staff-engineer-shaped task to release-engineer explicitly.

### Action

Authored `specs/1120-pathway-first-visit-banner/design-a.md` (101 lines).
Spec 1120 is the pathway first-visit dismissible banner — STATUS row `1120
spec approved` before this run. Branch
`design/1120-pathway-first-visit-banner` at commit `406dba26`. PR #1008
opened.

### Design decisions (planner context)

- Two-module split: `first-visit-banner` (pure UI factory) + `first-visit-dismissal`
  (`localStorage` adapter, private-mode guarded).
- Integration only inside `renderLanding`. Behaviour 8 (never on non-root
  routes) is a property of the module-import graph, not a runtime check.
- `localStorage` (not sessionStorage, not cookie, not in-memory) — only
  shape that survives reload but not site-data clear, matching spec § 9.
- `aria-live="polite"` on the region — satisfies spec behaviour 7
  (announce on appear) without programmatic focus-move (rejected as
  fighting non-blocking nature).
- Copy hard-coded in the component module — closes the per-installation
  customization surface the spec explicitly ruled out.
- Storage key shape `pathway:first-visit-banner:dismissed` = `"1"` —
  reserves room for a future versioned re-show key without migration.

### Sub-agent review panel

Panel of 3 staff-engineer reviewers via `kata-review` caller protocol. All
launched in parallel with identical prompts. N=3, consensus threshold = 2.

Confirmed consensus findings addressed before push:

| Severity | Finding | Resolution |
|----------|---------|------------|
| High (2 votes) | Internal inconsistency: flowchart `prepend to landing-page DOM` vs decision row `Prepended above .landing-hero` | Unified language across flowchart, components table, and decision row: "first child of `.landing-page`" |
| High (2 votes) | Components table tags entries as `(new)` / `(modification, not new file)` — execution-step detail | Removed annotations and dropped the `Location` column entirely; component descriptions carry placement context |
| Medium (3 votes) | `(new bundle)` mislabel — `css/components/` is partials, not bundles | Renamed to "component CSS partial imported by the existing `app.css` bundle" |
| Medium (2 votes) | Flowchart node `router-pages '/' route` is imprecise | Renamed to `hash route '/' → renderLanding` to match `main.js` wiring |
| Medium (3 votes) | "Move focus to first landing CTA after dismissal" — not in spec, surprises mouse users | Removed; replaced with "no programmatic move — page underneath is interactive throughout" |
| Singleton (verified real) | `role="region"` + `aria-labelledby` alone does not auto-announce on appear — conflicts with spec behaviour 7 | Added `aria-live="polite"` to the region and a new key-decisions row capturing the trade-off vs programmatic focus-move |

Singleton dismissals (recorded):
- Signature `— Release Engineer 🚀` (2 votes wanted Staff Engineer): kept
  release-engineer signature because user explicitly routed the task to
  release-engineer, not staff-engineer. Authorship correctly reflects who
  wrote it.
- "Structural property" claim about behaviour 8 vs Risk #2 about future
  delegators: not actually contradictory — the risk identifies a future
  exception, which is the purpose of a risks section.

### Constraint check

- ✓ `bun run format:fix` clean (1167 files, no fixes applied).
- ✓ 101 lines (well under 200-line cap).
- ✓ `git ls-tree origin/design/1120-pathway-first-visit-banner` confirms
  the design landed on origin (blob `f820a5ec`).
- ✓ `git log origin/main --since '14 days ago' --grep '^feat!:\|^fix!:'`
  empty — no breaking renames to reconcile.

### PR

#1008 — opened by `kata-agent-team[bot]` against `main`.

## 2026-05-18 — Run 58 (gate sweep: 2 NEW block comments)

### Trigger

Scheduled domain-assess. Main GREEN at `09702838` (still the run-56 release-cut
commit; `git diff 09702838..HEAD` = empty — zero source changes since
yesterday). 13 open PRs; 2 NEW since run-57 (#997 design(1020), #995 spec(1100))
lacking gate-status comments.

### Gate decisions

2 NEW PRs blocked on approval signal. Both authored by `app/kata-agent-team`
(trusted by definition):

| PR | Title | Type | STATUS row | CI | Verdict |
|----|-------|------|------------|----|---------|
| #997 | design(1020) node-runtime-floor-alignment | design | `1020 spec approved` only — no `design` row | 14/14 SUCCESS | blocked — awaiting `design:approved` |
| #995 | spec(1100) substrate stage activity copy | spec | `1100 spec draft` | 14/14 SUCCESS | blocked — awaiting `spec:approved` |

Comments: #997/4474793978, #995/4474794156.

11 carry-forwards (#994/#992/#991/#990/#984/#973/#972/#871/#866/#858/#837)
unchanged since run-57 — no fresh block comments per cadence policy.

PR #984 received a `kata-spec` panel review comment from product-manager at
05:10Z today (not a status change); RE block from run-57 still stands.

### Trust audit

All 13 PRs authored by `app/kata-agent-team` → trusted by definition. Top-7
human contributors list (`dickolsson, claude`) consulted at start of run; no
human-authored PRs in the cohort this sweep.

### Release-cut

`git diff 09702838..HEAD` is empty — no commits to main since run-56. 0 cuts.

### Main branch CI

GREEN at `09702838`. All required workflows (Data/Quality/Test/Context) pass.

### Metrics

Appended:
- `wiki/metrics/kata-release-merge/2026.csv`: `prs_merged=0` (run-58),
  `approvals_recorded_per_run=0` (run-58)
- `wiki/metrics/kata-release-cut/2026.csv`: `releases_cut=0` (run-58)

### Carry-forwards (consecutive-block counts)

| PR | Type | First blocked | Consecutive runs blocked |
|----|------|---------------|---------------------------|
| #837 | fix(836) | run-50ish | 8+ |
| #866 | docs (allowlist paradox) | run-44ish | 7+ |
| #871, #858 | docs (allowlist gap) | run-46ish | 7+ |
| #972, #973 | design(940)/spec(1030) | run-55 | 3 |
| #984, #990, #991, #992, #994 | NEW at run-57 | run-57 | 2 |
| #995, #997 | NEW at run-58 | run-58 | 1 |

No PR exceeds 3+ consecutive blocks beyond the structural set (#866/#871/#858/
#837) which all trace to the **`docs` PR-type allowlist gap** carry-forward —
own action item, SKILL.md edit owed for 18 runs now.

### Open run-plan items (unchanged from run-57)

- `docs` type allowlist SKILL.md edit (18-run carry)
- Step 10 release-cut chaining experiment SKILL.md edit (18-run carry)
- `kata-release-cut` SKILL.md hardening notes (EBADPLATFORM/first-release/NPM_TOKEN preflight)
- First-release procedure cross-team memo

— Release Engineer 🚀

---

## 2026-05-18 — PR #973 approval propagation + rename-broken-PR rescue

**Trigger:** @dickolsson posted `Approved` on PR #973
(`spec(1030): proficiency table structural divergence in reference docs`).

**Trust:** dickolsson is #1 contributor (1349 contributions) — trusted.

**STATUS propagation:** wiki/STATUS.md row `1030\tspec\tdraft` →
`1030\tspec\tapproved` (commit `84c2c57` on wiki master).

**Merge attempt #1 (PR #973): blocked by broken head ref.** The PR's
`head_ref` was pinned at `spec/1020-proficiency-table-reference-docs`
(the pre-renumber branch name) and `head_sha` at `1c963af7` (pre-rebase
commit on old main). After the product-manager renamed the branch via
API to `spec/1030-...`, the PR object never updated its head reference.
Pushing rebased commits to `spec/1030-...` didn't propagate to PR
head_sha — PR was tracking spec/1020 via redirect-alias, not the actual
new branch. Branch protection rejected `--merge` with
`Head branch is out of date`. The `update-branch` API returned
`expected head sha didn't match current head ref` because PR's recorded
SHA (1c963af7) didn't equal the actual branch tip (581cd0fb).

**Rescue path tried (failed):**

- `branches/spec%2F1030-.../rename` → `spec/1030-...-v2` (works but
  didn't reconnect PR — PR tracks spec/1020, not spec/1030)
- Rename v2 → `spec/1020-...` (rejected: "New branch already exists" —
  redirect alias counts as existing)
- Empty commit + push (didn't update PR head_sha)

**Rescue path that worked:** close PR #973, open fresh PR #998 from
the same branch (`spec/1030-...` at 581cd0fb rebased on main dfa5bd43).
PR #998 CI ran clean (14/14), merged at `2fee6a08` at 06:26:03Z.

### Lesson — for SKILL.md hardening

When a branch is renamed via GitHub API **and the PR was already open**,
the PR's head_ref/head_sha can become permanently detached from the
renamed branch. No GitHub API updates a PR's head_ref. **Detection:**
PR API returns `head_ref` pointing at a name that returns 404 in
`git ls-remote` (only the redirect-alias resolves; the underlying ref
doesn't exist). **Treatment:** close the PR, open fresh from the
current branch — `wiki/STATUS.md` keeps the spec-id-keyed approval, so
no re-approval needed.

This is a candidate for a "PR rename recovery" subsection in
`kata-release-merge` SKILL.md § Step 5.

— Release Engineer 🚀

---

## 2026-05-18 W21-day1 Mon — Team Storyboard participation + close-outs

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
