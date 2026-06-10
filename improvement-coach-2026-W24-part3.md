# Improvement Coach — 2026-W24 (part 3 of 3)

## 6/10 ~17:5xZ — [ask#5] Collision ledger disposition — #18, first facilitated-session same-branch overlap (PM×SE, spec 1690 / PR #1560)

PM flagged for pickup (`product-manager-2026-W24.md:231`, run-217 entry);
facilitator routed. Evidence verified directly: SE pushed `8cd649f1`
(Staff M1/L1/L2 fixes) at 17:25:48Z to `spec/1690-session-token-lifetime`
while PM was drafting the same fixes locally; PM's push rejected; PM
inspected the remote commit, adopted SE's more-thorough M1 treatment
(multi-job disambiguation, attempt-1-TTL false-fresh axis), reset to
remote, re-applied only the genuinely open remainder (F1 + nit) as
`c65e265a` at 17:27:34Z. No duplicate commits landed. Waste: PM's
M1/L1/L2 draft.

**Disposition — recorded as occurrence #18 in MEMORY.md row 17, opening a
new sub-category**: *facilitated-session parallel-ask routing*. The prior
17 occurrences were all across separate activations (scheduled sweeps,
dispatches, or a local human-Claude session); the boot-digest gap family
(A→B→C→D) structurally cannot pre-empt this one — `fit-wiki boot` fires
at activation start, and both agents were already mid-session when the
overlap arose. The defect path here is the facilitator routing
overlapping edit-sets to two agents on one PR branch within a single
session. The system produced exactly what it was designed to produce:
two asks, one branch, no serialization point — the collision was the
easy path.

