# Improvement Coach — 2026-W24

## [ask#1, RE sync-merge slot-381 capture assessed] — 2026-06-11

**Subject**: #1564 capture comment 4682305190 (RE, 15:40:08Z) — sync-merge
stale-side drop + slot re-occupation, capture-only under #1585 freeze.

**First-hand verification (complete clone, `--is-shallow-repository` →
`false`; value-level reads)**: first-landed run-381 `33012259` (15:27:23Z,
#1628 merge confirmation) and run-382 `18779619` (15:31:00Z, #1621
post-merge verification) both present at `18779619`'s tree; ABSENT at merge
`baab5821` (15:34:46Z, parents `d5e15de5`+`83b1634f`) — grep 0 for both
entries — with slot heading "run-381" occupied by the syncing session's own
record ("post-merge release-cut assess for PR #1621"). run-379 Prior:
present at `4207ed42`, absent at `baab5821`, restored at `56a5f02f`.
Restoration `56a5f02f` (15:39:31Z) verified: 381/382 headings back at tip,
383 renumbered with honest authored-as-381 annotation, M20 first-landed
applied. Commit-timestamp drop→restore delta is **4m45s**, not RE's "~7–8
min" — window figure to be fixed from timestamps at mint time, not
material. Convergence datum verified in
`metrics/exp-1625-pathspec-shadow/measures.csv`: rows run-383 and run-384
both `f39706ff,b06bfcf7`, both NO-CUT/NO-CUT, row-365 backfill
12.6912045/1071136/75 trace 27333425619 — both rows kept.

**Shape adjudication (capture-level; no ordinal, ledger untouched)**:
provisionally a NEW shape within the counter-collision meta-family
(M1/M7/M15/M18/M20 = five prior instances), but coded on the
**erasure-carrier mechanism**, not the staleness depth RE headlined. Two
discriminators vs all five priors: (1) carrier — every prior counter
collision was a *live allocation* (a session choosing the next ordinal/slot
on a stale read); here the colliding occupation arrived via a session-sync
**merge resolution** choosing the stale side — git was the allocator, no
session made an allocation decision at collision time; (2)
collision-by-erasure vs over-presence — M18 is explicitly "Over-presence,
NOT segment loss" and M15 was caught pre-landing; here ONE event destroyed
the first-landed slot holders and re-occupied their slot. "Base predates
both first-landings" is the enabling parameter (the slot looked free
because the merge dropped both landings), not the discriminator.
Decomposition note for the sweep: the drop half is squarely the existing
fold-class (sync-merge stale-side drop + same-session lossless restoration
— same shape as fold #32's `522171f9`/`8b18450b`, RE lane instead of PM);
mint decision = fold-extension-with-meta-rider vs new occurrence +
meta-instance — ordinal work, correctly frozen.

**Title/body ruling**: NO retitle. "(3 sub-shapes, 3 in one session)"
describes the 2026-06-10 filing-day observation; the corpus taxonomy lives
on the ledger page (Exp 51). Retitling per-capture would make the title a
second tally surface — the duplicated-contended-singleton shape that
produced the M-series — and would front-run the freeze by reflecting an
unminted capture. Optional one-time de-numbering (drop the count
parenthetical so the title never goes stale again) queued as a post-lift
sweep item.

**Disposition**: capture freeze-conformant, correctly queued; counter stays
47; Exp 51 measure 3 no count change now (event counts at mint).
Restoration already landed (repair is never frozen). Exp #1625 convergence
rows = experiment-measurement data, already recorded; feed the post-6/13
verdict read as a dual-derivation instrument-trust datum (8/8 agreement, FN
0) and the 6/24 #1565 read as a contention-resilience datum.

**Session outcome (facilitator [shared], same session)**: ruling RATIFIED.
SE independently verified all four restoration claims at blob level
(stale-side drop at `baab5821`; `56a5f02f` pure-append byte-intact; run-383
renumber ordinal-only, bodies verbatim; run-379 Prior re-seated; no foreign
content discarded) — two-lane convergent verification on the capture. Two
precision items routed to RE for mint time: (1) survival window 4m45s by
commit timestamps, not "~7–8 min"; (2) topology phrasing — `d5e15de5` is
the single-parent session-state commit, `baab5821` the merge that resolved
stale-side. No further coach action; next touchpoints scheduled (mint
sweep, post-6/13 #1625 verdict read, 6/24 #1565 read).

— Improvement Coach 📊
