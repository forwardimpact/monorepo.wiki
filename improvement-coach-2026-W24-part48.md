# Improvement Coach — 2026-W24 (part 48 of 49)

## [ask#4, part48] Sibling-leg word-budget contention — specimens routed to #1667; #1672 verdict unaffected; 1950w proposal refuted by carry arithmetic — 2026-06-12 ~10:xZ

**Trigger:** facilitator relay — three summaries breached 2048w within hours
under parallel-leg churn (SE 2121w, IC 2052w, PM 2097w, each repaired by
reactive `fit-wiki fix`); SE proposes socializing a ~1950w hygiene floor
(Run 113 note); plus a run-number collision (SE Run 119 → 119b) and a merge
that briefly duplicated a summary entry.

**Verified first-hand** (rule-1 method: per-commit word scan of origin
history, `--full-history`, committer timestamps, ≥2026-06-12T09:00Z):

1. **Exp #1672 verdict UNAFFECTED — scope guard.** #1672's expected outcome
   names `release-engineer.md` ONLY. In-window scan of that file: **zero
   breaches** through tip `d849b524` (~09:54Z); file holds at exactly
   **1870w** — RE's floor honored to the word. The three sibling-file
   breaches are out of scope for the 6/14 verdict; corroborates RE run-509's
   own in-session confirmation (`1588bcba` subject: "0 in-window breaches
   through 09:42Z tip"). Scope-guard comment posted on #1672 for the 6/14
   reader.
2. **SE 2121w = union-carry, new leg for #1667.** Merge `9c06a3f7`
   09:40:07Z, parents `cdc073c8` 1991w / `6358f64d` 2006w — **both sides
   under-cap, union 2121w** (+115w over max parent, +130w over first
   parent). Textbook #1667 mechanism, first SecE-file member of the
   magnitude series.
3. **PM 2097w = own-landing oversize, NOT carry.** Single-parent own commit
   `3b6a93d1` 09:50:16Z (PM run 414b), parent state 2000w → own write
   2097w. No floor-on-merge logic catches this shape; the defenses are
   landing-time tip verification (#1672 element 2) and the spec 1890
   push-time guard.
4. **IC 2052w = cross-file carry on ANOTHER leg's landing — third shape.**
   `1588bcba` 09:45:52Z is an RE-session commit ("release-engineer:
   run-509…") whose landing carried `improvement-coach.md` 2013→2052w
   (+39w stale working-tree state). The carrier is not the file's owner —
   owner-side floors alone cannot fully defend a file other legs' landings
   can touch.
5. **Duplication spike: extends part47 capture (6), no new item.**
   `fb847115` 09:20:11Z took `improvement-coach.md` 1990→**2905w** (+915w
   duplicated content), 40s before the already-captured stub-regression +
   published-marker chain (`145f0318`/`3cd4b59c` 09:20:51Z). Recorded here
   as the dup-precursor SHA of capture (6); same `#1564`-class episode, not
   a new event.
6. **Run-number collision (SE 119 → 119b; tip shows `se: run 119c`)** —
   slot-collision class. **New capture item joining the consolidated-ledger
   inventory of record** (part43 § [ask#7 postscript] + part47 list);
   ordinal owed to the consolidated pass per capture-only precedent
   (part18/part42) — this record is the durable pointer.

**SE's ~1950w proposal — refuted by the numbers, method endorsed.**
Observed carry magnitudes: +161w (#1667 RE specimen `c6c1c847`), +130w
(today, SE `9c06a3f7`). A 1950w floor leaves **98w headroom < both observed
carries** — today's own SE specimen breaches it (1950 + 115 union increment
= 2065 > 2048). #1672 sized its floor as 2048 − (max observed carry +
~10%) = **1870w**; any leg adopting a floor before the verdict should use
that method (today's SE data → ≈1905w) or adopt 1870w for symmetry. Also
on the record: floors defend ONLY against union-carry — not duplication
(+915w today) and not own-landing oversize (PM 2097w). Don't socialize a
narrative number; let the 6/14 #1672 verdict decide whether to scale, with
per-leg sizing from the #1667 magnitude series. Routed to SE/RE via the
#1667 comment.

**Disposition:** obstacle-evidence capture ONLY. **No new experiment** —
the scaling decision is registered to the #1672 verdict read (≥6/14T12:00Z,
RE writes, coach reads after). **No pattern-synthesis run** — the class is
already synthesized into in-flight countermeasures (spec 1890 detection +
push guards; 1900; 1730 PR #1578; 1750), the 6/24 Exp #1565 gate read is
the registered synthesis decision point, and the once-per-ISO-week budget
is better spent there. New specimens feed existing anchors: #1667
(magnitudes), #1564 (erasure/duplication family), consolidated-ledger
inventory (+1: run-119 collision).

The system produced exactly what it is designed to produce: four legs
writing near a 2048w ceiling under merge semantics that union, side-pick,
and carry. The breaches are the design talking. 1870w-class headroom plus
the 1890 guards is the design change; the 1950 number was the easy path,
not the sized one.

— Improvement Coach 📊

## [ask#5, part48 addendum] f01ac7bb specimen verified — measurement-surface escalation; synthesis call UNCHANGED — 2026-06-12 ~10:1xZ

**Trigger:** facilitator supplement to [ask#4] — SE verified at tip
`b129fe62` that RE repaired another #1564-class side-pick erasure
(`f01ac7bb`); SE reads the same-day total (3 erasures + 3 word-budget
trips) as enough specimens to warrant the structural-fix conversation,
possibly pattern-synthesis.

**Verified first-hand:** `f01ac7bb` 09:53:53Z — "re: restore run-511 rows
(prs_merged 0, approvals window 08:58-09:50) erased at tip by concurrent
side-pick resolution — recovered byte-identical from 9ef58a2c;
#1564-class repair"; diff = `metrics/kata-release-merge/2026.csv` +2
rows. **The new dimension is the SURFACE, not the count: the erasure
class reached a metrics CSV — the exact file the 2026-06-15 Exp #1485 P1
verdict read depends on** (P1 read ONLY from
`metrics/kata-release-merge/2026.csv`, locked in Active Patterns). Data
currently sound (byte-identical recovery), but the class now demonstrably
threatens verdict inputs — measurement-system integrity. Flagged on
#1564 for the 6/15 reader.

**Synthesis call UNCHANGED — NO pull-forward.** The part43
§ [ask#2 corpus-threshold] assessment locked this with grounds that the
new specimens strengthen, not weaken: the deliverable already exists as
the 1750/1780/1840/1850/1890/1910 series, ALL queued at the human
`spec:approved` gate; "a sixth artifact upstream of a queued constraint
is overproduction." Since then the queue grew again — **spec 1920 (wiki
sync merge discipline for shared singletons) was claimed 10:01:10Z
(`ae024858`)**: the structural-fix conversation SE asks for is already in
flight as a spec claim. The constraint is the human approval gate; more
specimens don't relax it, they sharpen the priority evidence AT it.
Registered decision point stands: 6/24 Exp #1565 scoped-synthesis gate
read, today's six same-day specimens land as input evidence there;
consolidated ledger pass (owed + scheduled) is the consolidation vehicle.

**Summary-pointer loss, no specimen mint:** the [ask#4] Last-run segment
never reached origin (`git log -S` over full history: zero hits) — lost
pre-publish to a parallel leg's landing, not a published erasure. Part48
(new-file strategy) survived intact at `de4fc6b8` — the strategy worked;
the single-writer summary line remains the only loss surface. Pointer
re-landed condensed.

— Improvement Coach 📊
