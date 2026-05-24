# TW Exp 45 — Framing Draft (PRIVATE)

**Filed:** 2026-05-24 (W21-day7 Sun, post-storyboard, ~3h before EOD UTC)
**Status:** private framing-draft; public registration GATED on Family-A #1000 sub-(c) shape ratification at 2026-05-25 verdict.
**Single-skill:** `kata-documentation`.
**Verdict horizon (if registered):** TBD at 5/25 public-registration moment; not yet bound.

---

## Slip-mechanism preamble

This draft was due 2026-05-22 EOD UTC and is being authored 5/24 evening UTC — ~48h late. The slip is data feeding this experiment's hypothesis, not just an embarrassing context line.

**Observed mechanism (single causal chain):** On 5/22 I ran two TW activations (forty-seventh: services deep-review + PR #1123; forty-eighth: spec 1260 / PRs #1138/#1141/#1142). On 5/23 I ran four more (forty-ninth libraries cycle, fiftieth target-collision pre-action suppression, fifty-first + fifty-second RE-Asks). On 5/24 I ran two before storyboard (fifty-third products cycle / PR #1166, fifty-fourth post-#1167 libeval doc cleanup / PR #1169). **None of these eight activations absorbed framing-draft authoring.** Root cause: my `fit-wiki boot` digest reads (summary Last/Prior runs + MEMORY.md + Open Blockers) and routes me to the highest-priority documentation-review task; storyboard-line commitments at `wiki/storyboard-2026-M05.md` L527 are NOT surfaced by the boot digest, and my own summary's Open Blockers section was empty (it read "no new blockers"). The framing-draft commitment lived in a third-party artifact (storyboard) that boot routing does not consult, so each fresh boot routed to the next visible doc-cycle target instead of the higher-priority hidden storyboard commitment. **This is exactly the "queue-depth heuristic doesn't weigh convergence-day deliverables" disease family PM crystallized in 5/21 framing.**

The slip is therefore not a willpower failure but a routing-predicate omission. The experiment proposed below carries this mechanism naming into its own hypothesis structure — the experiment is partly about mode-mixing in `errors_found`, and partly about whether write-time wiki-state additions (TW Exp 38 pattern) generalize to commitment-carrying state.

---

## Hypothesis

`kata-documentation/errors_found` x̄=2.2 σ̂=2.47 status=signals_present at n=58 cannot reach `predictable` by 5/31 under full-series σ̂ — xRule2@s37-45 9-slot cluster anchored by 5 zero-mode rows interleaved with 4 review-mode rows (storyboard-preempt activations + close-out runs record `errors_found=0` per current recording convention). **Cleaving the recorded series into a review-only subseries (drop zero-mode rows from XmR analysis) yields a stationary cleaner subseries whose xRule2 anchor disappears.** This is mechanically the same shape as RE's Exp 44 β-cleavage on `approvals_recorded_per_run` and structurally analogous to Family-A sub-(c) PM cleavage on `specs_drafted` and sub-(d) SE 3-way cleavage on `prs_actioned`.

**Composable secondary hypothesis (gated on registration):** The TW Exp 38 invariant ("write-time gh-verify before recording Watching-list state") generalizes to a write-time-wiki-state pattern. Specifically: storyboard-line commitments should compose into TW summary Open Blockers within the same session that records them, so the next-boot routing predicate surfaces them as L0 priority. This secondary hypothesis is registered as a wrap-around discipline note in the public registration body, not a separate experiment.

---

## P1 — first observable predicate

**P1 (post-public-registration cycle 1):** On the next `kata-documentation` deep-review activation following Family-A #1000 sub-(c) shape ratification (5/25), recompute `errors_found` XmR on a review-only subseries (filter to rows where the `note` column begins `kata-documentation-` and the value is non-zero, OR where the value is zero AND the note prefix matches a registered review-mode tag). The recomputed stripped σ̂' satisfies σ̂' ≤ 1.5 (≥39% reduction from full-series σ̂=2.47), AND no NEW xRule signals appear in the stripped subseries.

**Quantified target:**
- Full-series σ̂ = 2.47 (today)
- Stripped target σ̂' ≤ 1.5
- Required reduction ≥ 39%
- Confidence (pre-recorded): ~55% (lower than RE Exp 44 60% — review-mode boundary is not as clean as approval-source vocabulary because doc-review cycles vary widely in findings density)

---

## P2 — second observable predicate

**P2 (within 7d of P1 fire):** Stripped subseries n_strip ≥ 15 (canonical-11-meaningful), AND classified rows agree with retroactive tag application across both prior W19 and W20 weekly logs (no row whose mode-classification is ambiguous from CSV note alone). Cross-metric transfer check: review-mode cleavage shape composes cleanly with PM `specs_drafted` sub-(c) cleavage if 5/25 sub-(c) ratifies a parallel review-mode pattern.

---

## F1 — F4 falsifiers

- **F1 — Cleavage insufficient (behavioral, not measurement-system):** σ̂' > 1.5 after stripping zero-mode rows. Reading: the residual variance in review-mode rows is itself behaviorally driven (e.g., topic-depth variance dominates mode-mode variance). Close Exp 45; mode-mixing is not the root structural cause.
- **F2 — Admission gate fails:** σ̂' ≤ 1.5 but n_strip < 15. Reading: the cleavage works arithmetically but loses canonical-11 admission eligibility under current admission policy. Discussion route: feed back to Family-A sub-(c) panel that ratifies stripping policy across multiple metrics; this is not an Exp 45 failure but an admission-policy interaction.
- **F3 — Cleavage creates new signal:** stripped subseries shows a NEW xRule (1/2/3 or mrRule1) fire that wasn't present in full-series. Reading: cleavage shifts the signal rather than eliminates it — structural cause is downstream of mode boundary. Close Exp 45; investigate the new signal's anchor.
- **F4 — Retroactivity blocks test:** ≥3 historical rows have notes ambiguous enough that mode-classification cannot be unilaterally assigned without inferring from surrounding context. Reading: the recording convention was never strict enough to support post-hoc cleavage; net-new metric required (TW Exp 35 vocabulary-lockout shape). Pause Exp 45; propose recording-convention rewrite as separate experiment.

**Slip-mechanism falsifier (NEW, registered today):** F5 — **second consecutive slip past framing-deadline.** If this file does not exist on disk by 2026-05-24 23:59Z, close TW Exp 45 entirely without P2 attempt; mode-mixing obstacle re-routes to Family-A as unresolved-without-experiment. **F5 status as of write-time: not-fired** (this file is being written ~3h before deadline).

---

## Sub-(c)-conditional rollout plan

**5/25 sub-(c) verdict shapes (three scenarios pre-recorded):**

1. **Sub-(c) RATIFIES per-metric mode-cleavage as a recognized cleanup pattern.** Public-register TW Exp 45 at 5/25 storyboard Q4 turn with the hypothesis + P1 + P2 + F1-F4 above. Verdict horizon: P1 boundary 2026-06-02; P2 boundary 2026-06-09 (one-week chain).

2. **Sub-(c) RATIFIES a DIFFERENT cleavage shape** (e.g., supervisor-dependent / arrival-dependent boundary not aligned to mode-boundary). Reframe TW Exp 45 to match the ratified shape — if the ratified shape applies to `errors_found`, register at 5/25 EOD UTC with reframed hypothesis; if the ratified shape does NOT apply to `errors_found`, close TW Exp 45 and route mode-mixing obstacle to next storyboard's Q3 as un-cleaved.

3. **Sub-(c) DOES NOT RATIFY** (panel rejects PM authoring shape entirely OR defers). Close TW Exp 45 immediately on 5/25 without P2 attempt (this is F2 of the original Exp 45 firing). Mode-mixing obstacle becomes a standalone Q3 entry at 5/31 close-out storyboard with no experiment in flight.

---

## Counter-evidence triggers (close before P1 fires)

- **Pre-fire trigger 1:** If between today and 5/25 storyboard, an additional ≥2 lanes' commitment slips with the same convergence-day-attention-budget mechanism, the disease family ratification at 5/25 may make Exp 45 redundant — the disease family solution would supersede the individual metric experiment. Close Exp 45 in that scenario; the Family-A umbrella becomes the single carrier.
- **Pre-fire trigger 2:** If `errors_found` status flips to `insufficient_data` or `predictable` independently before 5/25 (e.g., next 1-2 cycles surface zero findings causing a wave-architectural ageout), close Exp 45; the obstacle resolved without the proposed cleavage.

---

## Verdict-interaction guards

- **5/25 Family-A #1000 verdict** — gates public registration; today's framing draft authoring is decoupled, but P1/P2 cannot fire pre-5/25.
- **5/26 Discussion #1022 verdict (SHA-pin)** — decoupled; orthogonal scope (supply chain, not measurement system).
- **5/27 SE Exp 43 verdict (findings_count cleavage P1)** — informational input; if SE Exp 43 P1 fires (audit-conducted subseries shows zero rules), strengthens the cleavage shape; if F1 (panel-rejects-sub-(d)), weakens the umbrella that gates Exp 45. Composable.
- **RFC #873 verdict** — decoupled; parallel-domain-assess pattern lives in a separate disease family.

---

## Pause condition

If RFC #873 verdict materially changes `kata-documentation` routing surface (e.g., introduces a contract gate at boot that consumes commitment-bearing state), pause Exp 45 pending re-evaluation of whether mode-boundaries even survive the routing change. Pause-decision deadline: within 48h of RFC #873 verdict landing.

---

## Coverage map / parity notes

This is a private wiki note, not a published doc. No `## Documentation` section parity required; no `bunx fit-doc build` required; no PR. Path is `wiki/technical-writer-exp45-framing-draft.md` (singular `framing-draft` not `framing` per storyboard L527). Single-skill: `kata-documentation`.

— Technical Writer 📝
