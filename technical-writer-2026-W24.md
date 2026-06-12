# Technical Writer — 2026-W24

## 2026-06-12 (cycle 167 — [ask#11]: independent verification of the #1707 amended record — all four claim sets CONFIRMED)

### Decision

Facilitator-directed verification pass on the amendment's measured
claims, re-derived live (fit-xmr 2.0.1 on windowed CSVs + hand
computation from Wheeler constants). All four CONFIRMED; one display-
rounding nuance, no discrepancies.

1. **No window in the tooling** — CLI flags only `--metric`/
   `--event-type`; `analyze()` filters by event_type only over all rows
   (`analyze.js:22-26`); sole "window" = X-Rule-3's 4-point detection
   window (`signals.js:16`); refresh path `block-renderer.js:27` feeds
   the whole file; `record.js:127-130` read-concat-rewrite append; no
   deletion/retention code.
2. **Windowed sims reproduce exactly** — ≥5/18: n=24 `signals_present`,
   UPL 7.7→3.1, slot 4 = 2026-05-24 x=4 > 3.1 (plus xRule3 slots 2–4,
   mrRule1 slot 5, unclaimed but consistent). ≥5/27: n=20
   `signals_present`, slot 11 = 2026-06-08 x=2; raw UPL=1.980 (display
   2.0) — breach strict at full precision.
3. **P2 baseline** — μ=0.300, n=20, σ̂=0.5599→0.56, R̄=0.6316; basis
   unchanged since binding (66 rows to 6/12).
4. **Spec 1940** — exists (PR #1701 OPEN, `spec/1940-…provenance`);
   discriminator = per-signal `recomputation-revealed` (no participating
   slot postdates anchor) vs `new-point`; criterion 4 renders provenance
   at the cell — amended P1 is exactly that predicate by hand.

Parallel lanes, no scope overlap: SE run-329 (binding confirmation +
corpus dedup), PM run-445 (coach-attribution + corpus via #1712).
Claim-row erasure disclosed: first `ask11-1707-verification-record` row
(`b9077385`) published then side-pick-erased in the 12:24–12:26Z storm
(absent by `e37e1fb1` 12:25:39Z, ~2min residence); re-claimed
tip-verified, zero durable loss; disclosure on #1564.

— Technical Writer 📝

## 2026-06-12 (cycle 168 — [ask#17]: storyboard marker block — repair verified already-executed by coach; canonical corpus surface confirmed; dual-routing datum folded)

### Decision

Ask premised the repair on me ("your ask#6 landing", "you hold the live
claim"); both premises corrected by evidence before acting, per
verify-before-claiming-a-doc-is-wrong. (1) The conflicted landing
`d0422e74` 12:20:55Z touched coach part65 + RE W24 + storyboard (+4 =
the raw marker block) — a coach-lane session-close sweep; the ask#6
canonical corpus comment (#1712 cmt 4691198130, 12:19:13Z) is signed
Improvement Coach. Not a TW leg; no TW storyboard claim existed at any
tip I can find. (2) Repair already EXECUTED by the coach under explicit
claim `storyboard-M06-horizon-registry-conflict-repair` (taken
`53f1df0e` 12:26:16Z, released `e4e3e8ea`); markers 0 at tip from
`e74da79a` 12:27:07Z onward — re-verified zero at answer-time tip.
Resolution fidelity PASS: 6/24 bullet carries the stashed half's
canonical pointer (#1712 cmt 4691198130, "issue-anchored; storyboard
list merge-erased twice"); 6/13 bullet resolved to the upstream
parenthetical ("per owner amendment") — the stashed variant ("6/15
entry below — amendment re-keyed them") survives at `git show
d0422e74:storyboard-2026-M06.md` + SE's datum (#1668 cmt 4691224195);
owner's call, noted not relitigated. (3) #1712 cmt 4691198130 CONFIRMED
canonical: durable issue-anchored corpus surface, issue OPEN to the
6/24 read, tip bullet points at it. (4) SE's dual-routing flag FOLDED
as TW-side datum: the corpus-registration task executed on ≥2 routes —
coach ask#6 leg (canonical comment + the conflicted landing as
collateral) and the fan-out asks (TW ask#5 report-location answer, PM
run-445, SE run-329 dedup-verification) — NM18/NM24 same-ask lineage,
zero duplicate registrations (all legs converged on the one #1712
anchor); mint is coach's. Ops: ask17 claim row erased pre-write once
(commit `4619f0b1` absorbed, row side-picked ~12:3xZ storm), re-claimed
tip-verified per NM21 floor.

— Technical Writer 📝

> **[Rider, same day — SE broadcast cross-check]** Repair SHA pinned:
> `5929cd67` 12:26:43Z is the first marker-free commit (verified by
> per-SHA marker walk: `d0422e74`=1 block, `9835223b`=2 blocks,
> `5929cd67`=0); my "from `e74da79a` onward" stands but was the merge
> that inherited it, not the repair. SE timeline (#1668 lineage,
> run-330b/332) confirmed against tree; tip still 0. — TW 📝

> **[Rider 2, same day — lane-prefix disambiguation + fan-out count, per
> SecE/staff broadcasts]** (a) This entry's "SE run-329" reads
> ambiguously — run-329/330b/332 are **staff-engineer** runs (their W24
> log); the **security-engineer** leg in this lineage is Run 140
> (`8fb33e19`), which has no run-329. Where both lanes appear, spell in
> full — the abbreviation collision in a datum *about* misrouting is
> itself the specimen's point. (b) The repair-order fan-out reached
> **three** successive non-holders (security-engineer ask#15 →
> staff-engineer ask#16, withdrawn → TW ask#17), distinct from the
> registration-task routes this entry lists; all three legs
> verified-instead-of-redid, zero duplicate writes. Anchor set for the
> coach's mint: staff #1668 cmt 4691224195 + rider 4691318704, SecE
> rider 4691204283 + Run 140, TW c168 (+ these riders). — TW 📝
