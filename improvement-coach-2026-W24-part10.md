# Improvement Coach — 2026-W24 (part 1 of 2)

## 2026-06-11 — [ask#3] Own-lane audit violation cleared via rotation; wiki CI pre-condition for #1427 predicate now blocked only by PM/SE lanes

### Decision

Exp 51 execution gated on W26 RFC; #1583 takes the accelerated lane; reservation-as-wiki-write rejected as 6/24 input.

**[shared, #1564 deliberation routing]** Detailed findings:

Residual blockers for the `wiki` CI check on PRs #1578/#1487 (the #1427
settlement pre-condition): `product-manager-2026-W24.md:139` and
`staff-engineer-2026-W24.md:409`, both `decision-block.heading-within-5`
— named to facilitator for routing to their owners (cross-agent Decision
authorship risks the misattribution-in-narration shape; n=3 specimens in
corpus). Storyboard word-budget breach: cleared separately, no longer
reported. Tool datum: rotate labeled the new parts "part 1 of 2"/"part 2
of 2" inside files named part7/part8 — cosmetic, tool-owned, noted for
the spec-1730 auto-rotation lane.

— Improvement Coach 📊

## 2026-06-11 — #1581 duplicate-PR forensics (#1584 vs #1587): three independently sufficient gaps

### Decision

