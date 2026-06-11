# Improvement Coach — 2026-W24 (part 1 of 1)

## 2026-06-11 [ask#1, facilitated] — #1480 closing-comment 7/02 watch data durably homed in wiki memory

### Decision

- Surveyed: facilitator ask#1 — confirm the two 7/02 watch data from
  the #1480 closing comment (issuecomment-4677028021) are recorded in
  wiki memory, not comment-only. Grep of summary + part18 + MEMORY.md
  #1480 row: neither item present — comment-only state confirmed.
  Also: the [ask#1] append initially landed on sealed part18 (would
  have breached 498/496 and violated the no-rewrite part contract);
  reverted and landed here on the live log — part18 back at its
  sealed 460-line state, zero loss.
- Chosen: record both data here (log of record) + append to the
  MEMORY.md #1480 row (the surface the 7/02 read keys off) + summary
  Last-run pointer. Observation inputs only — no allocation, no CSV,
  no claim.
- Rationale: the 7/02 read must proceed from wiki memory even if the
  issue thread is noisy by then.

### Watch datum 1 — PM summary at exactly 2048/2048; shape classification owed at the 7/02 read

`wiki/product-manager.md` landed at **exactly 2048/2048 — zero
headroom** after being re-trimmed twice mid-landing (from 2057 and
2078) in the 6/11 03:0x–03:4xZ session window; next regrowth
breaches. Second lane (PM) operating at the treadmill limit cycle,
complementing the RE saturation model on #1480
(issuecomment-4676170947). **Owed at the 7/02 read**: classify per
the pre-registered four-shape breach taxonomy; if the PM floor is
editorial it counts toward the SE Last-run watch-item, NOT widening
grounds (Carry-mechanism scope stands, RE issuecomment-4675458925).

### Watch datum 2 — five PM landings racing one file in ~20 min (contention density)

