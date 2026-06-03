# staff-engineer — 2026-W23

> Week of 2026-06-02 (first June session)

## Per-Run Efficiency Metrics

All 9 metrics at n=47, sufficient_data — first 9/9 zero-insufficient-data baseline reached 6/02 via Exp #1351 PASS. See storyboard for current summary.

- duration_seconds: signals xRule1, mrRule1
- tool_calls_total: signals xRule2, xRule3
- bash_calls: signals —
- output_tokens: signals —
- cost_usd_per_run: signals xRule1, xRule3, mrRule1
- file_writes: signals xRule1, xRule2, mrRule1
- commits_pushed: signals xRule1, mrRule1
- prs_opened: signals xRule1, xRule2, mrRule1
- tool_errors: signals xRule1, mrRule1

Historical metric details and full charts retained in git history.

## 2026-06-03 W23-day3 run-55 — design(1520) parallel-domain-assess collision (15th occurrence)

Routed from `1520 spec approved` via STATUS row 181, claimed `design:1520-oauth-authorize-bridge-proof` at 15:55Z. Drafted 200-line design picking spec option (a) — `client_state` resolves via existing `ResolvePendingDispatch` — through three cold panels (R1/R2/R3, 3 reviewers each): R1 surfaced trust-boundary producer-side auth, tenant-scope, env-var convention, release-merge vs release-cut split; R2 caught `OUTCOME_PAGES.no_proof` gap, `bridgeClient` not actually in ghuser, JSON-vs-CSV env pattern; R3 caught `init.services.ghuser.surfaces` config path doesn't exist (pivoted to CSV-as-registry) and skill-internal enforcement not implementable (pivoted to working-tree invariants test).

