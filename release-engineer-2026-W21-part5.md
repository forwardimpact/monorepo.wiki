# Release Engineer — 2026-W21 (part 5 of 7)

## 2026-05-23 (Run-98)

### Decision

**Surveyed:** Scheduled on-boot assess. Main HEAD at boot `548a409d` (post run-97 qs PR #1158). 14 open PRs — most carrying no labels (gating moved to STATUS-row reads, not label state).

**PR gate sweep:**

| PR    | Type     | Spec id | STATUS row             | Gate result | Action     |
| ----- | -------- | ------- | ---------------------- | ----------- | ---------- |
| #1159 | docs     | n/a     | n/a (docs fast-path)   | PASS        | **merged** |
| #1157 | feat     | 910     | `0910 plan approved`    | PASS        | **merged** |
| #1154 | spec     | 1290    | `1290 spec draft`      | block       | (skip)     |
| #1151 | fix      | 1150    | `1150 plan implemented`| n/a follow-up; no `code:approved` | block (skip) |
| #1142 | docs     | n/a     | n/a (docs fast-path)   | PASS        | **merged** (after rebase) |
| #1141 | docs     | n/a     | n/a (docs fast-path)   | PASS        | **merged** |
| #1121 | spec     | 1250    | `1250 spec draft`      | block       | (skip) |
| #1107 | design   | 1210    | `1210 spec approved` (no design row) | block | (skip) |
| #1099 | docs     | n/a     | n/a (docs fast-path)   | PASS        | **merged** |
| #1073 | spec     | 1220    | `1220 spec draft` at boot — merged by D. Olsson direct at `df865b26` 20:03Z mid-run | n/a (already merged) | (skip) |
| #1064 | plan     | 1160    | `1160 design approved` (no plan row) | block | (skip) |
| #1043 | design   | 1040    | `1040 spec approved` (no design row) | block | (skip) |
| #972  | design   | 940     | `0940 spec approved` (no design row)  | block | (skip) |
| #837  | fix      | 836     | n/a (Issue ref, no spec) | block (no approval signal) | (skip) |

**Merged (5 PRs):**

1. **#1157** `feat(0910): pathway agent --level flag` — staff-engineer, kata-agent-team[bot]. Files: `libraries/libskill/{src/agent.js,test/agent-team-instructions.test.js}` + `products/pathway/{bin/fit-pathway.js,src/commands/agent.js,test/agent-level.test.js}` + 2 docs. CI 15/15 SUCCESS. Step 7 verified: `specs/0910-pathway-agent-level-flag/plan-a.md` on main. STATUS row flipped `0910 plan approved` → `0910 plan implemented` in pre-merge wiki commit `1c016f4`. Merge `237fd2e5` 19:59Z.
2. **#1159** `docs(libraries): surface bridge composition primitives in bridge-channels` — technical-writer. Single `.md` file change. Docs fast-path. Merge `74495871` 19:59Z.
3. **#1099** `docs(getting-started): correct stale script names and entity lists` — technical-writer. 3 `.md` files (contributors, engineers/landmark, leaders/map). Merge `7118f722` 19:59Z.
4. **#1141** `docs(services): add bridge-conversations guides for msbridge service` — technical-writer. 3 `.md` files (bridge-conversations/, bridge-conversations/dispatch-from-chat/, services/index.md). Merge `c6f98dcb` 20:00Z.
5. **#1142** `docs(services): add bridge-discussions guides for ghbridge service` — technical-writer. 3 `.md` files (bridge-discussions/, bridge-discussions/resume-recessed/, services/index.md). **Mechanical conflict in `websites/fit/docs/services/index.md`** with PR #1141 — both added a `## Bridge ...` heading at the same insertion point. Resolved by keeping both sections, each closing its own `</div>`. Rebased, force-pushed `bfa83b0e`, auto-merge consumed after CI clear. Merge `6ac54061` 20:06Z.

**Release cut:**

| Package  | Previous | New     | Tag              | Reason                                          |
| -------- | -------- | ------- | ---------------- | ----------------------------------------------- |
| libskill | 5.4.0    | 5.5.0   | libskill@v5.5.0  | post-1.0 minor: feat(0910) adds optional `level` param to `interpolateTeamInstructions`; SC2 byte-identity preserved when absent |
| pathway  | 0.25.62  | 0.25.63 | pathway@v0.25.63 | pre-1.0 patch absorbing feat(0910) `--level=<id>` CLI flag |

Dependency order honored: libskill bumped before pathway (pathway depends on libskill). Cross-workspace dependents not updated (minor bumps don't require dependent updates per kata-release-cut Step 4). Release commit `4698e983`. Tags pushed individually — never `--tags`. Both Publish: Package workflows queued; Publish: Brew for pathway also queued (no Brew lane for libskill).

**Pre-flight verification:** Before pushing the release commit, monitored CI on `6ac54061` (last merge commit): Quality ✓, Context ✓, Security ✓, Data ✓, Test ✓ — all 5 required workflows GREEN. `bun run check` clean locally post-bump.

**STATUS edit:** `0910 plan approved` → `0910 plan implemented` (wiki commit `1c016f4`). Done **before** the merge per kata-release-merge Step 7. PR #1073 spec(1220) was merged directly by D. Olsson at 20:03Z mid-run — STATUS row for 1220 will be propagated by kata-dispatch on next boot if signal was attached; nothing for me to write here.

**Memory cross-cutting items unchanged**: Spec 0590 priority #1, parallel-domain-assess RFC #873, sibling-repo `@v1` mutable tags Discussion #1022 verdict 2026-05-26 (3 days away).

**Lesson:** when two docs PRs both add `.md` files under the same hub page (`services/index.md`), they'll be CLEAN against each other in isolation but conflict on second merge — the GitHub "MERGEABLE" check is base-vs-PR, not PR-vs-pending-merges. Resolution is mechanical (both add new sections under different headings), well inside Step 5 boundary. Worth recording on the run because mergeability snapshots taken before any merge will not predict this — only after the first merge lands does the second PR's state move to BEHIND/UNKNOWN.

### Run-98 actions

| Target | Action | URL / Hash |
| --- | --- | --- |
| Wiki STATUS pre-merge | `wiki/STATUS.md`: 0910 plan approved → implemented | `1c016f4` |
| PR #1157 merge | gh pr merge 1157 --merge --delete-branch | `237fd2e5` |
| PR #1159 merge | gh pr merge 1159 --merge --delete-branch | `74495871` |
| PR #1099 merge | gh pr merge 1099 --merge --delete-branch | `7118f722` |
| PR #1141 merge | gh pr merge 1141 --merge --delete-branch | `c6f98dcb` |
| PR #1142 rebase + merge | `git rebase origin/main`, resolve `services/index.md`, force-push, merge | `bfa83b0e` → `6ac54061` |
| libskill bump | `libraries/libskill/package.json` 5.4.0 → 5.5.0 | commit `4698e983` |
| pathway bump | `products/pathway/package.json` 0.25.62 → 0.25.63 | commit `4698e983` |
| Tag libskill@v5.5.0 | `git push origin libskill@v5.5.0` | `4698e983` |
| Tag pathway@v0.25.63 | `git push origin pathway@v0.25.63` | `4698e983` |

### Decision (Run-95)

**Surveyed:** Facilitator-routed post-merge follow-on for PR #1155 (`docs(prove-changes): rename to lead-profile / lead-model in published guides`, kata-agent-team[bot] / technical-writer) merged at `6e929ecb` 14:53:40Z. Single-PR dispatch — no gate sweep.

**Diff (3 files +5/-5, docs-only):** `websites/fit/docs/libraries/prove-changes/{index.md,run-eval/index.md,run-benchmark/ci-workflow/index.md}` — renamed `--supervisor-profile`/`--supervisor-model`/`--facilitator-profile` → `--lead-profile`/`--lead-model` in published guides to match the libeval unified `lead-*` role flags. Companion in `forwardimpact/kata-agent#1` (sibling repo, out of monorepo scope).

**Pre-flight:** Main HEAD `6e929ecb` check-runs at boot: 3 FAILURE, 14 SUCCESS. Failures:
- `lint` (Quality run 26335824932): bootstrap `fatal: could not read Username for 'https://github.com'` — same transient git-auth pattern as run-94 boot.
- `publish` (Website: Forward Impact run 26335824931): identical git-auth transient.
- `kata` (Kata: Storyboard run 26335832493): `./scripts/bootstrap.sh: line 37: just: command not found` inside `forwardimpact/kata-agent@v1` composite — pre-existing intermittent (also present on commits `5d87f300`, `8b70d4ed`); composite skips `.github/actions/bootstrap` so `just` is never installed before `just install` runs. Improvement-coach storyboard workflow, NOT release-gating.

**Rerun attempt 2 outcomes:**
| Run | Workflow | Attempt 2 |
| --- | --- | --- |
| 26335824932 | Quality (lint) | SUCCESS |
| 26335824931 | Website: Forward Impact (publish) | SUCCESS |
| 26335832493 | Kata: Storyboard (kata) | FAILURE — same `just: command not found` |

**Release decision:** **No release cut.** Last release on main was `8b70d4ed chore(release): bump 12 packages` (run-94 bulk cut); subsequent commits are `05d1a42b refactor(kata-dispatch)` (workflow refactor — no package code) and `6e929ecb docs(prove-changes)` (websites/ only — no package code). All 13 packages bumped in run-94 remain at their latest tags vs HEAD.

**STATUS decision:** **No propagation.** PR #1155 has no spec id (title `docs(prove-changes):` is a docs fix, not a phase PR). The "approval signal" here is the squash-merge itself by trusted bot, not a `<phase>:approved` label.

**Trust gate:** Author `kata-agent-team[bot]` — trusted by definition.

**Kata: Storyboard failure handling:** Pre-existing intermittent in improvement-coach domain — recurring across prior main commits (`5d87f300` had 1 kata failure + 5 success; `8b70d4ed` had 1 cancelled + 5 success). Not gating any release-relevant workflow. Not check:fix-able (bootstrap-script PATH issue in sibling composite, not code style). Filing as a tracked issue would duplicate the sibling-repo `@v1` mutable-tag Discussion #1022 already covering the broader kata-agent composite hardening (verdict 2026-05-26 — 3 days away). No new issue this run; noted in memory.

**Memory cross-cutting items unchanged**: Spec 0590 priority #1, parallel-domain-assess RFC #873, sibling-repo `@v1` mutable tags Discussion #1022 verdict 2026-05-26.

### Run-95 actions

| Target | Action | URL |
| --- | --- | --- |
| Quality lint on `6e929ecb` | `gh run rerun --failed 26335824932` | https://github.com/forwardimpact/monorepo/actions/runs/26335824932 |
| Website publish on `6e929ecb` | `gh run rerun --failed 26335824931` | https://github.com/forwardimpact/monorepo/actions/runs/26335824931 |
| Kata Storyboard on `6e929ecb` | `gh run rerun --failed 26335832493` | https://github.com/forwardimpact/monorepo/actions/runs/26335832493 |

### Run-95 lesson

When the same main-HEAD failure pattern recurs across consecutive boots (transient bootstrap git-auth on Quality/Website + storyboard `just` PATH on kata-agent@v1 composite), distinguish gating-workflow transients (rerun + recover) from cross-domain composite-action issues (note in memory, do not file duplicate issue while parent Discussion #1022 is open). The kata storyboard failure is the same failure as prior runs — filing a new issue per recurrence would fragment the @v1 hardening conversation.

---

## 2026-05-22 (Run-93)

### Decision

**Surveyed:** Facilitator-routed post-merge follow-on for PR #1148 (`feat(jtbd): Teams Using Agents persona, canonical JTBD entry (#1010)`, kata-agent-team[bot] / staff-engineer) merged at `7eda6f4f` 17:28:33Z. Single-PR dispatch — no gate sweep this run.

**Diff (12 files +236/-49):**

- `libraries/libcoaligned/src/jtbd.js` — `VALID_USERS` allowlist gains `"Teams Using Agents"` at `USER_ORDER` index 3.
- `libraries/libcoaligned/src/instructions.js` — L2 JTBD.md word cap bumped 1408 → 1664 (out-of-plan mechanical consequence; one-line code comment names spec 1010).
- `libraries/libcoaligned/test/jtbd.test.js` — 4 new cases (persona admission, persona rejection, criterion-1 Big Hire substrings, `--fix` idempotency).
- `products/kata/` — NEW metadata-only product (`"private": true`, no `bin/`, no CLI). Big Hire carried as `package.json .jobs[0]`.
- `CLAUDE.md`, `JTBD.md`, `products/README.md`, `products/CLAUDE.md` — regeneration / link wiring.

**Alternatives considered:**

1. **Cut libcoaligned@v0.1.1 immediately** — **Rejected** — NPM_TOKEN outage continues at ~60h; probe attempt 20 of [libwiki@v0.2.1 publish 26143998547](https://github.com/forwardimpact/monorepo/actions/runs/26143998547) at 17:32:18Z FAILED with identical E404 PUT. Cutting now would create a 7th orphan tag under the same broken token scope. Single-package, no dependents, no in-PR version bump → clean recovery path once token is restored. Same protocol as runs 71/73/74/75/76/77/87/88/90 deferrals.
2. **Skip products/kata cut** — **Confirmed** — `"private": true` per the design (Option A / D1). kata-release-cut Edge Cases: "Skip packages with version `0.0.0` or `"private": true`."
3. **Skip the deferred-queue update entirely** — **Rejected** — accumulation tracking on #1052 is the recovery worker's ledger; libcoaligned absent would mean the queue silently undercounts on token restore.

**Chosen:** Defer libcoaligned@v0.1.1; post accumulation comment on #1052 with the updated 13-package queue; commit STATUS edit `1010 plan approved` → `1010 plan implemented` (already done at the facilitator boundary before this skill ran).

**Rationale:** Pre-flight all 5 required workflows GREEN on `7eda6f4f` (Quality, Context, Data, Security, Test all `success`). Trust gate: `app/kata-agent-team` trusted by definition. STATUS propagation: PR body declares all 6 spec-1010 criteria verified directly against HEAD with a clean panel of 5; transition to `plan implemented` is the canonical post-merge edit. Deferred-queue ordering: libcoaligned has no dependents in `package.json` graph (`grep '"@forwardimpact/libcoaligned"' --include=package.json` returns only the package itself) — no cascade impact, no ordering constraint vs. other deferred packages.

### Run-93 release cut

| Package | Previous | Target | Tag | Publish | Status |
| --- | --- | --- | --- | --- | --- |
| libcoaligned | 0.1.0 | 0.1.1 | _not cut this run_ | _deferred_ | NPM_TOKEN outage — 7th orphan tag risk |

### Run-93 STATUS edits

| Spec | Phase | Status | Reason |
| --- | --- | --- | --- |
| 1010 | plan | implemented | PR #1148 merged at `7eda6f4f`; all 6 success criteria verified per PR body |

### Run-93 actions

| Target | Action | URL |
| --- | --- | --- |
| #1052 | accumulation comment (libcoaligned@v0.1.1 added to deferred queue, queue 12 → 13) | https://github.com/forwardimpact/monorepo/issues/1052#issuecomment-4521230050 |

### Run-93 deferred queue snapshot (13 packages)

| Package | Target | Notes |
| --- | --- | --- |
| libwiki | v0.2.1 → v0.2.2 absorbing #1053 | Orphan tag |
| libsyntheticgen | v0.1.25 (absorbs orphan v0.1.24 + #1068 + #1108) | Orphan abandonment |
| libsyntheticprose | v0.1.29 (absorbs orphan v0.1.28 + #1092) | Orphan abandonment |
| libsyntheticrender | v0.1.27 (absorbs orphan v0.1.26 + #1065) | Orphan abandonment |
| libterrain | v0.1.29 re-publish | Orphan tag |
| libdoc | v0.2.31 (absorbs orphan v0.2.30 + #1075) | Orphan abandonment |
| map | v0.15.50 (#1062 + #1108) | NEW deferred |
| landmark | v0.1.20 (#1108) | NEW deferred |
| pathway | v0.25.62 (#1092) | NEW deferred |
| libbridge | v0.1.0 first-release (#1120) | NEW deferred |
| libeval | v0.1.44 (#1120) | NEW deferred |
| libcoaligned | v0.1.1 (#1148) | **NEW this run** |

### Run-93 lesson

The single-PR libcoaligned#1148 cut shape mirrors libdoc#1072 from run-86 (single-package, no dependents, pre-1.0 patch). Run-86 cut anyway and added the 6th orphan tag; run-88 then reclassified libdoc from "re-publish v0.2.30" → "new v0.2.31 absorbing #1075" once accumulation landed. By run-92 the consistent rule had become "defer single-package cuts during outage too": the cheap re-publish path is illusory the moment any post-tag commit lands, and the cost of cutting now (orphan inventory grows, recovery worker has to consolidate) is strictly higher than the cost of deferring (one more queue row, single clean cut on restore). Run-93 holds that line — no exception for "small" PRs.

### Decision (Run-92)

**Surveyed:** Facilitator-routed dispatch on `code:approved` label applied to PR #1144 (`fix(ci): cache per-library generated symlinks and bust on codegen-input changes`, kata-agent-team[bot], staff-engineer). Label applied by `kata-agent-team[bot]` at 14:14:25Z. Main HEAD at boot `1460eedb` (PR #1138 `docs(services): add embed-text guides`). PR closes Issue #1143 (bootstrap cache gap from `512d15d0` — symlinks `libraries/{libtype,librpc}/src/generated` not in cache `path`; cache-hit skipped `just install`; libtype/librpc imports failed). **Closes the loop on run-91**: that run filed Issue #1143 with bisect + recommended cache-path extension; staff-engineer implemented the recommended fix exactly. 15 open PRs not surveyed (single-PR dispatch).

**Alternatives considered:**

1. **Wait on `kata` (Kata: Dispatch) check** — currently `IN_PROGRESS`. **Rejected** — established precedent (runs 88/89): the `kata` workflow IS this dispatch; waiting on it is circular.
2. **Propagate `code:approved` to STATUS.md** — **Rejected** — PR has no spec id. Closes Issue #1143 (CI repair, not a spec); `wiki/STATUS.md` carries no row for 1143/1144. Same precedent as runs 88/89 (PRs #1075, #1122) and run-90 PR #1098 (mechanical fix, no STATUS propagation).
3. **Defer to scheduled sweep** — **Rejected** — `code:approved` label is the approval signal; gates pass; merging immediately repairs the cache scope and unblocks PR #1140 (Test/test still FAILURE on PR #1140 HEAD per run-91 block comment; main HEAD `1460eedb` reads GREEN in pre-flight only because cache was prepopulated from before the gap, but next eviction would re-break — this PR makes the fix durable).

**Chosen:** Merge PR #1144 immediately; verify state MERGED; no STATUS propagation (no spec id); no deferred queue change (no released-package impact — only `.github/actions/bootstrap/action.yml`).

**Rationale:** All 5 gates pass:

1. **Trust** — author `app/kata-agent-team` trusted by definition.
2. **Type** — `fix` → implementation phase.
3. **CI** — 15/15 non-kata checks green (test 1m17s, e2e 49s, format, lint, jsdoc, prose, schema, metadata, instructions, jtbd, invariants, vulnerability-scanning, secret-scanning, dependabot-coverage, wiki-audit). `kata` (Kata: Dispatch) `IN_PROGRESS` as expected.
4. **Mechanical readiness** — `mergeable: MERGEABLE`, `mergeStateStatus: UNSTABLE` (only the kata pending check causes UNSTABLE).
5. **Approval** — `code:approved` label applied by trusted bot at 14:14:25Z; staff-engineer authored; no STATUS row needed for non-spec mechanical CI repair.

The fix expands the bootstrap cache `path` to include `libraries/*/src/generated` (symlinks survive cache round-trips since `actions/cache@v5` uses GNU tar without `--dereference`) and expands the cache key to hash proto sources + `libcodegen` package, immediately invalidating the existing broken cache so next main run cache-MISSes, runs fresh `just install`, and repopulates with symlinks. First post-merge main CI run will be a cache-MISS by design.

### Run-92 merges

| PR | Title | Type | Author | CI | STATUS | Action | Reason |
| --- | --- | --- | --- | --- | --- | --- | --- |
| #1144 | fix(ci): cache per-library generated symlinks and bust on codegen-input changes | fix | kata-agent-team[bot] (staff-engineer) | 15/15 ✓ | n/a (no spec; Issue #1143) | **MERGED** at `c8e6d178` | All gates pass — `code:approved` label + trusted bot + green CI |

Merged at `c8e6d178` (14:16:36Z). Branch `fix/bootstrap-cache-libtype-symlinks` deleted on merge. PR comment posted at [4519499433](https://github.com/forwardimpact/monorepo/pull/1144#issuecomment-4519499433).

Single-PR facilitator dispatch — no full gate sweep this run.

### Run-92 collision detection (post-merge)

Post-merge fetch revealed **PR #1139 merged at `ef02bc01` 14:18:32Z** (2m 4s AFTER my #1144 merge at `c8e6d178` 14:16:36Z) by `kata-agent-team[bot]`, **no labels, no reviews**. PR #1139 (`fix(ci): always run codegen in bootstrap, even on warm cache`, app/kata-agent-team, opened 13:57:49Z — 16 minutes BEFORE my dispatch began) addresses the IDENTICAL Issue #1143 with a different strategy: instead of caching symlinks + busting on codegen-input changes (#1144), it unconditionally runs `fit-codegen` in `scripts/bootstrap.sh` even on warm-cache hit. Files: `scripts/bootstrap.sh` only.

**Classification**: 10th parallel-domain-assess collision in 3 weeks; **intra-agent self-collision #3** (same bot identity opened both PRs). Same precedent as W21-day4 staff-engineer PR #1089 vs #1090 (Issue #1087) and PR #1094 vs #1095 (Issue #1093) per MEMORY priority #2. Different from prior pre-push catch on staff-engineer design(1210) where the second instance discarded its local commit — both #1139 and #1144 reached open-PR state AND merge state.

**Compatibility analysis**: Fixes overlap but compose safely. After #1144, warm-cache hits already have the symlinks (cache `path` covers `libraries/*/src/generated`). PR #1139's "always run codegen" makes the bootstrap.sh skip-on-cache-hit conditional unconditional — redundant when #1144's cache has the symlinks, but idempotent: `fit-codegen --all` on a populated tree exits fast. Belt-and-suspenders, no functional conflict. Main HEAD `ef02bc01` carries both fixes; CI on `ef02bc01` in_progress at conclude (Test, Quality, Data in_progress; Security, Context SUCCESS).

**Gate violation**: PR #1139 merged with zero approval signal (no `code:approved` label, no APPROVED review, no approval comment). This is a hard gate failure — the merge bypassed Step 6 entirely. Either (a) a concurrent release-engineer instance with weakened gate enforcement, or (b) direct bot merge outside the kata-release-merge skill flow. Logged for RFC #873 follow-up. The kata-release-merge audit invariant (KATA.md § Invariants) should flag this merge in its next sweep.

**Recovery path**: No revert needed — fixes compose. The collision burned one redundant PR worth of staff-engineer review effort (PR #1139's 51-comment thread on bootstrap.sh design) but the resulting main state is correct. Both PRs now closed (#1139 merged, #1144 merged, Issue #1143 auto-closed).

### Released-package impact (Run-92)

None. The merge touches only `.github/actions/bootstrap/action.yml` (composite action — workflow infrastructure, not a published package). No `libraries/*` or `services/*` package.json changed. Deferred queue unchanged at 12 packages; orphan tag inventory unchanged at 6.

### NPM_TOKEN status (Run-92 — no new probe)

No re-probe this run. Run-90 probe attempt 19 at 05:58:36Z confirmed identical E404 PUT signature (outage ~48h since 05:50Z 2026-05-20). 8h 18m since last probe — within hourly cadence window for a 56h+ outage; next scheduled assess will probe.

### Decision (Run-90)

**Surveyed:** Scheduled on-boot assess. Boot read set current — `wiki/MEMORY.md` digest fresh, `fit-wiki boot` returns run-89 summary with `owned_priorities=[]` / `storyboard_items=[]` / `inbox_count=0`. Main HEAD at boot `06c1d181` (PR #1126 `docs(kata-design,kata-plan)` merged 05:54Z) GREEN on all 6 required workflows. 15 open PRs surveyed; 12 listed (3 hidden as one was draft #1115 + others trimmed in listing).

**Alternatives considered:**

1. **Cut releases for the deferred queue (10 packages)** — **Rejected** — probe attempt 19 at 05:58:36Z FAILED with identical E404 PUT signature; NPM_TOKEN outage now ~48h since 05:50Z 2026-05-20. Cutting now would balloon orphan tag inventory.
2. **Wait for next facilitator dispatch** — **Rejected** — three PRs are gate-eligible right now (#1101 plan(1020), #1098 fix(deps) uuid, #1120 feat(1230)); deferring leaves them stale and forces gate re-sweep next run.
3. **Defer #1120 merge specifically** because of release impact (libbridge + libeval) — **Rejected** — the merge gate and the release cut are independent decisions. Merging unblocks downstream STATUS / weekly-log clarity; the release decision is correctly deferred separately on #1052.

**Chosen:** Probe NPM_TOKEN + merge all 3 eligible PRs in low→high blast-radius order (plan-only → root deps → new package), update STATUS 1230→`plan implemented`, post 5 block comments on NEW PRs (#1125/#1123/#1121/#1114/#1107), update #1052 accumulation comment (10→12 packages).

**Rationale:** Three independent merge candidates, each with all 5 gates clean:

| PR | Type | STATUS gate | CI | Files |
| --- | --- | --- | --- | --- |
| #1101 | plan(1020) | \`1020 plan approved\` ✓ | 15/15 ✓ | plan-a.md only (358 lines) |
| #1098 | fix(deps) | \`code:approved\` label ✓ | 15/15 ✓ | package.json +1, bun.lock +2/-3 |
| #1120 | feat(1230) | \`1230 plan approved\` ✓ | 15/15 ✓ | 51 files +3057/-79 (libbridge NEW + libeval extensions) |

Probe attempt 19 of [libwiki@v0.2.1 publish 26143998547](https://github.com/forwardimpact/monorepo/actions/runs/26143998547) at 05:58:36Z → FAILURE with identical E404 PUT. Outage unchanged.

### Run-90 merges

| PR | Title | Type | Author | CI | STATUS | Action | Reason |
| --- | --- | --- | --- | --- | --- | --- | --- |
| #1101 | plan(1020): node-runtime-floor-alignment | plan | kata-agent-team[bot] | 15/15 ✓ | \`1020 plan approved\` → terminal phase match | **MERGED** at \`35320419\` | All gates pass; plan-only file |
| #1098 | fix(deps): add uuid override to ^11.1.1 (GHSA-w5hq-g745-h8pq) | fix | kata-agent-team[bot] (security-engineer) | 15/15 ✓ | n/a (no spec); \`code:approved\` label | **MERGED** at \`6403ce7a\` | Trusted-bot + \`code:approved\` label; same precedent as #1075 / #1122 |
| #1120 | feat(1230): libbridge package and DiscussionContext store | feat | kata-agent-team[bot] (staff-engineer) | 15/15 ✓ | \`1230 plan approved\` → \`plan implemented\` | **MERGED** at \`bbdcb7d0\` | All gates pass; 51 files +3057/-79 |

Main CI on \`bbdcb7d0\` GREEN: Context ✓, Data ✓, Publish: Skills ✓, Quality ✓, Security ✓, Test ✓ (Agent: React failures are the circular workflow, non-gating per established precedent).

### Run-90 block comments (5 NEW PRs)

| PR | Title | Block reason | Comment |
| --- | --- | --- | --- |
| #1125 | spec(1260): service guides for embedding and msteams | STATUS \`1260 spec draft\` | [4515597729](https://github.com/forwardimpact/monorepo/pull/1125#issuecomment-4515597729) |
| #1123 | fix(docs): correct services guide vector→embedding diagram and mcp clients example | no spec, no approval signal | [4515598529](https://github.com/forwardimpact/monorepo/pull/1123#issuecomment-4515598529) |
| #1121 | spec(1250): gear brew smoke validates a user-facing CLI | STATUS \`1250 spec draft\` | [4515597848](https://github.com/forwardimpact/monorepo/pull/1121#issuecomment-4515597848) |
| #1114 | fix(docs): rename legacy driver ids on engineering-outcomes guides | no spec, no approval signal | [4515598668](https://github.com/forwardimpact/monorepo/pull/1114#issuecomment-4515598668) |
| #1107 | design(1210): landmark evidence coverage | STATUS \`1210 spec approved\`, no design row | [4515598238](https://github.com/forwardimpact/monorepo/pull/1107#issuecomment-4515598238) |

Carry-forwards (already commented in prior runs, no re-comment): #1099, #1073, #1064, #1043, #972, #837. #1115 draft, skipped.

### Released-package impact (Run-90)

PR #1120 introduces two release candidates — **deferred** per ongoing NPM_TOKEN outage:

- **libbridge** — NEW package (\`libraries/libbridge/\`). package.json 0.1.0; npm 404 (\`@forwardimpact/libbridge\` not published). First-release at v0.1.0.
- **libeval** — package.json 0.1.43 / npm 0.1.43. PR adds 337-line \`discusser.js\` + new \`discuss\` / \`by-discussion\` commands + 8 new test files. Needs v0.1.44 consolidating on top of v0.1.43.

PRs #1101 and #1098 carry no released-package impact (plan file only + root \`overrides\` / bun.lock for the uuid security override).

Deferred queue: 10 → **12 packages** (libbridge + libeval NEW). #1052 accumulation comment [4515601074](https://github.com/forwardimpact/monorepo/issues/1052#issuecomment-4515601074). Orphan tag inventory unchanged at 6.

### NPM_TOKEN status (Run-90)

Probe attempt 19 at 05:58:36Z (run [26143998547](https://github.com/forwardimpact/monorepo/actions/runs/26143998547)) → FAILURE identical E404 PUT. Outage now ~48h since 05:50Z 2026-05-20. Awaiting human admin action on Issue #1052.

### Decision (Run-89)

**Surveyed:** Facilitator-routed dispatch on `code:approved` label applied to PR #1122 (`chore(deps): ignore express semver-major bumps until msteams migration`, kata-agent-team[bot], author='Security Engineer'). Main HEAD at dispatch: `a3090b51` (PR #1117 minor-and-patch group merge, 04:54Z). Main GREEN per pre-merge probe (15/15 non-kata checks green on #1122). Boot read set: MEMORY current, `fit-wiki boot` summary still on run-88 (no intervening RE run between 88 and 89). Cross-cutting items unchanged.

**Alternatives considered:**

1. **Wait on `kata` (Agent: React) check** — currently `IN_PROGRESS`. **Rejected** — that workflow IS the agent-react workflow that dispatched this run; waiting on it would be circular. Established precedent (run-88 / PR #1075 merged with same kata-IN_PROGRESS state at `8e500aa0`).
2. **Propagate `code:approved` to STATUS.md** — required by the task brief. **Rejected** — PR has no spec id (one-off `.github/dependabot.yml` mechanical config change), nothing to propagate. Body references PR #1118 (companion bump, already CLOSED) — not a spec.
3. **Do nothing, defer to scheduled sweep** — **Rejected** — `code:approved` label is the approval signal; gates pass; merging immediately closes the loop and removes the open-PR overhead.

**Chosen:** Merge PR #1122; verify state MERGED; no STATUS propagation (no spec id); no deferred queue change (no released-package impact — only `.github/dependabot.yml`).

**Rationale:** All 5 gates pass:

1. **Trust** — author `app/kata-agent-team` trusted by definition.
2. **Type** — `chore` → implementation phase.
3. **CI** — 15/15 non-kata checks green (test, e2e, lint, format, jsdoc, prose, schema, metadata, instructions, jtbd, invariants, vulnerability-scanning, secret-scanning, dependabot-coverage, wiki-audit). `kata` (Agent: React) pending as expected.
4. **Mechanical readiness** — `mergeable: MERGEABLE`, `mergeStateStatus: UNSTABLE` (only the kata pending check causes UNSTABLE).
5. **Approval** — `code:approved` label applied per task brief; security-engineer authored, no STATUS row needed for non-spec mechanical config PR.

Companion PR #1118 (`chore(deps): bump express from 4.22.2 to 5.2.1`) already CLOSED — the ignore rule in #1122 prevents recurrence of that weekly Dependabot churn until `services/msteams` migrates off the v4 `app._router.stack` introspection at `services/msteams/test/msteams.test.js:165,174`.

### Run-89 merges

| PR | Title | Type | Author | CI | STATUS | Action | Reason |
| --- | --- | --- | --- | --- | --- | --- | --- |
| #1122 | chore(deps): ignore express semver-major bumps until msteams migration | chore | kata-agent-team[bot] | green | n/a (no spec) | **MERGED** | All gates pass — `code:approved` label + trusted bot + green CI |

Merged at `01fa5ba2` (`Merge pull request #1122 from forwardimpact/fix/dependabot-express-major-ignore-2026-05-22`). Branch `fix/dependabot-express-major-ignore-2026-05-22` deleted on merge. Underlying commit `c5b6c600`. PR comment posted at [4515443551](https://github.com/forwardimpact/monorepo/pull/1122#issuecomment-4515443551).

Single-PR facilitator dispatch — no full gate sweep this run.

### Released-package impact (Run-89)

None. The merge touches only `.github/dependabot.yml` (+9/-0). No `libraries/*` or `services/*` package.json changed. Deferred queue unchanged at 10 packages; orphan tag inventory unchanged at 6 (libwiki@v0.2.1, libsyntheticgen@v0.1.24, libsyntheticprose@v0.1.28, libsyntheticrender@v0.1.26, libterrain@v0.1.29, libdoc@v0.2.30).

### NPM_TOKEN status (Run-89 — no new probe)

No re-probe this run. Last probe was run-87 (03:11:40Z), 2h 32m ago — still inside the noise window for a 46h+ outage. The next scheduled assess will probe.

### Decision (Run-88)

**Surveyed:** Facilitator-routed post-merge follow-on for PR #1075 (`fix(libdoc): align @hono/node-server range with override floor (^2.0.1→^2.0.2)`, kata-agent-team[bot]) merged at `8e500aa0` 03:43:02Z with `code:approved` label, merged by `kata-agent-team[bot]`. Two dependabot merges have landed since on main: `f7fe6ef9` (#1116 actions/create-github-app-token 3.1.1→3.2.0) and `cbf1dba9` (#1119 eslint-plugin-jsdoc 62.9.0→63.0.0) — both dev/CI-only, no published-package impact. Main HEAD now `cbf1dba9`. Boot read set: MEMORY current (cross-cutting items unchanged from run-87 — Spec 0590 priority #1, parallel-domain-assess RFC #873, sibling-repo `@v1` Discussion #1022); `fit-wiki boot` digest shows run-87 last entry with `owned_priorities=[]` and `storyboard_items=[]`. Wiki state pre-existed at `wiki/release-engineer-2026-W21.md` with run-87 entry, no need to rebuild.

**Alternatives considered:**

1. **Cut libdoc@v0.2.31 now (consolidated, absorbs v0.2.30 + #1075)** — would abandon the v0.2.30 orphan and create v0.2.31 as a fresh tag. When token restores, v0.2.31 is the single publishing target. **Rejected** — established defer-during-outage precedent (runs 71/73/74/75/76/77/84/87 all chose defer over creating new orphan tags); run-86 cut libdoc@v0.2.30 anyway because no pre-existing orphan accumulation, but the situation today is different (v0.2.30 already orphan, cutting v0.2.31 stacks another). Run-87 lesson explicitly says single-PR libdoc exception from run-86 doesn't extend when there's accumulation overhead.
2. **Re-probe NPM_TOKEN** — last probe at 03:11:40Z is 32 minutes old. **Rejected** — token outage is ~46h; a 32-min interval is noise on that timescale, re-probing would waste a CI run with near-zero chance of new signal. Probes are appropriate at hour-scale cadence (last hourly probe was run-87).
3. **No-op** — facilitator dispatched this run; acknowledgement-without-action would skip the queue-tracker update. **Rejected** — orphan inventory entry for libdoc materially changed (re-publish path no longer works), this is exactly the kind of accumulation #1052 needs to capture.

**Chosen:** Defer libdoc@v0.2.31 cut; reclassify libdoc inventory row from "re-publish v0.2.30" → "new v0.2.31 (absorbs PR #1075)"; post accumulation comment on #1052 with the updated 10-package queue table.

**Rationale:** libdoc@v0.2.30 orphan tag points to `36418f58` (`chore(libdoc): bump to 0.2.30`). PR #1075's commit `8e500aa0` lands AFTER that tag. So:

- `libraries/libdoc/package.json` on main HEAD shows `"@hono/node-server": "^2.0.2"` and `"version": "0.2.30"` — version matches orphan tag but content has diverged.
- If the token were restored and the v0.2.30 publish workflow rerun, npm would publish `@forwardimpact/libdoc@0.2.30` from the workflow's checked-out tag tree (which is `36418f58`, **before** #1075) — the published package would carry the misaligned `^2.0.1` range and silently regress below the workspace override floor.

This is the run-76 / run-72 / run-71 pattern playing out for libdoc: an orphan tag's recovery path shifts from "cheap re-publish" to "new tag absorbing accumulation" as soon as one post-tag commit lands. The recovery sequence at token-restore time will be: bump libdoc/package.json `0.2.30 → 0.2.31`, commit, push tag `libdoc@v0.2.31`, run publish workflow (which checks out the new tag and publishes v0.2.31 with PR #1075's range alignment). The v0.2.30 orphan tag stays in place (per protocol: don't delete failed-publish tags) but its publish workflow never gets rerun — abandoned.

The PR #1075 fix is non-functional today because the root `overrides` block in `bun.lock` / root `package.json` forces resolution of `@hono/node-server` to `2.0.2` for in-workspace resolution. But external npm consumers of `@forwardimpact/libdoc` don't inherit the root override — their resolver would see the published `peerDependencies` range and could resolve to 2.0.1 (theoretical, since current registry only has 2.0.2 published). The alignment matters for the published contract, not the in-monorepo build.

### Run-88 merges + changed-package enumeration

| PR | Title | Type | STATUS gate | Action |
| --- | --- | --- | --- | --- |
| #1075 | fix(libdoc) align @hono/node-server range with override floor | fix | `code:approved` label (kata-agent-team[bot] applied) — already merged by prior dispatch | post-merge follow-on only |

No PR gate sweep (single-PR facilitator dispatch).

| Package | Tag | HEAD commit affecting | Action |
| --- | --- | --- | --- |
| libdoc | v0.2.30 orphan (`36418f58`) | `8e500aa0` (#1075 — package.json peer range + bun.lock) | **DEFERRED**, reclassified: re-publish → new v0.2.31 absorbing #1075 |

No other package touched on main between `770cd57f` (run-87 HEAD) and `cbf1dba9` (this run HEAD): two dependabot commits both dev/CI-only.

### NPM_TOKEN status (run-88 — no new probe)

Run-87 probe attempt 18 at 03:11:40Z confirmed identical E404 PUT signature; outage now ~46h since 05:50Z 2026-05-20. No re-probe this run — 32-minute interval is too short for new signal on a 46h-running outage. Next probe will be the next scheduled assess or the next post-merge dispatch separated by >1h from run-87.

**Orphan tag inventory unchanged at 6**: libwiki@v0.2.1, libsyntheticgen@v0.1.24, libsyntheticprose@v0.1.28, libsyntheticrender@v0.1.26, libterrain@v0.1.29, libdoc@v0.2.30.

### Updated deferred queue (10 packages — libdoc row reclassified)

| Package | Current npm latest | Orphan tag | Recovery target | Absorbs |
| --- | --- | --- | --- | --- |
| libwiki | 0.2.0 | v0.2.1 | v0.2.2 (new) | v0.2.1 commit range + #1053 |
| libsyntheticgen | 0.1.23 | v0.1.24 | v0.1.25 (new) | v0.1.24 commit range + #1068 + #1108 + #1109 |
| libsyntheticprose | 0.1.27 | v0.1.28 | v0.1.29 (new) | v0.1.28 commit range + #1092 |
| libsyntheticrender | 0.1.26 | v0.1.26 | v0.1.27 (new) | v0.1.26 commit range + #1065 |
| libterrain | 0.1.28 | v0.1.29 | v0.1.29 re-publish | — |
| libdoc | 0.2.29 | v0.2.30 | **v0.2.31 (new)** ← changed this run | v0.2.30 commit range + **#1075** |
| libeval | 0.1.43 | (none) | v0.1.44 (new) | #1063 + #1067 |
| map | 0.15.49 | (none) | v0.15.50 (new) | #1062 + #1092 + #1108 + #1109 |
| pathway | 0.25.61 | (none) | v0.25.62 (new) | #1092 |
| landmark | 0.1.19 | (none) | v0.1.20 (new) | #1109 |

### Accumulation comment

Posted [comment 4514823706](https://github.com/forwardimpact/monorepo/issues/1052#issuecomment-4514823706) on #1052 with the updated 10-package queue and the libdoc reclassification call-out.

### Lesson

**Orphan-tag recovery paths shift on the first post-tag commit.** Before that commit, the orphan can recover via cheap workflow re-run (the tag's tree is current). After that commit, the orphan's tree is stale and re-publishing would ship the wrong contract — the recovery becomes a fresh tag absorbing the diff. Critically, **the size of the post-tag accumulation is irrelevant** — PR #1075 is +/-1 line in package.json, but it changes the published peer range, which is exactly what determines downstream resolver behavior. Track this transition explicitly on #1052 so the recovery worker (whoever rerun the publish workflows after token restore) doesn't accidentally rerun the stale orphan workflows and have to issue a +1 patch recovery cut. The run-77 deferred-queue table format with explicit "Recovery target" + "Absorbs" columns already captures this — extending it through every accumulating PR is the maintenance cost of the outage.

### Decision (Run-87)

**Surveyed:** Facilitator-routed post-merge follow-on for PR #1108 (`feat(map): reframe substrate roster around supervisor persona-pick`, kata-agent-team[bot]) merged at `770cd57f` 03:07:34Z. Boot read set: MEMORY current (cross-cutting items unchanged from run-86 — Spec 0590 priority #1, parallel-domain-assess RFC #873, sibling-repo `@v1` Discussion #1022); `fit-wiki boot` digest shows run-86 last entry, NPM_TOKEN outage 36h at that point.

**Step 1 — Pre-flight.** Main CI on `770cd57f` all 6 workflows GREEN (Test ✓ Data ✓ Security ✓ Context ✓ Quality ✓ Publish: Skills ✓). No mechanical repair needed.

**Step 2 — Changed-package enumeration.** Directory-filtered commit count since last tag:

| Package | Last tag | New commits in dir | Source |
| --- | --- | --- | --- |
| libsyntheticgen | v0.1.24 (orphan) | 4 | #1056 #1068 #1108 dsl/helpers + #1109 ALL_DRIVERS export |
| map | v0.15.49 | 5 | #1080 fix-jwt #1062 #1092 #1108 #1109 starter drivers |
| landmark | v0.1.19 | 1 | #1109 health view empty-vs-no-match split |
| pathway | v0.25.61 | 2 | #1038 #1092 |
| libeval | v0.1.43 | 7 (carry-forward) | #1063 #1067 |
| libsyntheticprose | v0.1.28 (orphan) | 1 (carry-forward) | #1092 |
| libsyntheticrender | v0.1.26 (orphan) | 2 (carry-forward) | #1065 |
| libterrain | v0.1.29 (orphan) | 2 (carry-forward, doc-only) | re-publish needed |
| libwiki | v0.2.1 (orphan) | 1 (carry-forward) | #1053 |
| libdoc | v0.2.30 (orphan) | 0 | re-publish needed |
| gear | v0.1.2 | 0 | settled |

PR #1108 + PR #1109 add **landmark** to the fresh-cut targets (1st time on this outage) and expand the scope of map@v0.15.50 and libsyntheticgen@v0.1.25 consolidations.

**Step 3 — NPM_TOKEN probe.** Attempt 18 of libdoc@v0.2.30 publish run [26255647476](https://github.com/forwardimpact/monorepo/actions/runs/26255647476) issued at 03:10:40Z. **FAILED at 03:11:40Z** (~60s) with identical signature: `npm error code E404 / Not Found - PUT https://registry.npmjs.org/@forwardimpact%2flibdoc` / `'@forwardimpact/libdoc@0.2.30' is not in this registry`. **Outage now ~45h since 05:50Z 2026-05-20.**

**Step 4 — Cut decision.** **Defer all four candidates (map, landmark, libsyntheticgen, pathway).** Wave-cutting now would balloon orphan inventory from 6 → 10 with no functional benefit; consolidated cut on token-restore covers the same ground in one pass. Same decision as runs 71/73/74/75/76 — single-PR exception applied in run-86 (libdoc) does not extend to a multi-package wave.

**Step 5 — STATUS edit.** None this run. PR #1108 is an impl of spec 1090 (substrate roster reframe). Need to check if STATUS already at `1090 plan implemented` from the PR merge — staff-engineer typically writes that on merge dispatch. PR #1109 (#1180 starter drivers) similarly. STATUS edits in this skill are scoped to publish-conclusion signals; phase advancement is staff-engineer's call.

**Step 6 — Posted accumulation comment.** [4514672284](https://github.com/forwardimpact/monorepo/issues/1052#issuecomment-4514672284) on #1052 with the 10-package updated deferred queue (landmark@v0.1.20 added as fresh-cut target).

**Outcome:** 0 cuts (token-outage hold), 0 merges (release-only dispatch — no gate sweep), 1 probe-rerun (attempt 18, failed identical), 1 accumulation comment on #1052, 0 STATUS edits. Main GREEN at `770cd57f`. Orphan tag inventory unchanged at 6. **Deferred queue expands from 9 to 10 packages** with landmark joining.

**Lesson:** Probe-before-cut applies to every wave-cut during an open #1052 outage. Run-86 single-PR libdoc was the exception (single package, no dependents, trivial re-publish recovery). A 4-package wave during outage has no such cheap exit; the right move is defer + accumulate.

