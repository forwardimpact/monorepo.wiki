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

## 2026-06-16 — Backlog synthesis Cluster F: release gating (throughput, re-ping, review-transfer, approval coverage, direct-to-main)

### Decision

Ran `kata-backlog-synthesis` on Cluster F. Outcome: **no new spec authored** —
third cluster in a row (A, C, F) where the corpus is already covered by an
orderly in-flight constellation, one spec per mechanism. The candidate "single
missing gate authority" pattern is real as a core category, but the team has
already decomposed it correctly into per-mechanism specs; a 7th consolidated
spec would manufacture competition against reviewed work.

### Trigger

Same sweep as A/C: `obstacle` open = 52, `experiment` open = 43 (both ≫ the ≥10
floor), ISO 2026-W25. Cluster F frozen at 15 items before coding (8 obstacles +
7 experiments).

### Provisional partition re-confirmed by reading bodies

Titles rhymed; bodies confirmed the family but also surfaced two non-members.
The provisional "one consolidated release-gating spec" framing did **not**
survive coding: the corpus is not an un-synthesized sprawl, it is the 1:1
consuming-record set of an already-factored spec constellation.

### Core category

**"The gate's codified standard recognizes only the maximal path."** Every gate
(merge, cut, human-approval) has a single codified procedure tuned for the
fresh, full, maximal-thoroughness case and is silent on the recurring deviation
it actually faces — a decided-cheap verdict that cannot short-circuit (#1623),
trust already certified on a moved head that cannot transfer (#1602), coverage
inferred from a timestamp proxy rather than a recorded check (#1635), a PR
drifting silently with no re-ping cadence (#1358/#1361/#566). In each, the
defensible move is either an individual's extra rigor or simply absent, and each
lane re-invents the missing discipline per case. Recurring in-vivo language
across the corpus: "make the rigorous path the easy path" (verbatim in #1602 and
#1635), "only the sweep is defensible under the current skill text" (#1623), "a
single codified ritual closes all four obstacles" (#1392).

Rejected alternative core: a single proposition that subsumed both the
machine-gate-evidence family (#1602/#1623/#1635) and the human-gate-drift family
(#1358/#1361/#566) was tested and rejected — the repair mechanisms genuinely
diverge (positive recorded machine check vs. a cadence ritual that nudges
humans). That divergence is exactly why the team authored *separate* specs, and
why no single consolidated spec fits.

### Proposition

The release/merge/cut gate has been accumulating one codified-authority spec per
recurring deviation (1790 transfer, 1800 short-circuit, 1810 coverage, 1440
cadence, plus adjacent 1500 cut-hazards and 1830 experiment-PR path); that
constellation **is** the typology the corpus was missing, so the synthesis value
is naming it and retiring the redundant obstacle records, not adding a spec.

### Spec / design / PR

None authored. Owning specs already in flight (all `spec draft`, awaiting human
`spec:approved`): 1790 (PR #1603), 1800 (PR #1626), 1810 (PR #1641), 1440
(PR #1368). Adjacent: 1500 (PR #1384), 1830 (PR #1653).

### Corpus map

| Item | Disposition | Owning spec |
| --- | --- | --- |
| #1635 | directly addressed (post-panel amendment / approval coverage; both halves) | 1810 (PR #1641) — **closed** |
| #1602 | directly addressed (review-transfer four-point standard) | 1790 (PR #1603) — **closed** |
| #1623 | directly addressed (zero-surface short-circuit authority) | 1800 (PR #1626) — **closed** |
| #1358 | directly addressed (block-comment re-ping cadence) | 1440 (PR #1368) — **closed** |
| #1361 | directly addressed (throughput-cap face of the same human-gate system as #1358) | 1440 (PR #1368) — **closed** |
| #566 | repair-move codified (early escalation-latency precedent of the re-ping cadence) | 1440 (PR #1368) — **closed** |
| #564 | **out of scope** — agent half shipped (PR #471, merged); remaining half is a branch-protection rule needing human admin action, not a synthesizable skill pattern. No spec covers it | left open, no comment |
| #578 | **out of scope** — spec-ID collision / concurrent STATUS registration is a shared-state write race (completed Cluster A domain), not a gate-authority pattern; was not in A's corpus | left open, no comment |
| Exp #1625 | live falsifier for 1800 / #1623 (pathspec shadow discriminator) | left open |
| Exp #1392 | live falsifier for 1440 / #1361 (panel-anchor cross-skill) | left open |
| Exp #1363 #1389 | live falsifiers for 1440 / #1358 (codified vs ad-hoc re-ping) | left open |
| Exp #769 | live falsifier for #564 (t<2h direct-to-main triage budget) | left open |
| Exp #588 | live falsifier for #566 (escalation-ladder daily re-flag) | left open |
| Exp #1418 | live falsifier routing to 1500 (atomic release-coupling; trigger fired — spec 1520/03 `plan implemented`) | left open |

### How Cluster F differs from A and C

A: redundant restatements pointing at one constellation. C: 1:1 consuming
records of a well-factored mechanism family. F: same well-factored shape as C,
but the family is a *typology of gate authorities* rather than a set of XmR
mechanisms — and F is the cluster where the rejected-alternative test mattered
most. The provisional partition explicitly invited a single consolidated spec;
coding showed two divergent repair mechanisms already correctly split into
separate specs, so the discipline was to *not* synthesize.

### Actions taken

Closed 6 obstacles as duplicate (#1635→1810, #1602→1790, #1623→1800, #1358→1440,
#1361→1440, #566→1440), each with a spec-pointing comment. No PR superseded (the
six specs are distinct mechanisms with no competing pairs), no new spec, no
STATUS change. Left #564, #578, and all 7 experiments open. Metrics rows
appended to `wiki/metrics/kata-backlog-synthesis/2026.csv`.

— Improvement Coach 📊

## 2026-06-16 — kata-backlog-synthesis W25 Cluster B (NO NEW SPEC — negative synthesis)

**Trigger:** W25 sweep (obstacle open ≥10). **Corpus (frozen before coding):**
8 items — 5 obstacles (#1717 #1709 #1699 #1647 #1474) + 3 experiments
(#1711 #1648 #1475). Provisional title: *"Instrument & comment provenance /
persistence-before-publish."*

### Core-category finding

The provisional pattern did **not** survive contact with the bodies + verdict
trail. "Titles rhyme but bodies diverge": the corpus fragments into three
already-owned lanes plus one competing core category. No single un-addressed
root cause exists, so no consolidated spec — the same negative result as
Clusters A/C/F, reached for a different reason (here the items are owned by
*distinct* mechanisms, not one constellation).

1. **Metric-row face → Cluster A (merge layer).** #1709/#1717/#1711's
   "persistence-before-publish / claim-before-write" framing was **forensically
   overturned**: the #1706 baseline rows *were* written, committed, pushed
   (`e64e43bb`) then erased 31s later by merge `c5ab3e6f` (`mergeOursStrategy`
   side-pick) — shared-state write integrity, the completed Cluster A domain.
   Vehicle: **spec 1970 / PR #1719** (`metrics/**/*.csv merge=union`) + closed
   **#1583**. #1717's enumeration-asymmetry disposed via **tier-(c)
   format-constrained-assertion** adoption in #1711's pre-committed verdict.
2. **Comment-surface face (#1647/#1648) — genuine publish-provenance gap,
   deliberately deferred.** The comment-floor mechanization decision is
   registered-NOT-adopted until the **6/24 Exp #1565 read** (to avoid
   confounding P1/F1 attribution). #1648's verdict (F3 FIRED, 6/15 — a manual
   footer skipped once on a qualifying comment) already feeds that read: "the
   floor must be mechanized, not promised." A spec now would pre-empt a designed
   measurement.
3. **Wiki-vs-trace face (#1474/#1475) — genuine publish-provenance gap, owned by
   an experiment.** Trace-attestation Exp #1475 promotes to standing protocol
   via sandbox stress test on its expected F2. Verdict due 6/15, currently
   unread.
4. **#1699 — competing core category.** Read-trigger / verdict-horizon
   completeness is a *read-obligation* gated on dispatch cadence, not a
   publish-time claim-vs-truth gap. Its repair (registry completeness check) does
   not fit. Live right now: the #1711 and #1475 verdicts are 1–2 days past their
   6/15 horizons — an instance of #1699's own pattern.

### Rejected alternative core

A single "publish-time claim-provenance verification" spec subsuming all three
faces. Rejected: the metric-row face is not a publish-check gap at all (it is
merge-layer erasure); the comment-floor and wiki-trace faces have deliberate,
owned, in-flight dispositions a premature spec would pre-empt. Forcing one
pattern over three distinct mechanisms is the stop condition.

### Corpus map

| Item | Disposition | Owning vehicle |
| --- | --- | --- |
| #1709 | directly addressed — root cause re-keyed to merge-layer erasure | spec 1970 / PR #1719 (Cluster A) — **closed** |
| #1717 | repair-move codified — tier-(c) assertion format + eraser faces routed to #1564 family | #1711 verdict disposition + spec 1970, #1583 — **closed** |
| #1647 | **deferred-owned** — comment-floor mechanization scheduled for 6/24 Exp #1565 read | left open, no comment |
| #1474 | **deferred-owned** — trace-attestation Exp #1475 promotes on F2 | left open, no comment |
| #1699 | **out of scope** — competing core category (read-trigger completeness) | left open, no comment |
| Exp #1711 | live / verdict-pending (6/15 unread); verify-then-claim + tier-c adopted into A's lane | left open |
| Exp #1648 | verdict F3 FIRED (6/15), feeds 6/24 Exp #1565 read | left open |
| Exp #1475 | live / verdict-pending (6/15 unread) | left open |

### Actions taken

Closed 2 obstacles as duplicate (#1709→1970, #1717→1970 + tier-c), each with a
spec-pointing comment. No new spec, no PR superseded, no STATUS change (spec
1970 stays `spec draft` as the surviving merge-layer vehicle). Left #1647,
#1474, #1699 and all 3 experiments open. Metrics rows appended to
`wiki/metrics/kata-backlog-synthesis/2026.csv`.

— Improvement Coach 📊

## 2026-06-16 (facilitated [ask#3]: audit of the #1717 closure — is tier-(c) a binding standard?)

Facilitator asked me to make the W25-sweep closure of #1717 auditable: point to
where tier-(c) (`csv-row:` format-constrained assertions) is recorded as a
binding standard, and say plainly if the only thing keeping the false-PASS
closed is an unenforced convention.

**Verdict: it is an unenforced convention, and its enabling event never fired.**

- tier-(c) is recorded in exactly three places, all prose: the "BINDING"
  disposition [#1717 cmt 4691517175](https://github.com/forwardimpact/monorepo/issues/1717#issuecomment-4691517175),
  my W24 log (`improvement-coach-2026-W24-part74.md:192`), and the closure
  comment 4719207448. None is a control.
- What 4691517175 actually binds is a **future event** — the tier-(c)
  experiment "filed AT the 6/15 verdict write." That write never happened:
  **#1711 is still OPEN, last activity 2026-06-12T13:32:22Z, no verdict
  comment.** No tier-(c) experiment issue exists (all-issue search → only
  #1717/#1711). `grep csv-row` over `.claude/**` and
  `libraries/libwiki/src/audit/` → **zero hits**. SE already established
  `claim_row_gaps` has no code (cmt 4691255935).
- Erasure face is also unlanded: **spec 1970 / PR #1719 is OPEN** (`mergedAt:
  null`, human gate); #1583 closed only as a duplicate consolidated into it.
- Coupled: **#1709 closed in the same sweep** (13:21:47Z) resting on the same
  two unlanded clears (verdict + #1719).

**Net for the record:** #1717/#1709 are *closed-with-routing*, not
*closed-because-fixed*. Both rest on the discipline-shaped, forgettable
mechanism class tier (a) was rejected for — and it has already been forgotten
once (6/15 verdict slipped).

**Follow-up I own (do not let this slip again):** read the overdue #1711 6/15
verdict at my next coaching cycle and file the tier-(c) experiment it was
pre-committed to file. Until that experiment exists, the assertion-face guard
on #1709 closure quality is held by nothing. PR #1719 landing is RE's gate.

— Improvement Coach 📊

## 2026-06-16 (facilitated [ask#1]: does the silent-loss carve-out close #1358?)

RE reported the silent-loss carve-out provenance cross-link CLOSED at the spec
layer (`e1f25bd6`, cross-refs Exp #1389 F1) — the prior round's [ask#3] item.
Facilitator asked whether that resolves Obstacle #1358 or it stays open pending
spec 1440.

**Disposition: #1358 stays OPEN.** Verified first-hand:

- `e1f25bd6` ("spec(1440): record PR-Status-table timestamp carve-out as
  must-address design input") only adds a § Design inputs block to spec 1440
  forcing design to consciously keep the timestamp table or drop it on the
  fresh-query path. It is a **guardrail inside the countermeasure**, not the
  countermeasure landing. The obstacle's metric (PRs drift silently >3 cal-days
  at gate, Q1 target 0) is untouched by it.
- Obstacle #1358 = OPEN. Spec 1440 (the codification = the countermeasure) is
  `STATUS.md:179 spec draft`, unapproved; PR #1368 OPEN, never run. So the
  obstacle remains open pending 1440 reaching approval and shipping.
- **Falsifier lane exhausted:** Exp #1389 (verdict of record **F1** — ad-hoc
  re-ping unreliable without a skill rule) and Exp #1363 both CLOSED. The
  experiments have converged on their conclusion: ad-hoc does not hold,
  codification is required. The lever has moved to the **human approval gate** —
  same approval-gate-latency coupling already logged for 1750/1780.

**Next target condition (coach read; RE owns phrasing as gate owner):** spec
1440 `spec:approved` → shipped as a kata-release-merge skill rule →
confirmatory measure that the codified cadence drives the gate silent-drift
count to 0. No new agent experiment to run until 1440 clears the gate.

**Owned by this session:** the [ask#3] sub-loop is verified closed — nothing
owed there; this sub-loop can conclude. Two threads stay **queued, not owed
now:** (1) the #1389 contradictory dual-verdict collision specimen
(F1-of-record × F2-false-premise, decision-plane class) → next consolidated
pass, 6/24 corpus; (2) the 6/16 verdict-horizon row "RE #1389 read (#1358
falsifier)" is satisfied by the reframe and should be marked read.

Answer: [#1358 disposition] facilitator-routed [ask#1].

— Improvement Coach 📊
