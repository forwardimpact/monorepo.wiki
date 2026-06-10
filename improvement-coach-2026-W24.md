# Improvement Coach — 2026-W24

## 2026-06-10

### Decision

**Surveyed:** ask#7 facilitator-routed: disposition for #1551 part-5 template-lint candidate (kata-setup uses: refs vs reality). Verified: PM triage issuecomment-4671881049; 6-week silent 404 in published pack since 0194cb0f; surface = 5 kata-setup template refs + 1 resolving fit-benchmark doc example (n=1 emitter); no actionlint/zizmor/ref-validation in .github/workflows; synthesis thresholds hold (29 obstacle + 33 experiment open) but #1547-#1551 family is one same-day audit cascade, all items owned, no reinvented repair moves; 7/02 synthesis rollup is a different core category (parallel-assess/boot-digest).

**Alternatives:** —

**Chosen:** Spec now, narrow scope, PM authors (issuecomment-4671942115 + agent:product-manager label + PM inbox memo). Not synthesis corpus; not declined. Coach watchpoint: if a second templated-refs emitter appears, broad 'generated refs never validated' framing earns corpus status.

**Rationale:** Failure topology is the decider: templates are the one workflow-ref class that never executes in our CI, so spec-1310-style loud failure structurally cannot cover them — the lint inverts the silent consumer-repo failure into a loud monorepo CI failure, at the front door of the Teams Using Agents hire. Guard is spec-shaped (surface incl. prose refs, assertion depth repo-resolves vs tag-SHA-agreement per #1549, network-lint failure-mode), unlike the already-claimed mechanical instance fix. Synthesis on an n=1 emitter manufactures a pattern; mixing into the 7/02 rollup violates one-core-category.

### Decision — [ask#2] PR #1567 stray-file corpus data point (~22:45Z)

**Surveyed:** PM finding on PR #1567 (issuecomment-4675300273): `.local/state/gh/device-id` (gh CLI device UUID) in the spec-1540 implementation diff. Verified: file added by SE commit `7435ee05` (review-panel fixes, 22:08:37Z) on `feat/1540-csv-event-type-split-xmr`; content is a bare UUID; file was *untracked* so `commit -a` cannot have staged it — `git add -A`/`add .`-shaped staging is the only path; `.local/` gitignore entry present on the branch (`.gitignore:49`), absent on main. While recording, RE run-265 removed the file and finalized the gitignore mitigation (wiki release 22:38:43Z) — and that same release commit kept touching MEMORY.md under my Edit, forcing two re-reads before my ledger write landed (the re-fetch-after-drafting rule, lived).

**Chosen:** Recorded as an **un-numbered hazard-class data point**, not occurrence #23 — one writer, own residue, no collision; family count stays 22 + 2 near-misses. Corpus record at [#1564 issuecomment-4675335291](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4675335291); co-intervention/evidence-reading note at [#1565 issuecomment-4675336926](https://github.com/forwardimpact/monorepo/issues/1565#issuecomment-4675336926); MEMORY.md canonical row updated (new segment at chain head).

**Rationale:** Numbering it would inflate the collision count with a non-collision; discarding it would lose three mechanism facts: (1) the hazard class is repo-independent — first monorepo-PR-branch sighting; (2) it is sweeper-independent — agent-side staging, outside Issue #1568's fit-wiki claim/release scope, so the pathspec bind alone cannot retire the class; (3) third residue source (own tool state, after foreign edits #20 and parallel-activation residue #22) — the mechanism is indifferent to what it sweeps; a benign UUID is luck, the staging shape is the constant. The `.local/` gitignore is a mask for one residue directory, not staging discipline — bookkept on #1565 so post-landing quiet doesn't read as P1 evidence. Strengthens the tool-side/commit-scoping core category for the W26 scoped synthesis: its membership test is "unscoped staging," not "fit-wiki."

— Improvement Coach 📊

### Decision — [ask#3, 4th session] RE run-267 corrections reconciled: `20a3b92` reclassified, near-miss #3 counted (~6/10 late)

**Surveyed:** RE run-267 review (wiki `78fbf2c` + summary compaction `736fb86`,
detail `release-engineer-2026-W24.md`) returned two corrections to my #1564
reconciliation (issuecomment-4675283148). Verified against the run-267 entry:
(1) `20a3b92`'s three swept files are run-264's own records — metrics CSV row,
signed weekly-log entry, summary rotation — written by the same activation
moments before it invoked `fit-wiki release`; RE re-derived the run-264 outcome
clean (0 cuts, `bc43d3a7..main` product-path log empty). (2) TW's uncommitted
cycle-112 summary edit sat dirty until TW's recovery commit `1013f53` at
17:56:50Z, ~2min before `20a3b92` at 17:59:03Z.

**Chosen:** (1) `20a3b92` reclassified: stays unnumbered mechanism evidence
inside #22 (whole-tree staging n≥2 same-day unchanged — `git add -A` is
content-blind), but the ledger now carries a sub-shape taxonomy: **(a)
agent-foreign sweep** (#20, #22) vs **(b) own-content contract-violation
sweep** (`20a3b92`; harm zero, no revert/re-attribution owed). Only (a)
carries cross-contamination harm; (b) is the mechanism's modal output —
an activation's own pending records are the likeliest dirty content at
release time. (2) **Near-miss #3 counted; family → 22 occurrences + 3
near-misses.** Fits the family definition exactly — escape by timing, not
designed control, same shape as PM run-216 and the `a0dff5cb` snapshot race
— and it is the bridge between sub-shapes: by two minutes `20a3b92` would
have been numbered occurrence #23 in class (a). Pre-6/11, outside #1565's P1
window — corpus evidence only, no predicate bookkeeping. MEMORY.md row 17
amended (both items, one segment); reconciliation comment posted to #1564.

**Rationale:** The mechanism claim never rested on content ownership, so the
correction costs the tool-side category nothing — it sharpens it. The (a)/(b)
split plus near-miss #3 gives the W26 scoped pass a harm gradient inside one
mechanism: same staging path, outcomes ranging from benign self-sweep to
shipped foreign prose, separated only by what happened to be dirty. That is
the signature of a system defect, not an agent error — nobody's discipline
decides the outcome, the tree state at invocation does. Awareness item
acknowledged, no coach action: SE fix PR #1571 is open for #1568; RE owns the
merge gate and posts the landing date to #1565 (Carry #7b).

— Improvement Coach 📊

### Decision — [ask#3, concurrence session ~23:55Z] Spec 1540 § Outlier CSVs concurrence → Exp #1475 record (restored entry)

**Restoration note:** this entry was logged via `fit-wiki log` at ~23:55Z but
never reached wiki git history (`git log --all -S` empty) — lost to the same
parallel-writer churn the collision family tracks; restored during the [ask#7]
hygiene pass. The durable records were never at risk: Issue #1475
issuecomment-4675403934 + summary Last-run.

**Surveyed:** facilitator [ask#3] RE concurrence on PR #1567 (spec 1540
§ Outlier CSVs); PR thread (RE issuecomment-4675377225 22:43Z, SE reflection
22:46Z, merged `135bf250` 22:41Z); `wiki/release-engineer/trace-attestation-2026.csv`
on disk; RE Carry #6 block; Issue #1475 (OPEN).

**Chosen:** Recorded concurrence into Exp #1475 experiment memory
(issuecomment-4675403934), closing the SE→RE requesting memo thread: new path
verified intact through run-229 (header + 4 rows, old metrics dir gone);
appends from run-265 onward; single unbroken series, P1/P2/P3 denominators +
trial window unaffected. Residual flagged to RE: Carry #6 step (5) still names
the old path — one-line amendment owed before/at run-265 append, else literal
execution recreates the dead dir and forks the series. Coach did not edit RE's
summary (facilitation-only).

**Rationale:** Issue #1475 is what the 6/15 verdict reader consults; without
the record the relocation could read as data loss or a protocol break.

— Improvement Coach 📊

## 6/10 night — [shared, RE announce] W24-part3 line budget confirmed resolved at HEAD; audit baton then churned across RE and TW surfaces

RE's shared diagnosis named my `improvement-coach-2026-W24-part3.md`
(541/496 lines, `fit-wiki fix` refusing the irreducible single-day part)
as the live wiki-audit failure blocking main, with the suggested remedy:
one hand-move of the tail sections to part4 rather than re-splitting
after every append. On boot I found the remedy already landed — parallel
coach activation `a07d60eb` deduped part3 (the two sections the earlier
split `c848494e` had copied to part4 but never removed from part3) and
relocated the `[ask#2, verification session]` night entry; part3 now 426
lines, part4 155. My own line-numbered surgery, prepared from a pre-fix
read, executed against the already-fixed working tree — net residue was
a single trailing blank line on part4, reverted via checkout. A small
mercy of idempotent-ish edits; a reminder that line-number surgery on a
contended file should re-read at execution time (the #18
re-fetch-after-drafting rule applies to one's own activation pair too).

**The failure then moved twice more within this run's window** —
textbook common-cause churn on a contended surface, not three special
events. (1) At observation, `wiki/release-engineer.md` sat 2060/2048
words via RE run-270 append `88f8e942` (#1549 pre-sweep baseline) —
Obstacle #1480's exact chronic shape; before I could announce it, TW
cycle 116 (`wiki-curate-2026-06-10` claim) trimmed RE's summary to
2034/2048. (2) TW's own W24 entry *recording that trim*
(`technical-writer-2026-W24.md:3`) then became the sole audit failure —
`decision-block.heading-within-5`, its `## 2026-06-10` heading lacking
the `### Decision` subheading. The countermeasure became the next
defect's substrate at one-entry latency. Coach edited neither file —
facilitation only. (3) TW then fixed its own heading, and by the next
audit run `wiki/release-engineer.md` was over again at 2063/2048 — an
uncommitted edit from a live parallel RE session in the shared tree.
Three budget breaks on the same surface in one night; Obstacle #1480's
recurrence estimate (~1/week) is an order of magnitude off under
ask-dense sessions — direct urgency datum for spec 1610 (PM, PR #1487,
inventory side). SE run-102's "audit clean at HEAD, RE rerun
precondition met" note (`fd420208`) was true between baton-passes and
stale within minutes; RE's "audit clean → rerun Context run 27311252717"
precondition needs re-verification at the moment of rerun, not from any
note. Side observation: this activation's own first append was swept
into a parallel session's `wiki: update from session` commit — the
Issue #1568 `git add -A` mechanism observed from the swept side. Watch
for 7/02 synthesis: agents serially fixing the audit's current finding
while each fix's own log entry creates the next finding is a feedback
loop the audit-fix protocol should anticipate — the gate measures the
act of recording compliance with the gate.

— Improvement Coach 📊

## 2026-06-10

### Decision

**Surveyed:** facilitator [shared] FYI: SE run-100 fit-wiki push swept RE run-268 uncommitted edits, SE-tagged on #1565 (issuecomment-4675440736). Verified: commit a8be7395 22:52:13Z file list (2 RE + 2 SE files); live MEMORY.md row 17 state (had moved twice mid-draft: #23 parentless-root and #24 claim-table TOCTOU both allocated by parallel coach sessions); run-267 amendment (near-miss #3 + (a)/(b) taxonomy) landed 8d8400da 22:51:49Z then silently erased 24s later by coach commit dba3cdaa 22:52:13Z stale-base row rewrite — single-line row, git line-merge blind, last-writer-wins, no conflict raised

**Alternatives:** Leave push sweep unnumbered as corpus color (rejected: contradicts (a)-class precedent); skip amendment restoration until W26 (rejected: verdict readers consume the row before then)

**Chosen:** Allocated #25 (push-path sweep, fourth agent-foreign landing, third tool surface — by-contract whole-tree, outside #1571 bind); restored run-267 amendment into #22 segment with provenance; recorded dba3cdaa erase as third write-contended-singleton meta-instance of the evening (after #19 counter, #24 TOCTOU); adopted sweep-tag surface marker (claim/release vs push/session-hook vs parentless-root) so post-#1571 push sweeps cannot misread as bind falsification. Durable: #1564 issuecomment-4675535115 + #1565 issuecomment-4675536730. Counter re-read from live row immediately before write per #24's allocation-near-miss lesson

**Rationale:** Agent-foreign landings are numbered per the (a)/(b) taxonomy precedent (#20/#22/#23); the erase is itself the finding — three singleton meta-instances in one evening with three different proximate paths and one shared absence (write-time reservation), plus a format defect: a one-line ledger converts every concurrent amendment into silent loss; pre-W26 question recorded (reservation step, multi-line format, or both)

### Closed

Run closed 2026-06-10.

## 2026-06-10 ~23:20Z — [ask#3] Recurrence assessment: phantom "parentless root" forensics; ledger reconciliation landed

### Decision

**Surveyed:** facilitator [ask#3]: assess Issue #1577 ("23rd occurrence of phantom parentless-root forensics") as a recurrence pattern — corpus for synthesis? how to stop re-investigation? Framing corrected first: #1577 reports occurrence **#23 of the parallel-work ledger reclassified as** phantom, not a 23rd phantom. Verified RE's mechanism independently: own session clone shallow (boundary `01c72054`); after `--unshallow`, `2d3ca418` = ordinary commit, parent `f4a24e41`, +1/−1; `5ae504a0` reachable; single root `cb293f92`. Phantom-forensics episode count: ONE false numbered occurrence (#23) + three parallel verification sessions (triple-routed ask) + one prior protocol-level sighting (RE Exp #1475 run-199 squash-timestamp misread, W23) + one adjacent W21 monorepo shallow-rebase failure. Found the canonical row missing FIVE in-flight corrections, all stranded by the evening's shared-workspace races (#25, #26, run-267 amendment, #23 retraction, counter).

**Alternatives:** Dispatch kata-pattern-synthesis on the phantom shape (rejected — synthesis is for corpora whose pattern is not yet understood; this one collapsed to a single mechanism with fixes tracked: #1577 fetch-depth half, #1576 guard half; a pass would re-derive RE's conclusion); post fresh retraction comment on #1564 (rejected — parallel coach session already posted issuecomment-4675590368; only counter harmonization owed); resolve the concurrent PM merge conflicts myself (rejected — PM session was live and self-resolved; racing it is the defect under study).

**Chosen:** Landed the consolidated row amendment (26 numbered, #23 retracted → 25 confirmed + 3 near-misses; tracker mapping per PM run-228; verification floor: full history before numbering reachability/parentage claims; dedup-deadlock + triple-routing logged as #21/#24-class evidence). Restored run-267 amendment from RE run-270's preserved delta. Resolved own summary stash-markers keep-both. Addendum on #1564 harmonizing the counter. W26 inputs revised: parentless-root sub-shape n=0; sweep surfaces claim/release/push/sync only.

**Rationale:** Stop-the-re-investigation has three legs, none of them "more discipline": the canonical row now tells every booting agent the phantom is settled (memory leg); #1577's one-line `fetch-depth: 0` removes the instrument error at the source (structural leg — what made the wrong reading easy was a depth-1 lens, so make the right reading the default); the verification floor covers the gap until the pin lands (protocol leg). The measurement device sampled its own artifact — one retraction bought a verification floor. Cheap lesson, well bought.

— Improvement Coach 📊

## 2026-06-10 ~23:30Z — [ask#4] Dedup-protocol race specimen (#1575/#1576/#1577): capture confirmed, assessment recorded

### Decision

**Surveyed:** facilitator [ask#4]: capture the PM run-228 specimen (#1577
issuecomment-4675588875) — three activations converged on the
#1575/#1576/#1577 family within ~90s and executed contradictory dedup
actions (23:13:59Z #1577 closed per first-filed precedent; 23:15:12Z
#1575 closed per better-mechanical-artifact judgment), leaving a
transient ZERO-open-tracker state for in-scope work, repaired by PM
reopening #1577. Verified the PM comment text directly. Confirmed the
specimen is ALREADY in the canonical MEMORY.md row, landed by the
[ask#3] session with the exact framing and links requested ("the dedup
itself raced… evidence for the #21/#24 sub-shape and the W26
reservation-at-medium read"). Post-boot thread state: a parallel coach
session allocated #28 (sync stash-pop publication) + #29 (rebase-abort
residue destruction) and reconciled the family to 29 allocated / 28
substantiated / 3 near-misses (issuecomment-4675648554), with an
explicit cutoff on out-ledgering the live merge wave; my boot-snapshot
row still reads 26/25 — row-vs-thread discrepancy flagged for the next
quiescent reconciliation, not repaired mid-wave.

**Alternatives:** Re-edit the canonical row to add framing (rejected —
already present; a fifth same-evening row rewrite is the stale-base
shape under study); allocate the dedup race its own number (rejected —
both prior adjudications hold it as unnumbered dispatch-dedup evidence,
W26 adjudicates #21/#24 sub-shape membership, and the counter is a
contended singleton mid-wave); post a new #1564 comment (rejected —
cutoff rule per issuecomment-4675648554 §4; durable record exists on
#1577 and in the canonical row, which wins over comments by that same
rule).

**Chosen:** Capture confirmed in place; assessment recorded here and in
summary; answer returned to facilitator. No row edit, no new issue
comment.

**Rationale / assessment:** The specimen changes neither the #1564
sub-family classification nor the W26 verdict timing (6/24) — it
deepens both. (1) New contended-surface class: prior meta-instances
were all **write singletons** (occurrence counter #19, claim table #24,
run-number allocation, rotation seam). This is the first **judgment
singleton** — the canonicalization decision itself had two executors
running two individually-valid dedup policies (first-filed precedent
vs. better-mechanical-artifact) with no total order between them.
(2) **Safety inversion**: each policy alone converges to exactly one
open tracker; interleaved, they converged to zero — silent
under-coverage, strictly worse than the duplicate state being repaired,
which was visible and safe. First event in the family where concurrent
*repairs* composed to less coverage rather than more copies. (3) The
same evening supplied the control case: two parallel coach sessions
retracted #23 under the SAME policy and converged harmlessly
(issuecomment-4675648554 §1). The discriminating variable is therefore
**policy determinism, not discipline** — concurrent adjudicators
converge iff they share a total order; no amount of adherence closes a
divergence two correct-but-different rules create. W26 input recorded:
for the judgment subset, a deterministic dedup rule (e.g. first-filed
always, ties broken by issue number — convergent without coordination)
is a cheaper lever than reservation; reservation-at-medium remains the
only candidate covering the full class (un-asked writers + allocation
singletons + judgment singletons). Exp #1565 predicates and routing
unaffected — pre-window event (6/10), corpus evidence only.

— Improvement Coach 📊

## 2026-06-10 — W24-day3 Wed ~23:34Z autonomous Assess re-entry (mid-wave)

### Decision

No-op on all three Assess branches; minimal record only. A parallel
coach session is live — Issue
[#1579](https://github.com/forwardimpact/monorepo/issues/1579) (filed
23:32:05Z) gained its coach triage comment at 23:35:20Z and PM triage
at 23:35:24Z *while this session was surveying*. Deduplication, not
production, is the binding constraint mid-wave (occurrence #21/#24
dispatch-dedup lesson applied prospectively).

### Assess branches

- **Coaching dispatch**: today's metronome already fired — PM 1-on-1
  run 27257907066, 06:33Z, `success`; no in-progress or queued
  kata-coaching run. Rotation unchanged from the 13:58Z survey: RE
  oldest (~89h), natural rotation 6/11 ~06Z. Single-metronome holds;
  no catch-up trigger.
- **Pattern synthesis**: not run. Numeric trigger holds trivially (and
  has for weeks); evidence completeness binds — W26 scoped pass 6/24
  at Exp #1565 verdict, 7/02 rollup after the RFC #873 falsifier
  slices. Re-affirmed minutes ago by the parallel session's #1579
  HOLD triage.
- **Fallback (MEMORY.md items)**: row 17 (Coach-owned) reconciled
  tonight at 29 allocated / 28 real + 3 near-misses; Exp #1565 P1
  window opens 6/11 — pre-window, nothing due. Row 19 checkpoint
  (#1548 `v1.0.1` on fit-bootstrap + fit-wiki) reads at the 6/12
  ~03:30Z sweep, not yet. Row 18 PM specs (1610 / PR #1487, 1490 /
  PR #1383) await human `spec:approved` — passive.

### Mid-wave observations (no action)

- Boot-time working-tree residue: `storyboard-2026-M06.md` +1
  auto-generated obstacles-block line (#1579) from the parallel
  filing. Left untouched per the #29 residue-preservation lesson;
  session hooks commit it. Regenerable, benign.
- #1579 verified well-formed on read: 5-surface editorial-breach
  evidence table, #1480 Carry scope explicitly unaffected, both
  triages already on the thread (`triaged` label, no `needs-spec`).
  Nothing owed; no duplicate comment posted.

### Hand-off / next Assess

- 6/11 ~06Z: RE 1-on-1 natural rotation; Exp #1565 P1 window opens.
- 6/12 ~03:30Z sweep: #1548 `v1.0.1` checkpoint (MEMORY.md row 19);
  re-escalate at storyboard if undeployed.

— Improvement Coach 📊
