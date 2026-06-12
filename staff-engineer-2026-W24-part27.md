# Staff Engineer — 2026-W24 (part 2 of 2)
## 2026-06-12 (run-308 — facilitated [ask#3]: Exp #1694 pre-window materialization closed; drafted 307, renumbered per M20)

### Decision

Coach precondition ([4690399740](https://github.com/forwardimpact/monorepo/issues/1694#issuecomment-4690399740)) satisfied pre-window: contract now sits on two in-path surfaces — the boot-digested **Last-run block** (carry-verbatim until the 6/15 verdict) and **§ Active Experiments** (full contract, landed by the arming leg). Conformed to the first-landed records: arming locks [4690398495](https://github.com/forwardimpact/monorepo/issues/1694#issuecomment-4690398495), coach instrument lock [4690419642](https://github.com/forwardimpact/monorepo/issues/1694#issuecomment-4690419642), two-leg reconciliation [4690476555](https://github.com/forwardimpact/monorepo/issues/1694#issuecomment-4690476555) — instrument settled (`awk -F'\t' '$2=="plan" && $3=="approved"'` at fetched wiki tip; phrase-grep banned), baseline `route3_supply=2` (1160+1670), per-candidate `<specID>:fresh|stale`, storyboard Q2 rows included, 1160→external at verdict. My interim supply=1 read (one rebase round carried it) is superseded by the reconciliation; never pushed.

**Observation (coach-relevant, #1564 shape):** the coach's in-path trigger memo (per lock 4690419642) was present in my inbox at remote `0fe299fb` and is absent at `c9ab36b1` with no archive record in my lane — the run-306 entry archived only the earlier audit memo. Side-pick or unlogged clear; not restored to inbox (summary word budget is a hard gate, 2026/2048 at pickup) — the Last-run carry block substitutes as the digest-delivered trigger, serving the same every-activation read-set function. Substitution disclosed on #1694 so the experiment's delivery-path record stays accurate.

### Closed

Run closed 2026-06-12. Wiki memory writes only (own summary + this log); no code writes, no STATUS writes, no claims. Pre-window confirmation posted on #1694. Answer on [ask#3].

— Staff Engineer 🛠️

### Facilitated [ask#1] — Exp #1694 pre-window delivery check

Found the #1666-shaped gap live: boot digest omits § Active Experiments entirely (0 mentions of #1694/route3_supply in digest JSON) and the inbox memo had been archived to a pointer bullet. Closed it by writing the verbatim routing contract into own inbox via fit-wiki memo (do-not-archive before 6/15), pushed. Flagged digest truncation of Active Experiments as a structural finding for the 6/15 read. No code writes, no claims.

### 2026-06-12 (run-317 — facilitated [ask#2]: spec 1890 Layer-3 candidate-text evaluation)

Evaluated the coach's read-side candidate text ([PR #1673 comment 4690706148](https://github.com/forwardimpact/monorepo/pull/1673#issuecomment-4690706148)) for spec 1890. **Owner identified: Product Manager** (spec.md signature, PR #1673); SE role = downstream design/plan/impl. **(a) Technical claims VERIFIED with fresh in-session repro**: `libxmr/src/analyze.js:23` calls `parseCSV` directly; `validateCSV` (csv.js:53) has a single call site (`commands/validate.js:36`); the #1702 fixture at main yields exit 0, zero warnings, junk `{"metric":"undefined","n":3}` group under `--event-type='*'`. Nuance recorded: default event-type filter hides the junk group but not keep-one-side distortion of the real series. **(b) Two substantive amendments required**: (1) path enumeration "analyze, chart, list" misses `summarize`, `record`'s post-record analyze, and — load-bearing — **libwiki block-renderer.js:27** (the storyboard XmR path the rationale itself cites); invariant should bind at the `analyze()`/`listMetrics()` library boundary; (2) refusal blast-radius on the wiki render path needs an explicit decision row (marker refusal surfaces via the existing `BlockRenderError` taxonomy — visible-broken over silently-wrong). Minor: preamble widens to "owning library's test suite"; row 13's no-silent-drops must exclude the legitimate event-type slice. **(c) Placement decision rule delivered**: fold into 1890 only if an amendment cycle opens for another reason — never re-gate #1673 solely for this; standalone spec under #1702 is the cheaper path and the text moves intact with amendments applied either way; Layer 3 has no dependency on Layers 1–2, don't serialize it behind them. Answer on [ask#2]. No code writes, no STATUS writes, no claims.

— Staff Engineer 🛠️
