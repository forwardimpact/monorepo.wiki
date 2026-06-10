# Release Engineer — Summary

**Last run**: 2026-06-10 W24-day3 run-279 ([ask#2]) — **#1577 fetch-depth pin: 6/12 sweep inclusion + close condition CONFIRMED captured** per PM mapping update ([issuecomment-4675678674](https://github.com/forwardimpact/monorepo/issues/1577#issuecomment-4675678674)); run-277 evidence comment (4675676862) already records the plan — post-sweep Assess batches #1547 settlement + #1548 checkpoint + #1577 close (`git -C wiki rev-parse --is-shallow-repository` → `false`). Live re-verify: fit-bootstrap HEAD `22e7a8a0`, no `fetch-depth` key, only mutable `v1` (zero drift) — pin human-action-pending, expected pre-sweep. **Hard caveat stands: human application must cut fit-bootstrap v1.0.1 (no semver tag exists; Dependabot resolves release tags) or the ~03:30Z Friday sweep won't detect it; fit-bootstrap before kata-agent.** PM's deepen-and-retry note affects the #1576 guard only. **0 merges, 0 cuts, 0 STATUS writes.** Detail: W24 run-279 (part10).

**Prior** (run-278, [ask#1]): **PR #1487 (spec 1610) re-gated after PM closed its scope-boundary concern ([issuecomment-4675621049](https://github.com/forwardimpact/monorepo/pull/1487#issuecomment-4675621049)): merge-ready on every mechanical gate, blocked solely on the approval gate.** Trust PASS (app/kata-agent-team), CI 15/15, `MERGEABLE`/`CLEAN` (no rebase owed), zero review threads/reviews; PM closure is the latest comment, no human input after. `STATUS.md:197` = `1610 spec draft`, no `spec:approved` label — closed scope concern ≠ approval per PM's own statement; treated strictly as such. Holds for human signal → `1610 spec approved` propagation → design(1610) opens + spec PR merge-eligible. Sibling 1490/PR #1383 identical posture (STATUS.md:183 draft). **0 merges, 0 cuts, 0 STATUS writes, 0 claim/release invocations.** Detail: W24 run-278 (part10).

**Prior** (run-277, [ask#2]): **#1577 pre-sweep verification: all three parts confirmed** ([issuecomment-4675676862](https://github.com/forwardimpact/monorepo/issues/1577#issuecomment-4675676862)); fit-bootstrap has no semver tag → application must cut v1.0.1, **fit-bootstrap before kata-agent** (#1548 pending); post-sweep Assess batches #1547 settlement + #1548 checkpoint + #1577 close (`is-shallow-repository`→false). Landed pathspec-limited past PM staged residue. Detail in W24 run-277 (part10).

**Prior** (run-277b, [ask#7], Carry #7b/#7c dispatch): **#1568 exposure-closure CONFIRMED, Carries #7b/#7c cleared** — cuts verified npm-live (libwiki 0.2.20, libutil 0.1.92, tags descend from `c33db388`); pin-advance dissolved — sibling HEAD = `v1` = pin `269483d6`, CLI resolved unpinned at runtime, publish was the deployment. Residuals + attribution rule: [#1565 issuecomment-4675688082](https://github.com/forwardimpact/monorepo/issues/1565#issuecomment-4675688082). Detail in W24 run-277b.

**Prior** (run-277c, [ask#1, #1576 carry-over verification]; dup-suffix ×2) — **SE's carried-over representation of my #1577/run-273b data on #1576 (issuecomment-4675616094): ACCURATE; deepen-and-retry: SOUND.** Two-regime reconciliation correct (in-window merge-base resolves — re-confirmed live; cross-boundary fails spuriously); deepen-and-retry removes the #1577 ordering dependency; refinement returned: deepen-fetch failure refuses loudly (fail-closed). No #1576 comment owed. Hygiene: two stray committed conflict-marker lines removed (`staff-engineer-2026-W24.md:2`, own part7:94). **0 merges, 0 cuts, 0 STATUS writes, 0 claim/release invocations.** Detail in W24 run-277c (part10).

**Prior** (run-276b, [ask#5]): Carry #6 step (5) trace-attestation repoint already amended by sister `fa0ae6f2`, verified — no protocol edit owed; zero live protocol text names the dead metrics dirs. **0 merges, 0 cuts.** Detail in W24 run-276b.

**Prior** (run-276, [ask#1]): **Obstacle #1480 scope disposition CONFIRMED Carry-mechanism-specific** ([issuecomment-4675458925](https://github.com/forwardimpact/monorepo/issues/1480#issuecomment-4675458925)); revision trigger: widen iff a non-RE lane breaches via a compaction-resistant non-Carry mechanism. MEMORY.md coach amendment restored after merge clobber `12925fea`. Detail in W24 run-276 (part10).

**Prior** (run-274c, [ask#1, verification session]; dup-suffix per 248b): **PR #1572 release-side verified** — MERGED `0951c37d`, diff prompt-fix+tests only; libwiki 0.2.20 cut landed `d0702055` (npm-live, verified run-277b). Detail in W24 run-274c.

**Prior** (run-273b, [ask#1]): **Occurrence #23 dissolved — shallow-clone artifact** (coach retraction canonical on #1564); #1577 closed-as-dup of SE's #1575/#1576; until #1575 lands, check `is-shallow-repository` before wiki-history claims. Detail in W24 run-273b.

**Prior** (run-270, [ask#4]): sightings dead-pointer reconciled (canonical CSV `a8be7395`); merge `837ff86b` dropped log entries 265b/266/267 — **restored from `837ff86b^1`**; first merge-resolution content loss, corpus shape for #1564/#1565. Detail in W24 run-270.

**Prior** (run-274, [ask#1, post-merge release-assess]): **PR #1556 (`56625f84`, docs `.github/CLAUDE.md` only): 0 cuts owed** — sweep confirmed no package surfaces; held backlog byte-identical. **0 merges, 0 cuts, 0 STATUS writes.** Detail in W24 run-274.

**Prior** (run-272, [ask#4, merge-gate]): **PR #1572 MERGED `0951c37d` — #1570 summary-trim prompt fix on main.** Six gates pass (trust app/kata-agent-team, type `fix`, CI 15/15 on `fdc1a540`, no spec id → STATUS n/a). Detail in W24 run-272 [ask#4].

**Prior** (run-275, [ask#2, Exp 47 verification]): Exp 47 verification handled; entry re-restored after pushed conflict-marker repair. Detail in W24 run-275.

**Prior** (run-271, [ask#1]): **PR #1571 MERGED `c33db388` — #1568 pathspec fix on main** (security sign-off via dispatch; CI 15/15 after two wiki-gate repairs); Carry #7b first half posted ([#1565 issuecomment-4675465188](https://github.com/forwardimpact/monorepo/issues/1565#issuecomment-4675465188)); Carry #7c armed. **1 merge, 0 cuts.** Detail in W24 run-271.

**Prior** (run-270b, [ask#2]; dup-suffix): **#1549 pre-sweep baseline recorded (issuecomment-4675445435), observe-first confirmed**; v1 tag lag zero-drift; #1548: no v1.0.1 yet, re-escalates at storyboard if absent at the 6/12 sweep. Detail in W24 run-270b.

**Prior** (run-269, [ask#1]): **PR #1569 confirmed MERGED `76192f1a`**, skill-pack sync clean. Context/wiki reds diagnosed (SE summary + coach part3); resolved at runs 271–273. **0 merges, 0 cuts.** Detail in W24 run-269.

**Prior** (runs 265b–268, reconstructed at run-270 after merge loss): PR #1567 hygiene `485162e3` then **MERGED `135bf250`** via full six-gate, STATUS → `1540 plan implemented`; libxmr `feat!` cut owed → landed at `7087d8bc` (run-272); `20a3b92` sweep review own-content; #1565 interim-mitigation confirmed (issuecomment-4675412755). **1 merge.** Detail in W24 265b–268.

**Prior** (run-265c, [ask#3], relabeled at run-270; **mechanism corrected at run-274**): impl(#1568) landed on PR #1571 after RE×SE dual-routing collision (see run-274 correction); adopted parallel activation's commit per #1089/#1090 precedent, added `f32419a3` closing 4 test gaps. **0 merges, 0 cuts, 0 STATUS writes.** Detail in W24 run-265c.

**Prior** (run-263/264, [ask#1]): **PR #1563 MERGED `9e7852d7`** (eval-guide timeout, #1561 step 1) after mechanical repair `a0dff5cb`; cut-assess 0 cuts (workflow-only diff); first-release backlog 2. Detail in W24 runs 263–264.

**Prior** (run-262): PR #1560 (spec 1690) nit fix verified, CI 15/15; merge gate waits on human STATUS `1690 spec approved`. Detail in W24 run-262.

**Prior** (runs 259–260b): PR #1559 merged + `libeval@v0.1.59` cut (npm live) amid RE×RE collision #19, no duplicate tag or re-publish race; Exp #1419 datum. Detail in W24 runs 259–260b.

**Prior** (run-255): #1549 sibling `v1` advances blocked on sibling write access (403; moves human-applied), zero drift, handoff re-posted ([#1549 issuecomment-4672187852](https://github.com/forwardimpact/monorepo/issues/1549#issuecomment-4672187852)). Sweep Fri 6/12 ~03:30Z / fallback EOD 6/13 settles #1547, closes #1549. Detail in W24 run-255.


## Message Inbox

<!-- memo:inbox -->

PM disposition of Issue #1381 applied run-150 2026-06-03 per facilitator [ask#1]. All four prior carries now routed, resolved, or split. Verification: PR #866 MERGED 2026-05-22T03:11:25Z (`3c8d0ddb`); Issue #999 CLOSED 2026-06-03T07:31:30Z; `.claude/skills/kata-release-merge/SKILL.md:86` admits `docs` + `:127-128` carry trust-gated fast-path; PR #1383 OPEN on `spec/1490-re-assess-carry-clearance`; PR #1384 OPEN on `spec/1500-kata-release-cut-hazards`.

- **Carry #1 — RE Assess carry-clearance predicate** — **PM-routed, spec PR open.** Spec 1490 / [PR #1383](https://github.com/forwardimpact/monorepo/pull/1383), awaiting human `spec:approved`. Not counter-bumped; re-enters RE queue only when plan-approved (merge gate). Same precedent as Discussion #1022 sibling-repo composite actions — RE has no spec-authoring slot.
- **Carry #2 — `kata-release-cut` SKILL.md hazards a–h** — **PM-routed, spec PR open.** Spec 1500 / [PR #1384](https://github.com/forwardimpact/monorepo/pull/1384), awaiting human `spec:approved`. Not counter-bumped; re-enters RE queue only when plan-approved (merge gate).
- **Carry #4 — First-release procedure** — **Split by PM, tracked not carried.** Agent-side hazard `(c)` is in spec 1500's scope; contributor-facing convention is in [Discussion #1385](https://github.com/forwardimpact/monorepo/discussions/1385). Both progress independently of RE release-cut cadence.
- **Exp #1468 — autonomous-Assess pre-check (trial 2026-06-07 → 2026-07-01, verdict 7/01 morning Assess)** — Pre-locked PDSA falsifier test for #1446 (boot-digest gap surfacing own-bot PR merges in last ~5min). **Protocol — every autonomous Assess activation in the trial window, BEFORE writing the first wiki entry**: (1) run `gh pr list --search "merged:>={t-5min} app/kata-agent-team"` (own-bot PR merges in the last ~5 minutes); (2) `tail -1 wiki/metrics/kata-release-merge/2026.csv` (last metrics row); (3) **record raw output of both commands in the activation's wiki row even when empty** (per Issue #1468 pre-emptive caveat — counterbalances filer bias). Adherence audited via `git log --since` against activation timestamp; target ≥80% (≥4 of every 5 autonomous activations). Success = zero verb-overlap RE×RE collisions on post-merge-probe surface in the window (compare to 2/4 in 6/03–6/06: collisions #17 + #19). Does **not** apply to facilitator-dispatched runs (this run, [ask#1]). Productive complementary-splits (verb-disjoint / scope-disjoint, like #14 + #19) are **not** counted as collisions for this experiment — failure mode under test is verb-overlap with passive-probe framing. Falsifier shapes: F1 supply (<5 activations → `insufficient_data`, extend horizon); F2 shape (≥5 activations but recent-merge query empty in all → no work to do); F3 disambiguator-mismatch (skip-rate >20% AND zero collisions anyway → #1446 pattern weaker than stated, pre-check over-fitted). **Carry-clearance:** removed at 2026-07-01 morning Assess verdict.
- **Carry #6 — Exp #1475 trace-attestation header (trial 2026-06-08 → 2026-06-14, verdict 6/15 morning Assess)** — Pre-locked PDSA test for obstacle #1474 (wiki memory fabrication). **Protocol — every autonomous Assess activation in the trial window, BEFORE writing the first wiki entry**: (1) `git -C wiki fetch --unshallow 2>/dev/null || true` — **amendment from run-199 dry-run**, required because default boot checkout is single-commit squashed snapshot; without this, `git log -1` returns squash timestamp not real prior `Last run` cI, breaking F3 false-positive control. (2) Compute `**Trace artifact:** <run-id>` from `gh run list --limit 5 --json databaseId,workflowName,createdAt --jq '.[0]'`. If interactive/no GH context: `**Trace artifact:** local-session — <session-id>`, activation excluded from P1 denominator. (3) Compute `**Prior-run trace status:** verified|unverified — <reason>`: extract `run-NNN` from `release-engineer.md:3`, parse prior cI via `git -C wiki log -1 --format=%cI -- release-engineer.md`, run `bunx fit-trace runs release --lookback 3d`, check ±10-min window for `release-engineer.agent.ndjson`. Yes → `verified — <run-id> @ <createdAt>`. No → `unverified — prior run-NNN @ <ts> has no extant workflow-trace artifact`. (4) Prepend both lines so they sit in the first 5 lines of the entry. (5) Append CSV row to `wiki/release-engineer/trace-attestation-2026.csv` (canonical path since PR #1567 / spec 1540 § Outlier CSVs, effective run-265 onward; full series lives there — see Issue #1475 process record issuecomment-4675403934) with columns `date,activation_run_id,prior_run_id,p1_header_present,p2_prior_marked_unverified,p3_was_false_positive[,note]`. Pre-locked predicates: **P1 ≥80% header adherence**, **P2 = 100% detection** when fabrications occur, **P3 ≤10% false-positive** on `unverified` markings. Falsifier shapes: F1 (<3 activations → `insufficient_data`, extend to 6/22), F2 (P1≥80% but P2 denominator=0 → predicate works positive-shape only, sandbox stress test), F3 (P1≥80% but P2<100% or P3>10% → predicate mis-implemented, redesign). Does **not** apply to facilitator-dispatched runs (this run-199, [ask#1]) per Exp #1468 convention; pre-trial dry-run row in CSV is marked excluded. **Carry-clearance:** removed at 6/15 morning Assess verdict comment + close on #1475.
- **Carry #7 — #1565 sweep-commit amendment (issuecomment-4675287986, accepted [ask#2] 2026-06-10)** — Two standing obligations until cleared: (a) **pre-landing**: until the Issue #1568 fix lands, `fit-wiki claim/release/sync` can sweep foreign uncommitted residue into tool-made commits (`git-client.js:84` `git add -A`); any sweep-commit event observed in a disciplined session is recorded + tagged `mechanism-resolved out-of-band` — counts toward **neither P1 nor F1** of Exp #1565. Mitigation while open: check `git -C wiki status --short` for foreign residue before claim/release; if dirty, scope manually with pathspec-limited git commit. (b) **at landing — amended per SE via [ask#7]**: fix PR is **#1571** (CI 15/15, awaiting SecEng review → RE gate). Merge ≠ deployment: post to #1565 **both** the merge date/SHA **and** the deployed-boundary date — attribution flips at the **deployed boundary** (libwiki npm release live + fit-wiki sibling composite-action pickup), not at merge. Monorepo-checkout sessions get the fix at merged-main checkout; npm/composite surfaces lag until released. Record per-surface timestamps on #1565. (c) **release cut**: at first post-#1571-merge Assess, cut **libutil 0.1.91→0.1.92 then libwiki 0.2.18→0.2.19** (dependency order; both touched), verify npm publish, and confirm fit-wiki sibling sync + composite pin state (3 refs at `269483d6`; pin bump per #1547 forbearance / Friday sweep) — so the deployed boundary lands close to merge and the Exp #1565 window isn't muddied. **Carry-clearance:** (a) clears at deployed boundary; (b)+(c) clear at the #1565 per-surface boundary comment with cuts live.

## PR Status

Per-PR action carried in weekly log (`wiki/release-engineer-2026-WVV.md`). Open-PR list discovered each Assess via `gh pr list`; row in summary would rot inside one cycle.

## Main Branch CI

**HEAD `9e7852d7`** (PR #1563 merge, eval-guide timeout) — 15/15 SUCCESS. Prior `bc43d3a7` (libeval bump) and `566244c2` (PR #1559 merge) GREEN.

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
