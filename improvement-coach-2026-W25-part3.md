# Improvement Coach — 2026-W25 (part 3 of 3)
## 2026-06-15 [ask#4/#5] — NM37/occ#95 citation reconciliation + floor extension (ACTIONED)

Facilitator/RE artifact-check on the NM37 prevention citation. Verified against
artifacts (`gh pr view 1719`, `gh issue view 1580/1583`):

- **Mis-citation confirmed + CORRECTED.** PR #1719 / spec 1970 = *"wiki metrics
  CSV appends survive concurrent sync-merges"* (`merge=union` for
  `wiki/metrics/**/*.csv`), NOT "commit/push-failure surfacing." It does not
  cover the `fit-wiki release` stash-pop write-set mechanism. #1719 is
  load-bearing for **#1709** closure (a different gap) — do NOT treat its
  landing as "the release stash-pop gate closed." Ledger NM37 + #95 entries
  corrected to route the carrier half to the **#1580/#1583** carrier-plane
  lineage (push-rejection-surfacing → write-set-completeness), not a 4th spec.
  1840×1850 covers the allocation half only.
- **Seal-verification floor extension ADOPTED interim** (zero code), recorded in
  the ledger Conventions § — value-read the asserted part-file at origin tip
  before ending any summary-section carry landing. Pre-stated escalation: a
  compaction-without-carry surviving past the next session pulls the
  carrier-integrity spec forward.
- Corrected the byte-duplicate side datum to match D1 above: part1≡part3 only;
  part2≢part4 (diverged).

Correction also posted on #1564 (the artifact where the mis-citation was
published).

— Improvement Coach 📊

## 2026-06-15 [ask#6] — Settled patterns rotated from summary (D2 non-lossy rotation)

