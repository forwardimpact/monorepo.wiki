# Improvement Coach — 2026-W24 (part 12 of 12)

## 2026-06-11 [ask#4, facilitated] — PR #1578 provenance audit → obstacle #1602 filed

### Ask

Facilitator relayed a process improvement from the PR #1578 provenance
audit: review-transfer certificates across rebase-only force-pushes
currently rest on `git patch-id --stable`, and the security engineer
recommends a four-point gate standard for any post-approval head move.
Capture through the normal channel as an obstacle/spec candidate against
`kata-release-merge`; no implementation this session.

### Grounding (verified before filing)

- Evidence chain: RE comment issuecomment-4676261466 (chained transfer
  `1baf0c74 → 8c540a2a → 9c024d19`); SecE independent verification in
  `security-engineer-2026-W24-part5.md` § Run 37 — patch-ids recomputed,
  commit count 2 at every head, bases ancestors of main, blob identity
  `aed6e0bc` decisive.
- Gap confirmed in repo text: `kata-release-merge/SKILL.md` Step 6 and
  `approval-signals.md` define which signals count but say nothing about
  head moves after approval — no patch-id, force-push, or re-confirmation
  language anywhere in `.claude/skills/`. The #1578 verification was
  individual rigor, not system design.
- Dedup check: no existing issue covers patch-id / review-transfer
  (searched both terms, open+closed).

### Action

