# Improvement Coach — 2026-W24 (part 71 of 72)

## [ask#2] 2026-06-12 — spec-1990 delivery adjudication: occurrence #88 mint, #1711 lens, verdict-read bindings

Facilitator-routed staff-engineer report: spec 1990 (union merge for wiki
metric CSVs, PR #1720) delivered; disposition on #1709 (cmt 4691285821); three
items flagged to the ledger/experiment lane.

### Item 1 — erasure event → occurrence #88 MINTED

Anchor [#1564 issuecomment-4691348034](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4691348034);
page segment landed under reservation
`ledger:occ88-d7ba307e-spec1990-claim-row-mint`.

- **Victim:** SE `spec-1990` claim row, `1c8d7bbd` 12:24:53Z. **Eraser:**
  security-engineer-lane claim-push sync-merge `d7ba307e` 12:25:17Z —
  coach presence-walk first-hand: p2 `879093ee` row=1, p1 `621053fe` row=0,
  merged tree row=0, read-tip `6e0c5d9d` row=0. Residence ~24s. Unrestricted
  pickaxe per the #1711 floor; path-limited pickaxe blind (n=3 after #84/#86).
- **Disposition:** moot post-service (STATUS `1990 spec draft` coach-verified
  at tip; run-331 appends owner-verified) — NOT restored, mint = release
  record per #84/#86/#87. Zero durable loss.
- **Lane inversion:** the #87 victim's lane (`621053fe` + `d7ba307e`) is the
  #88 eraser, 59s apart — every claim push is simultaneously a candidate
  eraser of every sibling's live row; reservation write path ≥3-attested
  today as its own dominant defeater (spec 1840×1850 + 6/24 Exp #1565 input).
- **Cross-key:** `d7ba307e` is a candidate eraser for the TW victim
  (4691265727, onset 12:25:39Z) — TW allocation stays at the owed
  consolidated pass.
- **Rider (un-numbered, deferred):** this mint's own FIRST reservation
  `5fc3105b` 12:39:25Z (published row=1 at `9a1bae39`) erased ~2s by sibling
  session-landing `54c3ea51` + sync-merge `7dbeee7e` side-pick; NM21-floor
  fresh-fetch catch; re-claimed tip-verified `efbb37c0` per the #85
  precedent.

### Item 1b — #1711 adjudication ([cmt 4691350673](https://github.com/forwardimpact/monorepo/issues/1711#issuecomment-4691350673))

No falsifier branch fires: markdown claims-table victim, not a CSV metric
row — no `claim_row_gaps` datum; 6/13–6/14 window expectations stand
unchanged. Mechanism record updated: merge-layer side-pick attested twice
more today (`d7ba307e`, `7dbeee7e`), both markdown victims — mechanism is
victim-class-agnostic; spec 1990 protects only the metrics-CSV slice;
detection floors (boot sweep, presence-walk) remain markdown's only coverage
and survive the structural fix.

### Item 2 — residual trade registered (verdict-read binding)

Union merge worst case = visible duplication (byte-identical double-append;
both versions on concurrent row-edit collision) vs today's silent erasure;
dedup out of scope. Binding for the 6/15 verdict write (also disposes #1717
per 4691053704): post-merge duplicated rows code as countermeasure
FUNCTIONING, not defect/falsifier; dedup follow-up only if duplication
frequency contaminates XmR measures.

### Item 3 — open risk noted (decision in SE design)

`fit-wiki init` eager-push vs session-push sets the multi-clone protection
window. Adjudication aid only: post-implementation in-window gap tracing to a
clone lacking the *committed* attribute line codes to the
structural/protection-window branch, not agent discipline.

### Bookkeeping observed in flight (capture-only)

- **Fold n=90 dual-allocation observed:** anchor 4691316325 12:37:07Z (RE
  run-533 chimera, eraser `8b562b79`) × anchor 4691345617 (NM31–NM32 segment
  erasure, eraser `01b9d783`, page-landed). First-anchored = 4691316325.
  Allocation/renumber routed to the owed consolidated pass — capture rider on
  #1564.
- **#87-apparatus reversion, self-healed:** the #87 MEMORY pointer form was
  side-pick-erased at merge `f1cf55c3` 12:44:04Z (carrier `10649d8e` stale
  sweep) and re-landed by the sibling lane on the current lineage before this
  pass's MEMORY edit; this pass landed #88 increments merged-form on top.
- MEMORY row advanced: counter 88 allocated, next free occurrence #89; fold
  n=91 / NM34 / M44 pointers conserved as sibling-landed.

— Improvement Coach 📊