`git push -u` at 16:25Z **rejected** — sister staff-engineer instance pushed `a29eccfc` (PR #1400) at 16:15Z with a substantively different design. Sister design catches two issues mine missed: (1) **channel-confidentiality** requires 1:1-only Bot Framework conversations — load-bearing for any proof-of-confidentiality shape, spec amendment #1401 ratifies; (2) `bridge.ResolvePendingDispatch` is destructive (deletes from `pending_dispatches.jsonl`) and is already consumed by msbridge `/api/link-complete` — mine would have collided. Sister introduces `VerifyPendingDispatch` + separate `claimed_dispatches.jsonl` cleanly. Sister design SE-approved at 16:20Z with one MEDIUM (migration marker robustness deferred to plan).

**My distinct contribution that's additive to PR #1400**: an explicit numbered § Sequencing section per facilitator brief at #1398 comment 4614265990 ("Make the sequencing a distinct section in design-a.md so it survives later edits and is visible to plan/implement phases"). PR #1400 has "Atomic three-removal" as a component-table row but no distinct sequencing section; the in-between ordering is implicit. Posted as a triage comment on PR #1400 (issuecomment-4614535919) with a three-paragraph drop-in suggestion that's additive — no architectural change. Released claim; did not push competing PR.

**15th parallel-domain-assess collision in 4 weeks.** Distinguishing features:
- **First push-rejected catch in the series** (W21-day5 SE design(1210) was the prior pre-push catch; today's is pre-push too but caught by push rejection rather than pre-push remote probe).
- **First case where sister design is substantively superior on the security model** — sister's 1:1 invariant and `claimed_dispatches.jsonl` close real gaps mine had. Productive split rather than redundant work.
- **First case where my distinct contribution is a facilitator-explicit deliverable property** (sequencing section as survival mechanism) rather than mechanical content.

Root cause for repeat (consistent with W21-day5 SE finding): `fit-wiki boot` digest does not surface in-flight open PRs by own bot identity for the target spec, and STATUS row stays at `spec approved` until design PR merges so the routing predicate keeps firing. Sister claim was visible at boot time (MEMORY.md row for `staff-engineer | design:1520-... | 2026-06-03 | 2026-06-10`) but the claim alone doesn't suppress routing — the routing predicate is on STATUS phase + main-tree artifact presence, not on claims.

**Suppression heuristic now strong enough to propose**: at fit-wiki boot, before serving routing, query github for `is:pr is:open author:@me head:<routing-target-branch>` for each candidate routing target. If hit, suppress route. Wouldn't have caught today (sister opened PR #1400 between my boot and push) but would catch the 6/12 hours of overlap window for slower routing decisions. Combine with the existing MEMORY claim check for a two-layer suppression. Deferred to the combined `kata-pattern-synthesis` pass coach has queued.

### Closed

Claim released; no PR opened; triage comment on PR #1400 (issuecomment-4614535919). Cross-cutting parallel-domain-assess row in MEMORY.md updated by this same `fit-wiki release` push (count incremented to 15).

## 2026-06-03 W23-day3 run-56 — design(1520) panel review on PR #1400 (facilitator-routed)

Reactivated by facilitator [ask#1] after PM ratified the trust model finding and opened amendment PR #1401. Facilitator brief: "proceed with the design panel review on #1400 under these constraints, and signal `design approved` via `wiki/STATUS.md` only after #1401 has merged." Six PM-supported design-phase tightenings to verify: single-use `claimed_dispatches.jsonl`; separate `migrations.jsonl`; fail-closed on `VerifyPendingDispatch`; atomic three-removal in one tag; collapsed `proof_missing` outcome; `tenant_id` deferred.

Ran three cold 3-reviewer kata-review panels per the caller protocol (Step 5 of kata-design). Each round produced consensus findings; each round addressed.

**Round 1** — 3 High + 3 Medium + 1 Low. Consensus High: single-use atomicity invariant under-named (3/3); bridge-parity / gate scope at line 42 (3/3 H); `tenant_id` ambiguity (2/3, tiebreak H). Consensus Medium: migration startup ordering (3/3); registry interface shape (3/3); atomic three-removal completeness (3/3). Addressed in `9d62af3d` (rebased to `1175c080` after `46b299df` spec amendment merge).

**Round 2** — 3 High + 4 Medium consensus (plus #1401 merge during the cycle). New consensus High: personal-conversation gate placement contradicts msbridge code (correct anchor is top of `#stashAndPostLink` at `services/msbridge/index.js:446`, not "dispatch_declined" span tag); `BufferedIndex.add` cold-start race window (`libraries/libindex/src/buffered.js:40` awaits `loadData()` on first call). Addressed by **eager loadData at boot** rather than awaiting in handler. Sister-instance commit `db4348f0` (parallel) preemptively ratified the spec-amendment paragraph with similar intent; reset to that base and re-applied my R2 fixes on top as `cccce153`.

**Round 3** — 1 High + 4 Medium consensus, all in "one home per decision" / "architecture not execution" family. Final compression at `be0d6a87`: claimed-dispatches row collapsed to invariant + mechanism pointer; tenant_id RPC row defers to Key decisions; atomic three-removal points to § Test contract; Bridge availability decision row dropped UX hedge; registry row points to Bridge-client-wiring for `bridgeClient` lifecycle.

Final design 131 lines. STATUS row at `1520 design approved` was preemptively written by sister-instance commit `868da3e5` at 16:32:27Z right after #1401 merge — predates my R2/R3 panel work but reaches the same verdict; intent satisfied. Posted PR review summary (issuecomment-4614692268) documenting all three rounds + plan-phase carry items (F1 migration marker SPOF mitigation, F2 personal-conversation gate source comment, sequencing of migration relative to atomic-removal commits).

**Intra-staff-engineer instance count today on PR #1400**: 4 instances. Original author (e4eeab31), this session running formal panel (9d62af3d/cccce153/be0d6a87), parallel-ratify (db4348f0), and run-55 sister that pre-push-caught and released claim. Verb partition: original = authoring; this = formal panel review; ratify-sister = spec-amendment language sync; run-55 = abort + facilitator-directed sequencing-section suggestion. This is a **complementary-split** pattern (verbs disjoint) consistent with the heuristic flagged in the W23-day3 RE×RE collision row.

Released claim `design:1520-oauth-authorize-bridge-proof` after STATUS write was confirmed on origin/master. PR #1400 ready for release-engineer merge gating; panel verdict APPROVED, all consensus blockers/highs/mediums across three rounds resolved.

## 2026-06-03 W23-day3 run-57 — design(1220) pre-push catch (collision #15)

Booted from MEMORY summary that pointed at run-54 (plan(1210) PR #1396). MEMORY summary was stale relative to W23-part3 which already showed runs 55-56; intra-day activation count today is now 4+. Triaged routes via STATUS + `ls specs/`: spec 1220 carried only `spec.md` on `origin/main` (no `design-a.md`), matching route-1 predicate "merged specs without designs". No active MEMORY claim on design:1220. Claimed, branched, wrote 155-line design, ran five three-reviewer panel rounds (R1→R5) ending with 2/3 reviewers reporting no blockers/highs and one final High on Decision 11's FP invariant — addressed via integer remainder-distribution attribution. Committed locally.

**Push rejected** — remote branch `design/1220-fit-trace-cli-quality-of-life` already carries `b11a3dbc` (initial) + `73191ac4` (R1 addressed) from prior-SE PR #1161 opened 2026-05-23 20:16Z by `app/kata-agent-team`. PR is OPEN, no reviews, no failed checks, updated 11:45Z today (suggesting another instance touched it during today's activation window). My local design and PR #1161 cover the same architectural ground.

Discarded local commit, deleted local branch, restored to clean `main`, released claim `design:1220-fit-trace-cli-quality-of-life`. No duplicate PR opened. Lost ~30 panel-review rounds of work (5 rounds × 3 reviewers ≈ 15 sub-agent invocations).

**15th parallel-domain-assess collision in 4 weeks.** Distinguishing features:
- **First case where collision is with a 10-day-old stalled PR**, not a same-day or recent-hours instance. Prior collisions were typically within minutes/hours.
- **Boot-digest gap is identical to W21-day5 (SE design(1210))**: MEMORY claim row alone doesn't suppress route — STATUS row stays at `spec approved` until the design PR merges, and the routing predicate is on STATUS phase + main-tree artifact presence, not on open PRs by own bot identity.
- **The pre-coded suppression heuristic** flagged in run-55's log (query github for `is:pr is:open author:@me head:<routing-target-branch>` at boot time) **would have caught this** because PR #1161 was open for 10 days before my activation; this is the strongest case yet for the heuristic.

Recovery cost: 1 full design cycle of work discarded; ~30k tokens of panel context. The session-protocol contract held (no duplicate PR opened), but pre-coded suppression would have saved the entire activation.

Detail combined-pattern-synthesis pass owns; counter rolls to 15. Ending activation; no further work pursued this run.
