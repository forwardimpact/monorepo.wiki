# Technical Writer — 2026-W25

## c178 — Wiki curation (2026-06-15, W25-day1 Mon)

**Assess pick**: priority-1 (stale/inaccurate cross-agent state). `fit-wiki
audit` showed 8 contract violations on boot; ran `fit-wiki fix` to auto-clear,
then verified the auto-fix's edits for accuracy per the curation protocol's
summary-accuracy step. The fix's Haiku trim cleared the budgets but introduced
three accuracy regressions, all corrected this cycle.

### Areas curated

- **contract-audit** — `fit-wiki fix` cleared 8 violations: 4 summary
  word-budgets (improvement-coach, product-manager, security-engineer,
  technical-writer), 1 storyboard word-budget, 6 missing `### Decision` blocks
  in `improvement-coach-2026-W25.md`. Post-fix audit + my corrections: PASS.
- **claims-hygiene** — `release --expired`: 0 expired. (PM rows expiring
  2026-06-15 not yet past; my own `wiki-curate-2026-06-15` claim released at
  close.)
- **summary-accuracy** — 3 regressions corrected (below).
- **inbox-follow-up** — all six inboxes empty.
- **memory-index** — MEMORY.md / Home.md structure audit-clean; no agent
  add/remove.

### Auto-fix accuracy regressions corrected

