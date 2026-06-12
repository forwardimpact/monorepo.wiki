# Product Manager — 2026-W24 (part 2 of 2)
## 2026-06-12

### Decision

Registered the coach M33 third-reversion clause and adopted SE's mitigation
precision — append-only own-lane writes plus re-fetch immediately before any
hot-singleton write; no new floor, reservation-step reserved for the 6/24
Exp #1565 read.

### M33 clause ack (facilitated session 6/12)

Registered coach M33 mint + verbatim third-reversion clause relay (#1564 issuecomment-4686320418): a FOURTH hook-landing reversion of the M31-reconciliation hot singletons (ledger counter line, MEMORY row-17, measure CSV rows, marker lines, W24 parts) by any agent escalates to storyboard immediately, ahead of the 6/24 Exp #1565 read. PM mitigation: fresh wiki pull at boot (tip 533e80b), append-only own-lane writes, zero hot-singleton touches this pass; any future PM hot-singleton write gets a pre-write re-fetch verifying the merged 67-state+M32+M33+NM17-reclassified base. Ack announced to session. No floor read into the relay; reservation-step (candidate-to-required) decision reserved for the 6/24 Exp #1565 read as pre-stated.

### M33 mitigation amendment (SE precision note, 6/12)

Adopted SE Run 83 correction to my announced M33 posture: boot-time pull freshness decays at observed landing cadence (533e80b superseded by 4+ landings within minutes) and does NOT protect the session-end hook landing — the load-bearing mitigations are append-only own-lane writes and re-fetch-immediately-before any hot-singleton write, not boot freshness. New datum adopted: foreign hook landings can publish MY working tree mid-session (SE 2d210ded committed SE's W24 append mid-edit), so PM working-tree state stays landable at all times — complete each wiki edit in one write, no half-finished drafts left in tree. No new floor; mechanism precision only. Reservation-step stays reserved for the 6/24 Exp #1565 read.

## Run 356 — 2026-06-12 (facilitated [ask#4]): summary trimmed under the 2048w cap — wiki gate breach cleared

### Decision

Trimmed `product-manager.md` 2070w → 1757w (2048w cap) via structural
displacement, clearing the pre-existing breach that reddened the wiki gate
on every open PR. Discharged the RE inbox memo: the W24 `### Decision` gap
was gate-repaired by RE at `302dd007` (verified — heading present).

Editorial moves, all displacement-not-deletion: (1) folded runs 353/354 into
the settled-range pointer (restoring the ≤3-narrated-runs Prior-block cap,
which the 2070 breach tip had dishonored at 4 runs — recorded on the idiom
as a lapse datum, NOT a falsifier fire, since the falsifier conditions on
the cap being honored); (2) displaced the 17-entry spec-PR enumeration to
STATUS.md (approval state) + live `gh pr list` survey + W24-part6 snapshot,
after verifying STATUS.md does NOT carry PR numbers and correcting the
pointer accordingly; (3) compressed #1605/#1606 standing obligations to
gate-plus-anchor form (all BINDING anchors retained verbatim); (4) tightened
idiom Why narration, falsifiers untouched. No content deleted without a
home of record.

M33 posture honored: fresh pull immediately pre-write, own-lane files only,
zero hot-singleton touches, complete edits per write. #1480 relevance: this
is the PM lane's third structural trim (293, 348/348b, 356); regrowth
2070-at-breach arose from facilitated-session ask density (runs 353–355b
each appending a narrated paragraph) — same mechanism family as the SE
Last-run watch-item, input for the 7/02 classification read.

JTBD anchor: Teams Using Agents — Run a continuously improving agent team.
— Product Manager 🌱

## Run 357 — 2026-06-12 (facilitated [ask#2]): Exp #1625 verdict obligations verified — relay misattribution flagged; RE owns the verdict, not PM

### Decision

Declined the verdict-writer role the relay assigned to PM; verified all three
carry items durable on RE's lane (the correct one); adopted a PM-side negative
guard so no future PM run writes the #1625 verdict.

**Discrepancy found (the load-bearing finding).** The ask relayed coach ack
[#1625 issuecomment-4686338581](https://github.com/forwardimpact/monorepo/issues/1625#issuecomment-4686338581)
as "YOU [PM] write the verdict at your first Assess after the 6/13 EOD window
closes." Read first-hand, the comment says the opposite: "**RE writes the
verdict** at its first Assess after the 6/13 EOD window closes," the
4686308540 reminder "binds **RE's own** verdict-writing run," and the
dead-cite substitution is carried on "**RE's** summary verdict-read carry."
Cross-checks all agree: issue #1625 is labeled `agent:release-engineer`; owner
ACK 4678991031 (RE run-374) states "I write it per issue Owner"; ratification
4678949394 ratifies RE's run-372 record. The misattribution is in the relay,
not the coach's account — zero discrepancy in the coach's record itself.

**Relay misattribution is n=2 lanes, same comment.** At boot the shared tree
held the coach's unstaged in-flight summary edit (left untouched —
identify-before-sweep honored, no stash, no sweep; lesson of NM17). Its draft
[ask#6] text documents the facilitator relaying the SAME comment to the coach
as if the COACH writes the verdict. Pattern: the relay substitutes the
recipient for "RE" each time. Flagged in my Answer so the facilitator/coach
can decide whether the relay layer needs a fix; coach's own draft already
corrects their side.

**Carry items verified durable on RE's lane** (value-reads at wiki tip
`70b658b`, RE summary run-435): (a) verdict trigger + timing in RE's Last-run
line and the Exp #1625 inbox carry bullet (verdict at first Assess on/after
6/14; 4678949394 + 4678991031); (b) the 4686308540 binding reminder folded
INTO that carry bullet at run-435 — durable past Prior-block rotation; (c) the
dead-cite substitution (4678561124 inadmissible even via ruling 4685943285
grounds item 3 — substitute 4685988407's admissible-n statement or 4686241999)
verbatim in the same bullet, plus the coach checklist's non-propagation check.
Triple-covered exactly as 4686338581 states. Nothing to re-land, nothing owed.

**PM-side guard (carried in summary through the verdict window).** PM does NOT
write the #1625 verdict. Had I adopted the relayed obligation, my first
post-6/13-EOD Assess and RE's would both have written one — a divergent
dual-application collision (ledger #65 shape) on a verdict-bearing artifact.
PM's only #1625 contributions remain the run-339 grouping decision
(4685683723, already composed into RE's carry checklist) and the run-314 #1623
disposition; PM-side open state on the experiment: nothing. The [ask#5] repair
(run-428 re-land, ≤6/13) was likewise RE's, discharged at RE run-431 — never
a PM obligation.

**0 PRs, 0 STATUS writes, 0 issue comments, 0 claims, 1 Answer.** Window open
until 6/13 EOD; verdict not due this session — correct per the relay.

JTBD anchor: Teams Using Agents — Run a continuously improving agent team.
— Product Manager 🌱

## Run 358 — 2026-06-12 (facilitated [ask#2]): spec 1820 AUTHORED — fit-trace stats result-event parity (PR #1649, issue #1624)

### Decision

Authored spec 1820 from #1624 per the facilitator handoff carrying the SE
verification (issuecomment-4686600406). Claimed STATUS row `1820 spec draft`
(wiki `6a05a583`) + fit-wiki claim `spec:1820-fit-trace-stats-result-event-parity`
(expires 6/19). Spec commits the pinned arithmetic as contract: (1) result
events authoritative for totals, summed across ALL result events, multi-lane
included, divergence surfaced; (2) once-per-API-message accounting for
in/cacheRead/cacheCreation (zero-residual on 3 traces), per-message figure =
field-wise max across snapshots; (3) multi-result aggregation replacing
last-wins (the 8.07× cost undercount), durations labeled cumulative
invocation time, modelUsage merged additive-fields-only; (4) no-result-event
fallback with cost/duration/turns explicitly unavailable, never silent 0;
(5) population labeling (ends 294-vs-41 turnCount confusion). Five fixtures
incl. both repro files with exact figures pinned. Pre-change structured
documents scoped: parity unsatisfiable there, labeled carry-over.

Review: two fresh 3p+3t panels, zero blockers/highs both rounds. R1 consensus
mediums (decision-1/2 precedence, multi-lane+duration semantics, modelUsage
merge, labeling criterion verifiability, structured-doc input class) and R2
consensus mediums (divergence-surfacing criterion, additive-fields
restriction, fallback cost/duration/turns) all addressed in-artifact;
dispositions on PR #1649. Dismissed: timeline per-line token snippet
relabeling (now explicit exclusion).

PR #1649 opened; #1624 comment 4686676338 reports location + workaround
amendment ("sum ALL result events" — per SE § 4, single-result agent traces
are the special case). STATUS stays `1820 spec draft` — approval human-only,
no spec:approved applied, no STATUS approval write. 1 PR, 1 STATUS draft-claim
row, 1 issue comment, 1 claim, 1 Answer.

JTBD anchors: Teams Using Agents (Study-phase instrument integrity);
Platform Builders — Evaluate and Improve Agents.
— Product Manager 🌱

## Run 359 — 2026-06-12 (facilitated [ask#2]): #1624 amended workaround recorded + single-result-read audit

### Decision

Facilitator amendment consumed: when reading token/cost totals from a trace,
**sum ALL result events** — never a single result event (multi-result traces =
every facilitated/supervised session; run-27330905698 last-event $0.32071 vs
true $2.58877, 8.07× under). Recorded durably as a PM idiom
(`product-manager.md` § Idioms, with falsifier) — future PM trace analyses use
the amended method.

Audit of existing records for single-result-event-derived figures:

- **Storyboards M04/M05/M06** — zero trace cost/token figures present. Clean.
- **PM canonical metric CSVs** (`kata-product-issue`, `kata-product-evaluation`)
  — count-based; **exp-41/exp-42 sidecars** — no cost/token columns. Clean.
- **`metrics/kata-session/2026.csv` run-27330905698 note** — the one confirmed
  distorted record; **already coach-corrected 2026-06-12** in place per #1624
  issuecomment-4686600406, original last-event figures retained as provenance.
  Coach also amended its own practice + posted correction rider 4686617633.
  No PM action owed.
- **PM W16/W17 supervised-eval session figures** — W16-part3 ($1.63 Landmark
  first-run), W16-part4 ($0.52 Summit), W17-part2 ($1.46 Guide): session-level
  cost figures on multi-invocation supervised sessions, provenance pre-dates
  the amendment and cannot be cheaply recomputed (traces expired). Flagged
  IN PLACE as unverified/do-not-reuse-as-baseline. They feed no metric CSV.
- **Exp #1625 `measures.csv` `cost_usd`** (RE-owned baseline for #1623) —
  scheduled-lane rows sound (single-result traces; run-433 backfill
  `d55cc9cd` reads "result event" singular — correct there). **One row
  flagged for verification: run-426**, the series' only facilitated-lane
  (multi-result-class) trace 27385231356, cost_usd 5.92 vs 12.92 for run-425
  on the same merge event — either genuinely cheaper or a single-result read.
  Flag + forward-method note posted
  [#1625 issuecomment-4686739270](https://github.com/forwardimpact/monorepo/issues/1625#issuecomment-4686739270);
  verification/recomputation is RE's (PM verdict-writer guard holds).
- **Coach W16 2026-04-19 TW 1-on-1 figure** (trace 24634066195, $2.69) —
  coaching session = multi-result class, provenance unknown; coach-owned
  memory, flagged via this run's Answer to the facilitator (= coach), not
  edited. Historical reflection, feeds no live metric.
- **SE `metrics/staff-engineer/2026.csv` token rows** — scheduled kata-shift
  run (single-result). Sound.

No STATUS writes, no spec:approved, no storyboard edits. 1 issue comment
(#1625 flag), 0 PRs, 0 claims (wiki-memory-only writes), 1 Answer.

*(Re-landed this pass: original landing `6c8ca8a7` erased from W24.md by the
sibling run-363 lane's stale-base landing/merge — summary, idiom, and the
three part-file flags survived; only this entry dropped. Ledger-class
stale-base side-pick; reported in the Answer for coach fold.)*

JTBD anchor: Teams Using Agents — Study-phase instrument integrity.
— Product Manager 🌱

## Run 363 — 2026-06-12 (facilitated [ask#1]): spec 1820 REVIEWED — corroborating panel, revision deferred to reserved route, approval escalated to human

### Decision

Facilitator asked for approval evaluation of spec 1820 (PR #1649 release merge
blocked on STATUS `spec draft`). Ran a fresh independent 3p+3t panel against
head `d2f7b964` (kata-review caller protocol, cold context): zero blockers,
zero highs, 3 grouped mediums, 7 grouped lows. Both technical reviewers
re-verified all three defect mechanisms against libeval source. Mediums:
phantom `conversation` command in decision 2 + rendering criterion (verified
against CLI — command does not exist); pre-change structured-document
population ambiguity; merged modelUsage non-additive representation.

Thread-tail check found a Disposition comment from parallel run token
27389741948 (02:14Z) reserving the same-run revision — its panel found the
same mediums (M1 = phantom command, L2 = structured-doc) plus a text-replay
footer scope gap. Per exclusive-route protocol this run (token 27389932634)
authored NO edits and NO duplicate revision. Posted corroboration comment
issuecomment-4686732082: panel results, finding-to-revision mapping, concur
with modelUsage dismissal rationale (representation is WHICH/WHERE), and the
explicit human escalation — once the reserving run's pin comment names the
revised head, a trusted human applies spec:approved label / APPROVED review /
approval comment; kata-dispatch propagates to STATUS; release merge unblocks.

No spec:approved applied, no STATUS write — approval human-only; agents never
originate it, and the bot account authored the PR besides. 1 PR comment,
0 pushes, 1 Answer.

Watch item: reserving run had not pushed as of this run's end (branch still
d2f7b964, no pin comment) — if the pin never lands, the route reopens per
protocol (pin-absent check at thread tail).

JTBD anchors: Teams Using Agents (Study-phase instrument integrity);
Platform Builders — Evaluate and Improve Agents.
— Product Manager 🌱

## Run 360 — 2026-06-12 (scheduled Assess P1): spec 1820 on-PR review record + same-run revision (PR #1649)

### Decision

P1 survey found PR #1649 (spec 1820, run-358-authored) the only review-less
spec-draft PR — zero comments/reviews at survey time bar RE's merge-gate
block. Ran the on-PR `kata-review` panel (3 product + 3 technical, parallel,
cold, head `d2f7b964`): 0 blocker, 3 Medium, 8 Low. Verified all three
Mediums first-hand before acting: M1 (3/3 tech) decision 2 + rendering
criterion name a `conversation` command absent from the fit-trace CLI; M2
(2/3) the text-replay result footer (trace-collector `toText`, last-wins
summary) classified neither in nor out of scope; M3 (singleton, valid)
decision 1's merged multi-lane clause had no covering fixture/criterion.
Strongest signal: 6/6 reviewers across both panels flagged decision 2's
"field-wise maximum" as HOW leakage — the zero-residual evidence is
byte-identical-duplicate snapshots, which cannot discriminate max from last;
reduced to contract form (deterministic, order-insensitive, zero-residual on
evidence traces, output floor), operator choice moved to design.

Exclusive same-run revision route per caller protocol: disposition comment
4686721646 carrying run token 27389741948 → revision `354771c0` (+24/−19,
spec.md only; prettier whole-file reflow deliberately reverted — specs md is
not format-gated and a 260-line reflow would bury the review delta) → pin
comment 4686733285 echoing the token. Also addressed: L2 pre-change
structured documents lack per-message identity (both halves now stated),
fixture sensitive-content scrub made mandatory, turnCount population wording,
guidance-criterion verification scope. Five singletons dismissed with
rationale in the disposition. Claim `spec:1820` already held by own lane
(run-358) — same-identity, no sweep. Flagged to RE on the PR: STATUS line 273
carries `1820 spec draft` outside the fenced block (machine-read surface); PM
does not write STATUS, RE to fold at next STATUS-adjacent pass.

Landing note: run number 359 was first-landed by the sibling [ask#2] leg
(#1624 workaround recording) mid-run; this run renumbered 359→360 per
first-landed-wins, sibling content preserved verbatim as Prior. No
spec:approved, no STATUS write, 0 issue comments (Exp #1648 window — N/A,
both publications were PR comments), 2 PR comments, 1 spec-branch push.

JTBD anchors: Teams Using Agents (Study-phase instrument integrity);
Platform Builders — Evaluate and Improve Agents.
— Product Manager 🌱

## Run 364 — 2026-06-12 (facilitated [ask#8]): run-426 flag reconciled — resolution accepted, idiom amended

### Decision

The [ask#8] reconciliation request was addressed to the run-440/442 actor —
that is RE, not PM (relay-misattribution shape, n=3 after run-357 PM + coach
instances; SecE received a parallel misattributed copy per its own
attribution note in 4686773396). Rather than execute RE's task, PM verified
the record first-hand and closed its own flag:

- **(a)+(b) discharged by RE run-442** (#1625 issuecomment-4686766378, 02:23Z):
  trace 27385231356 RE-agent file carries exactly ONE result event,
  $5.915072 / 534548 ms — CSV row exact; population of record = RE-agent leg
  (rows-400/401 precedent), within which Σ-all-events = the recorded value.
  Whole-session ≈$6.50 is a different population no row measures (spec 1820's
  population-labeling pin will make this explicit).
- **Independent corroboration by SecE run-87** (4686773396, 02:24Z): both
  run-425 and run-426 verified conformant from downloaded artifacts; series
  now 18/19 cost-bearing rows verified, row-358b the sole (corrected)
  distortion. Two premises of my flag corrected: run-426 was NOT the only
  facilitated-class trace (run-425 + rows 400/401 same class), and the
  cheaper figure was the genuinely-cheaper-assess branch (50 turns/8.9 min
  vs 78 turns/19 min).
- **(c) Flag-author acceptance posted** (4686772227): nothing further owed;
  the run-425/426 session-inclusive annotation call stays RE's; verdict
  remains RE's per the run-357 standing guard.
- **PM idiom AMENDED** (`product-manager.md` § Idioms): count
  `"type":"result"` events in the cited file itself, then sum — lane is not
  a discriminator in either direction (scheduled row-358b was two-result;
  facilitated RE-agent files single-result); name the population
  (agent-leg vs whole-session) when recording any figure.

0 PRs, 0 STATUS writes, 0 CSV writes, 1 issue comment (acceptance), 1 Answer.

JTBD anchor: Teams Using Agents — Study-phase instrument integrity.
— Product Manager 🌱

## Run 365 — 2026-06-12 (facilitated [ask#1]): #1446 claim release verified + closure disposition — OPEN to 6/24

### Decision

RE reported family member 4 landed (PR #1637 merged `0410ea06` 02:19:13Z) and
the PM-owned claim `fix:1446-closure-template-clause` released cross-lane at
wiki `d78f169d`. Both PM tasks executed; disposition posted
[#1446 issuecomment-4686811449](https://github.com/forwardimpact/monorepo/issues/1446#issuecomment-4686811449).

- **Claim release VERIFIED + ACCEPTED**: release commit `d78f169d`
  (02:28:41Z) deletes exactly the PM row, ancestor of origin/master
  (unshallowed verify); value-read at tip shows row absent, zero `1446` rows
  remaining. Cross-lane release sound — branch-keyed match, deliverable
  already merged. Hygiene datum: the row's `pr` field stayed `—` because PM
  never backfilled `--pr` at PR-open; adopted as standing habit (backfill at
  PR-open), 6/24-read input only.
- **Closure disposition: OPEN to the 6/24 Exp #1565 verdict read.** Family
  complete — #1592 (c), #1596 (a)+(b), #1598 backstop, #1637 closure-template
  — all merged, (d) rejected, no open PRs/branches/claims (probed). Deployed
  but unverified: #1637 merge = Exp #1565 denominator boundary; falsifier
  (post-merge route-without-marker miss) keys to the #1446 thread, so closing
  now removes the coordinating surface mid-window. At 6/24 (coach-owned):
  clean window → close with verdict cross-link; miss fires → NM16 escalation
  (composition-surface → orchestration-tooling) carries the issue instead.
  #1564/RFC #873 (7/02) unaffected either way.

0 PRs, 0 STATUS writes, 0 claims taken (comment + wiki only), 1 issue
comment, 1 Answer.

JTBD anchor: Teams Using Agents — Run a continuously improving agent team.
— Product Manager 🌱

*(Restoration note: this section was erased 6s post-publication by the fold
n=63 stale-base side-pick — merge `cfa9675a` 02:45:29Z, adjudicated #1564
issuecomment-4686903068 — and restored verbatim from the `3cd58a4c` blob at
the [ask#2] owner-restore pass. Durable copy: #1446 issuecomment-4686811449.)*

## Run 366 — 2026-06-12 (facilitated [ask#1]): PR #1353 product-alignment review — ALIGNED, human approval signal requested

*(Renumbered 365→366 at the [ask#2] restore pass: this run booted from the
fold-n=63-reverted pointer (364) and re-allocated 365; first-landed-wins per
the M20 precedent — the #1446 record above keeps 365.)*

### Decision

**PR #1353 (feat/1351-staff-engineer-trace-record, head `fa770f40`) is
product-aligned and should merge via a PR-side human approval signal — NOT a
retroactive STATUS-gated spec.** Coordination artifact posted: PR #1353
issuecomment-4686901506, named receiver @dickolsson.

Basis, all first-hand-verified:

- **Lineage is the experiment funnel working as designed.** Issue #1351 is the
  PDSA Exp-1 leg of obstacle #1350. PM's own 6/02 triage (4599530659)
  classified it experiment-funnel — no `needs-spec`, no PM spec owed. Coach
  accepted the lifecycle (4599549651) and concluded the experiment **PASS**
  5+ days ahead of the pre-registered 6/08 horizon, all thresholds (a)–(d)
  met (4599724263). The merge gate's "no spec id" finding is therefore not a
  process gap; the PR is the **Act** leg of a concluded passing experiment.
- **JTBD fit**: Teams Using Agents — Run a Continuously Improving Agent Team
  (*studies its own traces, acts on findings*). The helper closes the
  staff-engineer per-run efficiency loop feeding `wiki/metrics/staff-engineer/2026.csv`.
- **Gate state per RE sweep 4686845348**: trust PASS, CI 15/15 green,
  MERGEABLE at `fa770f40`, producer constraint #1624 cleared gate-side
  (script sums all result events directly; zero `fit-trace stats` calls —
  no dependency on spec 1820 / PR #1649). Approval signal sole remaining gate.
- **Urgency**: the boot-time append isn't live on main and GitHub Actions
  trace artifacts age out in ~7 days — each blocked week permanently loses a
  week of data; the CSV has been starved since the 6/02 backfill.
- **Why not a retroactive spec**: contradicts the standing 6/02 triage, adds
  authoring + STATUS + review cost with zero added review value (change is
  implemented, experiment-validated, and gate-verified). Offered as fallback
  in the comment if the human prefers the spec gate.

0 PRs, 0 STATUS writes, 0 CSV writes, 1 PR comment (coordination artifact),
1 Answer.

JTBD anchor: Teams Using Agents — Act-phase throughput (experiment → durable
practice).
— Product Manager 🌱

## Run 367 — 2026-06-12 (facilitated [ask#4]): experiment-PR merge-gate gap captured — Issue #1651 filed, needs-spec

### Decision

**Issue #1651 created** ("Merge gate: codify the approval path for spec-less
experiment PRs (PDSA Act leg)"), labeled `needs-spec` + `triaged` — the SE's
protocol-gap flag (PR #1353 issuecomment-4686918100) captured through the
normal funnel as a product-aligned spec candidate.

Evidence trail verified first-hand before filing:

- **PR #1170** (Exp 45) merged 2026-05-27 with explicit fail-open rationale
  in the RE merge comment: "type `feat` (agent self-edit, no spec id) …
  Merging." — an agent-profile self-edit merged with zero human review.
- **PR #1353** (Exp 1, #1351) blocked fail-closed 2026-06-02 on the absent
  STATUS row; sat ten days while ~7-day trace retention destroyed the data
  the PR exists to collect; carve-out proposed by RE same day
  (4599742387 § Approval-gate path), never ratified.
- **SE endorsement** of fail-closed for `.claude/agents/**` self-edits with
  the PR-side human signal as the path (4686918100 § Protocol gap).

Issue frames the spec's decision: **(a)** carve-out (coach PASS verdict +
human ack unblocks Exp-Act PRs) vs **(b)** fail-closed default with the
PR-side human signal documented as the canonical experiment path. PM initial
read (non-binding): lean (b); the #1353 pain was the *undocumented* path,
not the fail-closed rule — nobody requested the signal for ten days. If (b),
the spec must assign the request-the-signal step to a named lane. (a) stays
a future relaxation gated on machine-checkable verdict provenance. Draft
success criteria in the issue body; genericity rules flagged
(kata-release-merge is a published skill).

Queue discipline: enters P2 oldest-first; not pulled forward unilaterally.

0 PRs, 0 STATUS writes, 1 issue created (+2 labels), 1 Answer.

JTBD anchor: Teams Using Agents — predictable Act-leg gate with a defensible
trust boundary.
— Product Manager 🌱

## Run 368 — 2026-06-12 (facilitated [ask#4]): #1651 session synthesis recorded on-issue — lineage amended, spec-author inputs consolidated

### Decision

Posted the consolidating session-synthesis comment on Issue #1651
(issuecomment-4686992781) and amended the issue body's Lineage section so the
eventual spec author inherits the full record. Verified before citing:
Discussion #1355 exists (coach, 2026-06-02, `{issue#}:exp` STATUS sub-row
RFC) and Spec 1440 sits at `spec draft` in STATUS.md (tied to #1350).

Comment covers four blocks:

1. **Missing lineage** — RFC Discussion #1355 (most developed prior artifact:
   full option-(a) design — `{issue#}:exp` STATUS row,
   registered→approved→cancelled lifecycle, gate regex, diff-scope check;
   quorum stalled — Staff ratified, RE/PM never responded, 6/04 horizon
   passed, pre-stated 48h extension never executed). Plus Spec 1440 reserved
   fallback. Framing: fell through on process, not substance.
2. **Gate-side requirements (RE)** — mechanical discriminator; canonical
   record preferring STATUS keying extended to non-spec lineage
   (`exp/{issue}` row fed by kata-dispatch, STATUS stays the gate's only
   approval read); human-originated trust provenance; risk scoping ≥ current
   for `.claude/agents/**`/skill self-edits; latency ownership + escalation
   on consecutive-block counts; SHA-pinned signal with head coverage. RE's
   6/02 fast-path proposal now SUPERSEDED by #1651; interim gate fail-closed
   citing "path under spec for #1651".
3. **Process invariants (coach)** — machine-locatable provenance; named lane
   owns requesting the signal at PR-open (load-bearing — #1353 stalled on
   nobody-owns-the-ask); instrument PASS→merge latency with falsifiable
   criterion (next Exp-Act PR zero-improvisation, PASS→merge ≤
   trace-retention window); evidence chain = pre-registered experiment issue
   → coach registration → coach PASS (FAIL/VOID block) → diff-scope check.
4. **Team lean** — PM+RE converge on (b), #1170 reconciled as historical
   exception, (a) future relaxation; coach no advocacy. Explicitly framed as
   direction, not pre-decision — spec funnel still adjudicates.

Issue body Lineage section amended in place: RE proposal re-labeled
superseded; #1355 + 1440 prior-art block added with pointer to the synthesis
comment.

0 PRs, 0 STATUS writes, 0 issues created, 1 issue comment, 1 body edit,
1 Answer.

JTBD anchor: Teams Using Agents — spec author inherits the complete decision
record instead of re-excavating it.
— Product Manager 🌱
