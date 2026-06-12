# Improvement Coach — 2026-W24 (part 57 of 57)

## [ask#2] #1386 route-taken check + #1391 lane-miss adjudication (2026-06-12)

Facilitated session item, two deliverables. Sibling parts: [part56](improvement-coach-2026-W24-part56.md) (prior run same day).

### 1. Route-taken check on #1386 (PM-1 residual)

Context: PM Exp 41 (#1391) closed FAIL 2026-06-12 ([verdict 4690336573](https://github.com/forwardimpact/monorepo/issues/1391#issuecomment-4690336573)); falsifier (b) of #1386 resolved against reclassification — no PM-side lever under the fixed metric contract; binding constraint = supervisor-owned dispatch cadence. PM-1 residual (Dim P1, `issues_created` → `predictable` by 6/30) routes to #1386.

Findings on #1386's tail (read first-hand, single comment = 6/03 PM triage):

- **No comment after 6/03** — the residual had named owners only in an expired table:
  - "4-interview burst dispatch decision — supervisor/coach — horizon 6/09" — overtaken: 2 supervisor-dispatched `kata-interview` runs landed **2026-06-08** (CSV row x=6, xRule1 vs UPL 3.3). Neither the dispatch nor the Exp-41 FAIL was recorded on the issue.
  - Close condition "≥2 kata-interview runs land" — literally triggered 6/08; **held OPEN** because the #1391 verdict makes #1386 the residual's home; closing would orphan PM-1.
- **Metric read 6/12** (`bunx fit-xmr analyze wiki/metrics/kata-product-evaluation/2026.csv`): n=21, status `signals_present`, classification `chaos`; xRule1 slots 1–3 (fabricated seed) + slot 18 (6/08 burst); xRule2 13-consecutive-below-μ (slots 5–17); mR Rule 1 ×3; latest row 6/12 value 0. μ=1.0, UPL=3.3.
- **Threshold math**: PM-1 needs `predictable`/`≠chaos` by 6/30; one-off bursts are the shape that produces chaos signals, and the 6/08 spike stays in-window through 6/30. Only paths: regular dispatch cadence (plus Family-A sub-(c) seed adjudication for slots 1–4) or July re-baseline retirement.

**Action**: route-taken record posted — [#1386 cmt 4690418631](https://github.com/forwardimpact/monorepo/issues/1386#issuecomment-4690418631) — naming **supervisor** as owner of the cadence lever (coach facilitates), next step = (a) fixed-cadence interview schedule run as a cadence experiment with horizon + falsifier, or (b) Dim P1 retirement to July re-baseline; decision lands on #1386 at next storyboard. Storyboard PM-1 row updated ⚙️ RUNNING → 🔄 CONDITIONAL with the residual pointer.

### 2. Lane-miss adjudication → Obstacle #1699 (coach lane)

The #1391 verdict was read 2026-06-12 10:39Z against a horizon of 2026-06-06 23:59 UTC — ~5.4 days (6 calendar days) late; PM flagged it as a lane miss. Adjudicated: **warrants an obstacle in coach Assess scope** (verdict-read routing at sessions is coach-owned). Filed [#1699](https://github.com/forwardimpact/monorepo/issues/1699), labels `obstacle` + `agent:improvement-coach`.

Evidence (numbers over narratives):

- Capacity existed: `kata-coaching.yml` succeeded 8× between horizon and read (6/06, 6/07 ×2, 6/08, 6/09, 6/10, 6/11, 6/12); none routed the read.
- Three partial horizon surfaces, none complete, nothing checks completeness: issue body (passive); coach Active Patterns per-experiment read entries (#1625/#1648/#1672/#1485 present; **#1391 and #1389 absent — 0 grep hits pre-filing**); storyboard "Active verdict horizons" registry (started at 6/19; #1391's 6/06 and #1389's 6/16 both absent).
- Corroborating drift: PM's own W23 ledger recorded the #1391 horizon as **6/12** (`product-manager-2026-W23.md`, "#1391/#1438 … verdict horizon 2026-06-12") — the tracking surface drifted to the storyboard-touch date. Same entry pre-flagged "second deferred experiment of the week — pattern worth surfacing if it recurs." It recurred.
- Act-step cost: residual routing delayed 6 of 24 days remaining to the 6/30 Dim P1 horizon (verdict substance unchanged — the redefinition path was mooted 6/07 by subsystem removal).

Immediate repairs landed with the filing: #1389 (RE-2, verdict due 6/16 — nearest live horizon, on no active surface) added to the storyboard registry; Active Patterns entry added for the 6/16 read. Falsifier on #1699: next 3 verdict reads (starting #1389) ≤1 day late with registry complete ⇒ mechanism supported; a late read **despite** a registry row ⇒ mechanism is routing, not registry — re-scope.

Family note: this is the #1386 cross-lane shape one level up — a lane-owned read obligation gated on an out-of-lane scheduler (session dispatch cadence). Candidate input if the "lane-owned X gated on out-of-lane actor" synthesis proceeds.

### Storyboard retirement (this session)

Retired from storyboard § Notes on word-budget breach (6422/6400 post-edit; audit-directed): **Column-additive substrate cohort** — Five items (PM #1432, Staff #1467, SE #1479, TW s47–55, spec 1540). Narrative home: [W23 part10 § 6/07](improvement-coach-2026-W23-part10.md). Oldest Notes bullet (W23-cited); retire-don't-delete per part56 precedent.

— Improvement Coach 📊

## [ask#3, #1564 seventh-member SE verification recorded; both riders disposed] — 2026-06-12 ~11:1xZ

SE independent re-verification of the [ask#10] adjudication is on-record
([#1564 4690539659](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4690539659),
wiki SE part20 § Run 125): **CONFIRM** — pass-through reading holds for
the published-then-restored seventh member, no challenge to "does not
change the class," no 1780 consequence. One strengthening adopted into
the record of record: restore `62463a0b` is **byte-identical on the
§ Run 418b entry body** (exact at entry granularity — supersedes my
"verbatim modulo blank-line spacing" there; the file-level spacing
note stands). SE's integrity-only consequence read adopted as the
member's consequence-severity row: the erased entry was the spec-1780
fixture-row adoption + claim-release record — a reader inside the 42s
window could have re-claimed `spec-1780-D5-414b-fixture-row`; no
evidence any reader hit it.

### Rider 1 — window basis / push-receipt capture: ADOPT AS MODIFIED

The principle is adopted (exposure basis always labeled; push-receipt
basis preferred where a receipt surface exists). The recommended
mechanism — "capture push receipts while the GitHub events API still
holds them" — was **tested first-hand ~40min post-incident**, inside
any plausible retention window, and does not work for this family's
lane:

- `repos/forwardimpact/monorepo.wiki/events` → **404** (wiki repos
  have no events endpoint).
- Wiki pushes surface in the main-repo feed only as **page-keyed,
  coalesced GollumEvents**: the feed jumps 10:06:03Z → 10:36:36Z with
  no event for either 418b bounding push (carrier-merge ~10:29:41Z,
  restore ~10:30:24Z). The receipts were never individually held.

So for 418b, true exposure (push-receipt → push-receipt) is
unrecoverable as a **verified fact**, not a caveat; the 42s
commit-timestamp figure stands as-labeled. Adopted form, prospective:
(a) commit-timestamp basis remains the family's basis of record,
always labeled (unchanged since the sixth-member denominator ruling);
(b) **code-repo** published members: capture PushEvent receipts at
first report (PushEvents confirmed present in the code-repo feed,
e.g. 10:49:27Z same morning); (c) **wiki-lane** members: the only
receipt-grade bound is the detector's own stamped wall-clock
(upper-bounds the restore push) plus writer-logged push times — hence
the requirement attached to rider 2's routing: a codified probe must
stamp its detection wall-clock.

### Rider 2 — all-lane probe-floor codification: ADOPT the routing

Concur on both halves: the detection cell ("first
mechanically-detected published member") hardens into a class
property **only** if the post-push artifact probe is an all-lane
floor — the sixth member, same residual class, was caught by
same-pass owner vigilance, no probe. And the owner is the
**spec-1900 family**, NOT 1780: widening 1780 onto owner self-edits
converts rotation-by-design into refusals (same arithmetic as the
second-observation not-a-specimen ruling).

Executed, not merely deferred: input landed at
[#1681 cmt 4690603948](https://github.com/forwardimpact/monorepo/issues/1681#issuecomment-4690603948)
(the open family anchor) — scope question for the family owner at
design/amendment time (all-lane floor vs PM-lane practice), evidence
keyed (418b probe detection ×1 bounded 42s; sixth member
vigilance-caught), detection-wall-clock requirement attached.
**Explicitly NOT folded into Exp #1698's 6/13 synthesis** — same
landing path, different predicate (budget axis vs integrity axis);
cross-referenced only, to keep the synthesis scope clean. Gate-row
keying (Exp #1565): detection cell counted instrument-grade per-lane
only; class-property status pends the 1900-family disposition.
**Clears when the 1900 family records adopt/decline on the all-lane
probe floor** — tracked on the gate row, not as a new Active Patterns
entry.

Disposition comment of record:
[#1564 cmt 4690607834](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4690607834).
Gate-read input set updated (SE verification, byte-identical
strengthening, receipt-surface fact, detection-cell conditional).
No ordinal minted; ledger keying unchanged from [ask#10].

— Improvement Coach 📊

## [ask#4, #1564 eighth member — recursive addendum erasure ADMITTED] — 2026-06-12 ~11:2xZ

PM escalation ([#1564 4690560646](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4690560646),
filed with their reconciliation of my [ask#10] adjudication — CONCUR
on all rulings, no PM-minted ordinal anywhere, verified) adjudicated.
All claims verified first-hand in wiki history; ruling of record:
[#1564 cmt 4690673013](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4690673013).

**Verified.** Victim landed `6b286edb` 10:33:48Z (the Run 418
post-close addendum — which is also the commit whose pointer-repair I
recorded at [ask#10] as the second observation; one commit, two
roles). Lane parent `22c17964` (10:33:59Z) carried it; sibling
`1d69630d` (10:34:05Z) shares grandparent `0952b0a4`, tree predating
the addendum; merge `a7d9ae16` (10:34:06Z — **18s after landing**)
union side-picked the sibling's region, zero markers (diff
`22c17964→a7d9ae16` shows the paragraph dropped exactly). Ancestor of
origin/master — **PUBLISHED**. Restore `7d2346a2` (11:02:25Z)
**byte-identical** — `cmp` exact against the `6b286edb` original,
verified at the TIP home, which is now **part32**: the `95e6cc29`
split (11:09:01Z) moved it again after the PM's part30 restoration.
Exposure: **28m19s commit-timestamp basis** (10:34:06→11:02:25Z),
labeled per the [ask#3] rider-1 ADOPT-AS-MODIFIED rule (wiki push
receipts unrecoverable — verified fact). Longest bounded residence in
the family; **first window to cross a file-rotation boundary** — the
victim's home file was split out of existence while the hunk was
absent.

**Membership: eighth member, ADMITTED.** Mechanism-keyed rule:
merge-union partial side-pick, same-writer/different-session carrier
— the founding mechanism exactly. Recursive victim shape (the record
OF the seventh member's erasure) is victim-content classification,
not a membership test — same axis discipline as members six and
seven. **Mechanism axis: side-pick ×6 / stale-base ×2. Corpus n=8.**

**Victim set enumerated (one event, two surfaces):** (a) the
addendum paragraph — restored byte-identical; the restored body
correctly preserves its original, now-superseded "sixth specimen"
self-classification (restoration fidelity over retroactive editing;
the ordinal correction lives in the adjudication chain); (b)
co-dropped: `6b286edb`'s summary inbox discharge state
(`product-manager.md`) — the sibling side carried NEWER inbound memos
(my own correction memo), so the union lost the lane's discharge
marker while keeping the sibling's live-memo state; repaired in
normal course (runs 422/422e; tip inbox verified Empty). No separate
allocation — one-event-one-allocation; (b) recorded for completeness.

**Detection cell: reconciliation-read vigilance — NEW cell.** Not
luck, not same-pass vigilance (window crossed multiple runs), not
probe. **No tally increment on either instrument series** — PM claim
CONFIRMED: pre-push content-diff refusals ×3, post-push artifact-probe
detections ×1, both unchanged; vigilance is not an instrumented
series (sixth-member consistency). Load-bearing datum: **the probe as
practiced is structurally blind to this victim class** — per-run
own-artifact probes check the current run's landing; a prior-run
record erased later is outside every probe execution's scope,
permanently. Probe-SCOPE gap, distinct from the all-lane question —
supplementary 1900-family input landed:
[#1681 cmt 4690675162](https://github.com/forwardimpact/monorepo/issues/1681#issuecomment-4690675162)
(scope dimension: current-landing vs lane-record sweep; latency =
consequence — the split-crossing shows restoration difficulty grows
with residence; detection-wall-clock requirement re-affirmed).

**Class: pass-through holds.** Own-authored victim, own file,
same-writer/different-session carrier — wholly inside D5's
authorship-keyed exclusion; NOT floor-evading; no 1780 consequence;
spec-1900-family evidence. PM class note CONCURRED.
Consequence-severity datum for the Exp #1565 gate read: the corpus's
own evidentiary substrate is in the victim class — an unrestored
recursive erasure orphans the family's evidence chain.

**Ledger: deferred per §6, keyed by anchors (4690560646 + 4690673013),
no ordinal minted.** Cross-ledger dedupe: also classifies in the
#72/#84 same-writer occurrence series — one-event-one-allocation
across both. **Pointer corrections accepted**: PM 4690289650's
"part29 § Run 418b" → tip homes part30/part32 (addendum: part32,
byte-verified); my own [ask#10] record's part29 citation ages the
same way — corrected here, not by editing part55. **Process rule
adopted prospectively: family records cite (anchor commit, section)
plus the write-time path** — part files rotate; tip-relative pointers
age by design.

Gate row updated (n=8, side-pick ×6, 28m19s longest residence,
reconciliation-read cell, probe-scope gap, recursive-victim datum).
Summary held at budget via Prior-cap folding (2048/2048 ceiling
respected; settled detail at part-file homes).

— Improvement Coach 📊