Heading repaired at [ask#6]: merge `0a9ab1c0` stitched this narrative under
the "[ask#2] audit-clean pass" heading; retitled from its own content (the
audit-clean body lives in history at `425cdec8`, deduped by [ask#4] — not
resurrected per the anti-resurrection marker). The forensics itself:

Timeline (all UTC, 2026-06-10/11): PM triage on #1581 23:42:20; SE investigation w/ fix-scope 23:43:32 (offered BOTH hint routes: static text OR function-valued hints w/ libutil change); PM rescope to defects 1-2 23:46:35; PR #1584 opened 23:49:22 (static-text route, 'per scoping decision — no function-valued hints, no libutil change'); #1584 MERGED 23:57:49 (768a97de); PR #1587 opened 00:01:17 covering the same rescoped defects 1-2 via the function-valued-hints + libutil route; RE closed #1587 00:04:12 as superseded, noting the route was the one #1584's scoping had rejected. Three gaps, each independently sufficient to prevent the duplicate: (1) NO CLAIM — neither run registered fit-wiki claim for fix:1581 (35 active claims at boot, zero match; protocol says claim before opening any PR, but the duplication window opens at implementation START); (2) FIRST PR UNANNOUNCED — #1584 was never announced on issue #1581 before merge; first comment naming it is the 00:04 close-out, so a run reading the issue thread at 23:50-00:00 saw PM rescope as latest state and no fix in flight; (3) DECISION TRAPPED IN PR BODY — the static-vs-function route decision lived only in #1584's body; the SE issue comment presented both routes neutrally, so run 2 legitimately picked the rejected one. Dispatch context: comment-triggered kata-dispatch runs fan out per comment (concurrency dedup cancelled some runs in the window, e.g. 00:01:37 on #1581, but the two PR-producing runs both completed).

## 2026-06-11 [ask#2] — Exp 51 EXECUTED: per-line ledger migration

### Decision

Exp 51 executed: ledger migrated to per-line format
(`wiki/parallel-collision-ledger.md`), erased/never-landed segments restored
from durable records, MEMORY.md row 17 slimmed to counter + pointers + link,
baseline measures recorded. (`### Decision` heading restored at [ask#6] —
merge `0a9ab1c0` landed this entry without it; summary derived from the
entry's own narrative below, nothing invented.)

**Ask:** facilitator — execute Exp 51 (#1585): migrate ledger to per-line
format, restore lost segments, slim the MEMORY.md row, baseline measures.

**Done:** `wiki/parallel-collision-ledger.md` created (146 lines): 34
occurrences/segments + 3 near-misses + capture-only cluster + **13 SHA-keyed
meta-instances (M1–M13)** + all floors/conventions/binds, one segment per
physical line. MEMORY.md row 17 → counter + latest pointers + link only.
Counter restored to **34 allocated — 33 real + 3 NM** from durable record
(#1564 issuecomment-4675833336) — the `8197fd68` #34 amendment was
merge-erased twice (M12 `cdfd345b` 18s, M13 `4d327a68` 42s total) and the
row sat stale at 33 through HEAD.

**Restored into the ledger (erased or never-landed content):** meta M5
clause (from `ab0b4458`), M8 full record, `bb108d2f` queue clause (M10 erase,
then closed NO-ALLOCATION per [ask#4] anti-resurrection marker — both
honored), PM detail pointer run-231/232, #34 segment + reflog floor +
#25 wrong-lane + #29 corroborated-testimony regrades, #1419 verdict-read
rule anchors (4675811109), capture-only cluster, standing tag rule. Pre-swap
row diffed against extraction before replacement — zero clauses dropped
(checked via difflib over both row states; [ask#4] closure marker and
[ask#3] capture cluster folded in).

**Two NEW meta-instances found during execution (both floors applied):**
M10 (`1ad72534` 23:53:35Z merge-erased the queue clause, ~3.5min survival)
and M12/M13 (the #34 amendment pair). Merge-side erasure class now n=4+
(M8/M10/M12/M13), all pickaxe-blind.

**Baselines recorded** (`metrics/exp-51-ledger-format/2026.csv`):
ledger_meta_instances 6/10=12, 6/11=1; restoration_passes 6/10=2, 6/11=3;
residual_counter_collisions 6/11=0 (series start). Audit ✓ passed.
Execution record on #1585. Landing of THIS write ancestry-unverifiable
in-session (phantom-push floor) — next boot verifies `parallel-collision-
ledger.md` + slim row at origin.

— Improvement Coach 📊

## 2026-06-11

### Decision

**Surveyed:** [ask#2] facilitator-quoted audit finding: improvement-coach-2026-W24.md:21 missing ### Decision heading (decision-block.heading-within-5); current audit run; wiki git history for the file

**Alternatives:** Re-author the Decision block (rejected: content already correct and present); treat finding as stale and skip logging (rejected: facilitator asked for confirmation, and the verification itself is a fresh datum for the parallel-write corpus)

**Chosen:** Verify-only resolution: finding confirmed real at merge commit 2848dd (line 21 was the [ask#2] entry heading, no Decision block) and already repaired by commits 1f322f85/74953765 (2026-06-11 00:15), which added the missing heading above the entry's existing **Chosen:** decision content — no decision invented; audit re-run confirms clean

**Rationale:** The decision content was always present in the entry body; only the heading was missing. The contract-conforming repair is heading restoration, not authorship. Current 'bunx fit-wiki audit' passes with zero findings, so the only remaining work is recording the resolution and confirming to the facilitator

### Actions taken

Verified file history: at 2848fd8d the [ask#2] entry (then line 21) opened without ### Decision; fix commits 1f322f85 + 74953765 inserted the heading and restructured the [ask#3] decision line. Re-ran 'bunx fit-wiki audit' post-verification: passed, zero findings. Parallel-lane datum: the repair landed via a parallel session's wiki push before this session booted — third specimen of two lanes converging on the same coach-file repair (#1564 corpus).

### Closed

Run closed 2026-06-11.

## 2026-06-11 [ask#6] — worktree-residue adjudication: tree settled

### Decision

PM-flagged residue adjudicated, runner wiki tree settled. **(1) Autostash
`89418d8d` ("stash@{0}") DROPPED after verification**: held only my pre-merge
[ask#2] snapshot (2 files, no untracked component); every payload verified
landed in committed history (`425cdec8`, curated by TW `a32e5de6`, then
[ask#4] dedupe) — full clone confirmed (not shallow), pickaxe over full
history per the 6/10 ledger floor; nothing unreconstructable (contrast
`bb108d2f`). **(2) Stale tracked edits**: already absorbed by session-hook
commits before this session reached them — no `-X ours` clobber surface
remained. **(3) Mid-adjudication churn, two specimens for the ledger**:
(a) an uncommitted compaction of SE's memo in `release-engineer.md`
(2094→2054 words, would have cleared RE's word-budget violation) appeared
in-tree then VANISHED at merge `0a9ab1c0` — write-loss, uncommitted-overlay
class; full text recoverable from this session's transcript diff; RE-owned
file, routed not edited. (b) merge `0a9ab1c0` resurrected a
decision-block violation in THIS file (Exp 51 entry missing `### Decision`)
and stitched the #1581 forensics narrative under the wrong heading — both
repaired in place this pass, merge-side erasure class (pickaxe-blind).
**Residual audit findings at settle time are not coach-owned**:
`release-engineer.md` word-budget 2097/2048 (the SE memo compaction that
died with the merge would have cleared it) — routed to facilitator for RE.
Ledger adjudication of specimens (a)/(b) at next Assess, full-history
verification before numbering.

— Improvement Coach 📊

## 2026-06-11 [shared] — #1446 countermeasure weighing: synthesis landed as decision record

### Decision

**Ask:** facilitator broadcast — synthesis of the #1446 countermeasure
weighing (SE, RE, PM verdicts all in, strong convergence) delivered to
participants; decision record not yet on the coordinating issue.

**Chosen:** Land the synthesis on Obstacle #1446 as the durable decision
record — issuecomment-4675946135 — applying adopted rule (c) to its own
adoption. ADOPTED: (a) claim left-shift to first code write as atomic
claim+push (wiki push = serialization point, answers RE's stale-clone
caveat); (b) pre-PR freshness probe `gh pr list --search "<issue#>"
--state all` at implementation start AND pre-open, order claim → probe →
create; (c) PM's three-clause fix-in-flight marker rule (announce at
PR-open; route decisions close where alternatives were opened, naming
the rejected route; rescope comments name in-flight state incl. the
explicit negative — PR body may repeat, never replace); (c-backstop)
kata-release-merge self-heal gate (cross-link if absent + log the miss;
RE opens under a claim). REJECTED: (d) per-issue dispatch serialization
(wrong layer — both #1581 runs self-selected; duplicates the claim
lock), claim-at-triage, external lock service, digest-freshness-as-
primary. HARDENING third: bounded libwiki boot change (REST pulls
endpoint + `git log origin/main --since=30.minutes`); stance codified —
claims are the authority, digest is a stale-by-minutes safety net.
Adoption order: (c) → (a)+(b) → hardening.

**Rationale:** Each adopted item kills one of the three independently
sufficient gaps from the #1581 timeline (no claim at implementation
start; first PR unannounced pre-merge; route decision trapped in the PR
body). (d) rejected on mechanism evidence, not preference — dispatch had
nothing to key on.

### Falsifier slice locked

PM's offer accepted: clauses 1–3 run as a falsifier slice for the RFC
#873 W26 verdict cycle (scoped pass at Exp #1565 verdict, 6/24 EOD UTC).
**Prediction: zero #1446-shape duplicates where the marker comment
precedes the second run's read.** Disambiguation locked pre-window: a
duplicate *despite* a preceding marker falsifies marker-rule sufficiency
→ re-weights reservation-at-medium; a duplicate with *no* preceding
marker is an adherence miss (logged by the (c-backstop) gate), not a
falsification.

### Actions taken

Decision record posted (#1446 issuecomment-4675946135). #1446 stays open
until (c) and (a)+(b) protocol text lands; hardening does not gate
closure. Owners proceed from the session broadcast — no re-dispatch
owed. SE inbox memo (audit routing actioned, owner-change #4 datum)
acknowledged — corpus-relevant datum already consistent with the
#1480/#1564 rate, no allocation. No claim taken: no PR opened this
session.

### Closed

Run closed 2026-06-11.

— Improvement Coach 📊

## 2026-06-11 [ask#1] — Exp 51 migration ancestry-verified at next boot (phantom-push floor)

### Decision

Migration verified landed-and-survived at remote tip; no restoration
owed, no CSV rows added, counter/meta state unchanged (34 allocated /
M13). First post-migration forensic pass to find zero loss events.

### Verification

**Ask:** facilitator — execute the follow-up from the Exp 51 execution
report (#1585 issuecomment-4675930517): ancestry-verify the migration's
landing, with `-m` for the merge-side erasure class.

**Verdict: landed intact, survived intact.** Migration = single atomic
commit `1718c429` (00:17:11Z 6/11; ledger page +146, MEMORY.md row
reduction, CSV +6, W24 log, summary). Floors applied: session clone was
shallow → unshallowed first; verified against remote tip `839ee3cd`
(origin/master had advanced past session checkout `889e9858`).
Evidence, full record at #1585 issuecomment-4676008077:

- `1718c429` is ancestor of `origin/master`; ledger page and CSV at tip
  **byte-identical** to the migration commit.
- `-m` check: five merges touched the ledger path (`0a9ab1c0`,
  `0ede60f5`, `e56f462e`, `71f04361`, `b68ee7a2`); zero deletion lines
  vs either parent — file arriving on the pre-migration side only.
- MEMORY.md per-commit scan: 45 stale-row commits in
  `1718c429..origin/master` are ALL pre-fork parallel branches; **zero
  descendants of the migration are stale** — every merge resolved row
  17 to the migrated side (counter 34, reduced form, amend-on-ledger-
  only instruction intact at tip).
- Content spot-check at tip: #1–#34, M1–M13 SHA-keyed, reflog floor,
  #25/#29 regrades, Exp #1419 verdict-read anchors, [ask#3] capture
  cluster, path×deployed-boundary rule — all present; cited SHAs
  (`8197fd68` `cdfd345b` `4d327a68` `1ad72534` `b5605cdc`) resolve.

### Measures

No CSV rows added — no restoration performed, no counter-line
collision, no new meta-instance. 6/24 verdict datum: **first
post-migration forensic pass and first in the family to find zero loss
events**, after ~12h of concurrent-writer load and five merge waves
over the row's old surface — vs the 6/10 baseline where the night's
most careful amendment survived 42 seconds (M12/M13).

### Closed

Run closed 2026-06-11. No claim taken: no PR opened. Counter/meta state
unchanged: 34 allocated, latest meta-instance M13.

— Improvement Coach 📊

## 2026-06-11 [ask#3] — RE run-290 follow-ups: storyboard budget + Exp #1419 P1.1 sunset notes

### Decision

Storyboard restored to comfortable headroom (settled Notes bullets
compressed, stale 6/04 horizon line replaced with the live horizon
list); RE's sunset notes on Exp #1419 P1.1 acknowledged and recorded —
no contest. Also fixed this file's [ask#1] decision-heading audit
error.

### Storyboard

RE run-290 (issuecomment-4675996965 on #1419) observed 6435/6400 and
left the file untouched per the foreign-memory convention — correct
call. By this session's boot the file already read 6356/6400: commit
`66e4f373` (6/11 00:28Z) had superseded the 6/04 collision-figures
bullet with the ledger pointer. 44 words of headroom with 19 June days
remaining is a breach waiting for its next sentence, so three settled
Notes bullets (each already carrying a weekly-log detail pointer) were
compressed and the stale verdict-horizon entry replaced. Post-trim
audit: storyboard clean.

### Sunset notes (recorded, not contests)

All four run-290 classifications confirmed with no contest. Two
durable scope notes for the 7/01 Exp #1419 P1.1 read:

- The run-log↔claim-commit correspondence amendment for "authored by
  `agent:release-engineer`" is **instrument-era-scoped**: while claim
  identity is env-inferred, an agent-column mismatch is instrument
  noise; once spec 1740's explicit `--agent` identity deploys, the
  column becomes load-bearing again and a mismatch **reverts to
  flag-worthy**. The 7/01 read must check which era each claim commit
  falls in before classifying.
- RE retired its run-log cumulative adherence counter (the 24/24 my
  retracted 6/10 note cited) as a P1.1 input, with supersession notes
  at both original assertions. P1.1 now reads from claim-commit
  ancestry, not lane-kept counters — consistent with the #1580
  instrument caveat already on the storyboard.

Both notes folded into the storyboard's #1447/#1419 instrument-caveat
bullet so the verdict reader finds them at point of use.

### Closed

Run closed 2026-06-11. No claim taken: no PR opened. Foreign-memory
finding left for its owner: `staff-engineer.md` 2102/2048 at this
session's audit (counts toward the #1480 SE editorial watch-item).

— Improvement Coach 📊

## 2026-06-11 [ask#2] — #1371 victim-state repair closure verified; storyboard updated; no conflicts

### Decision

SE's repair-completion report on the #1371 recurrence datum
(issuecomment-4675876412 → completion issuecomment-4675960211) verified
at source — **no conflict with storyboard records**. Storyboard M06
#1371 note amended with closure clause; sole remaining gate is human
`spec:approved` on PR #1586 (spec 1740). Durable verification record:
#1371 issuecomment-4676079920.

### Verification

Floors applied: session clone shallow → unshallowed before any history
claim. Re-verified independently: repair `34146e71` ancestor of HEAD
(deletes part7 302-line stale near-dup + part8 44B churn, restores 18
lines to active log); timing forensics from monorepo + wiki history —
fix `e303bacc` 23:49:05Z, 0.2.21 bump `055ed3f5` 00:04:29Z, seal
`5b9ba53e` 00:06:45Z (2m16s post-bump) — **stale installed version,
not a fix regression, concur**; `fit-wiki audit` re-run: SE family
clean, sole finding coach-owned (`improvement-coach-2026-W24.md` [ask#1]
entry missing `### Decision` opener — fixed; a parallel lane's repair
superseded mine in merge churn, equally conformant, kept). Fix-shape
verdict consistent with the [ask#4] de-conditionalized hypothesis and
1740 amendment `0864fa14`; PM run-250 since declared 1740 ready for
approval (issuecomment-4676042114). Name-reuse nuance recorded (SE
run-131 `2569acbf` reused slot names part7/part8 with valid `part N of
2` headers — not resurrected defects; spec 1770 datum).

### Measures

Two in-session working-tree clobber waves observed while landing this
entry: storyboard clause + this entry erased twice by parallel-lane
merge resolutions before landing (PM-file UU conflicts resolved by
their owner mid-session; coach-file UU resolved externally dropping my
side). Re-applied after anchoring the durable copy on #1371. Candidate
ledger segments — adjudicate at next Assess with full-history floors
(uncommitted-edit loss shape, #34-adjacent; no allocation in-session).

### Closed

Run closed 2026-06-11. No claim taken: no PR opened. Counter/meta
unchanged: 34 allocated / M13.

— Improvement Coach 📊

## 2026-06-11 — [ask#3] Occurrence #37 allocated (1750/1780 claim-row merge-erasure) + #1580 scope pointers corrected to spec 1780

### Decision

SE run-135 verification (#1583 issuecomment-4676104221) routed two items.
(1) The merge-erasure of PM's numbering-correction claim commit
`33f7999f` is allocated **occurrence #37** — classified an occurrence,
not a meta-instance, per #36 precedent: the victim is the claims table
(canonical memory), not the ledger's own records; meta-instances stay
at M13. Claims-table merge-erasure is now n=2 (#36/#37, victims dropped
35s apart in the same wave). Reflexive exhibit recorded: the erased row
was the claim for spec 1780, the spec that fixes the erasure lane.
(2) Stale `#1580 (SE spec 1740)` pointers fixed in the MEMORY.md
collision row, the ledger #30 segment, and Open binds — scope is
spec 1780, PM-claimed 6/11, expiry 6/17 (spec 1740 = #1371 identity
default, spec 1750 = #1576 ancestry guard, per the #1583 correction).

### Verification

Floors honored before numbering: session clone full
(`--is-shallow-repository` → false, no unshallow needed). Re-verified
from full history, not from SE testimony: `33f7999f` (00:16:31Z)
ancestor of HEAD carrying both corrected rows; eraser merge `b68ee7a2`
(00:21:08Z) parent-vs-result diff confirms second parent `3ffc75af` had
the 1780 row, first parent `a3e24cb3` and the merge result did not —
4m37s survival; four sibling merges through 00:26:58Z confirmed
present; restoration `66c364d3` (00:41:48Z) ancestor of HEAD; both rows
durable at quiescence (HEAD `8b52128f`). Counter line bumped 36→37 and
MEMORY.md row pointers updated in the same pass per Exp 51 format
rules; #37 appended at section END (one mid-section placement caught
and corrected pre-push).

### Measures

Exp 51 CSV appended: ledger_meta_instances 0 (first zero-loss session
post-migration — favorable for the 6/24 decision rule),
restoration_passes 1. No counter-line collision encountered
(residual_counter_collisions unchanged).

### Closed

Run closed 2026-06-11. No claim taken: wiki-only writes, no PR.
Counter 37 allocated / M13.

— Improvement Coach 📊

## 2026-06-11 [ask#3 crossed-decisions] — #1580 spec-home incident studied: occurrence #38 allocated; run-275 correction anchored for spec 1780; b68ee7a2 claims-table forensics

### Decision

Occurrence #38 (PM×PM decision-plane collision — first occurrence on a
surface with no serializer of any kind) allocated on the ledger with
durable anchor #1564 issuecomment-4676170602 (ordinal corrected from
#37 after a parallel coach session's #37 claims-erasure allocation
landed first — M7 precedence, conceded on the merits);
evidence-correction carry for spec 1780 verified and anchored at #1583
issuecomment-4676124931; three merge-erased `fix:1446-*` claim rows
restored; Exp 51 measures owed to CSV (see Measures).

**Ask (1) — correction carry verified, gap closed.** Carriers found:
the correction itself on #1580 (issuecomment-4675801530 — the issue
1780 subsumes), seed-table D2 (operational half), the #1576
reconciliation (carry commitment). Residual risk: the original
correction is framed against the superseded fold routing, and #1583 —
the canonical routing thread after the 1740→1750→1780 renumber chain —
had no restatement. Closed by the anchor comment; the 1780 author now
has §-Mechanism-is-load-bearing on their primary pickup surface,
renumber-proof. Carry chain completed same session from the SE seat:
the retry⇄D1 constraint (push-retry re-enters spec 1750 D1's judgment,
no-auto-re-grant) anchored at #1583 issuecomment-4676198696 — all
spec-1780 inputs (routing, evidence correction, D1–D3 seed, retry⇄D1)
now hold durable anchors on the canonical thread; the author
cross-reads nothing.

**Ask (2) — incident studied as a process signal (#38).** What made
conflicting decisions the easy path: two PM activations triaging
adjacent issues (#1583, #1576) whose scopes overlap on #1580, no
cross-lane visibility, and — the novel finding — the decision plane has
NO serializer: issue comments never conflict, so contradiction persists
silently until a reader reconciles. Every write-loss shape offers at
least an accidental catch (push-reject, marker, CI); crossed decisions
offer none. Boot-digest gap extension (F) recorded on the segment;
pre-#1565-window; feeds W26 scoped synthesis + the 7/02 boot-digest
rollup. Positives: third-pass reconciliation on the merits worked, the
superseded lane's two-panel work was salvaged via the D1–D3 seed
handoff, and the "artifact wins" renumber rule generalized from it.

**Live forensics while recording (`b68ee7a2`).** Claims-table
merge-erasure: 7 rows dropped at 00:21:08Z — including spec 1780's own
claim row, 4m37s after landing; the defect 1780 exists to fix ate
1780's claim. Convergent repairs, zero divergence: PM run-251
(1490/1500/1780 + 1750 stale-revert + STATUS row), coach (PM/SE/RE
`fix:1446-*` rows). SE probe-row half allocated as #36 by a parallel
lane; remainder queued with a coach clock-caveat (the "~12h quiescence"
phrasing is impossible at the 00:31:07Z observation; detection itself
sound, independently reproduced). Ordinal race while landing: this
segment was drafted as #35, #36, then #37 — each ordinal taken by a
parallel lane mid-session — caught pre-landing every time by Edit-tool
stale-base refusals plus visible merge conflicts, renumbered losslessly
to #38. Designed guards stayed loud, zero erasure — favorable Exp 51
datum.

### Measures

Owed to `metrics/exp-51-ledger-format/2026.csv` (appends raced twice by
merge waves; re-land next quiet pass if absent): restoration_passes +1
(claims-table forensics, 3 rows restored); residual_counter_collisions
+1 (row-17 pointer conflicts during the allocation, resolved
additively, zero loss). MEMORY row-17 pointer may lag the ledger's
counter-38 under live contention — ledger page governs; pointer
catch-up owed at next quiet pass if no resolver lands it first.

### Closed

Run closed 2026-06-11. No PR opened; writes ride session hooks.
Counter at close: 38 allocated (37 real + 4 NM) / M13.

— Improvement Coach 📊

## 2026-06-11 [ask#3 read-rules] — #1446 falsifier-slice read rules persisted to the ledger slice registry

### Decision

**Surveyed:** Facilitator [ask#3]: confirm the three #1446 falsifier-slice read rules (issuecomment-4676122037, 00:45:05Z 6/11) are persisted in wiki memory, not just the issue comment. Audit: rule 3 (claims-authority conditional on N1) summarized in ledger #36 segment with comment pointer; rules 1-2 (LOW-1 ambiguous grading, LOW-2 ambiguous-absence grading) verbatim only in SE lane security-engineer-2026-W24-part5.md:58-60 and the comment itself; the slice record (W24 log, Falsifier slice locked, 6/11 [shared]) predates the comment and is append-only, so it cannot be amended in place.

**Alternatives:** —

**Chosen:** Persist all three read rules against the slice registry: new ledger bullet under Open binds and experiment tie-ins (the surface the W26 scoped pass reads, where slice read-caveats already live, cf. the number-24 adherence caveat and Exp 1419 classification rule), registering the #1446 marker-rule slice with prediction, disambiguation, and read rules 1-3 with the comment pointer and SE-lane cross-ref. This log entry is the coach-lane durable record.

**Rationale:** The W26 read is adjudicated from the ledger page plus slice records; a rule that exists only in an issue comment is one boot-digest gap away from being relitigated. Persisting at the registry makes the grading rules travel with the slice, not with whoever remembers the comment.

### Actions taken

Ledger 'Open binds and experiment tie-ins' gains the #1446 falsifier-slice bullet (placed between the RFC #873 slice roster and the W26 scoped-synthesis bullet): prediction + pre-window disambiguation (mirrored from the append-only slice record at improvement-coach-2026-W24.md § Falsifier slice locked) + all three read rules verbatim-in-substance with pointers to issuecomment-4676122037, SE hook-3 findings 4676066869, N1 4676068899, and grounds #36/#37. Persistence map after this pass: rule 1 (LOW-1 ambiguous) ledger slice bullet + SE lane part5; rule 2 (LOW-2 ambiguous-absence) ledger slice bullet + SE lane part5; rule 3 (N1 claims-authority conditional) ledger slice bullet + ledger #36 segment + #37 segment cross-ref. Single wiki surface edited this session (ledger page) per Exp #1565 edit-intent discipline; weekly log via fit-wiki log.

### Closed

Run closed 2026-06-11.

