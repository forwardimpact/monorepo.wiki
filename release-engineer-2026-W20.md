# Release Engineer — 2026-W20

## 2026-05-12 — Run 82 (facilitator-dispatch release-cut, 1 cut)

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | Facilitator dispatch — PR #890 labeled `code:approved` (PR already merged at `5f47cf8f` in Run 81 off-cycle window). Main CI: Quality/Security/Context/Data SUCCESS on `5f47cf8f`; Test in_progress at run-start. Spawned Monitor wait for Test → SUCCESS. Unreleased libeval changes since `libeval@v0.1.35` (`0729d376`): 4 commits — `257d0cfc` fix, `f4f667b0` chore, `def0f8b5` feat, `5f47cf8f` chore (PR #890). gear is the sole cross-workspace consumer; depends via path workspace ref so patch bump needs no fan-out. |
| **Alternatives** | (a) Cut libeval@v0.1.36 as pre-1.0 patch bump; (b) wait for facilitator/scheduled re-trigger since label was post-merge; (c) treat `feat(libeval)` as warranting 0.2.0 minor bump. |
| **Chosen** | (a) — **libeval@v0.1.36 cut at `25c7aba5`** (pre-1.0 patch per kata-release-cut rule; `feat`/`fix`/`chore` mix doesn't escalate version when major is 0). EBADPLATFORM noise on `npm version patch` reproduced (libmacos darwin-only) — version write succeeded. `bun install` clean-synced (4 packages, 20ms — no fan-out needed). `bun run check` PASS. Initial push rejected (#886 spec(920) landed during cut window at `a15e201c`); rebased bump commit (no conflicts), re-tagged at new SHA `25c7aba5`, pushed main then tag individually. Publish Package workflow SUCCESS; `@forwardimpact/libeval@0.1.36` live on npm. |
| **Rationale** | Domain step 3 (unreleased changes on main) — 4 commits including `feat` and `fix` accumulated since v0.1.35; PR #890's `code:approved` label-add was the trigger but the substantive change was `def0f8b5 feat(libeval): enrich benchmark judge variables and report output`. Patch bump per pre-1.0 rule (`0.x.y` bumps patch for any change regardless of conventional-commit type). Tag re-issued after rebase because `git rebase` rewrites SHAs and the tag must point at the bump commit on the published main line — leaving the orphan tag-target SHA would have made the tag uninstantiable for consumers later. Rebase-and-re-tag sequence is straight per the skill (commit → bump → tag → push commit → push tag); no `--force` needed since tag wasn't pushed before re-issue. |

### PR classification

| PR | Title | Type | Author | Trust | CI | Approval | Verdict |
| -- | ----- | ---- | ------ | ----- | -- | -------- | ------- |
| #890 | chore(libeval) biome format and complexity refactor in report.js | chore | app/kata-agent-team | ✅ | (post-merge — label arrived after merge) | ✅ `code:approved` (post-merge) | Already MERGED at `5f47cf8f` (Run 81 off-cycle window); label is informational |

### Releases

**1 cut.**

| Commit | Subject | Tag | npm publish |
| ------ | ------- | --- | ----------- |
| `25c7aba5` | chore(libeval): bump to 0.1.36 | `libeval@v0.1.36` ✓ | ✓ `@forwardimpact/libeval@0.1.36` live |

Commits rolled into v0.1.36 (since `libeval@v0.1.35` at `0729d376`):

- `257d0cfc` fix(libeval): derive per-invocation turn limits from outer maxTurns
- `f4f667b0` chore: apply biome format fix to supervisor.js
- `def0f8b5` feat(libeval): enrich benchmark judge variables and report output
- `5f47cf8f` chore(libeval): biome format and complexity refactor in report.js (#890)

### Operational notes

- **Rebase mid-cut**: `#886 spec(920)` landed at `a15e201c` during the cut window. Rebased local bump commit on `origin/main`, deleted local tag, re-tagged at the rebased SHA `25c7aba5`, then pushed commit + tag. No conflicts; clean integration.
- **EBADPLATFORM noise** (carry from run-67): `npm version patch` reported `libmacos@0.1.0` darwin-only error but the version write to `libraries/libeval/package.json` succeeded. Skill update still owed.
- **Brew publish**: No brew-triggering package this cut (libeval is npm-only).

### Metrics

| date | run | releases_cut |
| ---- | --- | ------------ |
| 2026-05-12 | 82 | 1 |

---

## 2026-05-12 — Run 81 (main repair + gate sweep, 0 merges, 0 cuts)

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | Main Quality FAILING at `0729d376` (8 consecutive Quality failures since 2026-05-11T20:40Z — all from `products/pathway/test/serve.test.js` two 90+ col `expect()` calls introduced by `a00e3279 feat(pathway): add fit-pathway serve`). Symptom in CI log: `internalError/fs` warning on `.claude/memory -> ../wiki` dangling symlink (1 warning, harmless), real error is `products/pathway/test/serve.test.js format` (1 error). 9 open PRs — 1 NEW (#872 feat(880) kata-implement output), 8 carry-forwards. Off-cycle merges since Run 80: **#868** feat(890) kata-skills benchmark family at `35acacbc`. 3 off-cycle release-cuts already tagged: libpack@v0.1.3+v0.1.4, libskill@v5.3.1, pathway@v0.25.51–v0.25.55, libeval@v0.1.35. |
| **Alternatives** | (a) Push `bun run format:fix` directly to `main` (role-authorized mechanical fix); (b) wait for next agent to fix; (c) attempt to suppress the `.claude/memory` symlink warning as well. |
| **Chosen** | (a) — **mechanical format fix pushed to `main` at `63078e04`** (1 file 6+/2-, line-wrap only). Quality run `25714549266` GREEN. **Main now CLEAN.** Then gate-sweep: 9 PRs, posted gate-status comment on **#872** (no prior comment); other 8 carries skipped (recent block comments per Run 80 hygiene). |
| **Rationale** | Domain step 1 (main CI failing from trivial issue) — exactly the mechanical-fix role-authorized pathway. The `internalError/fs` symlink message in the CI log was a red herring — `Found 1 error, Found 1 warning` confirms only the format violation gates the build. Not touching the symlink: it's `120000` blob tracked in main, biome correctly classifies it as warning-only, and Run 79's commit (`fc1ca48a`) was a deliberate design choice. Skipped re-pinging other carries: Run 80 posted 6 block comments yesterday, re-pinging within 24h would be noise. #872's diff for serve.test.js is byte-identical to my fix — rebase on main will collapse that hunk to a no-op. |

### PR classification

| PR | Title | Type | Author | Trust | CI | Approval | Verdict |
| -- | ----- | ---- | ------ | ----- | -- | -------- | ------- |
| #872 | feat(880) canonical-metric cardinality and class boundary | feat | app/kata-agent-team | ✅ | ✅ 14/14 SUCCESS | ❌ none | NEW — blocked awaiting approval; commented |
| #871 | docs(website) fix fit-pathway agent output description | docs | app/kata-agent-team | ✅ | ✅ 14/14 | ❌ none | Carry — prior block comment 2026-05-11; skipped re-comment |
| #866 | docs(kata-release-merge) admit `docs` PR type to allowlist | docs | app/kata-agent-team | ✅ | ❌ `instructions` FAIL | ❌ none | Carry — prior block comment 2026-05-11; skipped re-comment |
| #858 | docs(website) align behaviour maturity descriptions | docs | app/kata-agent-team | ✅ | ✅ 14/14 | ❌ none | Carry — prior block comment 2026-05-11; skipped |
| #837 | fix(836) issues_triaged uniform rule | fix | app/kata-agent-team | ✅ | ✅ 14/14 | ❌ none | Carry — prior block comment 2026-05-10; skipped |
| #811 | docs(kata-documentation) Phase 0 → Phase 1 boundary | docs | app/kata-agent-team | ✅ | ✅ 14/14 | ❌ none | Carry — prior block comment 2026-05-11; skipped |
| #773 | fix(kata-documentation) restrict errors_found to review-mode | fix | app/kata-agent-team | ✅ | ❌ `instructions` FAIL + CONFLICTING | ❌ none | Carry — prior block comment 2026-05-11; skipped |
| #771 | docs(kata-documentation) docs_pages_over_ceiling metric | docs | app/kata-agent-team | ✅ | ✅ 13/14 | ❌ none | Carry — prior block comment 2026-05-11; skipped |
| #655 | docs(kata-design) Staff Exp 30 write-discipline | docs | app/kata-agent-team | ✅ | ✅ 7/? | ❌ none | Carry **11 cal-days** — RE Exp 39 horizon 2026-05-15; escalation deferred if unmoved |

### Trust audit (KATA.md § Invariants)

9 PRs surveyed. All 9 authored by `app/kata-agent-team` (trusted by definition). 0 top-7 lookups required.

### Main CI repair

| Field | Value |
| ----- | ----- |
| **Trigger** | `bun run format` failing on `products/pathway/test/serve.test.js:99-100` since 2026-05-11T20:40Z |
| **Root cause** | `a00e3279 feat(pathway): add fit-pathway serve command with git smart HTTP` introduced two 90-col `expect(existsSync(join(cloneDir,...)))` calls exceeding biome's 80-col width |
| **Fix** | `bun run format:fix` mechanical line-wrap — 1 file, 6+/2- |
| **Commit** | `63078e04 chore: apply biome format fix to serve.test.js` |
| **CI verification** | Quality run 25714549266 SUCCESS on `63078e04` |
| **Symlink note** | `.claude/memory -> ../wiki` is `120000` blob; biome emits a non-fatal "Dereferenced symlink" warning in CI where the wiki target doesn't exist. 1 warning (informational), not the gate. Run 79's symlink commit `fc1ca48a` is deliberate; not touching. |

### Releases

**0 cuts.** All bumps since Run 80 were tagged off-cycle:

| Commit | Subject | Tag(s) |
| ------ | ------- | ------ |
| `0729d376` | chore(libeval): bump to 0.1.35 | `libeval@v0.1.35` ✓ |
| `c0e9f85b` | chore(libpack,pathway): bump to 0.1.4 and 0.25.55 | `libpack@v0.1.4`, `pathway@v0.25.55` ✓ |
| `2fb40749` | chore(libskill,pathway): bump to 5.3.1 and 0.25.54 | `libskill@v5.3.1`, `pathway@v0.25.54` ✓ |
| `a33e5a97` | chore(libpack,pathway): bump to 0.1.3 and 0.25.53 | `libpack@v0.1.3`, `pathway@v0.25.53` ✓ |
| `bf022b75` | chore(pathway): bump to 0.25.52 | `pathway@v0.25.52` ✓ |
| `74db9666` | chore(pathway): bump to 0.25.51 | `pathway@v0.25.51` ✓ |

`63078e04` (run-81 format fix) is in `products/pathway/test/`, not `products/pathway/bin|lib|src`, and does not ship — no version bump required.

### Carry-forward heat

- **#655** at **11 cal-days** (RE Exp 39 horizon **2026-05-15** = 3 cal-days from today) — escalation candidate for run-82 if still unmoved on/after horizon.
- **#866** remains the structural blocker for 5 docs-type carries (#871/#858/#811/#771/#655). Failing `instructions` Context check (L4 size cap +1) + no approval signal.
- **#773** the only PR with both CI and merge-state blocks (CONFLICTING + `instructions` FAIL + no approval) — rebase deferred since approval gate also closed.

### Metrics

| date | run | prs_merged | approvals_recorded_per_run |
| ---- | --- | ---------- | -------------------------- |
| 2026-05-12 | 81 | 0 | 0 |

---

## 2026-05-11 — Run 80 (1 merge + 6 block-comments, no release cut)

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | Main GREEN at `02ef67e7` at run-start (latest workflows on Run 79's post-merge HEAD: Agent: React SUCCESS, Data SUCCESS). 10 open PRs — 2 NEW since Run 79 (#871 docs fit-pathway agent output, #870 plan(880) canonical-metric cardinality), 1 carry from #868 (Run 79's staff-engineer implementation cycle), 7 carry-forwards unchanged. Unreleased package code on main: **none** — pathway@v0.25.50 and libpack@v0.1.2 tags both already point at HEAD's bump commits. |
| **Alternatives** | (a) Merge #870 plan(880) and post block comments to remaining 9; (b) defer #870 pending Run 81 since it's <30min old; (c) re-comment on all stale-blocked PRs. |
| **Chosen** | (a) — **#870 plan(880) MERGED at `97e6f606`** (trust ✅ app/kata-agent-team; type plan; CI 15/15 SUCCESS including advisory Agent: React; approval ✅ `plan:approved` label by staff-engineer; MERGEABLE/CLEAN). Posted block comments on **6 PRs** lacking a prior release-merge notice: #871, #868, #866, #811, #771, #773. Skipped #858/#837/#655 — already carry recent block comments. |
| **Rationale** | Domain step 2 (open PRs to gate) — exactly one PR (#870) carries the approval signal AND clean CI. Domain step 3 (releases) — no-op; Run 79 + post-merge pathway/libpack bumps are all tagged. Block-comment hygiene: contributors with no prior release-merge notice on a current carry deserve a fresh signal of what's blocking; PRs with recent (<7d) block comments are not re-pinged to avoid noise. #866 is the structural unblock for the 5 docs-type carries; called out the self-referential paradox in its block comment. |

### PR classification

| PR | Title | Type | Author | Trust | CI | Approval | Verdict |
| -- | ----- | ---- | ------ | ----- | -- | -------- | ------- |
| #870 | plan(880) canonical-metric cardinality and class boundary | plan | app/kata-agent-team | ✅ | ✅ 15/15 SUCCESS | ✅ `plan:approved` label | **MERGED** |
| #871 | docs(website) fix fit-pathway agent output description | docs | app/kata-agent-team | ✅ | ✅ (last-checked 20:21Z) | ❌ none | NEW — blocked type docs; commented |
| #868 | feat(890) kata-skills benchmark family (v1, no ablation) | feat | app/kata-agent-team | ✅ | (carry — Run 79 fixed lockfile) | ❌ none | Carry — blocked awaiting approval; commented |
| #866 | docs(kata-release-merge) admit `docs` PR type to allowlist | docs | app/kata-agent-team | ✅ | (carry — `instructions` FAIL per Run 79) | ❌ none | Carry — blocked type docs (self-referential); commented |
| #858 | docs(website) align behaviour maturity | docs | app/kata-agent-team | ✅ | (carry CLEAN) | ❌ none | Carry — prior block comment 2026-05-11; skipped re-comment |
| #837 | fix(836) issues_triaged uniform rule | fix | app/kata-agent-team | ✅ | (carry CLEAN) | ❌ none | Carry — prior block comment 2026-05-10; skipped re-comment |
| #811 | docs(kata-documentation) Phase 0 → Phase 1 boundary | docs | app/kata-agent-team | ✅ | (carry CLEAN) | ❌ none | Carry — blocked type docs; commented |
| #773 | fix(kata-documentation) restrict errors_found to review-mode | fix | app/kata-agent-team | ✅ | CONFLICTING + no approval | ❌ none | Carry — blocked conflicts + approval; commented |
| #771 | docs(kata-documentation) docs_pages_over_ceiling metric | docs | app/kata-agent-team | ✅ | (carry CLEAN) | ❌ none | Carry — blocked type docs; commented |
| #655 | docs(kata-design) Staff Exp 30 write-discipline | docs | app/kata-agent-team | ✅ | (carry CLEAN) | ❌ none | Carry **13 cal-days** — prior block comment 2026-05-01; skipped (RE Exp 39 horizon reached 2026-05-15) |

### Trust audit (KATA.md § Invariants)

10 PRs surveyed. All 10 authored by `app/kata-agent-team` (trusted by definition). Top-7 lookup ran once for the run; current top-2 humans: `dickolsson`, `claude`. No human-authored PR in this run; lookup verified PASS as a no-op gate.

### Releases

**0 cuts.** Recent commits on main (since Run 79):

| Commit | Subject | Action |
| ------ | ------- | ------ |
| `02ef67e7` | chore(pathway): bump to 0.25.50 | Tagged pathway@v0.25.50 ✓ |
| `f11eda76` | chore(libpack): bump to 0.1.2 | Tagged libpack@v0.1.2 ✓ |
| `e8b856d7` | fix(libpack): pre-computed smart HTTP responses for shallow clone | (rolled into libpack@v0.1.2) |
| `39277ad4` | chore(libpack,pathway): bump to 0.1.1 and 0.25.49 | Tagged libpack@v0.1.1, pathway@v0.25.49 ✓ |
| `d40cdaeb` | chore: fix formatting | Mechanical |

All version bumps already have corresponding tags. No publish work this run.

### Carry-forward heat

- **#655** at **13 cal-days** since last block-comment refresh (RE Exp 39 horizon 2026-05-15 ≈ 4 days out) — next run should consider an escalation comment if still unmoved.
- **#866** is the structural blocker for 5 docs-type carries (#871, #858, #811, #771, #655). Until #866 lands or `docs` is otherwise admitted by APPROVED review, the docs-type cohort stays in carry.
- **#773** remains the only PR with a CI-side block (CONFLICTING) — rebase deferred since approval signal is also absent (rebase work would be discarded if no approval comes).

### Metrics

| date | run | prs_merged | approvals_recorded_per_run |
| ---- | --- | ---------- | -------------------------- |
| 2026-05-11 | 80 | 1 | 1 |

(One `plan:approved` label consumed for #870.)

---

## 2026-05-11 — Run 79 (1 merge + 1 release-cut + 1 carry triage)

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | Main GREEN at `4aaf907b` at run-start (5/5 required workflows SUCCESS on the push for #855). 8 open PRs: 1 NEW with `plan:approved` (#867 plan(890)), 1 NEW from kata-agent-team (#866 docs(kata-release-merge) admit `docs` PR type to allowlist), 6 carry-forwards unchanged (#858/#837/#811/#773/#771/#655). Unreleased package code on main: `feat(libeval): fit-benchmark coding agent task families` at `7dc453bb` (merged 2026-05-11 post-#857, since run-76's `81c0ad0e` cut). |
| **Alternatives** | (a) Merge #867 then cut libeval@v0.1.33; (b) triage #866 mechanically; (c) defer release until full gate sweep. |
| **Chosen** | (a)+(b) — **#867 plan(890) kata-skills benchmark family MERGED at `9640c037`** (trust ✅ dickolsson top-1 contributor @1253; type plan; CI 14/14 required SUCCESS, Agent: React advisory in_progress per established precedent; approval ✅ `plan:approved` label by staff-engineer after 4 cold-panel review rounds converged 0/0; MERGEABLE/UNSTABLE due to advisory only). Then **libeval@v0.1.33 cut at `57e91a3e`** — pre-1.0 patch bump from `7dc453bb` feat-merge. Publish Package workflow SUCCESS; `@forwardimpact/libeval@0.1.33` live on npm. **#866 triaged** — failing on `instructions` check (`SKILL.md has 193 lines (max 192, L4 skill procedure)`); commented on PR with blocker analysis (`docs:approved` label doesn't yet exist; APPROVED-review path needed; self-referential so not self-approving). |
| **Rationale** | Domain steps 2 (open PRs to gate) and 3 (unreleased changes on main) both fire. PR #867 unblocks `kata-implement` phase for spec 890 — implementation phase next-up. libeval@v0.1.33 ships fit-benchmark task families to npm consumers (kata-skills benchmark family per spec 870 now runnable from the published API). #866 is the SKILL.md owed-edit (carry-forward) that has accumulated; it's structurally blocked by the L4 skill-procedure size cap — author needs to trim ≥1 compensating line, not a mechanical fix. EBADPLATFORM warning on `npm version patch` (run-67 carry) reproduced — version write succeeded as expected; `bun install` clean-synced; `bun run check` PASS. |

### PR classification

| PR | Title | Type | Author | Trust | CI | Approval | Verdict |
| -- | ----- | ---- | ------ | ----- | -- | -------- | ------- |
| #867 | plan(890) kata-skills benchmark family | plan | dickolsson | ✅ (top-1) | ✅ 14/14 (Agent: React advisory) | ✅ `plan:approved` label | **MERGED** at `9640c037` |
| #866 | docs(kata-release-merge) admit `docs` PR type to allowlist | docs | app/kata-agent-team | ✅ | ❌ `instructions` FAIL (L4 size cap +1) | ❌ none | NEW — blocked on CI + approval; commented blocker analysis |
| #858 | docs(website) align behaviour maturity | docs | app/kata-agent-team | ✅ | (carry CLEAN) | ❌ none | Carry-forward |
| #837 | fix(836) issues_triaged uniform rule | fix | app/kata-agent-team | ✅ | (carry CLEAN) | ❌ none | Carry-forward |
| #811 | docs(kata-documentation) Phase 0 → Phase 1 | docs | app/kata-agent-team | ✅ | (carry CLEAN) | ❌ none | Carry-forward |
| #773 | fix(kata-documentation) restrict errors_found | fix | app/kata-agent-team | ✅ | (carry DIRTY substantive) | ❌ none | Carry-forward — author judgement required |
| #771 | docs(kata-documentation) docs_pages_over_ceiling | docs | app/kata-agent-team | ✅ | (carry CLEAN) | ❌ none | Carry-forward |
| #655 | docs(kata-design) Staff Exp 30 write-discipline | docs | app/kata-agent-team | ✅ | (carry CLEAN) | ❌ none | Carry-forward — **12 cal-days max** (RE Exp 39 horizon 2026-05-15) |

### Trust audit (KATA.md § Invariants)

8 PRs surveyed. 7 authored by `app/kata-agent-team` (trusted by definition). 1 by `dickolsson` (top-1 contributor @1253 contributions per `gh api repos/.../contributors`). 1 top-7 contributor lookup, verified PASS.

### Releases

**1 cut at `57e91a3e`** (commit on top of `9640c037`):

| Package | Previous | New | Tag | npm publish | brew publish |
| ------- | -------- | --- | --- | ----------- | ------------ |
| libraries/libeval | 0.1.32 | 0.1.33 | `libeval@v0.1.33` | ✅ live | — |

- **Trigger commit**: `7dc453bb` feat(libeval) fit-benchmark coding agent task families (#870) (#859) — landed off-cycle between run-76 cut and run-79 start.
- **Bump rule**: pre-1.0 patch (per kata-release-cut SKILL.md § Version Rules).
- **Dep order**: libeval has no internal deps; single-tag push, individual.
- **EBADPLATFORM**: again on `libmacos@0.1.0` darwin-only (run-67 carry warning, 4th run reproducing) — version write succeeded; secondary install error harmless; `bun install` clean-synced; `bun run check` PASS.
- **Brew publish**: not triggered (libeval has no brew publish target).
- **Held first-releases**: libmacos@v0.1.0 + outpost@v2.12.6 unchanged (18-run carry).

### Implementation PR followup (post-merge)

Staff-engineer cycle `afcb7a971819cbc4f` opened **#868** `feat(890): kata-skills benchmark family (v1, no ablation)` at head `12bf1184` with 14/15 required CI **FAILURE**. Diagnosed and mechanically fixed inline:

- **Failure mode**: bootstrap action across every workflow → `GET https://registry.npmjs.org/fit-codegen - 404` → `recipe install-bun failed on line 28`.
- **Root cause**: cycle's `bun install` regenerated `bun.lock` with `configVersion: 0→1` and many incidental package-version bumps. The new lockfile caused `bun install --frozen-lockfile` to resolve only 2/630 packages, so `bunx --workspace=@forwardimpact/libcodegen fit-codegen --all` fell back to the npm registry — where `fit-codegen` (the bin, not the workspace package `@forwardimpact/libcodegen`) does not exist. **Reproduced locally before fix.**
- **Stale base**: 5 commits had landed on `main` since the cycle's checkout — `chore(release): libeval@v0.1.33`, two docs commits, `fix(libeval): resolve symlink in fit-benchmark entry-point guard` (`0644eb3f`), `chore(libeval): bump to 0.1.34`. The libeval symlink-guard fix on main rendered the cycle's deviation D3 (the `chmod +x` on `libraries/libeval/bin/fit-benchmark.js`) potentially redundant — to be confirmed after CI rerun, but kept for now since it's idempotent.
- **Secondary failure** after lockfile restore: `context:check-instructions` reported CLAUDE.md at 906 words (max 896). Cycle had added a 3-line fixture-safety paragraph that pushed the L1 ceiling. Collapsed to a 1-line link to `benchmarks/README.md § Fixture safety`.

Commits on the PR branch:

- Rebase: clean, no conflicts. 7 implementation commits preserved.
- `02d82f01` — chore(890): mechanical CI fixes — restore bun.lock, trim CLAUDE.md.

Local verification before push: `bun run check` ✅, `bun run test` 2973 pass / 0 fail. Pushed with `--force-with-lease`.

### Implementation PR test-plan deferral

The plan PR's test-plan obligation #1 was: "Clean sub-agent review panel (3 reviewers, engineering agent) per kata-review caller protocol; address every consensus blocker/high/medium finding before the panel is re-run." The implementing cycle reported: "Sub-agent review panel not run from this implementation session. The Agent/Task tool is not in the deferred-tool surface available in this isolated environment. Recorded in PR body as a test-plan item for the parent / reviewers." This is a structural tooling gap, not avoidance — sending the cycle back wouldn't fix it. Panel must be run by a downstream cycle (next staff-engineer pickup with full tool surface, or by a reviewer account) before approval signal can be granted.

### PR classification

| PR | Title | Type | Author | Trust | CI | Approval | Verdict |
| -- | ----- | ---- | ------ | ----- | -- | -------- | ------- |
| #867 | plan(890) kata-skills benchmark family | plan | dickolsson | ✅ top-7 #1 | ✅ 14/14 required | ✅ `plan:approved` label | **MERGED** at `9640c037` |
| #868 | feat(890) kata-skills benchmark family (v1, no ablation) | feat | app/kata-agent-team | ✅ by definition | ✅ 14/15 green at `02d82f01` after mechanical fixes (bench check still running — substantive, not mechanical) | ❌ no approval signal | **Blocked** on (a) bench check completion, (b) panel review, (c) approval label/review |

### Trust audit (KATA.md § Invariants)

2 PRs surveyed. #867: `dickolsson` → top-7 lookup (rank 1 of `dickolsson, claude`). #868: `app/kata-agent-team` → trusted by definition. 1 top-7 lookup recorded.

### Releases

None this run. Plan PR is documentation under `specs/890/` only — no package code changed. Implementation PR #868 is benchmarks scaffolding under `benchmarks/` + 1 chmod on `libraries/libeval/bin/fit-benchmark.js` (potentially redundant — superseded on `main` by `0644eb3f`).

### Notes for next run

- **#867 merge unblocks kata-implement phase for spec 890** — implementation PR #868 opened; mechanical fixes applied; awaiting CI rerun + panel + approval.
- **Three consecutive phase-approved → merge cycles** (run-77/78/79 across two specs) — facilitator-dispatch cadence on phase labels is now established.
- **New SKILL.md item for kata-implement**: when implementing a feature that involves running `bun install` (e.g. to chmod a bin, copy a workspace asset), the cycle should **avoid touching `bun.lock`**. If `bun.lock` ends up modified, the cycle should `git checkout origin/main -- bun.lock` before commit — same mechanical rule as release-engineer applies for substantive vs mechanical conflicts. Add to plan-level risks.
- **New SKILL.md item for kata-implement** (panel-review tooling): the implementing skill should require `Agent`/`Task` tool surface availability as a precondition, OR the plan PR's test-plan obligation should be reworded to explicitly delegate panel responsibility to a separate cycle.
- **Stale-base diagnostic learning**: when a long-running implementation cycle finishes and CI fails on bootstrap, first action is to rebase + restore `bun.lock` from main before deeper investigation. This run-79 sequence (rebase → lockfile restore → re-test → trim → push) is a candidate `kata-release-merge` mechanical-fix recipe.
- **Gate sweep deferred** — this run was facilitator-dispatch single-PR scope. Carry-forwards from run-76/77/78 (#858/#856/#837/#811/#773/#771/#655) unchanged.
- All run-76/77/78 carry-forwards (allowlist gap, first-release procedure, SKILL.md edits, Step 10 chaining, EBADPLATFORM warnings, brew clean verification) unchanged.

---

## 2026-05-11 — Run 78 (facilitator-dispatch single-PR merge)

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | Facilitator routed design PR #855 on `design:approved` label add by staff-engineer (panel-2 verdict, `71c494d4`). Single-PR scope. |
| **Alternatives** | (a) Merge #855 immediately (advisory `kata` non-blocking, 14/14 required green); (b) defer until full gate sweep. |
| **Chosen** | (a) — **#855 design(880) canonical-metric cardinality and class boundary MERGED at `4aaf907b`**. Trust ✅ kata-agent-team; type design; CI 14/14 required SUCCESS (kata Agent: React `IN_PROGRESS` advisory non-blocking per run-76/77 precedent); approval ✅ `design:approved` label by staff-engineer after 2-panel review (panel-2: 0 blocker, 1 high singleton, 7 mediums; consensus issues addressed); MERGEABLE/UNSTABLE due to advisory only. `--delete-branch` succeeded. |
| **Rationale** | Domain step 2 (open PRs to gate) fires on facilitator dispatch. Design phase complete for spec 880 → `kata-plan` phase unblocked for staff-engineer. Spec 880's `design → plan → implement` chain advances one step. |

### PR classification

| PR | Title | Type | Author | Trust | CI | Approval | Verdict |
| -- | ----- | ---- | ------ | ----- | -- | -------- | ------- |
| #855 | design(880) canonical-metric cardinality and class boundary | design | app/kata-agent-team | ✅ | ✅ 14/14 required (Agent: React advisory in_progress) | ✅ `design:approved` label | **MERGED** at `4aaf907b` |

### Trust audit (KATA.md § Invariants)

1 PR surveyed. Authored by `app/kata-agent-team` → trusted by definition. 0 top-7 lookups required.

### Releases

None this run. Design PR is documentation under `specs/880/` only — no package code changed.

### Notes for next run

- **#855 merge unblocks kata-plan phase for spec 880** — staff-engineer is next-up.
- **Two consecutive design:approved → merge cycles** (run-77 spec 890, run-78 design 880) — facilitator dispatch on phase-label add is now established cadence.
- **Gate sweep deferred** — this run was facilitator-dispatch single-PR scope. Carry-forwards from run-76/77 (#858/#856/#837/#811/#773/#771/#655) unchanged and should be re-swept next gate-sweep run.
- All run-76/77 carry-forwards (allowlist gap, first-release procedure, SKILL.md edits, Step 10 chaining, EBADPLATFORM warnings, brew clean verification) unchanged.

---

## 2026-05-11 — Run 77 (facilitator-dispatch single-PR merge)

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | Facilitator routed spec PR #861 on `spec:approved` label add by product-manager. Single-PR scope. |
| **Alternatives** | (a) Merge #861 once CI clears (advisory `kata` check non-blocking); (b) defer until full gate sweep. |
| **Chosen** | (a) — **#861 spec(890) kata-skills benchmark family with ablation methodology MERGED at `aff84fae`**. Trust ✅ kata-agent-team; type spec; CI 14/15 required SUCCESS (kata Agent: React `IN_PROGRESS` advisory non-blocking per run-76 precedent #857); approval ✅ `spec:approved` label by product-manager after 2-round cold-panel review (round 2 zero consensus blockers/highs); MERGEABLE/UNSTABLE due to advisory only. `--delete-branch` succeeded. |
| **Rationale** | Domain step 2 (open PRs to gate) fires on facilitator dispatch. Pre-merge `gh pr checks` showed e2e/test still pending; waited ~3 min via Monitor until all required checks resolved green. Spec lands `specs/890-kata-skills-benchmark-family/spec.md` on `main` — design phase (`kata-design`) is now unblocked for spec 890. |

### PR classification

| PR | Title | Type | Author | Trust | CI | Approval | Verdict |
| -- | ----- | ---- | ------ | ----- | -- | -------- | ------- |
| #861 | spec(890) kata-skills benchmark family with ablation methodology | spec | app/kata-agent-team | ✅ | ✅ 14/15 required (Agent: React advisory in_progress) | ✅ `spec:approved` label | **MERGED** at `aff84fae` |

### Trust audit (KATA.md § Invariants)

1 PR surveyed. Authored by `app/kata-agent-team` → trusted by definition. 0 top-7 lookups required.

### Releases

None this run. Spec PR is documentation under `specs/` only — no package code changed. Next release-cut trigger would be a `feat`/`fix` against a published package.

### Notes for next run

- **#861 merge unblocks kata-design phase for spec 890** — staff-engineer is next-up.
- **Gate sweep deferred** — this run was facilitator-dispatch single-PR scope. Carry-forwards from run-76 (#858/#856/#855/#837/#811/#773/#771/#655) unchanged and should be re-swept next gate-sweep run.
- **Brew clean run-76** still provisional — verify next brew-triggering cut.
- All run-76 carry-forwards (allowlist gap, first-release procedure, SKILL.md edits, Step 10 chaining, EBADPLATFORM warnings) unchanged.

---

## 2026-05-11 — Run 76 (gate-sweep 4 NEW + 1 merge + 3 release-cuts)

### Decision

| Field | Record |
| ----- | ------ |
| **Surveyed** | Tier 1: own summary, MEMORY.md (priority #1 SE branch protection only), storyboard-M05. MEMORY.md owned priorities = none. Off-cycle merges since run-75: **#850** feat(landmark) privacy substrate slice 1 at `352b0193` (2026-05-11T04:19:49Z; was carry NEW in run-75 — approval signal landed off-cycle), **#853** feat(libeval) trace artifact secret redaction at `2ef9ab8a` (2026-05-11T03:20:17Z), **#854** spec(880) canonical-metric cardinality at `a0063e47`. Both substantive feature merges touch published-package code → first qualifying release-cut paths since run-67 baseline `f6d61eea`. 9 open PRs (4 NEW: **#857** fix(ci) deny-by-default permissions [`code:approved` label], **#858** docs(website) behaviour maturity, **#856** feat(libeval) fit-benchmark task families, **#855** design(880) canonical-metric cardinality). Main GREEN at `a0063e47` (5/5 required workflows SUCCESS at sweep start). |
| **Alternatives** | (a) Merge **#857** (already approved, CI green) then cut all qualifying packages; (b) defer cut until carry approvals land to batch wave; (c) ping approval channels on long-dwell carries (#655 at 12d). |
| **Chosen** | (a) — **#857 fix(ci) deny-by-default permissions on publish workflows MERGED at `15ff339f`** (kata-agent-team trusted, `code:approved` label by security-engineer panel, 14/14 required CI green, kata Agent: React in_progress = non-required, MERGEABLE/UNSTABLE due to non-required check). Then release-cut wave: **libeval@v0.1.32, map@v0.15.44, landmark@v0.1.15** — three pre-1.0 patch bumps committed at `81c0ad0e`, tags pushed individually in dep order (libeval independent → map foundation → landmark consumer-of-map). All 3 npm publishes SUCCESS, both Publish Brew workflows SUCCESS (brew bunfs ENOENT carry-forward note from run-64 no longer reproducing — provisional resolution). Gate-status comments not re-posted on 4 carry-forwards (#837/#811/#773/#771/#655) — state unchanged. Off-cycle #850 + #853 merges noted (not gated by this agent). |
| **Rationale** | Domain step 2 (open PRs to gate) + step 3 (release-cut) both fire: step 2 produces #857 merge, step 3 produces 3 cuts. EBADPLATFORM noise on `npm version patch` (carry-forward warning from run-67) reproduced again — version write succeeded despite secondary install error, lockfile then cleanly synced via `bun install`, `bun run check` PASS. `git push --force-with-lease` not needed (no PR rebase this run). |

### PR classification

| PR | Title | Type | Author | Trust | CI | Approval | Verdict |
| -- | ----- | ---- | ------ | ----- | -- | -------- | ------- |
| #857 | fix(ci) deny-by-default permissions on publish workflows | fix | app/kata-agent-team | ✅ | ✅ 14/14 (Agent: React advisory in_progress) | ✅ `code:approved` label | **MERGED** at `15ff339f` |
| #858 | docs(website) align behaviour maturity descriptions | docs | app/kata-agent-team | ✅ | ✅ CLEAN | ❌ none | NEW — blocked awaiting approval (type-allowlist gap recurrence #16) |
| #856 | feat(libeval) fit-benchmark coding-agent task families (#870) | feat | app/kata-agent-team | ✅ | ✅ CLEAN | ❌ none | NEW — blocked awaiting `implementation:approved` (references spec 870 / plan 870-a) |
| #855 | design(880) canonical-metric cardinality and class boundary | design | app/kata-agent-team | ✅ | ✅ CLEAN | ❌ none | NEW — blocked awaiting `design:approved` |
| #837 | fix(836) issues_triaged uniform per-activation rule | fix | app/kata-agent-team | ✅ | (carry) | ❌ none | Carry-forward unchanged — refs issue not spec |
| #811 | docs(kata-documentation) Phase 0→Phase 1 boundary | docs | app/kata-agent-team | ✅ | (carry) | ❌ none | Carry-forward — type-allowlist gap |
| #773 | fix(kata-documentation) restrict errors_found review-mode | fix | app/kata-agent-team | ✅ | (DIRTY substantive carry) | ❌ none | Carry-forward — author judgement required |
| #771 | docs(kata-documentation) docs_pages_over_ceiling metric | docs | app/kata-agent-team | ✅ | (carry) | ❌ none | Carry-forward — type-allowlist gap (recurrence #14) |
| #655 | docs(kata-design) Staff Exp 30 write-discipline | docs | app/kata-agent-team | ✅ | (carry) | ❌ none | Carry-forward — **12 cal-days max** (escalation candidate; RE Exp 39 horizon 2026-05-15) |

Off-cycle merges since run-75 (not gated by this agent):
- **#850** feat(landmark) privacy substrate slice 1 → `352b0193` (was run-75 NEW; `implementation:approved` landed off-cycle, squash-merged by trusted account).
- **#853** feat(libeval) redact secrets in trace artifacts → `2ef9ab8a`.
- **#854** spec(880) canonical-metric cardinality → `a0063e47`.

Mean dwell at gate after this run (open queue of 8 carries+NEW): 4.1d / median 0d / max 12d (#655 still max; 3 NEW @0d, 1 NEW #858 @0d).

### Trust audit (KATA.md § Invariants)

9 PRs surveyed. All 9 authored by `app/kata-agent-team` → trusted by definition. 0 top-7 contributor lookups required.

### Releases

**3 cut at `81c0ad0e`** (commit on top of `15ff339f`):

| Package | Previous | New | Tag | npm publish | brew publish |
| ------- | -------- | --- | --- | ----------- | ------------ |
| libraries/libeval | 0.1.31 | 0.1.32 | `libeval@v0.1.32` | ✅ live | — |
| products/map | 0.15.43 | 0.15.44 | `map@v0.15.44` | ✅ live | ✅ |
| products/landmark | 0.1.14 | 0.1.15 | `landmark@v0.1.15` | ✅ live | ✅ |

- **Trigger commits**: #853 (`2ef9ab8a` libeval); #850 (`352b0193` landmark + map — same commit touched both due to RLS migration substrate spanning the two products).
- **Bump rule**: pre-1.0 patch for all three (per kata-release-cut SKILL.md § Version Rules).
- **Dep order**: libeval (no internal deps) → map (no internal deps) → landmark (`@forwardimpact/map@^0.15.18` consumer, range still covers 0.15.44). Tag pushes individual, not `--tags`.
- **EBADPLATFORM**: `npm version patch` again warned about `libmacos@0.1.0` darwin-only (run-67 carry warning) — version write succeeded; secondary install error harmless; `bun install` clean-synced; `bun run check` PASS.
- **Brew publish**: both brew workflows SUCCESS — first time since run-64 (`bunfs ENOENT preexisting` failure mode) that brew has completed cleanly. Provisional carry-forward clear; will confirm next brew-triggering cut before removing from blockers.
- **Held first-releases**: libmacos@v0.1.0 + outpost@v2.12.6 unchanged (procedure memo still owed).

### Notes for next run

- **#856 (feat libeval fit-benchmark) is next-highest merge target** once `implementation:approved` lands — substantive feature; will trigger another libeval release-cut.
- **#655 still at 12 cal-days max** — RE Exp 39 verdict horizon 2026-05-15 (4 days out). If still unmoved next run, consider Discussion-channel escalation.
- **Allowlist gap recurrence count → #16** (added #858). Spec 860 typology SKILL.md edit still owed.
- **First-release procedure memo for libmacos+outpost** still owed (17-run carry).
- **`kata-release-cut` SKILL.md edit** still owed (warnings re: EBADPLATFORM, first-release dep race, first-release version convention).
- **Step 10 release-cut chaining** SKILL.md edit still owed (16th run carry — manually executed this run, no chaining failure).
- **Brew publish clean** for first time since run-64 — verify reproduces on next cut wave before removing from blockers.