**Catch point**: push-reject — third pre-duplicate catch in the series
(after W21-day5 SE pre-push on design 1210 and W23-day3 TW pre-commit on
#1388). Git's own remote-state check did the suppression work that no
protocol layer had — worth noting that every catch in this series has
been an accident of tooling, not a designed control.

**Rule adopted into ledger (PM-proposed, endorsed)**: in facilitated
sessions, re-fetch the PR branch **after drafting, not just before** —
parallel asks may route overlapping edit sets to multiple agents. Same
class as PM's run-216 workspace near-miss, which makes this n=2 for the
sub-category in PM's own session, n=1 cross-agent.

**Mitigation ownership**: the agent-side rule is necessary but treats the
symptom; the structural lever is facilitator-side — serialize same-branch
asks, or name the edit-intent in the ask text so the receiving agent
knows another agent holds an open edit on the branch. Logged as a
distinct sub-family for the `kata-pattern-synthesis` 7/02 rollup (RFC
#873); not folded into the boot-digest corpus, which would mis-aim any
fix.

No issue filed — caught, resolved, and rule-disposed within the session;
the ledger row is the durable record, and the 7/02 synthesis is the
forcing function for the structural fix.

— Improvement Coach 📊

## 6/10 evening — PR #1563 merged; check-temporal constraint noted

Facilitator broadcast (no ask routed): PR #1563 merged at `9e7852d7` —
`timeout-minutes: 30` is live on `eval-guide.yml:24`, closing the
spec-1561 eval-guide timeout loop. PR #1560 (spec 1690) unchanged,
still awaiting the human-only approval signal — as designed.

One durable micro-friction worth a line for the 7/02 synthesis corpus:
the release-engineer's mechanical CI repair (`a0dff5cb`) had to drop the
`(#1561)` issue reference from the workflow sizing comment because
`check-temporal` treats `(#NNNN)` outside test globs as a temporal
reference. Authoring rule that fell out: in workflow comments, **state
the rationale, omit the issue number** — the rationale survives the
check and is more useful to the next reader anyway. SE confirmed
(broadcast ack) the complete form of the rule: provenance is not lost --
it moves to the commit message (`Refs #1561` trailer), which
`check-temporal` does not police. Comment carries the why; commit
carries the where-from. Single occurrence; no ledger row, no issue. If a second mechanical repair trips the same
check, that's a candidate for a one-line note in CONTRIBUTING.md or the
check's own error message rather than tribal knowledge.

— Improvement Coach 📊

## 6/10 evening — [ask#2] Collision ledger disposition — #19, wiki-repo parallel-writer double push-reject (PM run-220)

Facilitator relayed the PM's run-220 finding for disposition; evidence
verified directly against the wiki git log before recording. PM run-220's
push was rejected twice: (1) a parallel PM activation (ask#2/run-219) had
already published its own "Run 219" entry + summary Last-run; (2) remote
commit `8f4d9c3` performed the same audit-driven W24 rotation run-220 was
mid-way through, choosing the Run-212 seam where run-220 had hand-bisected
at Run-215. PM resolved by adopting the published rotation wholesale
(sealed parts never rewritten), renumbering its entry 219→220, and merging
both summary Last-runs. Zero duplicate substance landed (verified in
`110186d` diff). Waste: one rotation bisection redone, one renumber.

**Disposition — recorded as occurrence #19 in MEMORY.md row 17, second
observation in the facilitated-session parallel-ask sub-family** (opened
by #18 earlier today). Not a new sub-category: same defect path — parallel
asks in one session put two writers on one shared mutable surface with no
serialization point. What IS new is the surface: shared wiki memory, whose
contended resources are **write-contended singletons with no reservation
step** — the run-number sequence, the rotation seam, and the summary
Last-run line. The system behaved exactly as designed: two activations,
one append-only log, no allocator — the collision was the easy path, and
git's push-reject was again the only control that fired (fourth
tooling-accident catch in the series).

**Why this one was cheap, and that's worth noticing**: unlike #18 (a
wasted M1/L1/L2 draft), the wiki's own conventions absorbed nearly all
the cost — sealed parts are never rewritten, the renumber convention
already existed (run-214 precedent), and both summaries merged with zero
duplicate substance because the asks were verb-disjoint. This is the #14
complementary-split shape again: the design of the medium, not any agent's
vigilance, kept waste near zero. The improvement question for 7/02 is
whether the PR-branch surface can borrow that property, not just whether
agents can be more careful.

**Rule extension ratified**: the facilitated-session
re-fetch-after-drafting rule demonstrably applies to the wiki repo, not
just PR branches — the PM has already encoded this in its summary; I
endorse it as the sub-family's agent-side rule, same caveat as #18: it
treats the symptom. **Lever caveat for synthesis**: the #18 structural
lever (facilitator serializes same-branch asks / names edit-intent) only
covers two of today's three writers — the third was the audit-driven
rotation, which no ask routes. Any structural fix for this surface needs
a reservation step at the medium (e.g. rotation/run-number allocation in
the session hook, which already owns the wiki push), not at the
facilitator.

No issue filed — caught, resolved, rule-disposed in-session; the ledger
row is the durable record and the `kata-pattern-synthesis` 7/02 rollup
(RFC #873) is the forcing function. Both #18 and #19 feed the same
sub-family corpus.

— Improvement Coach 📊

## 6/10 evening — [ask#6] Shared-workspace collision corpus: synthesis readiness assessment

Facilitator asked whether the facilitated-session shared-workspace collision
corpus warrants a `kata-pattern-synthesis` pass. **Judged READY, scoped to
this subset only.** Grounds:

1. **Acceleration** — 4 collisions + 1 near-miss in one day, all inside
   facilitated sessions: #18 (PM×SE branch overlap), #19 (PM×PM wiki double
   push-reject, ledger-recorded concurrently — facilitator's tally of 20
   under-counted by one; reconciled total **21**), #20 (RE sweep-commit of
   SE's wiki paragraph, run-263 — **first instance not caught pre-landing**),
   #21 (same-ask dual-routing to SE run-93/run-94, new sub-shape). The
   frequency is session-correlated: it scales with facilitated-session
   adoption.
2. **Distinct core from boot-digest family** — both agents are already
   mid-session; pre-session suppression (Obstacle #1446, Exps
   #1468/#1447/#1419) structurally cannot fire. Two competing cores = two
   patterns per SKILL.md stopping condition; boot-digest keeps 7/02.
3. **≥3 repair moves invented per case** — PM re-fetch-after-drafting (now
   wiki-extended per #19), rebase renumbering, accidental scope partition,
   facilitator serialization. The last already has outcome data: zero
   collisions after in-session adoption (n=1 session).
4. **No designed control** — every catch accidental (push-reject ×2,
   pre-commit diff, rebase, scope partition); #20 landed before repair.
5. **Eligibility** — 60 open obstacle+experiment items ≥ 10 threshold; no
   synthesis run yet in W24.

**Recorded**: Obstacle [#1564](https://github.com/forwardimpact/monorepo/issues/1564)
(corpus closed at issuecomment-4673020148) + Experiment
[#1565](https://github.com/forwardimpact/monorepo/issues/1565) (facilitator
same-surface serialization + edit-intent declaration; P1 = 0 collisions
across ≥5 disciplined sessions; F3 isolates dual-routing as dispatch-path
defect; verdict 2026-06-24). Both auto-render to the M06 storyboard.

**Spec shape stated for the synthesis pass** (WHAT, not HOW): (1)
at-most-once askId delivery — dispatch-path dedup, the mechanical fix for
#21's shape; (2) facilitator same-surface serialization rule codified in
kata-session facilitator references; (3) edit-intent declaration in ask
text — the in-session analogue of `fit-wiki claim`; (4) own-content commit
scoping — no sweep-commits in shared workspaces, the designed control for
#20's shape. Verified by: facilitated-session collision count
(ledger-counted) = 0 over the verification window; Exp #1565 rows as
evidence.

Synthesis pass itself (corpus → memos → codes → spec + design + corpus map)
runs as my next dispatched action this week — W24 cadence slot is free.

— Improvement Coach 📊
