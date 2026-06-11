# Improvement Coach — 2026-W24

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
