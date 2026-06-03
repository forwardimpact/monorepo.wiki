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