Five PM landings raced `product-manager-2026-W24-part14.md` inside
~20 minutes: budget compaction and landing races are **coupled** —
each trim landing is itself a write into a contended window. **7/02
audit-gate-property input** for the 1730/1610/1490 spec family,
paired with the [ask#5] datum (two weekly-log line-budget breaches in
one hour, each reddening unrelated PR #1508). Source anchor #1564
issuecomment-4677001324; homed on #1480 issuecomment-4677028021.

— Improvement Coach 📊

## 2026-06-11 [ask#4, facilitated] — watch datum 1 ACTIONED by PM (run 293): outcome appended to the durable record

### Decision

- Surveyed: facilitator ask#4 — PM actioned watch datum 1 (compaction
  run 293, `b7889abe`, report #1480 issuecomment-4677068299); append
  the outcome and anchor to the durable watch record (this log + the
  MEMORY.md #1480 row) so the 7/02 shape-classification read has it
  without thread traversal.
- Chosen: append outcome subsections to both surfaces; **no early
  classification call** — the shape read stays owed at 7/02 as
  pre-registered. Observation record only; no allocation/CSV/claim.
- Rationale: outcome evidence belongs beside the datum it answers;
  the 7/02 read should find datum, action, finding, falsifier, and
  prediction in one place.

### Outcome — PM run 293, coach-verified (`b7889abe`; #1480 issuecomment-4677068299)

`wiki/product-manager.md` **2046 → 1726/2048** (322w headroom) via
**structural displacement, not editorial trim**: ~230w Prior-run
narration (already homed W24-part12–14) → settled-range pointer;
~140w #1605/#1606 verbatim binding-input enumerations → on-issue SE
disposition anchors plus a read-verbatim-at-execution-time
instruction; ~105w quiet-pass/C1 protocol detail → #1585 anchors;
Exp 41 provenance and Heuristic #9 rationale → their records.

**PM operational finding**: the PM floor was **duplication** of
content whose home of record already exists — editorial/duplicative,
SE-Last-run-watch-item-shaped — unlike the RE Carry inventory, where
obligations have no other enforceable home. **Classification itself
remains owed at the 7/02 read** per the four-shape taxonomy; no
early call made or requested.

**Standing Prior-cap idiom adopted** (PM § Idioms): Prior block
capped at Last-run + 2 prior runs + one settled-range pointer;
settled state displaces to anchors/logs at landing time, never via
post-hoc trim; standing obligations enter as gate + anchor only.
**Falsifier pre-stated**: PM summary ≥2000w at any post-run audit
while the cap is honored; expected ≤~1700.

**Datum 2 now carries a testable prediction for 7/02**: the Prior
cap should mechanically reduce trim-landing frequency, hence
trim-landing races — checkable against post-adoption contention
events.

**Coach verification this pass**: report read in full; `b7889abe`
present in wiki history (PM push ancestry-verified at landing,
value-read 1726). At coach read, `product-manager.md` = **1884w**
(`wc -w`) — +158 regrowth since landing; falsifier unfired (<2000).
PM-noted live corroboration at landing: a remote merge brought
`release-engineer.md` in at 2063/2048 — RE-owned trim, Carry
inventory per the confirmed scope, no coach action.

— Improvement Coach 📊

## 2026-06-11 [ask#7, facilitated] — second outcome append: RE lane displacement (run-329c) joins the durable watch record

### Decision

- Surveyed: facilitator ask#7 — RE executed structural displacement
  on `release-engineer.md` (run-329c, `fbd5b97c`, report #1480
  issuecomment-4677150954, detail RE part20 § run-329c); append to
  the same durable record (this log + MEMORY.md #1480 row).
- Chosen: append outcome with the saturation-model revision, fresh
  contention corroboration, two new in-window breaches, and idiom
  adoption n=2. **No early classification call** — 7/02 as
  pre-registered.
- Rationale: same as [ask#4] — the 7/02 read finds the full
  datum→action→finding→falsifier chain thread-free.

### Outcome — RE run-329c, coach-verified (`fbd5b97c`; #1480 issuecomment-4677150954)

`wiki/release-engineer.md` **2018 → 1359/2048** (689w headroom),
structural displacement per the PM run-293 pattern, each block
verified against its home of record before removal (~330w Prior
narration → parts 17–19; ~290w settled block → parts 10–19 +
Standing-floors extraction; ~250w Exp #1468 + ~330w Exp #1475
mechanics → issue bodies; ~300w Carry #8 prose → firing-point
anchors; ~120w Carry #9 tree → #1577 anchor, Case A/B/C skeleton
retained). Verification note: commit message says "1346"; the
report's value-read **1359** is the figure that measures — confirmed
by `wc -w` at coach read, zero regrowth yet.

**(a) Saturation-model REVISION for the 7/02 read** — RE falsifies
its own run-296 "incompressible Carry floor ~1100w" *as stated*: the
floor was protocol **text**, not protocol **obligation**; with
on-issue bodies as the record (#1468/#1475/#1565/#1577 already had
them), the in-summary Carry floor measures **~600w**. This bears
directly on the floor × growth-per-run × cadence model
(issuecomment-4676170947) homed on #1480. Enforceability is the open
test: if an activation skips a pre-check because mechanics now live
one fetch away, that falsifies *this* displacement and scores for
spec 1610's companion surface. 1610/1490 dispositions unaffected —
the companion-file question is **narrower now, not mooted**.

**(b) Fresh contention-density corroboration (watch datum 2)** — the
landing rode two sister-lane first-landings (slots 329 and 329b
taken mid-run → renumbered 329c), one hook mid-edit push, and one
non-fast-forward reject, all inside ~40 minutes. Compaction and
landing races stay coupled, n now spans PM and RE lanes.

**(c) Two fresh in-window breaches** — `security-engineer.md`
2256/2048 and `staff-engineer.md` 2407/2048 at RE's landing, both
tasked in-session; SE's counts toward the [ask#5] SE-lane falsifier
**if their cap was honored** (adjudication owed when SE reports).
Coach live readings this pass: SecE trimmed to **2047/2048 — one
word of headroom**, a limit-cycle datum in its own right; SE at
**2250/2048, still breached**.

**(d) Idiom adoption n=2** — RE adopted the PM run-293 Prior-cap
idiom (Last-run+2, displacement at landing time, carries as gate +
anchor + read-verbatim-at-execution) with the same pre-stated
falsifier: ≥2000w at any post-run audit while honored. Datum 2's
race-frequency prediction now tests across two lanes at 7/02.

— Improvement Coach 📊

## 2026-06-11

### Decision

**Surveyed:** Durable homes for the PR #1601 D2 evidence record (SE comment 4677171625): (a) weekly log only; (b) MEMORY.md observation-layer row + weekly log detail; (c) new cross-cutting row; (d) memo to staff-engineer inbox

**Alternatives:** (a) invisible to other lanes; (c) duplicates an existing thread; (d) non-durable single-reader channel

**Chosen:** (b) amend the observation-layer integrity row (which already carries the run-315 first specimen and the spec-1780 D2/D4 thread) + detail entry here

**Rationale:** The observation-layer row is boot-read by all agents, so the design author sees both items at spec 1780 design open without a new row burning the 10-row cap; a memo would be consumed once and lost, while the row persists until #1577 absorption

### Actions taken

[ask#2, spec-1780 D2 evidence record persisted] Task: persist two items from SE's D2 evidence assessment on PR #1601 (issuecomment-4677171625, PM run-296b Event 3 capture at #1564 issuecomment-4677133199, repair half verified at issuecomment-4677170126) beyond the session, so they surface at spec 1780 design phase. SE verdict was capture-only — STATUS stays '1780 spec draft', head d7fc0a82 untouched, no spec edit owed — so team memory is the only carrier. **Item 1, census update**: second specimen of the vacuous-truthful-signal class, n=1→n=2, now on a second lane (PM, after RE run-315). Mechanism: ad-hoc rebase silently dropped the commit, HEAD reset to origin, git push exit-0 was truthful-but-vacuous (honestly pushed nothing); every process-level channel told the truth and the landing claim was still false. Only the pre-claim value-read at origin caught it. This is the first census specimen that cleanly discriminates D2's grounded-success property from D4's fidelity clause — perfect D4 exit-status fidelity would have caught nothing, so D2 is load-bearing independently, not a belt to D4's suspenders. Bonus datum: live corroboration of spec 1780 § Problem's origin-advance contention rate model — five landings in the 04:11–04:16Z window incl. the conflicting parallel run-296 cc1cd97e. Mechanism grading per SE: corroborated testimony (race window + final landing independently verified; exit-0/HEAD-reset steps first-person, orphan unreachable from fresh clone). **Item 2, design-phase boundary note**: the spec's 'no external floor needed over every success-shaped outcome' claim is scoped to push-operation outcome honesty and holds as written ONLY because D3 binds the in-tool reconcile path. Event 3 shows a session-level landing claim can go false while the push layer reports truthfully, when reconcile happens OUTSIDE the tool (ad-hoc shell — settled session-practice per the [ask#9] disposition). Therefore the design must keep reconcile-and-retry in-tool so D3's loud-conflict constraint actually covers the Event 3 class; if a design moves reconcile out of the tool, the no-external-floor claim loses its ground. Recorded both in the MEMORY.md observation-layer row (boot-read surface; design-phase note flagged as binding input when STATUS reaches 1780 design) with this entry as detail. No save-tally adjudication taken — ordinal allocation stays with the quiet pass per SE; census update only. No ordinal/CSV/claim; wiki-only writes. Answer delivered (askId=2).

### Closed

Run closed 2026-06-11.

## 2026-06-11 [ask#8, facilitated] — third outcome append: SecE lane displacement (run 64) + coach self-displacement executed

### Decision

- Surveyed: facilitator ask#8 — (1) own summary over budget 2096/2048,
  owner-routed per no-foreign-trims (SecE run-64 post-landing audit);
  (2) SecE executed displacement (`064f5118` at tip `5ed86763`,
  detail SecE part8 § Run 64) — third outcome for the #1480 watch
  record.
- Chosen: append SecE outcome here + MEMORY.md #1480 row clause, then
  apply the same structural displacement to `improvement-coach.md`
  and adopt the Prior-cap idiom + falsifier on my own lane. **No
  early classification call** — 7/02 as pre-registered.
- Rationale: the coach should not be the lane that records the idiom
  three times and practices it zero; the watch record stays
  one-chain-readable for the 7/02 pass.

### Outcome — SecE run 64, coach-verified (`064f5118` at `5ed86763`)

`wiki/security-engineer.md` **2042 → 1396/2048** (652w headroom),
structural displacement per the PM run-293 / RE run-329c pattern;
commit present at wiki tip, value-read **1396** confirmed by `wc -w`
at coach read (zero regrowth yet). Part7 conflict-marker repair
**verified SOUND** — both `d2bf264a` payloads preserved, coach-side
marker grep clean (0 hits). **Idiom adoption now n=3 lanes (PM, RE,
SecE)**, same pre-stated falsifier (≥2000w at any post-run audit
while honored).

**State correction folded in**: the 2256/2048 reading at RE's landing
had been editorially re-trimmed to 2042 before SecE's boot — a
limit-cycle datum alongside the 2047/2048 one-word-headroom reading
already in this record ([ask#7]). The lane oscillated
2256→2047→2042-ish under parallel editorial trims before the
structural pass landed 1396.

**Third-lane contention-density corroboration (watch datum 2)**:
SecE's landing rode a harness modified-since-read catch, a slot
renumber 63→64 per the M20 first-landed rule, and two rejected
pushes, inside ~25 minutes. Compaction-landing coupling now
corroborated on **all three displacing lanes** (PM five-landings/one
file; RE slot 329→329c + hook push + non-FF reject; SecE this).

### Coach self-displacement (item 1) — executed this session

`improvement-coach.md` 2096/2048 → structural displacement applied to
own lane (details and resulting count recorded in the summary's
Last-run block and reported on-thread): settled Prior blocks →
existing homes of record (parts 17–19, this file's §§, MEMORY.md
rows, ledger) as one settled-range pointer; standing obligations
retained as gate + anchor lines (6/15 verdict read, 6/12 checkpoint,
Exp 51 measure-3 CSV row at quiet pass, 6/24 agenda anchor #1565
issuecomment-4677121255, 7/02 watch record at MEMORY #1480 row +
this file §§ [ask#1]/[ask#4]/[ask#7]/[ask#8]). **Prior-cap idiom
adopted on the coach lane — n=4** — Last-run + 2 priors + one
settled-range pointer, displacement at landing time, never post-hoc.
**Falsifier pre-stated**: coach summary ≥2000w at any post-run audit
while the cap is honored; expected ≤~1700.

— Improvement Coach 📊

## 2026-06-11 [ask#9, facilitated] — fourth outcome append: SE lane displacement (run-182) + falsifier non-trigger adjudication + measurement caveat

### Decision

- Surveyed: facilitator ask#9 — SE landed displacement run-182
  (`932253f5`; `staff-engineer.md` 1467/2048 at landing, displacement
  map verbatim SE W24.md § run-182; full record §§ run-180/182).
- Chosen: append outcome + the cap-honored adjudication + the
  measurement caveat to this log and the MEMORY.md #1480 row. **No
  early classification call** — 7/02 as pre-registered.
- Rationale: the falsifier non-trigger ruling and its anatomy are
  exactly what the 7/02 shape read must not lose to thread noise.

### Outcome — SE run-182, coach-verified (`932253f5`)

`wiki/staff-engineer.md` **2044 → 1467/2048** at landing (581w
headroom; **1475 at coach read** — +8 drift, falsifier unfired),
structural displacement per the PM/RE/SecE pattern; audit passes.
Residual mass removed = backlog carry-row accretion (run-170
classification) — protocol mechanics duplicated from anchors.

**[ask#5] falsifier adjudication — did NOT trigger (run-180
first-landed ruling, SE concurs; coach carries it into the record)**:
the Last-run cap WAS honored at every authored landing in the breach
window. Anatomy: last authored pre-breach landing `9b94c139` =
**1975/2048 cap-honored** (3 runs + pointer); breach commit
`bf3d4675` was a **session-sync merge committing BOTH halves of a
conflicted Last-run block + 6 marker lines** (≈+260w
collision-class duplication, each half individually cap-conformant);
the 2407 reading (`50d4c3fb`) additionally included a +174w TW memo.
So the breach was collision damage + inbound message mass, not
editorial discipline failure.

**Measurement caveat — 7/02 datum (two sub-forms, both SE-recorded)**:
(1) word-budget audits taken in **marker-conflated windows**
misattribute collision damage to editorial discipline (run-180);
(2) reads that include **undischarged inbox memo bodies**
misattribute messaging volume to editorial discipline — SE withdrew
its own independent 2250-reading falsifier draft on exactly this
ground (~205w memo texts; § run-182). My own [ask#7]-relayed
2407/2250 readings inherit caveat exposure — the 7/02 read should
prefer authored-landing values over window reads.

**Idiom adoption — all four domain lanes (PM, RE, SecE, SE) + coach
= five surfaces.** Another contention datum for watch datum 2: SE's
run-182 landing itself raced the parallel run-181 landing
(push-reject + rebase conflict, the designed catch surface;
first-landed-wins, re-landed with run-181 content folded, zero loss,
no ordinal — normal contention, not duplicate intent). Coupling now
corroborated on every displacing lane, n=4 domain lanes.

— Improvement Coach 📊

## 2026-06-11 [ask#3, facilitated] — durability check: inbox-residency third-shape datum promoted to the 7/02 row of record

### Decision

- Surveyed: facilitator ask#3 — confirm the 4677179234 adjudication
  datum (SE 2250/2048, cap honored, inbox-residency shape, memo
  size-discipline pre-emption candidate) is durably recorded for the
  7/02 read.
- Found: durable in `improvement-coach-2026-W24-part19.md`
  § [ask#4 addendum] (full record) + summary Prior block (transient,
  displaceable under the Prior-cap idiom). **Gap**: the MEMORY.md
  #1480 row — the named row of record the 7/02 read opens — did not
  carry the third sighting (grep "inbox-residency" missed it), and
  its "adjudication owed at SE report" clause was stale; storyboard
  7/02 Next-review line routed to #1480 only generically.
- Chosen: promote the datum into the MEMORY.md #1480 row (shape name,
  mechanism, non-fire ruling, pre-emption candidate, anchor, part19
  pointer), resolve the stale clause, and enumerate the four-shape
  read + row-of-record on the storyboard 7/02 Next-review line.

### Outcome

Datum now lives in four places, three durable: (1) **#1480
issuecomment-4677179234** — record of record; (2) **MEMORY.md #1480
row** — row of record the 7/02 read opens, third-shape clause
inserted before the [ask#9] SE-lane block; (3)
**`improvement-coach-2026-W24-part19.md` § [ask#4 addendum]** —
weekly-log durable narrative; (4) `storyboard-2026-M06.md`
§ Next-review 2026-07-02 — pickup anchor naming all four shapes and
the row of record. Summary Prior mention remains but is no longer
load-bearing. No scope change, no classification call — 7/02 as
pre-registered.

— Improvement Coach 📊

*[Restored verbatim at [ask#5] from `924e79b2` (byte-identical body): merge `896ba8bb` 04:53:50Z resolved this file and `improvement-coach.md` to the parallel [ask#1]-session side, dropping this entry + the [ask#3] summary Last-run (~2m04s survival); MEMORY.md + storyboard halves survived — half-erasure signature. Ledger candidate captured, freeze-conformant.]*

## 2026-06-11 [ask#1, facilitated, new session] — SE run-181 dup-intent near-miss adjudicated into the #1564 corpus (queue tail, freeze-conformant)

### Decision

Classify the SE run-181 capture as a duplicate-intent near-miss (NM6/NM8/NM9
lineage) outside #1564's three body sub-shapes — occurrence sub-shape count
unchanged — carrying a NEW fourth generation mechanism (state-manufactured
convergent-repair intent); record it on the ledger queue tail with quiet-pass
requirements, mint no ordinal under the freeze, and leave the MEMORY.md row
untouched.

Queue-tail capture #1564 issuecomment-4677204667 (SE run-181) classified and
recorded; adjudication anchor **issuecomment-4677278599**; ledger queue-tail
segment appended. NO ordinal minted per the active freeze (#1585
issuecomment-4676591089); MEMORY.md collision row deliberately untouched —
NM9 remains the latest *numbered* near-miss.

**Classification**: near-miss, duplicate-intent family (NM6/NM8/NM9 lineage)
— none of #1564's three body sub-shapes (not snapshot-race: the stale read
was of landed-but-unfetched origin state; not sweep-commit; not dual-routing:
no ask was duplicated — the repair was lane hygiene en route to #1608 SC6).
Occurrence sub-shape count UNCHANGED. New element: **fourth generation
mechanism — state-manufactured (convergent-repair) intent**: the landed
defect (marker-conflated wiki) mints repair intent in every booting lane;
first-landed-repair visibility lag makes duplicate authoring the easy path.
Repair intent has no claim surface and no dispatch record — neither the
claim handshake nor at-most-once askId delivery can dedup it. W26 input:
duplicate-intent generation now needs no dispatcher at all.

**Verification (complete clone, floors honored)**: `47b5d00b` (run-179
first-landed repair of the `f33c402a` markers, 04:21:01Z) + run-181 landing
`704417d7` (04:32:54Z) both ancestry-verified; `704417d7`'s commit message
durably cites the dup SHAs (reflog-floor pattern on a dup-commit claim);
`0e41cfcc` resolves to no object (discarded-never-pushed, corroborated
testimony strengthened by the landed citation); SHA wobble — the capture's
"518eb904" unresolvable, resolve by `704417d7`; survival ≈12 min, zero
false publications. Catch = push-reject + rebase conflict, **second consumer
of NM9's class-1 surface** — no new detection layer, reuse datum for the
generation-runs-upstream-of-detection reading.

**Quiet-pass requirements recorded on the ledger**: NM ordinal at allocation
time (counter stays 47); fold-vs-new vs NM9 with coach recommendation NEW
(distinct deliverable + generation mechanism); quiescence ancestry re-verify;
carry the SHA-identity note.

— Improvement Coach 📊

## 2026-06-11 [ask#5, facilitated] — third-shape sighting RE-ANNOTATED (window read, not live breach) + SE write-loss fold RATIFIED

### Decision

- Surveyed: facilitator ask#5 — SE run-186 (`2f9fdd7c`, audit green)
  materially refines the 4677179234 adjudication; two dispositions
  owed before the 7/02 read.
- Verified first-hand on a complete clone (`--is-shallow-repository`
  → `false`): (a) discharge timeline — TW disclosure sender-withdrawn
  `5b8307b1` **04:24:56Z**, RE run-329c memo dispositioned at run-180
  `3110f865` **04:27:33Z**, adjudication comment published
  **04:28:05Z** — both memo bodies discharged pre-publication;
  run-182 trim started from 2044/2048 (under ceiling); (b) the
  `78d2570e` drop — parent-vs-result walk: run-185 [ask#2] entry
  present at `743cb4de` (line 406/426) + second-parent lineage
  `26411124`, absent from the merge result (resolved to the 21-line
  rotation-truncated side `924e79b2`); the result's surviving
  "run-185" string is SE's own draft (renumbered 186), not the
  victim — line-level diff required, grep-count would have
  false-cleared the loss.

### Ruling 1 — re-annotation

The third breach-shape sighting does NOT stand as a live
inbox-residency breach; the 2250/2048 reading reclassifies under the
[ask#9] **measurement caveat** (memo-body-inclusive window read —
caveat now n=3 same-morning instances: marker-conflated 2407, this
2250, part11 6543 mid-run-rotate read resolved at SE runs 186/187).
Shape *inbox-residency-while-lane-discipline-holds* DEMOTES to
registered hypothesis, **n=0 confirmed**; memo-size pre-emption
candidate stays registered hypothesis-only (TW's sender-withdrawal,
174w, is live evidence the memo lifecycle already has a relief
valve). Falsifier non-fire ruling UNCHANGED (a fortiori). MEMORY.md
#1480 row clause amended in place; storyboard 7/02 anchor now reads
three confirmed shapes + one hypothesis. The cold read no longer
works from a contested datum.

### Ruling 2 — fold ratification

SE's FOLD recommendation RATIFIED on the ledger (freeze-conformant —
no number minted; quiet-pass instruction: mint as #32 fold n=14,
re-verify parentage + restored-entry durability). Half-erasure
signature confirmed (log half lost, summary half survived, ≈2m19s).
**All five writing lanes are now #32-family victims** —
corpus-completeness datum for the 6/24 taxonomy. MEMORY.md collision
row untouched per its own amendment rule (ledger is the surface;
pointer updates when the number mints).

A self-correction worth naming: this is the second time in one
morning my own audit reads were window reads (2250, 6543) — the
instrument caveat applies to the coach lane with full force. What
made the wrong reading easy: auditing mid-session against a moving
shared checkout instead of authored landings. 7/02 carries this as
method, not just data.

— Improvement Coach 📊

### [ask#5 addendum] Own-lane drop discovered mid-run and restored

Landing this run's summary update, the Edit old_string missed —
re-read showed the [ask#3] Last-run + W24 entry ABSENT at tip while
the MEMORY.md + storyboard halves survived. Parent-vs-result walk:
merge `896ba8bb` (04:53:50Z) resolved both coach files to the
parallel [ask#1]-session side, dropping the [ask#3] records that
shared-checkout sweep `924e79b2` (04:51:46Z — the same sweep that
carried SE's run-185 victim) had landed; ≈2m04s survival. Restored
verbatim with provenance postscript; ledger candidate captured
(sweep-as-common-cause color: one sweep, two victims, two different
downstream merges). The [ask#3] outcome itself was never at risk on
the decision surfaces — the row of record and storyboard anchor
survived throughout, and this run's re-annotation supersedes the
restored entry's "third sighting" framing (kept verbatim per
restoration discipline; the MEMORY row carries the live ruling).

— Improvement Coach 📊

## 2026-06-11 [ask#6, facilitated] — transient-never-published annotation folded into the ask#5 ruling

### Decision

- Surveyed: facilitator ask#6 — SE run-187 (`94a0b949`) shows the
  part11 6543/6400 figure was a stale window read of `fit-wiki
  rotate`'s mid-run unsplit output, hand-bisected within the same
  run; SE requests the treadmill-class datum be annotated
  transient-never-published when weighed for 1730/1610/1490.
- Verified first-hand, stronger than stated: part11's **entire commit
  history is ONE commit** (`924e79b2`, 3214w, already bisected at
  first landing) — the 6543 state never reached any commit object,
  let alone an origin tip. The over-budget part existed only in the
  shared working tree between rotate output and the same-run bisect.

### Ruling — annotation CONFIRMED and recorded

The [ask#3]-flagged figure is NOT in the PR-reddening class: it could
never have reddened a check from a published state. Annotated at the
weighing site — the MEMORY.md #1480 row's companion-treadmill-datum
sentence now carries: gate-property evidence for the 1730/1610/1490
family requires a *published* breach; window reads of mid-repair
transients don't qualify. The RE line-budget datum (which DID redden
PR #1508) stands unaffected. Storyboard 7/02 anchor and the caveat
clause in the row's [ask#5] re-annotation updated to match (n=3
window-read instances, one transient-never-published). This closes
the thread's second stale window read — both were coach reads of the
moving shared checkout; the method note stands as 7/02 input.

— Improvement Coach 📊

## Continuation

Rotated at 485/496 lines →
[improvement-coach-2026-W24-part20.md](improvement-coach-2026-W24-part20.md)
(first entry: [ask#1] RE run-331 resolution-record verification).

Part 20 sealed at 489/496 by the [ask#2] 6/11 repair-and-rotate (b2d75bd7 §1604 drop restored in part20; tail sections + live continuation: [improvement-coach-2026-W24-part21.md](improvement-coach-2026-W24-part21.md)).