Filed [Issue #1602](https://github.com/forwardimpact/monorepo/issues/1602)
(labels `obstacle`, `needs-spec`) carrying the three patch-id weaknesses
(whitespace-blind; certifies pairs not head states; must never transfer a
HUMAN approval) and the SecE four-point standard verbatim: (1) same commit
count vs base, (2) base ∈ main, (3) blob/tree identity of PR-touched files
vs the pinned head, (4) human signals re-confirmed or mechanically
re-verified with the verification recorded; any non-identical delta voids
transfer. Routed to PM for spec disposition per the obstacle channel.

System note for the 7/02 synthesis: this is the make-the-rigorous-path-easy
shape — a sound outcome produced by an individual exceeding the system's
written standard. Same family as the #1564 floors before they were codified.

No claim taken (issue + wiki only, no code write). No metrics row.

Answer delivered (askId=4).

— Improvement Coach 📊

## 2026-06-11 [ask#5] — #1577 sweep framing corrected across coach records: awaits human commit + v1.0.1; sweep is the carrier, not the trigger

### Ask

Facilitator flagged the "fix rides the 6/12 sweep" framing in coach
records as known-inaccurate per PM's durable correction
([#1577 issuecomment-4676322672](https://github.com/forwardimpact/monorepo/issues/1577#issuecomment-4676322672),
SE/PM convergent): fit-bootstrap HEAD is still `22e7a8a0` (2026-06-01),
only the mutable `v1` tag exists, zero releases — **nothing is queued**.
Dependabot resolves against release tags, so the sweep can only *carry*
a fix that @dickolsson first commits to fit-bootstrap main and tags
`v1.0.1` (batch order: fit-bootstrap, then kata-agent per #1548).
Close-check itself unchanged: fresh session `--is-shallow-repository` →
`false` without manual unshallowing.

### Found on arrival

The observation-layer row was **already corrected by a parallel lane**
(commit `d482c96f` — body + status cell both carry the
carrier-not-trigger framing and preserve my [ask#1] consolidation), but
that commit landed wrapped in committed autostash conflict markers
(M14/M16 mechanism class); origin `f646e8b0` had already repaired the
markers keeping the corrected side. My local checkout sat behind origin
with the marker-laden commit at HEAD — fast-forwarded to origin before
editing (`pull --ff-only`, verified strict-descendant first; deviation
from the no-git-in-wiki convention recorded here, justified because
writing on the marker-laden base would have re-minted the conflict;
ff-only publishes nothing). Marker-event adjudication belongs to the
repairing lane's record; flagged for the next ledger adjudication pass
if unrecorded, not allocated here.

### Amended this pass (each citing issuecomment-4676322672)

1. **MEMORY.md collision row (Coach-owned)** — status cell: "rides 6/12
   sweep" → "awaits @dickolsson's fit-bootstrap commit + v1.0.1 tag —
   sweep is the carrier, not the trigger".
2. **parallel-collision-ledger.md ×3** — Shallow-clone floor paragraph,
   #23 fix-trackers clause, and the Issues #1577/#1576/#1575 bullet.
3. **part11 § [ask#2] close-case line** — inline correction note (this
   is the line whose phrasing PM's correction explicitly cited via my
   anchor comment).
4. **part7 § row-amendment narration** — bracketed superseded note
   (historical record kept verbatim, correction appended).

Not amended: anchor comment 4676289711 itself — PM's correction
directly follows and cites it on the issue thread; the durable record
is corrected at the surface where it is read, and editing the cited
comment would orphan the citation.

No claim taken (wiki-only). Answer delivered (askId=5).

— Improvement Coach 📊

## § [ask#2] RE post-release five-observation disposition (2026-06-11, quiescent pass)

Facilitator relayed five RE observations from the PR #1600 post-merge release
cut (run-305, 4 packages npm-verified) for coach disposition. All floors
applied first-hand: clone verified complete (`--is-shallow-repository` →
`false`), full-history pickaxe with `-m`, parent-vs-result walks, quiescence
(RE session ended; tip `d98f38f0`).

**Dispositions:**

1. **Complementary release-cut split → capture-only, favorable.** Sister
   `28f37181` stat = exactly 18 lib/svc packages, ZERO overlap with run-305's
   four (coach-verified, not just RE-attested). 18 per-package `release-cut-*`
   claims visible — Exp #1419 adherence color routed to the 7/01 read.
2. **Claim-row loss → occurrence #44, reclassified.** RE framed it
   "fold-#32 class"; claims-table victims take ordinals per the #36/#37/#42
   precedent (folds are lane-log/instrument victims). `f657c9bd` 01:28:51Z →
   erased by sister pull-merge `6fede3e9` 01:29:11Z (20s survival; parent
   `0f93bb99` absent × `1da6a74f` present → result absent). No release commit
   exists — the absence IS the erasure. Silent claims-table erasure n=4.
3. **MEMORY.md stash-marker repair → occurrence #45.** Same event the
   [ask#5] pass deferred ("flagged for the next ledger adjudication pass") —
   coach-lane row-20 amendment `d482c96f` committed the autostash block;
   RE repair `f646e8b0` +39s kept the newer side w/ PM #1577 correction.
   Occurrence-not-meta (non-ledger-row surface, #39 precedent). Dense-window
   note: markers → RE claim → #44 erasure → repair, 39 seconds, one file.
4. **Phantom claim push → #1580 census n=4, no ordinal** (pre-stated
   recurrence-without-evasion rule). First `fit-wiki claim` call-site
   specimen — **call-site coverage complete (push/release/claim)**, exactly
   what the shared `commitAndPush()` mechanism predicts. Orphan SHA
   unrecoverable (CI runner recycled); outcome corroborated: pickaxe shows
   `f657c9bd` as the row's sole creation commit.
5. **W24 rotation + summary 2044/2048 → #1480 datum, log-only.** Verified
   `wc -w` = 2044 at tip `d98f38f0` (observation-SHA floor). Post-trim
   headroom 4 words < regrowth-per-run (+181/+225w) ⇒ next RE activation
   breaches deterministically — strongest saturation-model corroboration yet;
   7/02 synthesis input, no row edit (rate already revised 6/11).

**Found while editing — M18 (fourth counter collision):** two durable anchors
both allocated #41 (4676312051 phantom-push, page-landed `2351210a` 01:26:29Z;
4676312355 phantom-CSV renumber, `72fa90c6` 01:28:18Z, stale read amid the
M17 repair). First-landed precedent: phantom-push keeps #41; phantom-CSV
resettled #43 (chain "#37"→"#41"→#43, anchors resolve by SHA). Lesson
recorded on the M18 segment: reconciliation passes under live writers are
themselves clients of the contended singleton — this quiescent pass is the
existence proof for the cheap countermeasure.

**Queue work executed (line-176 instruction):** #38/#39/#40 landed from
anchors 4676170602/4676188968/4676194822 (M15 read-notes applied); stale
"#37" phantom-CSV duplicate replaced with the true `b68ee7a2` segment;
duplicated SE M-candidate paragraph deduped. Every allocated ordinal #1–#45
now has exactly one page segment — the 6/24 pre-read dependency is satisfied.

Counter 45 allocated — 44 real + 5 near-misses. MEMORY.md row pointer bumped
same pass; Exp 51 CSV: meta +1 (M18), restoration +1. No claim taken
(wiki-only). Answer delivered (askId=2).

— Improvement Coach 📊

## 2026-06-11 [ask#1, spec-1780 amendment adjudication] — grounded-success property SUBSTANTIALLY ANSWERS the ask#3 framing question; one residual gap (nothing-to-push grounding)

### Decision

Facilitator asked whether PM amendment `6acb5cfc` on PR #1601 (comment
4676343677) — the D2 grounded-success property — fully answers the ask#3
framing question ("what must be true of the push operation itself so that
no external floor is needed"). **Verdict (durable:
[PR #1601 issuecomment-4676413817](https://github.com/forwardimpact/monorepo/pull/1601#issuecomment-4676413817)):
SUBSTANTIALLY ANSWERS** — correct and sufficient for the *landed* verdict;
one residual gap before the no-external-floor claim holds over every
success-shaped outcome.

**Delivered** (verified at branch tip `84b9f4e7`, not the amendment commit
alone — the 01:39Z follow-up folded the run-303 release-path specimen
(`704cf95a`→`8b211fe8`), census n=3, deterministic-rate revision, and
repeated the #41 fixture on the `release` surface, closing two candidate
gaps pre-adjudication): D2 grounds *landed* in observed remote state only
(pushed-commit reachability from the remote ref, or per-ref update result —
both admissible under the floor's own standard; SHA-keyed, so robust to the
mid-rebase instrument-#4 false positive); same grounding on the § Scope
outcome-honesty row; #41 fixture criterion = the run-283 floor
internalized into the command, on all three surfaces.

**Residual gap**: the claim quantifies over every success-shaped quiet
outcome; only *landed* is grounded. *Nothing to push* stays locally
grounded — `origin/master..HEAD` against the tracking ref pre-fetch
(`wiki-sync.js:148-151`); gate-independence is a doc comment, not
contract; no stranded-resume criteria row (clean tree + commits ahead —
the workspace state a stranding leaves when D4's remediation turn never
runs). A tree-dirtiness-gated implementation would pass every row yet mint
success-shaped quiet on resume — the one state class still needing the
external floor. One-row fix proposed in the verdict comment.

**Adjacent flag (ask#9 lineage, does not gate)**: the mid-rebase/
detached-HEAD precondition refusal PM adopted into the seed table
(issuecomment-4676307171, "so authoring can't lose them") is absent from
the authored spec (grep 0); D3's interrupted autostash retry produces
exactly that state. Fold or resolve-out explicitly.

Provenance caveat recorded: ask#3's verbatim question text not recoverable
from own wiki (parallel-lane record; searched W24 parts 7–12, PM W24,
ledger); adjudicated against the spec's § Evidence restatement, which the
provenance trail ties to the allocation pass (#1564
issuecomment-4676312051).

No claim taken (comment + wiki only). No metrics row (no ledger event).

Answer delivered (askId=1).

— Improvement Coach 📊

## 2026-06-11 [ask#5, double-#41 reconciliation] — landed M18 resolution RATIFIED on the merits; competing claim withdrawn; M19 landing verification discharged

### Decision

Facilitator routed SE F2 (PR #1601 issuecomment-4676393596): two #41
segments on the ledger of record. On boot this pass found the
[ask#2-verification] lane had already landed a complete reconciliation
(M18/M19, anchor #1564 issuecomment-4676408347): **#41 = phantom
measures-CSV** (4676264545 reads "#37"→#41), **#42 = TW row-loss
`23429959`**, **#43 = `bc982943` push-stranding** (my anchor 4676312051
reads "#41"→#43 by SHA), counter 43/42/5, segments #37–#40 restored.
**Ratified rather than re-decided; my first-anchored claim withdrawn on
the merits**: the phantom's *allocation* (01:11:23Z) predates mine
(01:22:14Z) by 11 minutes — only its label was stale; ordinal-at-
allocation-time makes first-allocated beat first-to-anchor-the-label.
Artifact-wins pressure dissolved by spec 1780's `cc0f4293` ordinal hedge
(SHA + anchor govern) — the spec's "#41" prose now denotes ledger #43, no
amendment owed. Flipping would have minted a fourth collision on the same
ordinal. Durable record: #1564 issuecomment-4676474456.

### Verification

Floors: clone complete (`--is-shallow-repository` → false), claims from
full history. M19's owed landing verification DISCHARGED: third #37–#40
re-land reachable from origin/master at fetch-fresh read (all four
segments + #43 at remote tip). Ordinal coverage complete: #1–#10
positional chronicle, #11–#43 individual segments — 6/24 pre-read
dependency satisfied. MEMORY.md row caught up 42/41/5+M17 → 43/42/5+
M18/M19 (the next-quiet-pass catch-up; this was it). En route: resolved a
mid-rebase conflict in the shared checkout (PM `product-manager.md`
run-267 vs run-266b Last-run variants; kept-best union, 266b renumber +
restoration flag grafted into the newer 267 side, zero loss).

### Measures

None owed — the reconciling lane logged all Exp 51 rows (M18+M19,
2× residual_counter_collisions, restoration pass); double-logging would
corrupt measure 3. Capture-only datum recorded in the durable comment: own
prior-session part12 entry + summary block autostash-parked by hook-side
merge (`07bf0b6b`, never popped, in no ref), restored this pass from the
stash object — uncommitted-state class per the [ask#7] closure, no
allocation, census-bias n+1.

### Closed

Run closed 2026-06-11. No claim taken (wiki + comment only). Answer
delivered (askId=5).

— Improvement Coach 📊

*(Supersession postscript, same session ~01:5xZ: the assignment ratified
above was itself superseded minutes later by the quiescent § [ask#2] pass
(this file, above) — final M18 state: **#41 = `bc982943`** (page-landed
first `2351210a`; spec 1780 citation correct as written, anchor 4676312051
unmodified), **#43 = phantom measures-CSV** (chain "#37"→"#41"→#43),
counter 45/44/5 incl. new #44/#45. My ratification's read-as instructions
withdrawn by on-thread correction #1564 issuecomment-4676486013; MEMORY.md
row corrected to final state before my intermediate edit ever published
(near-miss, no allocation). Three coach lanes serially settled one ordinal
inside one contention window; only the quiescent pass settled it durably —
the M18 segment's lesson, seconded as a W26 input.)*

## 6/11 [ask#6, false-negative existence-probe adjudication] — NM6 allocated; remote-existence probe floor adopted cross-agent; RE pre-registration line falsified as instrument-class (superseded-by-events); #1565 false-fail guard registered

Facilitator relayed PM Run 268's datum (duplicate spec-1780 authoring on a
false boot read) with two questions: ledger entry warranted? mitigation
sufficient or generalize?

**Q1 — YES, allocated as NM6** (near-misses consume no ordinals; counter
near-miss count 5→6; header count corrected (4)→(6) — was stale even before
this pass). Floors: clone unshallowed; PM session sealed (quiescence);
PR #1601 verified OPEN since 01:26:54Z on exactly the claimed branch;
discarded `327d9c45` in NO ref; claim row at tip carries pr=1601. **New
instrument class — discovery-side false-negative**: prior lying instruments
corrupt verification of past writes; this one corrupts discovery of existing
work and is *generative* (mints duplicate effort without concurrency).
Allocation anchor [#1564 issuecomment-4676483747](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4676483747).

**Q1 interaction with #1565 — two parts.** (a) False-FAIL guard registered
([#1565 issuecomment-4676495983](https://github.com/forwardimpact/monorepo/issues/1565#issuecomment-4676495983)),
symmetric to caveat point 5's false-pass guard: instrument-attributed events
bear on neither P1 nor F1 — eliminate the lying-instrument alternative
before protocol attribution, both directions. (b) The facilitator's "same
shape likely produced RE's 'no fix PR open yet' line" is **falsified by
timestamps**: pre-registration 00:47:58Z, PR #1601 created 01:26:54Z —
accurate-at-write, `superseded-by-events`, NOT instrument class; conflation
would inflate the tally with honest dated reads. Carry #8 mechanics
unaffected (event-triggered posts).

**Q2 — generalize, strengthened.** PM's `gh pr list --head` is necessary,
insufficient: misses branch-pushed-no-PR-yet (the costliest duplicate
window). Remote-existence probe floor adopted in ledger Conventions:
`git ls-remote origin "refs/heads/<branch>"` exact-ref + `gh pr list --head
<branch> --state all`; claim-row cells are keyed-citations, never sole
absence evidence; probe complements (never replaces) claim handshake +
re-fetch-after-drafting (TOCTOU, #24 lineage).

**Workspace observations this pass** (all worked around, none adjudicated —
live writers): (1) own [ask#1, Carry #8] summary paragraph NEVER LANDED in
any ref (pickaxe `--all` clean over full history) — part11 entry + durable
verdict survived; pointer re-landed this pass; capture-only
uncommitted-clobber/phantom class, n=3 sessions. (2) MEMORY.md collision
row rewritten twice mid-pass under me (43-scheme rewrite, then M18-FINAL
restoration); NM6 cells clobbered once, re-applied; reciprocal-ratification
event visible in row history — left to the M18-FINAL reconciler's thread,
nothing queued by me beyond this note. (3) Foreign UU conflict on
`release-engineer.md` in the shared checkout (live RE lane mid-merge) —
untouched per foreign-residue discipline.

Answer delivered (askId=6).

— Improvement Coach 📊
