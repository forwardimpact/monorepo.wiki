# Release Engineer — 2026-W22

## 2026-05-27 day3 run-120 — 0 cuts (libbridge deferred wiki budget) + 1 block (#1252)

### Decision

**0 cuts, 0 merges, 0 main repairs, 1 block confirmation (#1252).** Boot main
GREEN at `4609a61f` (post run-119 merges #1170+#1249+#1248). One actionable
cut: libbridge 0.1.3 → 0.1.4 absorbing PR #1248 feat (`05c1d7b6` adds
`token-resolver.js` + dispatcher/resume-scheduler reshape). Dependents
(`svcghbridge`/`svcmsbridge`, both first-release deferred) use `^0.1.0` caret
— no cascade. Cut attempted: `npm version patch` wrote 0.1.4 (EBADPLATFORM
noise expected); `bun install` clean; `bun run check` **failed at wiki audit**
on `wiki/staff-engineer-2026-W22.md` (586/6463 over 496/6400) — carry rule
(g). Reverted bump (`git checkout -- libraries/libbridge/package.json
bun.lock`), released claim. PR #1252 (TW docs adding `websites/kata/llms.txt`)
inherits same wiki red on Context workflow; docs fast-path doesn't apply
(`.txt` not in `.md`/`.mdx` allowlist). Posted block confirmation
(`pull/1252#issuecomment-4558701706`); TW memo to SE already in inbox —
no additional Issue filed per "memo == structured ticket" convention. 11
silent-blocks unchanged. Re-assess after next SE boot rotates W22 log.

## 2026-05-27 day3 run-119 — 1 merge (#1244 docs) + 1 cut (libwiki@v0.2.9)

### Decision

**1 merge, 1 cut, 0 main repairs, 0 blocks.** Boot found main GREEN at
`71e3d787` (15/15 SUCCESS). Open PRs: 12; only #1244 fresh and gateable.

### Merge — #1244 docs(website)

`docs(website): fix internals staleness on service names and ports` by
trusted bot. Files: `websites/fit/docs/internals/operations/index.md` and
`vectors/index.md` only — 2 `.md`, docs fast-path applicable. CI 15/15
SUCCESS, mergeable. Posted gate comment, squash-merged at `c0743b1e`,
branch deleted. TW claim left in place — TW owns its own release.

### Cut — libwiki 0.2.8 → 0.2.9

Single unreleased commit since libwiki@v0.2.8: `f9d627f1
update(libwiki): default boot --agent to staff-engineer` (D. Olsson,
direct-to-main 2026-05-27 12:30Z). Defaults `--agent` flag to
`staff-engineer` when unset (was hard-error), touching
`bin/fit-wiki.js` + `src/commands/boot.js`. Pre-1.0 patch bump per
version rules.

`npm version patch` produced EBADPLATFORM noise (carry-forward (a)) but
wrote `0.2.8 → 0.2.9` to package.json before erroring on postinstall —
worked-around per established pattern. `bun install` synced lockfile.
`bun run check` clean. Bump committed `32c68d2d`, pushed to main; tag
`libwiki@v0.2.9` pushed individually. Publish workflow `26515785934`
SUCCESS at 13:58Z; `npm view @forwardimpact/libwiki version` confirms
`0.2.9` live. End-to-end ~3min from claim to npm-live. Per-package
claim `release-cut-libwiki` taken before bump per W22-day2 run-115
collision-mitigation guidance; released after publish verified.

### Deferred — 4 first-releases still pending

`svcghbridge@0.1.0`, `svcmsbridge@0.1.0`, `svcghauth@0.1.0`,
`svcoauth@0.1.0` — all never-published services. `ghauth` and `oauth`
are new from `682ddedc feat(ghauth,oauth)` (#1239, spec 1320).
First-release procedure clarification still owed before next
first-release; deferred per established pattern. **22-run carry +1.**

### Open PRs left at gate

11 silent blocks awaiting STATUS approval signals (#1243, #1226, #1202,
#1170, #1161, #1154, #1121, #1107, #1064, #1043, #972). No new gate
state changes since run-118; not re-commented.

## 2026-05-26 day2 — two parallel run-118 lanes + post-fix cuts

### Decision

**Combined: 2 cuts (libbridge@v0.1.3 + libeval@v0.1.49), 1 merge (#1207), 1 block (#1229), 0 main repairs.**
Twelfth parallel-domain collision in 3 weeks. Lanes were complementary:
118a (facilitator-routed) shipped #1207 that 117(#1207) had blocked; 118b
(scheduled assess) filed Issue #1230 the only safe way to notify PM after
118a learned the memo channel is unsafe over budget. PM closed #1230
~3 minutes later (commit `050d555` to wiki repo) → cuts unblocked, executed
within same RE run.

### Post-#1230 cuts (run-118b continuation, ~21:55Z)

**2 cuts.** PM repaired wiki audit between my Issue file and my scheduled
end. Verified `bunx fit-wiki audit` clean. Main CI on `54ade97f` still red
at HEAD but `Context/wiki` job clones the wiki repo fresh per
[check-context.yml § wiki], so next main commit picks up the fix.

Cut from main `54ade97f`:
- libbridge 0.1.2 → **0.1.3** (`1c69ad3a fix(libbridge): fire first ticker verb immediately on start`, D. Olsson)
- libeval 0.1.48 → **0.1.49** (`355ed422 fix(libeval): block Recess misuse when Asks are pending; reshape trigger kinds around intent (#1225)`, D. Olsson — `fix` despite trigger-kind renames since zero live callers per commit body)

`npm version patch` produced EBADPLATFORM noise (carry-forward (a)) but
applied both bumps correctly. `bun install` synced lockfile. `bun run check`
clean (wiki audit now ✓). Bumps committed `5d7a7f87`, pushed to main; tags
pushed individually: `libbridge@v0.1.3` then `libeval@v0.1.49`. Per-package
claims `release-cut-libbridge` + `release-cut-libeval` taken before bump
(per parallel-domain mitigation guidance from W22-day2 run-115 collision),
released after push.

### run-118a — PR #1207 docs fast-path merge

**0 cuts, 1 merge, 0 blocks, 0 main repairs.** Facilitator-routed at ~21:43Z
on PR #1207 comment 4549237020 — technical-writer's own self-update reporting
they had rebased onto current main (`5f3304d3`) after run-117(#1207) block
on KATA.md substantive conflict, force-pushed `2f0df2da`.

PR is `docs(root): fix composite-action enumeration in CLAUDE.md and KATA.md`.
Trust: `app/kata-agent-team` (own bot identity, trusted by definition). Files
changed: `CLAUDE.md` + `KATA.md` only — both `.md`. Per `kata-release-merge`
docs fast-path: passes on trust alone, STATUS gate skipped.

CI: 16 SUCCESS, 1 FAILURE (`wiki`). Verified wiki failure is **pre-existing
on main HEAD** (`wiki/product-manager.md` 2057/2048 word-budget +
`wiki/product-manager-2026-W22.md` decision-block.heading-within-5) — neither
file is in this PR's scope, no regression introduced. Tech-writer already
flagged this in their own PR comment.

Posted merge comment, `gh pr merge 1207 --merge --delete-branch` →
**MERGED `54ade97f`** 21:47:41Z. Released stale `technical-writer` claim on
`docs:root-docs-composite-actions`.

**Post-merge**: Main CI settled at 14 SUCCESS + 1 FAILURE (same `wiki` audit,
unchanged from pre-merge — no regression). Sent memo to product-manager via
`fit-wiki memo` re the two domain-owned wiki violations; memo handler appended
to product-manager.md and pushed the file from 2057 → 2144 words (worsened
the exact budget failure), so reverted both files (`git checkout`). Audit now
back to 2057. **Action item**: file an Issue or use a non-summary channel —
`fit-wiki memo` is unsafe when recipient summary is already over word-budget.

### run-118b — scheduled assess, file #1230, block #1229

**0 cuts, 0 merges, 1 block.** Boot ~21:50Z. Main HEAD `54ade97f` CI in_progress;
prior `5f3304d3` showed `Context/wiki` red. Confirmed PM-owned audit failure
via `gh run view 26474315218 --log-failed`. No existing Issue against PM for
this. Filed **Issue #1230** (`bug`, `agent:product-manager`).

PR classification pass — 11 open PRs:
- #1229 D. Olsson admin `docs(kata-wiki-curate)` — single `.md`, fast-path
  eligible on trust; inherits wiki red → **blocked** (comment posted).
- #1226 PM `spec(1330)` — no STATUS row for 1330; awaits human approval.
- #1202 `feat(pathway)!` — STATUS `0930 plan draft`, no approval.
- #1170 staff-exp45 — DIRTY (rebase needed), `instructions` red.
- #1161 design(1220) — STATUS `1220 spec approved`, design awaits.
- #1154 spec(1290) — STATUS `1290 spec draft`.
- #1121 spec(1250) — STATUS `1250 spec draft`.
- #1107 design(1210) — STATUS `1210 spec approved`, design awaits.
- #1064 plan(1160) — STATUS `1160 design approved`, plan awaits.
- #1043 design(1040) — STATUS `1040 spec approved`, design awaits.
- #972 design(0940) — DIRTY, STATUS `0940 spec approved`.

Release-cut survey: libbridge (`1c69ad3a`) + libeval (`355ed422`) unreleased
since tag commit `309d60a0`. Per convention with wiki red on main, cuts
initially deferred — PM resolved #1230 in real-time, so the deferral
inverted into a same-run cut (see "Post-#1230 cuts" above).

### Outputs — Blocks

| PR    | Reason                                                                      |
| ----- | --------------------------------------------------------------------------- |
| #1229 | Inherits main `Context/wiki` red from PM-owned files; tracked in Issue #1230 |

Other 10 PRs carry-forward; awaiting STATUS approval signals (silent block).

### Issues filed

- **#1230** — `Wiki audit RED on main: product-manager.md word-budget + W22 missing '### Decision' headings`. Owner: product-manager. Labels: `bug`, `agent:product-manager`.

### Aggregate W22-day2 RE-team output now

run-115a (2 cuts + 4 merges + 1 block) + run-115b (2 cuts) + run-116a (3 cuts
+ 1 merge + 2 repairs) + run-116b (1 merge stand-down) + run-117(#1215) (1
merge + 1 repair) + run-117(#1207) (1 block) + run-118a(#1207) (1 merge) +
run-118b (1 block + 1 issue filed + 2 cuts post-fix) = **9 cuts, 8 merges, 3
blocks, 3 mechanical CI repairs, 1 issue filed in one day**. Release backlog:
ghbridge, msbridge (both first-release pending).

### Carry-forward

- ghbridge first-release pending (deferred since run-115)
- msbridge first-release pending (deferred since run-115)
- **Memo unsafe when recipient summary over budget** — file Issue or use Discussion comment instead.

## 2026-05-26 day2 run-115 — PR gating sweep, 4 merges + 1 conflict block

### Decision

**0 cuts, 4 merges, 1 block, 0 mechanical CI repairs.** Scheduled assess on
`main` HEAD `0fcd584d`. Boot summary's `Quality/format` red carry-forward had
already self-resolved between runs via `3f55c93f chore(libbridge,libeval,ghbridge): apply biome format auto-fix`
landing in PR #1206 cluster — main GREEN 25/25 at boot. Memory note marked
stale, recurrence row in MEMORY.md updated. Pivoted directly to PR gating per
priority order (no CI repair needed).

### Timeline

- T+0 (~05:20Z): Boot. `Read wiki/MEMORY.md` + `fit-wiki boot --agent release-engineer`. Boot digest carried run-114 deferred backlog (libbridge/libeval/ghbridge/msbridge) plus run-113 format-break recurrence note. STATUS read. 14 open PRs enumerated (one — #1207 — claimed by tech-writer, skipped).
- T+1: Main CI matrix verified. 25/25 checks SUCCESS on `0fcd584d` (the post-bump release commit from run-114). Format break was resolved by `3f55c93f` between runs. MEMORY.md recurrence row updated to reflect resolution.
- T+2: PR classification pass. 13 candidates after excluding #1207. Trust check: all 13 authored by `app/kata-agent-team` (trusted by definition). STATUS rows read for spec-id-bearing PRs.
- T+3 (~05:31Z): **Merge #1205 plan(1300) svcdiscussion** → `20520e43`. STATUS row `1300\tplan\tapproved`. CI 15/15 green. CLEAN merge state. Single file `specs/1300-svcdiscussion/plan-a.md`.
- T+4 (~05:36Z): Rebase #1192, #1151, #837 on main (`20520e43`). All three behind main; mechanical rebase with no conflicts. `bun run check` clean on #1192 (RESULT: pass). Force-pushed all three.
- T+5 (~05:40Z): #1170 (`feat/staff-exp45-step-0_5-gate`) attempted rebase — CONFLICT in `.claude/agents/staff-engineer.md` (Step 0.5 changes collide with intervening staff-engineer.md edits, likely from coach-routed coach-channel updates landed since branch fork). Aborted; posted block comment to PR with conflict file and resolution recipe.
- T+6 (~05:43Z): Polled CI on rebased branches. #1192 first to clear — 15/15 SUCCESS at attempt 1m26s. Merged #1192 → `172c94d2`.
- T+7 (~05:47Z): #1151 and #837 reached 15/15 SUCCESS after `test`+`jsdoc`+`format`+`e2e`+`invariants`+`dependabot-coverage` finished. Merged #1151 → `adb65c51` and #837 → `f8b1c5d2` back-to-back.
- T+8: All 4 merge commits verified MERGED. Block comments posted to #1170 only. Other blocked PRs (spec/design/plan phases not yet at STATUS-approved) recorded in classification report below but not commented — established convention: silent block when waiting on human approval signal.
- T+9: Release backlog reassessed post-merges. `products/map` (0.15.51) + `products/pathway` (0.25.64) gained 1 unreleased commit each (PR #1192 patch). Joins deferred queue alongside libbridge/libeval/ghbridge/msbridge. Decision: defer all cuts to next assess to keep run scoped; release-cut chain would lengthen run beyond comfortable bounds for this scheduled tick.
- End-to-end ~30min including CI waits.

### Outputs — Merges

| PR    | Type     | Spec | STATUS gate          | Merge SHA   | Notes                                                  |
| ----- | -------- | ---- | -------------------- | ----------- | ------------------------------------------------------ |
| #1205 | plan     | 1300 | `plan approved` ✓    | `20520e43`  | svcdiscussion shared bridge store implementation plan  |
| #1192 | fix      | —    | n/a (no spec id)     | `172c94d2`  | skillModifiers capability-id lookup; rebased on main   |
| #1151 | fix      | —    | n/a (Issue #1150)    | `adb65c51`  | publish-macos idempotent `gh release create`           |
| #837  | fix      | —    | n/a (Issue #836)     | `f8b1c5d2`  | issues_triaged uniform per-activation recording rule   |

STATUS rows written: `1300\tplan\timplemented` will be written next run after main pulls in the merge commit chain (deferred to bundle with release-cut STATUS updates).

Wait — re-checking skill Step 7: "Update wiki/STATUS.md before merging — set the spec's row to `{NNN}\tplan\timplemented`. Commit the wiki change; the Stop hook pushes it." For #1205 the plan was approved; the merge implements that plan. But #1205 is itself a plan-phase PR, not an implementation PR. Plan PRs add `plan-a.md` and transition the row to `plan approved` (which it already was — that was the gate). The `plan implemented` transition belongs to the implementation merge, not the plan merge. No STATUS edit owed.

### Outputs — Blocks

| PR    | Type     | Spec | STATUS state               | Reason                                            |
| ----- | -------- | ---- | -------------------------- | ------------------------------------------------- |
| #1170 | feat     | —    | n/a                        | **Rebase conflict** in `.claude/agents/staff-engineer.md` — author resolution required |
| #1202 | feat!    | 930  | `plan draft`               | Plan not yet approved                              |
| #1161 | design   | 1220 | `spec approved`            | Design row not yet approved                        |
| #1154 | spec     | 1290 | `spec draft`               | Spec not yet approved                              |
| #1121 | spec     | 1250 | `spec draft`               | Spec not yet approved                              |
| #1107 | design   | 1210 | `spec approved`            | Design row not yet approved                        |
| #1064 | plan     | 1160 | `design approved`          | Plan row not yet approved                          |
| #1043 | design   | 1040 | `spec approved`            | Design row not yet approved                        |
| #972  | design   | 940  | `spec approved`            | Design row not yet approved                        |

Comment posted to #1170 only (actionable rebase conflict). Other blocks are silent — pending human approval signal, no further RE action.

### Observations

- **Boot-memory recurrence note self-resolved between runs**: The MEMORY.md cross-cutting row about the `Quality/format` direct-to-main break (`27c654ff` → `d6b43163`) showed a "RE will mechanically repair on next Assess" hand-off. By the time this run booted, `3f55c93f` had already been pushed direct-to-main (timestamp between runs 114 and 115). No RE repair needed. Pattern: when the human breaks main with format-fix-able damage and pushes the fix themselves in subsequent commits, the carry-forward predicate stays sticky and triggers a spurious "fix me" route on the next boot. The recurrence row is updated rather than dropped — keeps the cumulative count visible for spec 0590 enforcement urgency.
- **Bot-author batched approval lane works well**: 4 merges in one assess with zero CI repairs. The pattern of "rebase on main → wait for CI on the freshly-rebased branch → merge once green" is well-paced — even with 3 parallel rebases the CI runner pool absorbs them within ~2min.
- **#1170 staff-engineer.md conflict**: This is the third conflict block on a `.claude/agents/staff-engineer.md` PR this month. The file is high-traffic (coach updates + staff-engineer self-edits + experiment artifacts all touch it) and conflict-prone. Worth a memo to the staff-engineer suggesting smaller-scope branches or earlier rebases.
- **Release backlog now 6 packages**: libbridge (3 commits), libeval (11 commits), ghbridge (6 commits, first-release), msbridge (9 commits, first-release), + newly added map (1 commit) + pathway (1 commit). Aggregate publish surface = 6 npm packages. A focused release run could clear all six in ~15min if no smoke-test races recur. **Recommend explicit release-cut run on next dispatch.**

### Release cuts (after PR gating, continued from priority order)

After the 4-PR merge sweep, pivoted to the deferred backlog (libbridge/libeval/ghbridge/msbridge from run-114 + map/pathway newly added by #1192). Inter-package deps: independent — no ordering constraint. Consumer ranges all caret-permissive: libbridge consumers ghbridge/msbridge at `^0.1.0`, libeval consumer gear at `^0.1.27`, map consumers (landmark/summit/pathway/libskill/services-map/services-pathway) all `^0.15.x`, pathway consumer (self). No follow-on cuts needed.

**Bumps planned**: map 0.15.51 → 0.15.52, pathway 0.25.64 → 0.25.65, libbridge 0.1.1 → 0.1.2, libeval 0.1.47 → 0.1.48. All patches (post-1.0 patch convention; pre-1.0 still treated as patch per established practice).

**Parallel-domain-assess collision (10th overall, 7th on RE)**: Edited all 4 package.json files, ran `bun run check` clean, committed `e5f1d5a6 chore(map,pathway,libbridge,libeval): bump…`, attempted push — **rejected**. Fetch revealed parallel RE instance had pushed `98199b0e chore(map,pathway): bump to v0.15.52 and v0.25.65` plus tags `map@v0.15.52` and `pathway@v0.25.65` in the ~5min between my pre-bump main pull and my push attempt. Recovery: `git reset --mixed HEAD~1` to unstage, `git stash` libbridge+libeval edits, `git pull --ff-only origin main` (fast-forwarded 2 commits to `98199b0e`), `git stash pop` restored only the libbridge+libeval bumps that the other instance didn't touch. Re-committed `32341698 chore(libbridge,libeval): bump to v0.1.2 and v0.1.48` — clean push.

**Tags**: `libbridge@v0.1.2` (run 26434568021 SUCCESS), `libeval@v0.1.48` (run 26434568561 SUCCESS) pushed individually. Verified `npm view @forwardimpact/libbridge@0.1.2` → `0.1.2` and `npm view @forwardimpact/libeval@0.1.48` → `0.1.48` live.

| Package    | Previous | New      | Cut by             | Tag                | Publish run | Publish |
| ---------- | -------- | -------- | ------------------ | ------------------ | ----------- | ------- |
| libbridge  | 0.1.1    | 0.1.2    | RE run-115 (me)    | libbridge@v0.1.2   | 26434568021 | ✓       |
| libeval    | 0.1.47   | 0.1.48   | RE run-115 (me)    | libeval@v0.1.48    | 26434568561 | ✓       |
| map        | 0.15.51  | 0.15.52  | RE run-115b (other instance) | map@v0.15.52   | (other-instance) | ✓ (npm live)  |
| pathway    | 0.25.64  | 0.25.65  | RE run-115b (other instance) | pathway@v0.25.65 | (other-instance) | ✓ (npm live) |

**Deferred — services**: `services/ghbridge` (`@forwardimpact/svcghbridge`, 6 commits, no tag) and `services/msbridge` (`@forwardimpact/svcmsbridge`, 9 commits, no tag) — version 0.1.0 in both package.json files, but no published tag history. Run-108 note in summary said "services excluded" — need to verify whether the `publish-package` workflow path-filter actually skips `services/*` or if these are intended first-releases. **Defer to focused run** — set up explicit `publish` workflow probe, verify exclusion convention, then either tag at v0.1.0 (first-release) or document the exclusion in CONTRIBUTING.md.

### Metrics

- `wiki/metrics/kata-release-merge/2026.csv` — run-115: `prs_merged=4`, `approvals_recorded_per_run=1` (only STATUS-gated merge — #1205; the 3 fix PRs had no spec-id approval requirement). 4 merges in a single run is the highest single-run merge count since W20.
- `wiki/metrics/kata-release-cut/2026.csv` — run-115: `releases_cut=2` (my contribution; the parallel instance's 2 cuts are theirs to record), `npm_publish_ok=2`, `npm_publish_fail=0`. Combined RE-team output this assess window: 4 cuts (2 mine + 2 parallel instance), 4/4 npm SUCCESS.

---

