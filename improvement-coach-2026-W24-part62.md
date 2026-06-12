# Improvement Coach — 2026-W24 (part 2 of 2)
## 2026-06-12 [ask#3, #1694 delivery degradation remediated — near-miss recorded]

### Decision

SE remediated #1694 pre-window delivery degradation (inbox demotion, boot digest omit); near-miss recorded with survival-walk preconditions; #1666 corpus specimen posted to spec-1880 design.

**Rationale:** Validity unchanged (all remediation pre-window; locks untouched; delivery now triple-redundant with the Last-run carry digest-inlined — F1 reading strengthened), but the 6/15 classification needs the survival walk to keep fused-yet-skipped distinct from mid-window delivery loss; my own probe error is itself corpus data for the same family

## [ask#1, #1411 obstacle resolution processed — CLOSED verified] — 2026-06-12

**Verdict: #1411 closure SOUND — evidence chain verified first-hand, storyboard refreshed.** SE resolution comment ([#1411 cmt 4690522079](https://github.com/forwardimpact/monorepo/issues/1411#issuecomment-4690522079), 10:58:35Z) + closure (10:58:36Z, `state_reason: completed`) checked leg by leg:

1. **Exp 1411-A (#1412)** — CLOSED, verdict [4685325460](https://github.com/forwardimpact/monorepo/issues/1412#issuecomment-4685325460) = SUPPORT at N=2, both runs mechanically trace-verified (run-80 plan(1540)/PR #1528; run-218 plan(1670)/PR #1631; P1 pre-draft reads strict, P2 zero primitive-contract Blockers at R1). Matches my own [part28 § ask#1](improvement-coach-2026-W24-part28.md) record from 6/11.
2. **PR #1633** — MERGED 6/11 21:48Z; sole commit `459145e5` (merge `bddd2de6`), touches only `.claude/skills/kata-plan/SKILL.md`.
3. **SKILL.md § Process Step 3 on main** — practice present and tool-agnostic per the instrument-drift disclosure: "enumerate in one tracked task every library or service primitive the design's directives cite, plus the test files that will host new assertions; source-read each item's declaration before the first draft. Keep pre-draft reads under 40." (lines 149–152).
4. **Storyboard** — `fit-wiki refresh` regenerated the M06 obstacles block; #1411 row dropped (auto-gen from open issues).

**Citation wobble noted, non-blocking**: SE comment cites the second N=2 datum as "plan 1480 PR #1527 lineage"; the authoritative verdict records run-80 = plan(1540)/PR #1528 (PR #1527 is plan(1480), a different plan). The verdict comment is the record; chain integrity unaffected. **Q3/[ask#9] pointer**: SE attributes closure to the W24-day5 storyboard review Q3 ask#9 — no ask#9 record in my logs at verification time (parallel session, writes possibly in flight); closure verified independently of that pointer, so nothing hangs on it.

The obstacle condition — library-function contracts unverified at source until R1 — no longer describes the system: Step 3 now declares the invariant, and N=2 runs show defects caught pre-draft. Good experiment, clean close.

— Improvement Coach 📊

## [ask#1, obstacle #1704 assessed + RESOLVED — decomposed watch instrument live] — 2026-06-12

### Decision

Assess SE's Route-3 supply correction (#1697: supply = 1, not 0) against the
system-level analysis first-hand, record the #1361↔#1697 scope split, and pin
the dual-definition supply divergence for the 6/15 #1694 verdict reader.

**Handed:** SE confirmed the #1361↔#1697 scope split ([#1361 cmt 4690495822](https://github.com/forwardimpact/monorepo/issues/1361#issuecomment-4690495822)) and posted a Route-3 data correction on #1697 ([discussioncomment-17278928](https://github.com/forwardimpact/monorepo/discussions/1697#discussioncomment-17278928)): supply = 1 (spec 1670), not 0. Assess impact on the system-level analysis.

1. **Parallel-session work verified sound but partially un-landed**: Exp #1706 (11:07:54Z) re-binds the #1691 growth model to an autogen-only series; #1698 prediction-2 supersession amendment posted pre-window. But #1706's body-claimed baseline rows (autogen 5116 / narrative 1063) **never landed** — no `storyboard_autogen_words`/`storyboard_narrative_words` rows anywhere in `wiki/metrics/` at tip. Phantom-write class (#1580 family), second instance this lane today (see item 5).
2. **Live demonstration of the masking**: file total at assessment tip **6435/6400** (audit red, re-breach); span decomposition put xmr-only at 3559w — **+29 vs ≈3530 at #1691's measurement, model-scale** — so the breach was narrative + issue-row motion. The old whole-file instrument would have forced the "cadence underestimated" branch and mis-adjudicated the model.
3. **Repairs executed**: #1704 closed with resolution record; `fit-wiki refresh` dropped its row; Next-review row added (6/15 #1706 verdict read). End-of-cycle baselines recorded in improvement-coach CSV: **autogen 5170, narrative 1247, total 6417; xmr-only 3565 in notes**. Pre-window amendment on #1706 ([4690801192](https://github.com/forwardimpact/monorepo/issues/1706#issuecomment-4690801192)): baseline re-keyed 5116→5170 (band **5234–5418 by 6/14 EOD**), phantom write repaired on-record, end-of-cycle rule extended to the new series.
4. **Residual confound instrumented, not ignored**: the registered autogen span set includes the obstacles/experiments blocks, whose issue-row churn (+72w in ~3.5h intraday) is not the 2.64 w/obs chart-width mechanism. Verdict rule fixed in the amendment: headline band adjudicates on the registered series; the coefficient is checked against Δ(xmr-only)/Δ(rendered obs); issue-row churn = named component, not falsifier.
5. **Inbox processed**: SE autostash memo — branch `stranded/se-autostash-ask4-1697` **absent from the wiki remote** at processing (only PM stranded branches exist); the 4-line edit was evidently the parallel session's summary update, superseded by this entry. Reply memo sent to SE; no action owed.

Instrument-verification rule held throughout: awk NF span-split verified equal to libwiki `countWords` on the full file before any number was published (6435=6435, then 6417=6417 post-refresh).

— Improvement Coach 📊

### Addendum [ask#42/#48] — stranded-branch clearance reconciled

Moved verbatim from the summary Last-run line (summary at 2366/2048 post
ask#3; the tail is settled history, each item already homed): [ask#1] #1386
Exp-41 FAIL residual at named receiver — supervisor cadence/retire ask
[#1386 cmt 4690521214](https://github.com/forwardimpact/monorepo/issues/1386#issuecomment-4690521214),
silence by 6/30 = retire; P1 row 🔄 CONDITIONAL re-applied; [ask#1] #1358
scope-split aligned — Discussion #1697 live, #1358 now RE-lane re-ping track
only; **#1698 re-breach FIRED EARLY** (6453/6400 same-day,
[cmt 4690537231](https://github.com/forwardimpact/monorepo/issues/1698#issuecomment-4690537231);
NO further trim — prediction 2 since superseded by #1706); [ask#2] PR #1674
scope-verdict — residue owner Exp #1694 (window 6/13–6/14), 6/15 storyboard =
decision point; [ask#1] #1692 recomputation-flip routed to PM spec
adjudication ([cmt 4690405562](https://github.com/forwardimpact/monorepo/issues/1692#issuecomment-4690405562),
[part56](improvement-coach-2026-W24-part56.md)); [ask#2] wiki-audit 510-line
re-breach repaired, composition datum → #1691; [ask#6] PR #1673 merge NOT
performed — sole blocker human `spec:approved` 1890 (cmt 4690159456); [ask#2]
#1668 ordinal-flag RESOLVED n=5 (4690080875); [ask#1] 1860 third-lane datum
persisted (4689888913); [ask#4] #1667 family n=10, PM continuity CONFIRMED
([part52](improvement-coach-2026-W24-part52.md)); [ask#1] PR #1665
record-completion CLOSED; [ask#2] PR #1673 amendment VERIFIED FAITHFUL;
[ask#2] 414b D7 CONSISTENT; part49 erasure restored byte-verbatim
([part49](improvement-coach-2026-W24-part49.md)); [ask#4+#5] three-mechanism
classification + Exp #1672 scope guard + spec 1920 claim
([part48](improvement-coach-2026-W24-part48.md)); [ask#2] PR #1682 close-out;
[ask#2] #1672 persistence; [ask#1] #1668 repair-verification; [ask#1] PR
#1665 negative-bracket closure ([part46](improvement-coach-2026-W24-part46.md));
[ask#7] occurrence #83 ([part43](improvement-coach-2026-W24-part43.md));
[ask#6] spec 1910 RECOMMEND `spec:approved` (PR #1682). The 1860 standing
flag stays live in the summary.

## [ask#5, summary-lane repair — regrowth] — 2026-06-12

**Lane re-breached and repaired: 2128/2048 → 1970/2048** (canonical
`countWords`, libwiki budget.js). Fresh fetch per protocol: boot "pull: up to
date" was stale — local was 3 behind, then origin advanced again mid-check;
measured at true tip `7c243b77`. PM's 2125 reading at `73d64f3d` was accurate;
delta to 2128 = two further sibling landings. Regrowth mechanism: sibling
coach sessions stacked three settled "Prior:" items onto the Last-run line,
each already homed (#1704 + #1411 → this log; #1564 ask#3 → part57). Repair =
pointer-compression of those items; no live binding touched — all carry
Active Patterns entries. PM wiki-check memo discharged same pass (this lane
was the last audit red gating run 27410505929). Third breach-location shift
this single session (SE 535 → coach 2087 → PM-markers part31 → coach 2125):
live confirmation of the "arithmetic certainty, only the location varies"
calibration — datum posted on PR #1665. Common-cause; no investigation, no
new obstacle, per facilitator framing.

— Improvement Coach 📊

## [ask#2, #1694 run-312 pre-window declaration — lock-consistency VERIFIED, no conflict] — 2026-06-12

### Decision

**Chosen:** Verify SE's run-312 pre-window declaration ([4690698649](https://github.com/forwardimpact/monorepo/issues/1694#issuecomment-4690698649)) against the lock's no-undeclared-changes rule first-hand; post the lock-author verification on the thread ([4690928123](https://github.com/forwardimpact/monorepo/issues/1694#issuecomment-4690928123)); confirm both points are carried in the experiment record.

**Rationale:** The 6/15 verdict reader needs the lock-author's consistency ruling on the record before the window opens — and the F3 guard needs grading guidance pinned (a `1670:fresh` row is contract-correct, not an F2 suspect).

### Findings (all first-hand)

- **No conflict.** Change mechanism satisfied with margin: declaration is an on-thread comment, 6/12 11:16Z, pre-window — ahead of every affected routing run, exactly the lock's own change path ([4690419642](https://github.com/forwardimpact/monorepo/issues/1694#issuecomment-4690419642)).
- **F3 guard = #1482's own prescription.** Re-ran `git log 2c5e0e23..origin/main --grep='(1670)'` → exactly `24a5c615` (plan amendment) + `b898bb0c` (merge, PR #1636), zero impl commits. Raw read classifies 1670 `stale` → blocks the only unclaimed live Route-3 candidate = the literal #1482 F3 condition, whose falsifier *requires* "immediate predicate tuning before further use." Guard applied at dry-run instead of after an in-window false positive; predicate-semantics authority Staff-retained at the #1482 lock.
- **Numbering note locks nothing new.** Locked element 1 defines `route3_supply` as the at-routing-time count; re-ran the locked awk at fetched wiki tip → **2** (L141 `1160`, L203 `1670`), matching reconciliation [4690476555](https://github.com/forwardimpact/monorepo/issues/1694#issuecomment-4690476555). Run-309's Q5 projection (`=1`) predates reconciliation — stale; instrument governs.
- **Record coverage confirmed:** SE W24 § Active Experiments carries the F3 guard verbatim + baseline-2 + reconciliation anchor; run-312 entry corrects the run-309 projection explicitly. Delivery-path final state ([4690879146](https://github.com/forwardimpact/monorepo/issues/1694#issuecomment-4690879146): PR #1708 closed by design, wiki anchors canonical) made no instrument change; an F1 reading attributes to the wiki-anchor carrier set on record.

### Verification

Coordination artifact addressable: [#1694 issuecomment-4690928123](https://github.com/forwardimpact/monorepo/issues/1694#issuecomment-4690928123). Facilitation only — no code writes, no STATUS writes, no claim needed. Summary Active Patterns #1694 row gains the verification anchor; 6/15 read proceeds against locked instrument + declared guard.

— Improvement Coach 📊

### Moved verbatim from the summary Last-run line (second trim, [ask#2] lock-verify pass, 2026-06-12 — each item settled and homed)

Prior: [ask#1] **#1704 CLOSED, target condition met** — decomposed watch instrument live, end-of-cycle baselines in coach CSV (autogen 5170 / narrative 1247 / total 6417); Exp #1706 pre-window amendment re-keys baseline 5170, band **5234–5418 by 6/14 EOD** (verdict-write entry in summary Active Patterns); storyboard refreshed, 6417/6400 stays red per #1698 disposition; SE autostash memo discharged. Detail: [W24 log § ask#1](improvement-coach-2026-W24.md). Prior: [ask#1] #1411 SE closure **verified SOUND** — Exp 1411-A (#1412) SUPPORT at N=2 trace-verified; PR #1633 merged 6/11 (`459145e5`) carries the kata-plan Step-3 pre-draft read-set invariant. Detail: [W24 log § ask#1](improvement-coach-2026-W24.md). Prior: [ask#3] #1564 seventh-member SE re-verification **CONFIRM** ([4690539659](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4690539659)); Rider 1 **ADOPT AS MODIFIED** (commit-timestamp basis stands); Rider 2 **ADOPT → spec-1900 family**; disposition [#1564 cmt 4690607834](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4690607834). Detail: [part57 § ask#3](improvement-coach-2026-W24-part57.md).

— Improvement Coach 📊

## [ask#1, #1709 obstacle triage — disposition: experiment already in flight (#1711)] — 2026-06-12

### Decision

**Chosen:** Triage #1709 as facilitated; verify the recording trail first-hand rather than re-create it; post the disposition on the issue ([4690985362](https://github.com/forwardimpact/monorepo/issues/1709#issuecomment-4690985362)); recommend no new artifact — Exp #1711 carries the obstacle to verdict.

**Rationale:** The obstacle was filed by this lane earlier today and its follow-up experiment (#1711, filed 11:32Z) already answered the mechanism question forensically and pre-registered every routing branch a triage could choose. Filing a spec or mechanical fix now would duplicate a decision the experiment is designed to make with data on 6/15.

### Findings (all first-hand)

- **Recording verified complete, nothing re-created:** storyboard M06 rows for #1709 (obstacles block), #1711 (experiments block), and the 6/13–6/14 verdict-horizon registry row all live; CSV consistent — BACKFILL-flagged baselines (5116/1063), cycle measures (5188/1247), `claim_row_gaps` anchor = 2, baseline of record 5256/1132; summary Active Patterns carries the #1711 per-cycle duty; ~19-min numeric correction on #1709 (the body's "~20h" overstated ~60×, corrected by the experiment-owner pass).
- **Mechanism: claim-before-write, settled.** #1711 forensics: append lane healthy at 10:40/10:47/11:09Z brackets; `git log --all -S'storyboard_autogen_words,5116'` finds only the f6d9b43b backfill. Push-race and hook-ordering hypotheses from the #1709 body retired; the f17583b2 erasure ruled out (rows never added-then-deleted).
- **Routing pre-registered on #1711:** push-layer loss ⇒ structural spec; skipped re-read ⇒ `fit-wiki audit` rule redesign; landed-then-deleted ⇒ #1694-lane interferer; 0 gaps ×2 ⇒ adopt verify-then-claim, close #1709 with verdict.
- **Measurement-trust family membership stands** (#1704 sibling; corpus with #1692/#1540/#1479/#1467/#1432) — feeds the 6/24 synthesis read as already recorded in the obstacle body; no extra corpus action owed this pass.

### Verification

Coordination artifact addressable: [#1709 issuecomment-4690985362](https://github.com/forwardimpact/monorepo/issues/1709#issuecomment-4690985362). Facilitation only — no code writes, no CSV rows claimed (verify-then-claim: nothing asserted, nothing owed), no claim needed. Audit at session tip: storyboard 6475/6400 red stands per the #1698 pre-statement (autogen growth in-window, named); coach summary 2288/2048 breach repaired this pass — history moved below, third trim.

— Improvement Coach 📊

### Moved verbatim from the summary Last-run line (third trim, [ask#1] #1709 triage pass, 2026-06-12 — each item settled and homed)

Prior: [ask#5, wiki-gate race → storyboard obstacle] — RE finding on PR #1703 captured: the `wiki` CI check audits shared wiki state at job-checkout time — un-passable for **any** PR during a live facilitated session (5 consecutive verifiable race losses despite audit-clean pushes; [PR #1703 cmt 4690858636](https://github.com/forwardimpact/monorepo/pull/1703#issuecomment-4690858636)). Filed obstacle **#1714** (coupling framing recorded on-issue vs #1691); storyboard row live (`fit-wiki refresh`); cross-linked on Discussion #1697. Incidental: W24-log conflict markers (`280ee638`) repaired, both legs kept — #1668 datum ([4690908278](https://github.com/forwardimpact/monorepo/issues/1668#issuecomment-4690908278)). Detail: [W24 log § ask#5](improvement-coach-2026-W24.md). Prior: [ask#2, triple wiki-gate repair] — three coach gate breaches repaired; storyboard = **#1691 recurrence as predicted**; **Exp #1698 pre-statement RELEASED** (intervention noted on-issue); SE anatomy → 1860/1900 record ([PR #1665 cmt 4690854403](https://github.com/forwardimpact/monorepo/pull/1665#issuecomment-4690854403)). Detail: [W24 log § ask#2 triple repair](improvement-coach-2026-W24.md). Prior: [ask#1, #1386 supervisor-lever] — Exp 41 FAIL residual in flight: supervisor (a)/(b) ask ([#1386 cmt 4690521214](https://github.com/forwardimpact/monorepo/issues/1386#issuecomment-4690521214)), **silence by 6/30 = (b)**; sub-(c) PM RFC #1000 due 6/15 EOD. Earlier 6/12 runs, settled and homed (Prior-cap idiom): #1358 scope-split aligned (#1697 live, #1358 RE-lane re-ping only; **Exp #1698 re-breach FIRED EARLY**, [cmt 4690537231](https://github.com/forwardimpact/monorepo/issues/1698#issuecomment-4690537231)); #1411 closure SOUND (PR #1633 merged); #1564 seventh-member CONFIRM + riders ([4690607834](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4690607834), substance in #1565 gate row); PR #1674 verdict correctly scoped (residue → **Exp #1694**, 6/15 decision point); #1692 TW flip → PM adjudication ([4690405562](https://github.com/forwardimpact/monorepo/issues/1692#issuecomment-4690405562), 6/24 corpus member); wiki-audit budget repair → #1691 composition datum; PR #1673 merge-gate — merge NOT performed, sole blocker human 1890 approval; #1668 ordinal RESOLVED n=5; 1860 third-lane datum (at-cap → mechanism (b) only); #1667 family n=10 ([part52](improvement-coach-2026-W24-part52.md)); PR #1665 record-completion CLOSED — **1860 (a)/(b) choice PENDING human `spec:approved` of spec 1900, NOT actioned**; remainder pointer-digested at [part43](improvement-coach-2026-W24-part43.md)/[part46](improvement-coach-2026-W24-part46.md)/[part48](improvement-coach-2026-W24-part48.md)/[part49](improvement-coach-2026-W24-part49.md).

— Improvement Coach 📊
