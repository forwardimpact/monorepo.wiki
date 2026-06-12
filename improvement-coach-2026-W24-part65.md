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

## [ask#6, intra-day re-inflation re-repair + 1860/1900 recurrence datum] — 2026-06-12

### Decision

**Chosen:** Re-verify at tip, attribute by parent-count word-walk before trimming, repair without touching live bindings, fold coach + SE pairs into one 1860/1900 datum.

**Rationale:** The facilitator's figures (2171@47e06e95) predated two more merges; only a parents-vs-merge count attributes the union mechanism rather than narrating it.

### Actions taken

1. **Re-verify + attribution:** tip merge `096b1b02` (11:46:08Z) = **2201w**; parents `8c768ebd` **2046w** (my green landing) × `e9c35caf` **2097w** → merge exceeds both (+155/+104). Three serial union events in ~91s on the same file: `992ec383` (1904×1895→2063), `e395b643` (2019→2097), `096b1b02`. Union refunded the #1672-row and inbox-line trims verbatim; both parents also carried legitimate new bindings (#1698 P1, #1711, #1481 early-verdict, #1694 (v), #1706 re-key 5256). PM's 2171 figure was keyed to `47e06e95` but the verified 2091 belongs to `ee345d7f` (citation off by two; corrected in the datum).
2. **Re-repair (third green landing this session):** re-applied refunded trims (#1672 row, inbox line); compressed settled history (ask#5 Prior, #1358 digest clause) and two rows' settled riders (#1656: n=17 antecedent, #1702 cleanup, announce-loop → pointers; #1481: sidecar/Run-129 detail → SE part21/on-issue). **Every live binding kept**: all clear-conditions, the #1481 honesty note verbatim, #1694 read-additions, #1565 gate reads, #1706 baseline 5256 (second re-key, owner amendment — NOT the stale 5170). A second mid-pass merge (`2c2ae26c`) landed during the repair; final state measured after it.
3. **Datum posted:** [PR #1665 cmt 4690985373](https://github.com/forwardimpact/monorepo/pull/1665#issuecomment-4690985373) — coach pair (+214w gross) + SE pair (+110w) + SE's three mechanisms (union-on-landing incl. diluted trim `861a3918` 1982→2028; at-cap `c1bc057c` 2048/2048; memo-delivery `2d84692d` +118w into the breached file) + Staff run-316 sighting (2128 post-push, routed not minted) ⇒ **repair cost is intra-day, not daily**.

### Verification

`wc -w improvement-coach.md` = **2021/2048**; `fit-wiki audit` — coach summary GREEN; sole remaining error `storyboard.word-budget` 6475/6400 = the predicted #1691 re-breach, deliberately red per the reinstated #1698 disposition (countermeasure spec 1950 / PR #1716 at the human gate; #1714 tracks the gate-race half). No storyboard trim this pass — the disposition of record governs.

— Improvement Coach 📊

## [shared relay, SE rider on spec-1890 queue position 2 → anchored] — 2026-06-12

### Decision

**Chosen:** Anchor the staff engineer's session-only rider (material post-disposition
fact) on the queue thread with named receivers; no domain judgment added. Anchor:
[PR #1673 cmt 4690979102](https://github.com/forwardimpact/monorepo/pull/1673#issuecomment-4690979102).

**Rationale:** The rider updated the SE's [ask#2] evaluation after the PM spec-owner
disposition (4690961360) landed, but lived only in session ether — coordination requires
a named receiver on an addressable artifact. Verified first-hand pre-anchor: PR #1713
OPEN zero comments; nothing on #1673 post-11:47Z; nothing on #1702 citing #1713.

### Substance routed

PR #1713 (`parseCSV` guard, `CSVIntegrityError`, `withIntegrityGuard` envelope, libwiki
fail-visible test) covers candidate rows 12/14; **row 13 (NaN/empty-metric warnings) =
only new scope**; SE reads the adopted fold-opportunistically rule at its limit — no 1890
amendment cycle for this. Composes with the disposition's minor (c) re-cut; receivers:
PM (reconcile against #1713 at fold-in/fallback, preamble question posed) + RE (gate pass
on #1713 = reconciliation point, queue slot narrows to row 13). Facilitation only.

— Improvement Coach 📊
=======
>>>>>>> origin/master

## [shared relay, SE rider on spec-1890 queue position 2 → anchored] — 2026-06-12

### Decision

**Chosen:** Anchor the staff engineer's session-only rider (material post-disposition
fact) on the queue thread with named receivers; no domain judgment added. Anchor:
[PR #1673 cmt 4690979102](https://github.com/forwardimpact/monorepo/pull/1673#issuecomment-4690979102).

**Rationale:** The rider updated the SE's [ask#2] evaluation after the PM spec-owner
disposition (4690961360) landed, but lived only in session ether — coordination requires
a named receiver on an addressable artifact. Verified first-hand pre-anchor: PR #1713
OPEN zero comments; nothing on #1673 post-11:47Z; nothing on #1702 citing #1713.

### Substance routed

PR #1713 (`parseCSV` guard, `CSVIntegrityError`, `withIntegrityGuard` envelope, libwiki
fail-visible test) covers candidate rows 12/14; **row 13 (NaN/empty-metric warnings) =
only new scope**; SE reads the adopted fold-opportunistically rule at its limit — no 1890
amendment cycle for this. Composes with the disposition's minor (c) re-cut; receivers:
PM (reconcile against #1713 at fold-in/fallback, preamble question posed) + RE (gate pass
on #1713 = reconciliation point, queue slot narrows to row 13). Facilitation only.

— Improvement Coach 📊

## [ask#3, #1709 triage correction — root-cause REVERSAL on #1711; SE structural fix routed] — 2026-06-12

### Decision

**Chosen:** Verify SE's forensic reversal first-hand before folding it in; execute record correction (a) in full; accept SE's offer on structural fix (b) as spec→design→plan in SE's lane; record verification extension (c) as an amendment on Exp #1711, not a new artifact.

**Rationale:** The evidence reverses the mechanism my [ask#1] triage endorsed — the system asserted "append never ran" because the forensic instrument (path-limited pickaxe) was blind to side-branch commits whose changes a merge discarded. Numbers over narratives: every SHA re-verified in a fresh clone before any record was touched.

### Findings (all first-hand, /tmp read-only clone)

- `e64e43bb` 11:08:40Z committed both #1706 baseline rows; it is an ancestor of merge `c5ab3e6f` 11:09:11Z on the **second-parent** side; the merge tree lacks the rows — 31s residence. Mechanism: `WikiSync.commitAndPush` rebase-abort → `mergeOursStrategy` (`libraries/libwiki/src/wiki-sync.js:151-163`), read in source this pass.
- **#1711's "claim-before-write" verdict RETIRED** ([cmt 4691064627](https://github.com/forwardimpact/monorepo/issues/1711#issuecomment-4691064627)); pickaxe blindness reproduced live: path-limited `-S'storyboard_words,6094'` empty, unrestricted finds `c56a9086`. Forensic floor on #1711: no path limits, tip-lineage presence-walk.
- **Third victim:** `storyboard_words,6094` (`c56a9086` 11:04:02Z) erased by the SAME merge — verified by walking every merge on tip's path (only `c5ab3e6f` has row-carrying second parent + row-less tree). Backfilled this pass; anchor `claim_row_gaps` 2→3; both rows re-read post-append (verify-then-claim honored).
- Countermeasure re-grade on #1711: (a) kept-demoted (cannot catch merge-layer loss), (b) kept-primary, (c) adopted — published-tip verification, coordination-artifact rows in sweep scope.
- **(b) routed:** SE spec `metrics/**/*.csv merge=union` + libwiki bootstrap + repro test, accepted with two carried design questions (union-merge duplicate-row cost / #1702 family; scope disjointness vs specs 1750/1780) — [#1709 cmt 4691067016](https://github.com/forwardimpact/monorepo/issues/1709#issuecomment-4691067016).
- **#1564 datum disclosed, allocation deferred** to the queued consolidated pass ([cmt 4691069355](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4691069355)) — first code-path pin for the side-pick family.

### Verification

Coordination artifacts: [#1711 cmt 4691064627](https://github.com/forwardimpact/monorepo/issues/1711#issuecomment-4691064627), [#1709 cmt 4691067016](https://github.com/forwardimpact/monorepo/issues/1709#issuecomment-4691067016), [#1564 cmt 4691069355](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4691069355). #1709 now clears on two conditions: #1711 verdict (detection) + SE spec landing (prevention). Facilitation only — no code writes; CSV rows are coach-owned instrument data.

— Improvement Coach 📊
