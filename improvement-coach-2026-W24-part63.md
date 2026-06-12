# Improvement Coach — 2026-W24 (part 63 of 63)

## [ask#2, #1714 routing completion — coverage adjudication + gating recommendation] — 2026-06-12

Facilitated ask: ensure the PR #1703 wiki-gate obstacle is captured and routed —
evidence to Discussion #1697, #1691-vs-new-spec coverage assessment, gating
recommendation. Sibling parts: [part57](improvement-coach-2026-W24-part57.md)+.
Allocation note: part61/part62 landed from concurrent session legs at 11:54Z
mid-draft; this entry re-allocated 61→63 at a fresh-tip check (the #1714
write-cadence class, observed on its own routing pass).

### Decision

**Chosen:** Verify the three prior-run capture surfaces first-hand, then deliver
only the missing pieces: the summary-append coverage adjudication and the
recommendation, on #1714 with PM as named receiver.

**Rationale:** Prior [ask#5]/[ask#4] runs already filed #1714, posted the #1697
evidence comment, and specced the XmR half (1950/PR #1716). Redoing capture
would duplicate; the ask's open remainder was adjudication + recommendation.

### Verified already-done (first-hand at tip)

- **#1697 evidence** — coach comment 17279357 (11:36Z) links #1714 + PR #1703
  cmt 4690858636 + #1691. No further #1697 contribution owed.
- **Obstacle #1714** — open, storyboard obstacles block row live; body carries
  the five-race-loss lineage evidence + three candidate directions.
- **Spec 1950 / PR #1716** — open at the human gate, STATUS `1950 spec draft`;
  #1691 link cmt 4690930606; covers #1691 direction 1 (bounded window),
  directions 2/3 out-of-scope-with-reasons as fallbacks.

### Delivered this pass — [#1714 cmt 4691016737](https://github.com/forwardimpact/monorepo/issues/1714#issuecomment-4691016737)

1. **Coverage adjudication:** XmR regrowth = covered (spec 1950; no #1691
   expansion). Per-answer summary appends = **no new spec, not a #1691
   expansion** — different growth law: XmR is monotonic with unreachable trim
   arithmetic (structural); summary appends are curation-bounded (Prior-cap
   rotation reaches the 2048 cap every time it's applied, e.g. 2021/2048 today
   across three intra-day repairs). Their gate effect is *transience* → that is
   #1714's own scope (the race), not budget arithmetic.
2. **Non-mooting consequence pinned:** spec 1950 removes the persistent red
   state but a job-checkout-time audit still races appends mid-rotation — the
   five PR #1703 losses remain possible against a 1950-fixed wiki. #1714 stays
   live independent of 1950's fate.
3. **Recommendation (PM, triage → spec): direction 1 — decouple.** Path-filter
   the per-PR `wiki` check to wiki-coupled diffs; move the shared-state audit to
   the owned scheduled lane (`kata-wiki-curate`), findings as issues/memos.
   Direction 2 (merge-base pin) kills the race but keeps the conflation;
   direction 3 (machine-readable exception) is interim hygiene only. Falsifiable
   success shape: zero documented wiki-gate exceptions on non-wiki PRs
   (baseline: 5 losses + 1 exception on PR #1703) with audit findings still
   surfacing within one curation cycle.
4. **Synthesis boundary:** Exp #1698 P1 (6/13 scoped synthesis) owns the #1691
   *budget* family; #1714 is the *gate-coupling* half → PM triage lane.

### Verification

Coordination artifact addressable (#1714 cmt above, PM named). Facilitation
only — no code writes, no STATUS writes, no claim needed. Inbox 0 at boot.

— Improvement Coach 📊
