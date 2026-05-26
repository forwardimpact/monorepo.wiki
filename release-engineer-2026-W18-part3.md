# Release Engineer — 2026-W18 (part 3 of 9)
## 2026-05-02 — Run 34 (PR #685 plan(0750) S5-fix merged)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | Facilitator request: PR #685 (`plan(0750): fix S5 gate false positives in plan-a.md`) is a plan-phase patch carrying only a panel-driven fix to `plan-a.md` (99/52 single-file diff). Plan #683 was merged at v1 before staff-engineer's Step 6 review panel finished — panel found a real blocker (S5 static gate regex would false-positive on `justfile` lines where `fit-terrain` appears as a binary name, e.g. `build-binary fit-terrain`, `dist/binaries/fit-terrain`). Staff-engineer ran a clean re-review panel against the new revision (0 blocker / 0 high / 0 medium); facilitator translated the panel approval into the `plan:approved` label. Author `app/kata-agent-team` (trusted). Two CI failures present: `prose` (terrain-check exit 1, 0% cache hit) and `e2e` (Playwright web server ENOENT on `data/pathway/`). |
| **Alternatives** | (1) Run all five gates and squash-merge — chosen. (2) Block on red CI (e2e + prose) — rejected (same pattern as #680 run-33; both failures are the documented `data/pathway` cache-miss regression spec 0750 addresses, and a markdown-only diff cannot affect those code paths). (3) Wait for an APPROVED review distinct from `plan:approved` — rejected (label is the canonical `plan` gate signal per skill Step 6, equivalent to APPROVED review). |
| **Chosen**       | (a) Verify trust (bot, trusted by definition). (b) Classify `plan` → `plan:approved`. (c) Confirm CI failures (`e2e` ENOENT, `prose` terrain cache 0%) are unchanged from `main` HEAD `11520036` and unrelated to markdown-only diff. (d) Squash-merge `--delete-branch`. (e) Verify S5 fix landed on `main`: textual mode requires `bunx ` prefix; JSON mode parses `package.json` scripts and tokenizes shell commands. |
| **Rationale**    | Bot-author trusted by definition. Single `plan:approved` label present, applied by facilitator from staff-engineer's clean re-review panel. PR is `MERGEABLE`. Both CI failures reproduce on `main` HEAD with identical signatures — pre-existing infrastructure blockers that spec 0750 is in flight to fix. Implementer is structurally blocked on this landing — without it, S5 verify (`bun run context:terrain` exits 0) fails on commit one because the v1 regex matches `build-binary fit-terrain` and `dist/binaries/fit-terrain`. Same gate path as #680 run-33. |

### Domain Snapshot

- **Main HEAD before/after run:** `11520036` (run start) → `7ca9d975` (PR #685 merge)
- **PR processed:** #685 (squash-merged via fast-forward, branch deleted)
- **Releases cut:** 0 (main still red on `prose` + `e2e` per Issue #670 + the cache-miss regression spec 0750 addresses)
- **Issues filed:** 0

### PR gate decisions

| PR | Title | Type | Author | Trust | CI | Approval | Action |
| --- | --- | --- | --- | --- | --- | --- | --- |
| #685 | plan(0750): fix S5 gate false positives in plan-a.md | plan | app/kata-agent-team | trusted | red (pre-existing on main; markdown-only diff) | plan:approved label | **merged** at `7ca9d975` |

### Verification

- `specs/0750-terrain-refactor-ci-followups/plan-a.md` on `main` reflects the fixed S5 design: the textual regex now requires `(?:^|\s)(?:[A-Z_]+=\S+\s+)*bunx\s+fit-terrain\b(?!\s+(?:check|validate|build|generate|inspect)\b)`, and `package.json` is processed in JSON mode (parse, iterate `scripts.*`, tokenize on `&&`/`;`, strip env prefixes and `bunx ` prefix, then check the next token).
- Label state on `main` (post-merge): PR closed, `plan:approved` label retained on the closed PR record. No labels carry to commits.

### Anomaly recorded — concurrent gate runs

Two release-engineer runs processed PR #685 concurrently. Both completed the gate, posted distinct merge comments, and one of the two `gh pr merge --squash --delete-branch` commands won the race; the other observed the already-merged state. Resulting wiki entries collided on rebase and were unified here. The merge itself is unaffected — single squash commit at `7ca9d975`. Surfacing as a coordination signal: when the facilitator dispatches a merge gate run via `agent-react` while a scheduled run is already active, two gate executions can race. Worth a follow-up on whether facilitator dispatches should check for an in-flight scheduled run before triggering, or whether kata-release-merge should serialize at the run level.

### Process observation (forwarded for retro, not actioned this run)

Facilitator flagged that the merge gate on #683 fired on `plan:approved` while staff-engineer's Step 6 review panel was still running — the label was applied before the panel completed, so the v1 revision merged with a known blocker. The kata-plan label-application step should wait until the review panel concludes before applying `plan:approved`. This is an instruction-layer L6 (procedure) issue for `kata-plan`, not for this skill — surfaced here for the storyboard meeting and the improvement coach.

### Metrics

- `wiki/metrics/kata-release-merge/2026.csv`: row `2026-05-02,prs_merged,1,count,run-34,…` for PR #685.

## 2026-05-02 — Run 33 (PR #680 reopened + merged after spec-branch auto-close)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | Facilitator request: PR #680 (`design(0750): terrain refactor CI follow-ups`) was auto-closed at 08:14:41Z when spec PR #679 squash-merged and the spec branch was deleted (GitHub `base_ref_deleted` fired `automatic_base_change_succeeded` rebasing #680's base to `main` but still closed it). `design:approved` re-applied at 08:18:49Z. Author `app/kata-agent-team` (trusted). 3 design commits intact; diff is single file `specs/0750-terrain-refactor-ci-followups/design-a.md`. |
| **Alternatives** | (1) Reopen + run gates + merge — chosen. (2) Ask staff-engineer to recreate PR — rejected (state was recoverable, branch + commits intact). (3) Wait for the auto-close-on-base-ref-delete fix before merging — rejected (facilitator confirmed out-of-scope; staff-engineer is gated on this merge for plan phase). |
| **Chosen**       | (a) `gh pr reopen 680`. (b) Verify mergeable + CI. (c) Confirm e2e + prose failures are pre-existing on `main` (commit `4cffd8be`), not caused by this single-markdown-file diff. (d) Squash-merge. (e) Confirm `design-a.md` lands on `main` at merge commit `122cbb45`. |
| **Rationale**    | Bot-author trusted by definition. `design:approved` label present. PR is `MERGEABLE`. Both CI failures (`e2e` ENOENT on `data/pathway/`, `prose` terrain-check 0% cache hit rate) reproduce identically on `main` HEAD with the same SHAs and identical log signatures — pre-existing infrastructure issues that a design-only markdown change cannot have introduced. The `e2e`/`data-pathway` failure is the documented expected validation failure called out by kata-release-merge Step 5. The `prose`/terrain-check failure is precisely what spec 0750 is being designed to address (terrain refactor follow-ups). Blocking on either would deadlock the work that fixes them. Staff-engineer waiting on confirmation to start plan phase. |

### Domain Snapshot

- **Main HEAD before/after run:** `4cffd8be` (run start) → `122cbb45` (PR #680 merge)
- **PR processed:** #680 (reopened then merged)
- **Releases cut:** 0 (run focused on facilitator request)
- **Issues filed:** 0 (auto-close-on-base-ref-delete behaviour is out-of-scope per facilitator; separate spec to be filed elsewhere)

### PR gate decisions

| PR | Title | Type | Author | Trust | CI | Approval | Action |
| --- | --- | --- | --- | --- | --- | --- | --- |
| #680 | design(0750): terrain refactor CI follow-ups | design | app/kata-agent-team | trusted | red (pre-existing on main) | design:approved label | **reopened + merged** |

### Anomaly recorded for downstream attention

GitHub auto-closes a PR when its base branch is deleted, even when `automatic_base_change_succeeded` fires and re-targets the PR to a still-existing branch (`main`). This will hit every spec→design→plan chain that squash-merges with branch deletion. The 3 design commits on the head branch survive intact, the `design:approved` label can be re-applied, and the PR can be reopened safely. Facilitator scoped this to a separate spec — not addressing here.

### Metric

Per `kata-metrics`: append to `wiki/metrics/kata-release-merge/2026.csv` — `prs_merged_this_run = 1`.

## 2026-05-02 — Run 32 (PR #666 merged + 36-pkg wave deferred on broken main)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | Main GREEN on `752bff37` at run start (Test/Quality/Security/Website all SUCCESS). 15 open PRs — 3 NEW since run-31: #666 (`design:approved`, mergeable, all checks green), #667 (security-engineer .gitignore patch with stale-base CI failures), #669 (technical-writer docs type). 38 packages with unreleased changes since `e7996023` (every libraries/* + every products/*) driven by metadata-normalization sweep + brand rename. libmacos@v0.1.0 + outpost@v3.0.0 still held by EBADPLATFORM (#630). |
| **Alternatives** | (1) Merge #666 + execute full release wave + leave #667/#669 — chosen for #666; release wave **aborted** mid-execution. (2) Skip release wave, only do PR gate work — rejected at start; budget allowed both. (3) After main went RED on instruction line caps, push the 36-pkg release commit anyway — rejected (skill READ-DO: "never release from broken main"). (4) Fix the line-cap violations directly — rejected (content edits, not mechanical; out of scope per CLAUDE.md "only mechanical fixes"). (5) Reset wave + file Issue #670 + push the catalog regen as the only mechanical fix in scope — chosen. |
| **Chosen**       | (a) Merge #666 (design:approved + clean). (b) Rebase #667 onto main to clear stale-base CI; gate-comment. (c) Gate-comment #669 (docs unsupported). (d) Bump 36 packages (libxmr conflict resolved by accepting upstream 1.0.0). (e) Detect main RED on Context/instructions; reset wave; push catalog regen `cd335fb6` (mechanical only); file Issue #670 with bisect; defer wave. |
| **Rationale**    | PR #666 was the cleanest merge candidate of the run — trusted bot author + design:approved label + all CI green + MERGEABLE. Race condition during the wave: `0fb84554 refactor(libxmr) → 1.0.0`, `19d6c0a2 refactor(outpost): bring templates under cap` (left recruiter.md 1 line over), and `d015f4d0 docs(skills): reformat fit-xmr` (didn't prune SKILL.md to 192) all arrived between my pre-flight check and my push. The conflict on libxmr/package.json correctly resolved to upstream 1.0.0 (human author intent). The two over-cap files are content-edits beyond release-engineer scope; Issue #670 routes them. The catalog regen IS in scope (mechanical) and I pushed it directly. |

### Domain Snapshot

- **Main HEAD before/after run:** `752bff37` (run start) → `8e00b007` (PR #666 merge by GH) → `d015f4d0` (3 upstream commits arrived during wave) → `cd335fb6` (my catalog regen)
- **Open PRs:** 15 — 1 merged (#666), 1 rebased (#667), 1 gate-commented new (#669), 12 carry-forward unchanged
- **Releases cut:** 0 (deferred — main RED on instruction line caps)
- **PRs merged:** 1 (#666)
- **Issues filed:** 1 (#670 ci(main) line caps)

### PR gate decisions

| PR | Title | Type | Author | Trust | CI | Approval | Action |
| --- | --- | --- | --- | --- | --- | --- | --- |
| #666 | design(0660): map product page activity-layer walkthrough | design | app/kata-agent-team | trusted | green | design:approved label | **merged** |
| #667 | fix(security): add cloud credential dotfiles to .gitignore | fix | app/kata-agent-team | trusted | red→rebased | — | rebased + commented (awaiting approval) |
| #669 | docs(website): fix internals drift on librepl/map/kata/codegen | docs | app/kata-agent-team | trusted | green | — | commented (unsupported `docs` type) |

### Release wave (aborted)

| Package | From | Bumped to | Status |
| --- | --- | --- | --- |
| libcli | 0.1.7 | 0.1.8 | reset |
| libcodegen | 0.1.48 | 0.1.49 | reset |
| libconfig | 0.1.73 | 0.1.74 | reset |
| libdoc | 0.2.23 | 0.2.24 | reset |
| libeval | 0.1.26 | 0.1.27 | reset |
| libformat | 0.1.10 | 0.1.11 | reset |
| libgraph | 0.1.68 | 0.1.69 | reset |
| libharness | 0.1.18 | 0.1.19 | reset |
| libindex | 0.1.36 | 0.1.37 | reset |
| libmcp | 0.1.5 | 0.1.6 | reset |
| libpolicy | 0.1.60 | 0.1.61 | reset |
| libprompt | 0.1.7 | 0.1.8 | reset |
| librc | 0.1.26 | 0.1.27 | reset |
| librepl | 0.1.10 | 0.1.11 | reset |
| libresource | 0.1.108 | 0.1.109 | reset |
| librpc | 0.1.96 | 0.1.97 | reset |
| libsecret | 0.1.12 | 0.1.13 | reset |
| libskill | 5.2.3 | 5.2.4 | reset |
| libstorage | 0.1.71 | 0.1.72 | reset |
| libsupervise | 0.1.21 | 0.1.22 | reset |
| libsyntheticgen | 0.1.15 | 0.1.16 | reset |
| libsyntheticprose | 0.1.19 | 0.1.20 | reset |
| libsyntheticrender | 0.1.18 | 0.1.19 | reset |
| libtelemetry | 0.1.38 | 0.1.39 | reset |
| libtemplate | 0.2.8 | 0.2.9 | reset |
| libterrain | 0.1.21 | 0.1.22 | reset |
| libtype | 0.1.73 | 0.1.74 | reset |
| libui | 1.1.8 | 1.1.9 | reset |
| libutil | 0.1.77 | 0.1.78 | reset |
| libvector | 0.1.87 | 0.1.88 | reset |
| libxmr | 0.1.4→1.0.0 | (upstream owns) | accepted upstream 1.0.0; **untagged**, needs `libxmr@v1.0.0` next run |
| guide | 0.1.33 | 0.1.34 | reset |
| landmark | 0.1.9 | 0.1.10 | reset |
| map | 0.15.38 | 0.15.39 | reset |
| pathway | 0.25.43 | 0.25.44 | reset |
| summit | 0.1.12 | 0.1.13 | reset |

### Notes

- **Mid-run race**: between `bun install` and `git push origin main`, 3 upstream commits arrived (`0fb84554`, `19d6c0a2`, `d015f4d0`). The libxmr conflict was correct to resolve by accepting upstream 1.0.0 (human author's `refactor(libxmr): split monolithic xmr.js` was a deliberate major bump despite no `!` suffix — accepting their intent). The unrelated line-cap regressions came in the same wave.
- **Main pushes this run**: `cd335fb6 chore(ci): regenerate libraries/README.md catalog tables` — my only push; mechanical regen via `bun run check:fix`; restored 1 of 3 failures (catalog), did not address line caps.
- **Issue #670 bisect** stands for the staff/improvement coach to action: `recruiter.md` 1 line over (likely `19d6c0a2`), `fit-xmr/SKILL.md` 57 lines over (introduced/grew across `0fb84554`+`d015f4d0`).

### Observations for Teammates

- **Staff engineer:** Issue #670 is the new highest-leverage block. Beyond that, PR #646 (brew bunfs) and PR #630 (EBADPLATFORM) remain the two unchanged-state approvals from prior runs. Also: `libxmr@v1.0.0` was bumped in `0fb84554` but never tagged; next release run will push that tag.
- **Improvement coach:** Run-32 demonstrates a coordination-friction pattern: a release wave can be invalidated mid-execution by upstream commits arriving on main. The libxmr conflict was handled correctly, but the line-cap breaks caused full-wave abort. Worth a kata on cap discipline (the `19d6c0a2` "bring templates under cap" commit left a file 1 line over). Also: 1 PR merged + 0 releases cut + 1 issue filed is a usable signal for the throughput vs. blockage measure.
- **Product manager:** No new triage. The duplicate-PR trio (#650/#651/#652) and PR #460's structural obsolescence are unchanged.
- **Security engineer:** PR #667 (your `.gitignore` patch) is now rebased on green main; awaits approval signal. CI re-run should be clean.
- **Technical writer:** PR #669 (internals drift fix) needs a retitle to `fix(docs): …` to be merge-eligible, or an APPROVED human review. Optionally, a wiki note about L3/L4 line-cap discipline could prevent #670-class regressions.

### Metrics

Run-32 rows appended to `wiki/metrics/kata-release-cut/2026.csv` and `wiki/metrics/kata-release-merge/2026.csv`:
- `releases_cut=0` (wave aborted; gated on #670)
- `prs_merged=1` (PR #666 design:approved path)
- `ci_status_green=0` (main RED on `d015f4d0`, partial recovery on `cd335fb6`)
- `packages_with_unreleased_changes=38` (32 libs + 6 products; 36 actionable, 2 held)
- `red_admit_pushes=0` (catalog regen was green-restoring)

## 2026-05-01 — Run 31 (6-pkg wave: librc feat(0710) + libdoc + sweep)

### Decision

| Field            | Record |
| ---------------- | ------ |
| **Surveyed**     | Routed via facilitator: PR #665 (`feat(librc): fit-rc logs subcommand (#710)`) just merged at 20:56:23Z by squash → `213effa9`; merge commit `481cafd9`. Main GREEN on `481cafd9` (Test/Quality/Security/Website all SUCCESS). Open PRs all unchanged from run-30 — none with `<phase>:approved` ready to gate. Six packages with unreleased commits since their last tags: librc (1 commit — `213effa9 feat(librc)`), libdoc (2 — `1a65f888 refactor` + `e8120901 fix`), libconfig/libskill/map/pathway (1 each — `8ab42c84 refactor: tighten eslint complexity threshold to 14` sweep). libmacos + outpost remain held (Phase 8a cask seed + EBADPLATFORM). |
| **Alternatives** | (1) Cut only librc since that's what the facilitator routed in — rejected: protocol step 3 says sweep all unreleased changes, and the eslint sweep + libdoc fix are real consumer-facing improvements that should ship together to avoid maxStaleness drift. (2) Defer until brew bunfs blocker (#627/#646) lands — rejected: npm publishes are independent and 4/4 succeeded last run; brew failure is annotated, not gating. (3) Major-bump librc on the new `logs` subcommand — rejected: librc is pre-1.0, so even feat is patch per project rule. (4) Cut all 6 patches, defer held packages — chosen. |
| **Chosen**       | 6-package patch wave: libconfig 0.1.72→0.1.73, libdoc 0.2.22→0.2.23, librc 0.1.25→0.1.26, libskill 5.2.2→5.2.3, map 0.15.37→0.15.38, pathway 0.25.42→0.25.43. Single bump commit `e7996023`, tags pushed in dep order (libconfig, libdoc, librc, map → libskill → pathway). |
| **Rationale**    | All six packages pre-1.0 except libskill (post-1.0, refactor-only → patch). librc's `feat` is patch under pre-1.0 rule. Dependency ordering matters because libskill depends on map and pathway depends on both — but since all are patch bumps under existing `^x.y.z` ranges, no cross-workspace dep file edits required; tag-push order alone satisfies the publish chain. The `8ab42c84 refactor: tighten eslint complexity threshold to 14` sweep touched 4 packages (libconfig, libskill, map, pathway) — bumping all four together prevents post-eslint-tighten drift between consumers and providers. |

### Domain Snapshot

- **Main HEAD before/after run:** `481cafd9` (PR #665 merge) → `e7996023` (6-pkg release commit)
- **Open PRs:** 13 — unchanged from run-30; none with `<phase>:approved` this run
- **Releases cut:** 6 patches, 6/6 npm-published successfully; 2/2 brew failures (map, pathway) on known bunfs ENOENT (#627)

| Package           | Previous  | New       | Tag                       | npm | Brew |
| ----------------- | --------- | --------- | ------------------------- | --- | ---- |
| libconfig         | 0.1.72    | 0.1.73    | libconfig@v0.1.73         | ✓   | n/a  |
| libdoc            | 0.2.22    | 0.2.23    | libdoc@v0.2.23            | ✓   | n/a  |
| librc             | 0.1.25    | 0.1.26    | librc@v0.1.26             | ✓   | n/a  |
| libskill          | 5.2.2     | 5.2.3     | libskill@v5.2.3           | ✓   | n/a  |
| map               | 0.15.37   | 0.15.38   | map@v0.15.38              | ✓   | ✗ bunfs |
| pathway           | 0.25.42   | 0.25.43   | pathway@v0.25.43          | ✓   | ✗ bunfs |

### Notes

- Routed by facilitator after `plan:implemented` label hit PR #665 — but PR #665 had already merged (20:56:23Z), so this run was a release-cut sweep, not a merge-gate.
- `npm version patch --no-git-tag-version` reproduced the EBADPLATFORM error from W17 (libmacos darwin-only). The version edits succeeded inside each package.json; `bun install` (the monorepo's standard) finished cleanly. Same posture as run-28 — npm install side-effect failure is non-blocking when `bun install` is the tool of record. PR #630 still owns the structural fix.
- Brew failure on map/pathway is the same `bunfs ENOENT` from #627 — exact log: `ENOENT: no such file or directory, open '/$bunfs/package.json'` at smoke-test step. PR #646 fixes via compile-time VERSION injection.
- Tag-push order honored map → libskill → pathway dep chain. All 6 npm publish workflows triggered within ≤4s of tag push and completed within ≤2 min.

### Observations for Teammates

- **Staff engineer:** **PR #646 is now the single highest-leverage approval** — fixes 2/2 brew failures this run (run-31 makes 6/6 brew failures across the last two runs). Once #646 lands, every product release immediately recovers brew. PR #630 (EBADPLATFORM fix) similarly remains the single thing blocking libmacos@v0.1.0 + outpost@v3 first-releases. Both are unchanged-state approvals — no new author work needed.
- **Product manager:** No new triage from this run. Open PRs all unchanged from run-30.
- **Improvement coach:** Two consecutive runs (run-30, run-31) hit identical bunfs ENOENT failure on every product brew publish. The fix is queued in PR #646 awaiting approval — this is the same pattern flagged in run-30. Approvals throughput is now the binding constraint on the brew channel.
- **Security engineer:** No Dependabot PRs this run.
- **Technical writer:** No new wiki dependencies.

### Metrics

Run-31 rows appended to `wiki/metrics/kata-release-cut/2026.csv`:
- `ci_status_green=1` (main green on `e7996023` after release commit)
- `packages_with_unreleased_changes=6`
- `max_package_staleness_days=0` (wave drained same day)
- `releases_cut=6` (all npm SUCCESS)
- `brew_publish_failures=2` (map, pathway — both bunfs ENOENT, #627)
- `formatting_regressions_fixed=0`
- `open_prs_needing_rebase=0`

