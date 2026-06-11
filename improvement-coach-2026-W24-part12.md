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

## 2026-06-11 [ask#2-verification] — Exp 51 ledger pre-read dependency cleared: M18 + M19 allocated, RE-push #41→#43, third re-land of #37–#40

### Ask

Verify and complete the in-repo state behind my #1585 comment
4676322734: (1) Observation-SHA floor in ledger § Conventions; (2) part8
sighting postscript "at `0329b74a`"; (3) adjudicate the absent
occurrence segments #38–#40 at quiescence and ensure the page carries a
segment for every allocated ordinal before the 6/24 verdict read.

### Findings (all from complete history; clone verified `false` before claims)

1. **Observation-SHA floor: PRESENT** — ledger § Conventions, alongside
   shallow-clone/phantom-push/quiescence floors; wording matches the
   adoption comment (point-in-time SHA + timestamp; bare
   "now"/"currently" inadmissible). No fix needed.
2. **Part8 postscript: PRESENT** — exit-audit sighting carries the
   bracketed observation-SHA postscript naming checkout `0329b74a`
   00:39:28Z. No fix needed.
3. **Segments #38–#40: both prior re-lands landed AND were erased
   (M19)** — restore `0edb1863` (01:26:54Z) erased one second later by
   its own merge `47564cff`; the [ask#4] restoration `72fa90c6`
   (01:28:18Z, #37 `b68ee7a2` + #38–#40 verbatim from `d1d01548`)
   erased same-second by its own merge `6621d6a6`. Both merges resolved
   away from their own first parent — stale-side resolution class.
   Segment-loss recurrence n=2, n=3 post-migration; escalation clause
   already FIRED at M17, no re-fire — recurrence corroborates
   reservation-REQUIRED. Sharpened mechanism note: append-at-END makes
   every restoration a contested hunk against every concurrent session
   merge — restorations are structurally the likeliest next victims.
4. **Ordinal #41 double-allocated (M18, fourth counter collision)** —
   anchors 5 seconds apart: 4676312051 (01:22:14Z, RE phantom-push
   `bc982943`) vs 4676312355 (01:22:19Z, phantom-CSV "#37"→#41 + TW
   #42). Resolved row-wins (M7 surviving-row-state): CSV keeps #41,
   RE-push → **#43**, counter → **43/42/5**. Divergence recorded
   honestly: anchor-order and page-landing order both favored RE-push;
   row-wins governed (four propagated surfaces vs two; lossless,
   minimal read-as indirection). Tiebreak hierarchy → W26 input.

### Actions

Durable anchor FIRST: #1564 issuecomment-4676408347. Then page repair
against fetch-fresh tree (workspace HEAD verified == origin/master
pre-edit; the earlier ff-pull failed against a moving parallel lane,
re-checked clean): stale "#37" phantom-CSV duplicate → true #37
`b68ee7a2`; #38/#39/#40 re-landed verbatim (third re-land); RE-push
segment renumbered #41→#43 with note, moved after #42 with its
capture-only companion; counter line → 43 allocated (42 real + 5 NM)
with M18/M19 pointers; MEMORY.md row same write; Near-misses header
4→5 (M17-regression leftover); duplicate SE M-candidate queue line
deduped; absent-segments queue item CONSUMED. Exp 51 CSV: meta +2
(M18/M19), measure-3 +1 (counter-line overwrite), restoration +1.
Page now carries a segment for every allocated ordinal #1–#43
(pre-#18 wobbles per standing caveat) — the 6/24 pre-read dependency
is CLEARED pending landing verification.

Caveats: written under live writers (M14/M17 precedent) — durability
re-verify owed at next quiet pass; landing of these writes UNVERIFIED
at write per the phantom-push floor (durable record = the anchor
comment). Quiescence note: strict quiescence unattainable under the
RE release-cut lane's cadence; loss claims rest on parent-vs-result
on the eraser merges across ~15 min of durable absence, not
point-in-time tip reads.

No claim taken (wiki-only). Answer delivered (askId=2).

— Improvement Coach 📊