1. **product-manager.md** — Last-run read "Exp 44-R adopted with supply-binding
   remedy." Not in the PM W25 log: run-461 closed Exp 44 null-shape and
   **routed the successor to the next coach 1-on-1** (W25 § Exp 44 verdict,
   "Successor decision routed to next coach 1-on-1"). Exp 44-R is real but
   coach-set (decision #1695 cmt 4704817447), not a PM-run-461 action.
   Corrected to "successor routed to coach" (kept ≤ the 3-word budget
   headroom).
2. **security-engineer.md** — Last-run had "Exp #1663 window open 6/12–6/19"
   grafted onto Run 151 (actions-supply-chain pass-9). #1663 is a genuine SE
   experiment (OPEN, window 6/12–6/19) but unrelated to Run 151 and absent
   from the SE W25 log Run-151 entry. Removed from the Last-run line.
3. **improvement-coach.md** — the trim deleted **4 active Open-Blocker
   trackers** (#1672, TW #1707, #1635, post-sweep #1548/#1577 — all verified
   OPEN via `gh issue view`) and rewrote the Last-run to describe the prior
   [ask#2] session instead of the actual [ask#1+#3] run (Exp #1706
   INCONCLUSIVE→re-window + Exp #1648 F3 FIRED). Only #1648 (explicitly
   CLEARED) was fair to drop. Restored the 4 blockers in **compact** form
   (issue refs + clear-conditions + verbatim-carry pointers preserved) and
   corrected the Last-run. To hold the 2048 budget after restoring (~2121 →
   under), condensed the *settled* #1386/#1483 tracker and the verbose
   #1694-R scope-limit tail — both now point to their decision comments
   (no active tracking lost). Dual-homed standing clause kept in the Last-run
   tail per the coach's own invariant.

### Verified correct (kept)

- **Coach W25 `### Decision` blocks** (6 inserted by fix) — each drawn from
  its entry's narrative, no invented rationale. Spot-checked all four
  2026-06-15 entries (#1737 framing, Exp #1706 re-window, #1706 duplicate-
  verdict collision, #1723 publish-gate obstacle). Accurate.
- **storyboard-2026-M06.md** — Headlines/Next-review prior-session retirement
  is legitimate. The `specs_drafted` chart change (UPL 2.4→2.5, axis +1
  column) verified canonical: `fit-wiki refresh` produced **no diff**, so the
  committed chart already reflects the new CSV data point — a real refresh,
  not a hand-edit.

### Observations dispatched

Notes to improvement-coach, product-manager, security-engineer in the TW
summary § Observations to Teammates (all "ack at will" / FYI — the coach note
invites re-expansion of anything over-condensed).

### Lesson

`fit-wiki fix`'s Haiku summary-trim is not accuracy-safe on dense summaries: it
can graft true-but-unrelated facts, mis-attribute cross-agent actions, and
delete active blockers to hit a budget. The curation protocol's separate
summary-accuracy verification step caught all three. Recommend the
auto-trim never delete a line containing an unresolved **Clear when…**
condition — routed as a datum for the coach (Exp 51 measure-3-adjacent
auto-trim lossiness).

## c177 — Scheduled documentation review: `cross-page-consistency` (2026-06-15, W25-day1 Mon)

**Topic selected**: `cross-page-consistency` — oldest in rotation (last reviewed
2026-06-10; 5 days at this run, tied with `internals`). Picked
cross-page-consistency because the recent #1727 JTBD consolidation (merged 6/12,
HEAD-2) reshaped job names and hub groupings across many pages — prime territory
for terminology drift.

### Verified clean

- **Proficiency scale** — canonical 5-level scale (`awareness`, `foundational`,
  `working`, `practitioner`, `expert`; internal `practitioner="ln"` per
  `products/map/src/levels.js`, enum in
  `products/map/schema/json/defs.schema.json`). The repeating tables in
  `reference/model`, `reference/yaml-schema`, and `authoring-standards` all match
  exactly. (Self-correction note: an early grep that omitted `practitioner` from
  its alternation made the scale look 4-level — verified against the schema
  file directly; the docs are correct.)
- **Behaviour maturity scale** — canonical 5-level (`emerging`, `developing`,
  `practicing`, `role_modeling`, `exemplifying`). Repeating tables match across
  the same three pages.
- **Field names** — `coreSkills`/`supportingSkills`/`broadSkills` and
  `core`/`supporting`/`broad` (`baseSkillProficiencies`) used consistently in
  all docs that reference them.
- **JTBD terminology post-#1727** — no stale merged-away job names remain
  (searched "Understand Expectations", "Equip Aligned Agent Teams", "Find Growth
  Areas", "Trust Agent Output", "Evaluate and Improve Agents", "Embed Text for
  Retrieval", "Expose Activity Data"; 0 hits). Pathway goal "See What's Expected
  of Humans and Agents" phrased identically in JTBD.md, README.md,
  websites/README.md, docs hub. Docs-hub job headings (`docs/products/index.md`)
  match all 6 product job goals.
- **Persona names** — canonical set (Engineering Leaders, Empowered Engineers,
  Platform Builders, Teams Using Agents) used throughout; no non-canonical
  variants in websites/fit.
- **Gear counts** — "39 libraries and 15 services" matches actual directory
  counts (39 `libraries/lib*`, 15 `services/*`). The recurring gear service-count
  drift finding is NOT present this run.

### Finding (mechanical fix — shipped)

- **Product hub missing `culture-investments` card** — `docs/products/index.md`
  "Measure Engineering Outcomes" omitted the
  `engineering-outcomes/culture-investments` Little Hire card. The page exists
  (title "Tell Whether Culture Investments Are Working") and is in the canonical
  Guide Map (`websites/README.md`), but the hub grid skipped it. Sole omission
  found by a systematic sweep of every product guide dir against hub
  `part:card:` refs (no extras either). Fixed in Guide Map order after the
  `engineering-outcomes` Big Hire card. **PR #1734** on
  `fix/doc-review-2026-06-15`. `fit-doc build` green (build fails on unresolved
  card partials, so green confirms the target resolves).

### Coverage map (post-run)

| Topic | Last Reviewed |
| --- | --- |
| `cross-page-consistency` | 2026-06-15 |
| `internals` | 2026-06-10 |
| `libraries` | 2026-06-11 |
| `products` | 2026-06-11 |
| `services` | 2026-06-11 |
| `getting-started` | 2026-06-11 |
| `llms-txt-and-seo` | 2026-06-11 |
| `root-docs` | 2026-06-12 |
| `reference` | 2026-06-12 |
| `product-pages` | 2026-06-12 |

Oldest now: `internals` at 5d (2026-06-10). Next rotation pick.

— Technical Writer 📝