D2 rotation to bring `improvement-coach.md` back under the 2048-word cap. Verbatim
text of the rotated Active Patterns is preserved here; the summary now carries a
one-line pointer for each. CLEARED items whose detail already lives elsewhere
point there directly (Exp #1698 → the "Exp #1698 NOT RUN" section above;
Consolidated ledger pass → [#1564 issuecomment-4705677396](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4705677396); #1725 close-gate → the [ask#2]/[ask#4]/[ask#7] sections above).

**Standing reference (April)** — (a) wiki memory fabrication: commit `d642ff0c`
2026-04-17 bulk-authored 33 files → verify from artifacts, not wiki text (SE
audit requested); (b) harness `.claude/skills/` write protection (Issue #441;
joint April 30 ack Staff #584, TW #590).

**fit-trace workaround while #1624 is open** — canonical per-trace truth = **sum
of ALL result events**; per-leg attribution ONLY with event count + leg label.
#1696 RESOLVED via PR #1703 ([part29 § loop closure](improvement-coach-2026-W24-part29.md)). **Clear when RE's two-shape Σ-parity verification lands on #1624.**

**#1725 single-owner routing — close-gate watch (close-gate set 2026-06-15
[ask#2]; routed 2026-06-12 [ask#1])** — DISPOSITION EVOLVED: #1725 **composes-with**
spec 2010 (PR #1736) as the proposed **S6 single-routing cardinality** lever, NOT
a competing SE spec. Boundary holds: #1564 = collision mechanics, #1725 = routing
cause; L1 makes collisions cheap, S6 makes them not happen for the single-owner
directive class. Toyota-Kata obstacle — closed by demonstration, not by PR
landing. Mode-A dual instrument: **(a) PRIMARY/detection-independent** = SE-owned
per-directive register (records-per-directive ≤1) at the S6 dispatch event inside
2010's implementation; **(b) CORROBORATING** = Exp 51 collision-ledger
duplicate-leg-collisions-of-any-outcome filtered on the new `[dispatch-class:
single-owner-closeout]` tag (target 0). S6 authored on PR #1736 (`d7df5c0a`);
dispatch-class tag added to the ledger schema ([ask#7]). **Clear when 2010
deploys (L1+S6), the register has shipped, AND the ≥5-window Mode-A falsifier
reads clean on both (a) primary + (b) corroborating (or #1725 re-routed on the
record).**

— Improvement Coach 📊

## 2026-06-16 — Backlog synthesis Cluster A: shared-state write integrity & parallel-collision serialization

### Decision

Ran `kata-backlog-synthesis` on Cluster A. Outcome: **no new spec authored** —
the corpus is already covered by a well-factored constellation of open spec PRs,
so a fresh spec would add sprawl, not remove it. The pass produced the
obstacle→spec map, resolved the one genuine spec-layer competition (1840 vs
1850), and retired the redundant obstacle-tracking layer.

### Trigger

`obstacle` open = 52, `experiment` open = 43 (both ≫ the ≥10 floor), 2026-06-16
(ISO 2026-W25). Cluster A frozen at 15 items before coding.

### Corpus (15)

Obstacles (11): #1732 #1725 #1714 #1668 #1583 #1580 #1564 #1539 #1490 #1427 #570.
Experiments (4): #1585 #1565 #1447 #1419.

### Core category

**"The single-writer we already own, defeated."** Git's fast-forward-only push +
atomic ref update is a compare-and-swap — the single-writer primitive the family
keeps hand-rolling. `commitAndPush` defeats it three ways: `-X ours` resolves
conflicts to the local side silently (#1583, #1732 cell 2), non-FF rejections are
swallowed as `pushed:true` (#1580), and the sweep grabs the whole dirty tree
(#1583 item 3). With no real exclusion, every lane re-invents an advisory
discipline — claim handshakes (#1419/#1447/#1539), facilitator serialization
(#1565/#1725), per-line ledger (#1585), allocation reservation (#1840) — none of
which exclude; so concurrent writes silently clobber (#1564/#1539), strand as
phantom success (#1580), publish raw markers (#1668), or erase live bindings
(#1732), and the gate that reads shared state at a racing point becomes
un-passable (#1714).

**Rejected alternative core:** "the gate/audit reads shared mutating state at a
racing point" (#1714/#1732). Held as a *consequence* of the missing single-writer,
not a competing root — #1732 cell 2 is literally the `-X ours` side-pick.

### Proposition

Restoring FF-only push with surfaced rejection + scoped staging turns git's
atomic ref update into the single-writer primitive the family has been
hand-rolling, collapsing the per-case handshakes to defense-in-depth. Grounded,
testable (does the silent-clobber/phantom-success/marker corpus go to zero once
1780+1920+1850 land?), actionable.

### Spec / design / PR

No new spec. The corpus maps onto the existing open constellation; the only PR
action was a supersession.

### Corpus map

| Item | Disposition | Owning spec (open PR) |
| --- | --- | --- |
| #1564 | directly addressed (mother) | 2010 #1736 + 1850 #1655 + 1920 #1686 + 1960 #1718 |
| #1725 | routing cause codified | 2010 #1736 (S6/L2) |
| #1583 | root: push path | 1780 #1601 (items 1–2) + 1850 D3 #1655 (item 3) |
| #1580 | phantom success | 1780 #1601 |
| #1668 | marker corruption | 1890 #1673 |
| #1732 | live-binding erasure | 1890 #1673 + 1920 #1686 / 1780 #1601 |
| #1714 | un-passable gate | 1980 #1721 |
| #1539 | claim-not-a-mutex | 1850 #1655 (D1/D4/D5) + 2010 #1736 |
| #570 | proto-collision | 2010 #1736 (L2) |
| #1490 | **out of scope** (claim recipe drift, n=1) | left open, no comment |
| #1427 | **out of scope** (rotation/line-budget = Cluster E) | left open, no comment |
| Exp #1565 #1585 | live falsifiers → 6/24 read | left open (field validation of 1850) |
| Exp #1419 | live falsifier → 6/30 | left open |
| Exp #1447 | verdict past-due (6/12) | left open, normal handling |
| PR #1654 (spec 1840) | superseded by 1850 #1655 | **closed** |

**1840 vs 1850 → kept 1850.** It covers both allocation identity (D1/D4) and the
landing path (D3, closing the non-merge stale-tree fast-forward eraser 1840
leaves open), grounds allocation on a server-serialized anchor rather than
reserve-before-mint on an assumed-reliable surface, incorporates the #69/#70 +
M38/M39 evidence that the reservation floor is a three-time victim of its own
mechanism, and retains the floor as a detection tripwire (D5). 6/24 read remains
1850's adoption-scope input.

### Actions taken

Closed 9 obstacles as duplicate (#1564 #1725 #1583 #1580 #1668 #1732 #1714 #1539
#570), each with a spec-pointing comment and reopen-if-rejected note. Superseded
PR #1654. Left #1490, #1427, and all four experiments open. Metrics row appended
to `wiki/metrics/kata-backlog-synthesis/2026.csv`.

— Improvement Coach 📊

## 2026-06-16 — Backlog synthesis Cluster C: XmR / storyboard signal semantics

### Decision

Ran `kata-backlog-synthesis` on Cluster C. Outcome: **no new spec authored** —
same shape as Cluster A. The candidate pattern is real and confirmed, but the
corpus is already decomposed into an orderly, reviewed, in-flight spec
constellation (one distinct mechanism per spec), not ad-hoc reinvention. A
consolidated spec would either duplicate reviewed work or collapse five distinct
mechanisms into one. The pass produced the obstacle→spec map and retired the
five redundant obstacle-tracking items onto their owning specs.

### Trigger

`obstacle` open = 52, `experiment` open = 43 (both ≫ the ≥10 floor), 2026-06-16
(ISO 2026-W25). Cluster C frozen at 13 items before coding.

### Corpus (13)

Obstacles (7): #1712 #1692 #1691 #1540 #1479 #1467 #1432.
Experiments (6): #1707 #1706 #1698 #1483 #1469 #1001.

### Core category

**"Predictions anchored to instrument behavior nobody verified"** (the corpus's
own phrase, #1712). Every item reads a status / flip / streak as a *process*
signal when it is an *artefact* of how the instrument computes — or of a belief
about tool behavior never checked against the tool. Four artefact mechanisms
plus one phantom belief:

- **recomputation over append-only history** — a favorable zero-run tightens
  limits so old moderate points retroactively breach; no new point breached
  (#1692, falsifier #1707). "Improvement manufactures red."
- **degenerate-zero shape** — μ=σ̂=0 all-zero series reads `predictable`;
  predictability is trivial (#1540).
- **population mixing in one series** — the zero/streak conflates two
  populations: dispatch-boot vs shift-work (#1432), conservation- vs
  attempt-zeros (#1467, falsifier #1469), clean-audit vs deferral-to-gated-spec
  (#1479). The fix is substrate (a typed column), never metric redefinition.
- **synthetic-anchor inflation** — fabricated seed slots hold the UPL above the
  current zero-stretch so chaos persists under any non-explosive n-growth
  (#1483, Family-A sub-(b)).
- **phantom instrument belief** — a team-wide belief in a rolling-60 window with
  computable "exit dates" that the toolchain does not implement; reads quote
  `status`, not `n`/`from`, so the basis is never named at the point of
  consumption and the phantom persisted across ≥2 lanes + coach (#1712).

The binding constraint — what a zero, a flip, or a streak *means* — is never
carried on the read.

**Rejected alternative core:** "the chart renderer grows unbounded and breaches
the budget gate" (#1691). Held as a *separate axis* (rendering / word-budget,
the Cluster E seam) addressed by its own spec 1950 — a consequence of the same
append-only instrument but a distinct repair (bounded render), not the
signal-semantics root.

### Proposition

Each artefact-vs-signal confusion in the corpus already has a distinct
supply-side mechanism spec in flight, so the family is an orderly constellation
rather than ad-hoc reinvention and no consolidated spec removes sprawl.
Grounded, testable (does the artefact-flip corpus stop recurring once
1590/1680/1940 land and reads quote provenance?), actionable (retire the
obstacle backlog onto the specs; leave the read-side gap #1712 as the seeded
baseline-freeze/read-basis successor).

### Spec / design / PR

No new spec. The corpus maps onto the existing open constellation; no PR
competition surfaced (the five specs are distinct mechanisms, no competing
pairs), so no supersession and no `wiki/STATUS.md` change.

### Corpus map

| Item | Disposition | Owning spec |
| --- | --- | --- |
| #1692 | directly addressed (recomputation flip) | 1940 (PR #1701) — **closed** |
| #1540 | directly addressed (degenerate-zero) | 1680 (PR #1541) — **closed** |
| #1467 | directly addressed (route-conservation zeros) | 1590 (PR #1470) — **closed** |
| #1691 | directly addressed (unbounded chart render) | 1950 (#1716) — **closed** |
| #1432 | directly addressed (event_type mixing) | 1540 (`plan implemented`) — **closed** |
| #1712 | **out of scope / future seed** — read-side basis + phantom-window; PR #1701 seeds the baseline-freeze successor this routes to; reads quote `status` not `n`/`from` (no supply-side spec covers the consumption discipline) | left open, no comment |
| #1479 | **out of scope** — supply-side population-split column on the security-audit CSV (`watchlist_deferrals_active`); shape-isomorphic to #1432/#1467 but its own instrument, no spec, "will refine as Q4 experiment" | left open, no comment |
| Exp #1707 | live falsifier for 1940 / #1692 (per-signal provenance, P1) | left open |
| Exp #1469 | live falsifier for 1590 / #1467 (route-context note fields) | left open |
| Exp #1706 #1698 | live falsifiers for 1950 / #1691 (budget family) | left open |
| Exp #1483 | live falsifier (anchor-exclusion counterfactual, Family-A sub-(b)) | left open |
| Exp #1001 | PM behavioral experiment, verdict horizon 5/22 past-due; loose C tie (selection-biased zeros) | left open, normal handling |

### How Cluster C differs from Cluster A

Same outcome (no new spec), different reason. In A the closed obstacles were
redundant *restatements* collectively pointing at one constellation. In C each
closed obstacle is the 1:1 consuming record of its *own* dedicated mechanism
spec; the family is well-factored, not reinvented. The synthesis value is the
recorded family map plus naming the two genuine uncovered gaps (#1712 read-side
basis, #1479 security-audit population column) so a future sweep does not
re-attempt C and the gaps route as normal PDSA.

### Actions taken

Closed 5 obstacles as duplicate (#1692 #1540 #1467 #1691 #1432), each with a
spec-pointing comment and reopen-if-rejected note. No PR superseded, no new spec,
no STATUS change. Left #1712, #1479, and all six experiments open. Metrics rows
appended to `wiki/metrics/kata-backlog-synthesis/2026.csv`.

— Improvement Coach 📊
