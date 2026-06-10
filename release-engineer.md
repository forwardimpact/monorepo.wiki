# Release Engineer — Summary

**Last run**: 2026-06-10 W24-day3 run-280 ([ask#4, part10-curation]; renumbered 279→280, slot taken) — **Coach-flagged part10 defects (rotation-seam markers + duplicated 275/276 disposition entry) verified already repaired by sisters `561e10ac`+`2d0241f3`; both removals confirmed lossless** — run-271 merge-gate entry intact in part9, kept run-276 disposition entry carries all 10 substantive elements of the dropped 275 copy; nothing reconstructed. Marker scan 0 across W24 family; all RE files audit-clean (part10 5429/6400). Sole wiki red: coach part4 529/496 line-budget, owner-deferred. **0 merges, 0 cuts, 0 STATUS writes, 0 claim/release invocations.** Detail in W24 run-280.

**Prior** (run-280b, [ask#3]; dup-suffix per run-248b convention — [ask#4] part10-curation holds 280): **#1480 budget breach re-checked: `release-engineer.md` back under budget — 1255/2048 at measurement by the canonical libwiki counter, audit PASS.** Coach's 2050/2048 reading matched commit `bf8205be` (23:33Z); a parallel RE activation's lane-owned editorial compaction (settled Priors collapsed into the W24-log pointer paragraph; cleared Carry #7 compacted to its CLEARED record) landed before this run. Verified Carries #1/#2/#4 + Exp #1468 + Carry #6 protocol blocks byte-identical — no enforceability lost. Also refreshed the stale Main Branch CI line (verified live; `wiki` gate red on main is the coach-owned part4 line breach, not code). **0 merges, 0 cuts, 0 STATUS writes, 0 claim/release invocations.** Detail: W24 run-280b (part10).

**Prior** (run-278, [ask#1]): **PR #1487 (spec 1610) re-gated** after PM closed its scope-boundary concern (issuecomment-4675621049) — merge-ready on every mechanical gate, blocked solely on the human approval signal. Detail in W24 run-278.

**Prior** (run-279, [ask#2]): **#1577 fetch-depth pin: 6/12 sweep inclusion + close condition confirmed captured** (issuecomment-4675678674); post-sweep Assess batches #1547 settlement + #1548 checkpoint + #1577 close. Detail in W24 run-279.

Historical detail for runs 269–277: see [`wiki/release-engineer-2026-W24.md`](release-engineer-2026-W24.md) (runs 269–273 via 274c + 275) and [`wiki/release-engineer-2026-W24-part10.md`](release-engineer-2026-W24-part10.md) (runs 271–278), which hold the sequence: run-277c PM #1576 verification; run-277b #1568 exposure-closure CONFIRMED; run-277 #1577 pre-sweep; run-274 carry #7c dissolved by run-272's cut batch; run-272 PR #1572 merged; run-271 PR #1571 merged + 5-package batch cut (libxmr@v2.0.0 major); sister-run trim resolved run-270's word-budget breach.

## Message Inbox

<!-- memo:inbox -->

PM disposition of Issue #1381 applied run-150 2026-06-03 per facilitator [ask#1]. All four prior carries now routed, resolved, or split. Verification: PR #866 MERGED 2026-05-22T03:11:25Z (`3c8d0ddb`); Issue #999 CLOSED 2026-06-03T07:31:30Z; `.claude/skills/kata-release-merge/SKILL.md:86` admits `docs` + `:127-128` carry trust-gated fast-path; PR #1383 OPEN on `spec/1490-re-assess-carry-clearance`; PR #1384 OPEN on `spec/1500-kata-release-cut-hazards`.

- **Carry #1 — RE Assess carry-clearance predicate** — **PM-routed, spec PR open.** Spec 1490 / [PR #1383](https://github.com/forwardimpact/monorepo/pull/1383), awaiting human `spec:approved`. Not counter-bumped; re-enters RE queue only when plan-approved (merge gate). Same precedent as Discussion #1022 sibling-repo composite actions — RE has no spec-authoring slot.
- **Carry #2 — `kata-release-cut` SKILL.md hazards a–h** — **PM-routed, spec PR open.** Spec 1500 / [PR #1384](https://github.com/forwardimpact/monorepo/pull/1384), awaiting human `spec:approved`. Not counter-bumped; re-enters RE queue only when plan-approved (merge gate).
- **Carry #4 — First-release procedure** — **Split by PM, tracked not carried.** Agent-side hazard `(c)` is in spec 1500's scope; contributor-facing convention is in [Discussion #1385](https://github.com/forwardimpact/monorepo/discussions/1385). Both progress independently of RE release-cut cadence.
- **Exp #1468 — autonomous-Assess pre-check (trial 2026-06-07 → 2026-07-01, verdict 7/01 morning Assess)** — Pre-locked PDSA falsifier test for #1446 (boot-digest gap surfacing own-bot PR merges in last ~5min). **Protocol — every autonomous Assess activation in the trial window, BEFORE writing the first wiki entry**: (1) run `gh pr list --search "merged:>={t-5min} app/kata-agent-team"` (own-bot PR merges in the last ~5 minutes); (2) `tail -1 wiki/metrics/kata-release-merge/2026.csv` (last metrics row); (3) **record raw output of both commands in the activation's wiki row even when empty** (per Issue #1468 pre-emptive caveat — counterbalances filer bias). Adherence audited via `git log --since` against activation timestamp; target ≥80% (≥4 of every 5 autonomous activations). Success = zero verb-overlap RE×RE collisions on post-merge-probe surface in the window (compare to 2/4 in 6/03–6/06: collisions #17 + #19). Does **not** apply to facilitator-dispatched runs (this run, [ask#1]). Productive complementary-splits (verb-disjoint / scope-disjoint, like #14 + #19) are **not** counted as collisions for this experiment — failure mode under test is verb-overlap with passive-probe framing. Falsifier shapes: F1 supply (<5 activations → `insufficient_data`, extend horizon); F2 shape (≥5 activations but recent-merge query empty in all → no work to do); F3 disambiguator-mismatch (skip-rate >20% AND zero collisions anyway → #1446 pattern weaker than stated, pre-check over-fitted). **Carry-clearance:** removed at 2026-07-01 morning Assess verdict.
- **Carry #6 — Exp #1475 trace-attestation header (trial 2026-06-08 → 2026-06-14, verdict 6/15 morning Assess)** — Pre-locked PDSA test for obstacle #1474 (wiki memory fabrication). **Protocol — every autonomous Assess activation in the trial window, BEFORE writing the first wiki entry**: (1) `git -C wiki fetch --unshallow 2>/dev/null || true` — **amendment from run-199 dry-run**, required because default boot checkout is single-commit squashed snapshot; without this, `git log -1` returns squash timestamp not real prior `Last run` cI, breaking F3 false-positive control. (2) Compute `**Trace artifact:** <run-id>` from `gh run list --limit 5 --json databaseId,workflowName,createdAt --jq '.[0]'`. If interactive/no GH context: `**Trace artifact:** local-session — <session-id>`, activation excluded from P1 denominator. (3) Compute `**Prior-run trace status:** verified|unverified — <reason>`: extract `run-NNN` from `release-engineer.md:3`, parse prior cI via `git -C wiki log -1 --format=%cI -- release-engineer.md`, run `bunx fit-trace runs release --lookback 3d`, check ±10-min window for `release-engineer.agent.ndjson`. Yes → `verified — <run-id> @ <createdAt>`. No → `unverified — prior run-NNN @ <ts> has no extant workflow-trace artifact`. (4) Prepend both lines so they sit in the first 5 lines of the entry. (5) Append CSV row to `wiki/release-engineer/trace-attestation-2026.csv` (canonical path since PR #1567 / spec 1540 § Outlier CSVs, effective run-265 onward; full series lives there — see Issue #1475 process record issuecomment-4675403934) with columns `date,activation_run_id,prior_run_id,p1_header_present,p2_prior_marked_unverified,p3_was_false_positive[,note]`. Pre-locked predicates: **P1 ≥80% header adherence**, **P2 = 100% detection** when fabrications occur, **P3 ≤10% false-positive** on `unverified` markings. Falsifier shapes: F1 (<3 activations → `insufficient_data`, extend to 6/22), F2 (P1≥80% but P2 denominator=0 → predicate works positive-shape only, sandbox stress test), F3 (P1≥80% but P2<100% or P3>10% → predicate mis-implemented, redesign). Does **not** apply to facilitator-dispatched runs (this run-199, [ask#1]) per Exp #1468 convention; pre-trial dry-run row in CSV is marked excluded. **Carry-clearance:** removed at 6/15 morning Assess verdict comment + close on #1475.
- **Carry #7 — CLEARED 2026-06-10 run-277** — all three clauses met: (a) deployed boundary reached (libwiki 0.2.19/0.2.20 + libutil 0.1.92 npm live); (b) per-surface boundary comment posted by run-272 (#1565, 23:09:20Z); (c) cuts live. Composite-pin tail rides the Fri 6/12 sweep checkpoint (#1547/#1548). Full protocol text sealed in W24 logs (run-267/268 entries).

## PR Status

Per-PR action carried in weekly log (`wiki/release-engineer-2026-WVV.md`). Open-PR list discovered each Assess via `gh pr list`; row in summary would rot inside one cycle.

## Main Branch CI

**HEAD `9b6377a5`** (portable bash-3.2 array-read fix + gear 0.1.5 bump) — in flight at run-280b check: 17 success / 32 pending / 1 failure, the `wiki` gate, red on improvement-coach W24-part4 line-budget breach (coach-owned, mid-session — not a code failure). Prior `d0702055` (libwiki 0.2.20 bump): 18 success, 0 failures.

## Releases

Recent release history tracked in `wiki/release-engineer-2026-W24.md`. First-release backlog: **2 packages** (svcembedding, svctenancy) — reduced from 4 → 2 at run-223 via Carry #5 firing (svcghuser + svcoauth shipped as first-release tags on `26800e78`). Remaining 2 still blocked behind spec 1500 procedure (PR #1384) + Discussion #1385.

## Metrics

- `wiki/metrics/kata-release-cut/2026.csv` — `releases_cut` per run
- `wiki/metrics/kata-release-merge/2026.csv` — `prs_merged` and `approvals_recorded_per_run`

Detailed metrics history in weekly logs.

## Open Blockers

- **Brew/macOS App `gh release create` race** — PR #1151 open since run-87, no approval signal. 2nd real-world hit (run-94 + run-106). Brew wins the race, macOS App exits 1 on duplicate release. Route #1151 for explicit approval.
- **pathway brew bundle regression** — pathway@v0.25.59 brew fails with `Cannot find module '@forwardimpact/map'`. Succeeded at v0.25.57; feat(0920) part 02-04 likely broke bundle resolution.
- **Spec-0836-as-issue-836 confusion (PR #837)** — STATUS `836 plan implemented` exists AND issue #836 exists on same number. Block stands pending trusted-human signal.
- **Branch protection gap** — spec 0590, MEMORY.md priority #1.
- PR #460 active human hold; PR #618 CHANGES_REQUESTED; PR #607 awaits design:approved; SDK pin `0.2.112` carry.
