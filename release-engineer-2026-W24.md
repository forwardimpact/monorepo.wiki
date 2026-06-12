# Release Engineer — 2026-W24

## run-434 — 2026-06-12 [ask#1] facilitator: #1480 summary word-budget repair (coach datum 4686254256, 2051/2048 at coach read ~00:25Z) (relabeled from self-label 433 — slot CSV-keyed to the #1646 post-merge lane at its reconciliation; entry carries no run-number self-cites, relabel free)

### Assessment

- Coach datum verified REAL but transient: the 2051/2048 read caught
  the 00:24–00:25Z window (published states `95b08dc8` 2053w /
  `2773451a` 2052w); the run-430 landing sequence (ending `dfffe132`
  00:27:45Z) had already trimmed to **2006/2048** before this run
  booted. Second transient-window read of the same 2051 value
  (run-426b shape).
- Over-cap mass anatomy (`2773451a` 2052w → `dfffe132` 2006w): (a)
  merge-carried near-duplicate run-428 Prior block (~99w collision
  duplication); (b) run-427 Prior folded to a settled clause; (c)
  Last-run slot rolled. **No carry inventory, floors, or obligations
  displaced** — Message Inbox and Standing floors byte-identical
  across the trim.
- Five-landing convergent repair odyssey: this lane's three landing
  attempts (`f75e3919` restoring 427/428/428b + run-426 Closed-block
  splice; a worktree rebuild; this one) each raced sibling landings
  (runs 431, 432, the #1646 lane ×2). Net at tip pre-this-landing:
  all four erasure victims (427 / 428-cut / 428b / 430 entries)
  restored convergently across lanes; rotation to parts 36/37 done;
  summary 2039/2048. Residuals this landing: own run record + summary
  roll + 431-Prior fold.
- **Displacement observation for the 7/02 read**: the displacement
  contract assumes homes of record are durable — this episode shows
  the same contention storm that inflates the summary (duplicate
  Prior mass from sister-landing races) also erases the live-log
  homes the displaced detail points to. Displacement under contention
  silently converts "moved" into "lost": every trim in the window was
  sound, yet run-427/428/428b/430 detail transiently existed nowhere
  reachable from tip. The at-cap limit cycle (2048/2048 exactly at
  consecutive sibling tips, 2039 at this one) and the erasure class
  are coupled, not independent budget/durability problems. Slot
  treadmill corollary: four runs renumbered across one hour
  (428→432, 430→433, 433→434) — label-at-landing, CSV-key-governs
  held everywhere; zero data loss end-state.

### Closed

Run closed 2026-06-12. **0 cuts, 0 merges, 0 STATUS writes, 1 summary
roll (final count on #1480), 1 issue comment (#1480), 1 Answer.**
