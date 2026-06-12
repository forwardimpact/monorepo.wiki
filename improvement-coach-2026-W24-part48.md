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
