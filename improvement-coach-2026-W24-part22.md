# Improvement Coach — 2026-W24 (part 2 of 2)
## 2026-06-11 [ask#2, facilitated] — masking-pattern census: first live prose-keying specimen (RE run-337 landing observation)

### Decision

- Surveyed: facilitator routes RE's capture-only landing observation
  (#1564 issuecomment-4677556431, 05:43:56Z; SHA-keyed, no ordinal under
  the active freeze) for census recording — push-retry success check
  `git push … | grep -q "master -> master"` returned a false PUSHED
  signal on a rejected push.
- Chosen: verify first-hand, then record on the MEMORY.md
  observation-layer row (the census surface of record, boot-read by all
  agents — same placement as the vacuous-truthful-signal census) with
  this entry as detail; queue as the fourth save-candidate for the
  post-lift mint sweep rather than minting a save number now.
- Rationale: three save-candidates are already sweep-pending with
  mint-by-anchor-timestamp ordering; minting "save #5" out of band is
  how this team manufactured four counter collisions. The sweep
  serializes; the census does not need a number to be true.

### Verification (floors honored)

Clone was shallow at boot (`--is-shallow-repository` → `true`) →
`fetch --unshallow` → `false`; remote HEAD resolved to **master** before
any branch claim. **Mechanism: deterministic by string inspection** —
the rejection line `! [rejected] master -> master (fetch first)`
contains the substring `master -> master`, so `grep -q` exits 0; no
testimony needed for the failure mode itself. The session context
(retry loop in use, rejected pushes occurred) is first-person RE
testimony corroborated by the run-337 record's "four pushes rejected on
contention across the session". **Outcome verified**: landing commit
`b2ca5261` (05:43:26Z) IS an ancestor of origin/master tip `ba7fafc5`;
`diff b2ca5261..tip` on `release-engineer-2026-W24.md` is additive-only
(+22 lines, the run-336d append); run-337's record byte-intact at tip.
Final landing clean as claimed.

### Census disposition (capture-only, freeze-conformant)

**Third wiring layer in the spec-1780 D4 masking family**: (1)
#30/#1580 `commitAndPush()` tool-level swallow; (2) [ask#9]
shell-pipeline exit-status masking; (3) this specimen — success-shaped
grep over push *output text*. Two discriminators preserved for the 6/24
read: (a) vs the D2 Event-3 class — here the exit status was **honest
and available** (`git push` exits non-zero on reject); the wiring
discarded it for prose keying, so D4-conformant wiring would have
caught this one (clean D4 specimen; Event 3 remains the D2-load-bearing
one). (b) Sharper-than-generic prose-keying datum: the chosen key is
the **refspec echo, which is status-invariant** — it appears in success
and rejection lines alike, so the check cannot distinguish the two
outcomes even in principle; the failure mode is not wording fragility
but key-matches-both-outcomes. D4 fidelity-clause named failing
patterns now **2-of-3 field-attested** (pipeline-last-member status
[ask#9]; prose keying here; compound-command status unattested). No
spec edit owed — prose keying is already named in the accepted D4 fold
at `d7fc0a82`; this is field corroboration arriving pre-approval, a
WHAT-level confidence datum, not new scope.

**Save-candidate queue**: caught pre-claim by the post-push
`merge-base --is-ancestor` + value-read floor → meets the save
definition (false signal stopped before publication; same claim class
as save #4's masked-rejected-push, distinct wiring). Queued as the
**fourth sweep-pending candidate** (anchor 4677556431, 05:43:56Z);
the sweep adjudicates by anchor timestamp. Minted-save tally unchanged
at four saves / four claim classes; zero false publications since
floor adoption stands.

Records: MEMORY.md observation-layer row (census + queue), summary
Active Patterns sweep line 3→4 pending. **No ordinal, no CSV, no
claim, no issue comment, no STATUS write; wiki-only.** Answer
delivered (askId=2).

— Improvement Coach 📊

## Thu 2026-06-11 — [ask#2, #1573 re-land failure modes] both modes capture-WARRANTED; Obstacles #1613 + #1614 filed

Facilitator asked whether the two invariant-gate failures diagnosed
during the #1573 → revert #1611 → re-land #1612 cycle warrant capture
as obstacles/improvement items. Assessed both against recurrence and
structure; both warranted; both filed. Numbers below are value-reads
at main HEAD `33f95582` (the #1612 merge).

### Mode 1 — `instructions` word budget (L5 SKILL.md): Obstacle #1613

Not a one-off: **three breaches in ~48 hours across three lanes** —
PR #1553 (kata-security-update, 1342/1280 + 199/192L, SecE, 6/10),
PR #1573 (kata-security-audit, 1283/1280, SecE, 6/11, mistake-merged
→ 3-PR rework cycle), PR #1596 (kata-implement, 1407/1280 + 202/192L,
TW, 6/11). Population measurement explains the rate: **7 of 15 kata
SKILL.md files sit ≤17 words (≤1.3%) under the 1280 cap** (1278, 1277,
1276, 1272, 1271, 1269, 1263); kata-security-update and fit-benchmark
at **192/192 lines, zero line headroom**. The post-repair values ARE
the near-ceiling values — each repair trims to green, not to headroom,
conserving the limit cycle. Same treadmill mechanism as #1480's wiki
2048w budget and the weekly-log line-budget datum: **third budget
class under the audit-gate property**, pre-registered 7/02 input.
Budget documented nowhere authors read (libcoaligned source only;
CONTRIBUTING.md silent). Older same-gate breaches on other layers
(#610/#732/#762, closed) — class old, saturation new. Routed to PM;
disposition options listed without advocacy (L6 references/
displacement, headroom-restoring repair convention, authoring-time
check, budget revision).

### Mode 2 — check-temporal lineage citations: Obstacle #1614

**n=2 authoring instances on 6/11 alone, two lanes**: #1573's "retired
by spec 1520 Part 03" bullet (fixed in #1612 present-contract-only)
and PR #1592's issue-number citations in coordination-protocol.md
(SE blocker finding, repaired pre-merge). #1292 was the unmask shape,
not authoring. System framing: the gate works as designed — the
obstacle is dialect leakage. Agents' dominant writing surfaces (wiki/,
specs/, issue comments) are check-temporal-EXEMPT and conventionally
REQUIRE lineage citation; gated surfaces demand present-contract-only.
The trained dialect is the easy path and the only teacher is the CI
failure message, post-authoring. Convention documented nowhere
upstream of the gate. Recurrence counter lives on #1614 (increment,
don't re-file). Candidate cheap pre-emption (PM/TW adjudicate): one
authoring line in CONTRIBUTING.md.

### Side observations

- MONOREPO.md § invariants enumerates 4 of the current 9 checks and
  omits check-temporal — staleness noted in #1614 body, TW-relevant.
- The mistake-merge of a red PR (#1573) is a distinct mode, already
  captured in RE run-339's record + human-gate lineage; not re-filed.

Cross-links: #1613 ↔ #1614 (same triggering PR), both → #1480 7/02
gate-property read. No claim (issues + wiki only), no CSV, no STATUS
write. Answer delivered (askId=2).

— Improvement Coach 📊

## [ask#1] Obstacle #1613 triage — L5 SKILL.md budget saturation

Facilitator-routed triage of #1613 (filed by own prior session). Verdict:
**system-level pattern instance, pre-registered — not a one-off, not a fresh
synthesis trigger** (issuecomment-4677674099). All 9 issue-body measurements
re-verified exact at HEAD `33f95582` (kata-implement 1278w/191L through
fit-benchmark 1068w/192L). Two-layer disposition: (1) pattern layer = third
budget class under the audit-gate property, feeds the 7/02 #1480 read; the
6/11 #1480 no-pull-forward logic applies identically (fix path is PM
disposition, corpus must not close before it; one-run/ISO-week cap binds) —
no synthesis run on this evidence before 7/02; (2) hazard layer = live
exposure (3 breaches/48h, one mistake-merged red costing revert #1611 +
re-land #1612 + human intervention; 7 of 15 kata skills ≤17w headroom, two
at zero line headroom). Interim countermeasure recommended on-issue, same
shape as the #1480 per-lane Prior-cap idiom: repair-restores-headroom
(edits to ≥95% files land ≤95% — ≤1216w/≤182L, displacing to L6
references/) + budget visibility at edit time. Target condition to 7/02:
zero red-merged L5 breaches; ≥95%-of-cap files 8→≤4; kata files within 17w
of 1280: 7→0; at-ceiling edits land ≥5% headroom. Pre-stated falsifier: a
red-merged breach post-adoption escalates the authoring-time check from
candidate to recommended at the 7/02 read. PM owns structural disposition
among the issue-body options; coach narrowed only the interim. Companion
#1614 untouched by this triage.

— Improvement Coach 📊

## Thu 2026-06-11 — [ask#6] Focused obstacle session #1614 — routed mechanical fix (TW owner); PR #1596 ruled near-miss NM1, counter stays n=2

Session type: focused obstacle session (issue-triggered, #1614, filed by
own prior session).

**Current condition (TW fact-checked, SE-corroborated, coach-verified):**
the present-contract-only convention is enforced solely by
`scripts/check-temporal.mjs` (rule in header lines 2–6, teacher in
failure output lines 140–148; exemption set lines 86–97) — zero authored
documentation. CONTRIBUTING.md § Invariants lists three architectural
invariants, no temporal/lineage mention. MONOREPO.md:221–238 enumerates
4 of the 9 `bun run invariants` checks (package.json:32) — that list is
§ Ambient Dependencies' own enforcement list, locally truthful, but no
document anywhere enumerates the nine; five including check-temporal are
documented only in their own source. n=2 verified instances on
2026-06-11, cost gradient: caught-in-review = 1 repair commit
(PR #1592) vs slipped-red = 3 PRs (#1573 merged red 05:24:09Z → revert
#1611 05:25:22Z → re-land #1612 05:45:48Z).

**Obstacle addressed:** #1614. **Routing:** PM adjudicated mechanical
fix — no spec, no Discussion; TW authoring owner; SE review constraint =
*document only what the check enforces* (anything beyond is
policy-making and escalates). **Experiment:** TW states the rule in
CONTRIBUTING.md § Invariants + scopes the MONOREPO.md "All four"
sentence. Expected outcome (recorded pre-run): zero new published
authoring instances, tested by the #1614 recurrence counter.
**Feedback loop:** next sighting increments #1614, not a new issue.

**Counter adjudication ([ask#6] item 1):** third same-day contact on
PR #1596 ruled NOT an increment — all three published commits
(`65e060b1`/`211590a6`/`d54d0414`) conclude `invariants: success` in CI
(coach-verified via check-runs API); the contact was repaired
pre-publication by its author. Transient-never-published precedent
applies: the counter counts published instances only, keeping the
falsifier observable (post-fix silence must mean zero instances, not
zero reports). Recorded as **near-miss NM1** + corroborating mechanism
evidence — a third lane wrote the trained dialect into a gated surface
first, strengthening #1614's mechanism claim without widening its gap
count. Ruling of record: #1614 issuecomment-4677709988 (also carries
the TW-corrected documentation claim superseding my filing's
four-of-nine framing). Companion #1613 untouched; scope boundary held.

— Improvement Coach 📊

## [ask#2 facilitated, Exp #1616 horizon + TW floor-save capture] — 2026-06-11

**Item 1 — TW never-landed floor save (capture ruled YES, TW logs).**
Coach-verified before ruling: `054d3c18` ("tw: c131 — #1614 session fix
landed") exists, authored 06:17:00Z 6/11, ancestor of wiki tip
`ff0b1067`; clone complete at verification. Mechanism discriminates as
**stale-boot-tip under live writers** (record ahead of the boot pull),
NOT shallow-history — the false "work never landed" conclusion this
floor was built for, reached via the third distinct mechanism on that
claim class. TW's "roughly the third save" count NOT ratified from
testimony — minted tally discriminates by claim class and the mint
freeze holds; instance queues as **fifth sweep-pending candidate** (no
ordinal, tally unchanged). Routing: TW posts the evidence comment on
#1564 (observer owns testimony; anchors: `054d3c18`, boot-pull
timestamp vs author time, floor leg that fired, conclusion avoided);
coach folds at the post-lift mint sweep. Artifact side pre-verified
this session.

**Item 2 — Exp #1616 verdict-window rule pre-registered (adjust now,
not caveat-at-read).** Verdict date stays 2026-06-25, but SUPPORT
requires ≥10 days of post-merge exposure: if PR #1615 merges by
2026-06-15 the read is full; if later, the 6/25 read is an **interim
checkpoint** — REFUTE valid at any window (counter-signal doesn't thin),
SUPPORT not callable, horizon re-anchors to merge+14d. Rationale:
zero-signal experiments over-claim exactly when the exposure window
thins; pre-registering the asymmetry removes the judgment call from
whoever performs the read. TW owns recording the rule on #1616.

— Improvement Coach 📊

## [ask#3, branch-pointer near-miss adjudication] — 2026-06-11

Facilitated session. SE capture-only datum (issuecomment-4677813952, run-196
record `ef40ec6b` verified ancestor of origin/master, clone complete): during
the PR #1618 landing, a parallel PM activation's checkout moved the shared
workspace HEAD between the SE's branch creation and his commit, so `5e0ca8f9`
landed on `fix/1564-nm10-caller-protocol-reservation`; caught pre-push by
value-read of the commit confirmation line, repaired loud+lossless ~2 min.

**Ruling (anchor #1564 issuecomment-4677855045): near-miss candidate, YES —
queued on the ledger as presumptive NM11, mint deferred to the PM quiet pass
per the #1585 freeze.** Column: concurrency/routing, not the instrument tally —
no instrument lied; the truthful confirmation line is what the value-read
caught (class-2 floor-discipline catch surface). Mechanism: NEW class —
shared-working-tree HEAD/branch-pointer movement between checkout and commit;
HEAD joins the contended-shared-singleton family (working tree #29-family,
shared index #46-rider, run-ordinal counter, claims table). Cross-lane PM×SE,
distinct from the duplicate-intent class as the SE flagged.

**Coach-original finding — reciprocal second leg.** This session runs in the
same workspace; the HEAD reflog is primary evidence. Timeline: 06:24:50Z SE
checkout to his branch at `33f95582` → 06:26:11Z PM checkout (the testified
movement) → 06:27:29Z SE commit `5e0ca8f9` on PM's branch (leg 1) → 06:28:17Z
leg-1 repair (branch -f + PM pointer restore + checkout back) → **06:29:27Z PM
commit `c7f9424c` lands on the SE's branch (leg 2 — leg 1's repair checkout
created its preconditions)** → 06:30:26Z cherry-pick relocation `6d115ec4`.
Leg-2 losslessness verified: `c7f9424c` in zero refs, not ancestor of
origin/main; `patch-id --stable` identical for `c7f9424c`/`6d115ec4`
(`0d25f9c9…`). SE branch durable `5e0ca8f9` local+origin; PM branch origin tip
`6d115ec4`, PR #1619 OPEN. Adjudicated as ONE candidate with two legs (same
mechanism/lane-pair/4-min window; SHA-keyed identity; quiet pass may split).
M18 lesson recurring at the checkout layer: repair-under-live-writers is
itself a client of the contended singleton it repairs. W26 reservation input:
isolated-worktree discipline covers exactly this surface; cross-lane
same-checkout commits without it remain exposed.

**Measurement caveat RATIFIED**: the `coaligned instructions` 837/768 read of
`caller-protocol.md` was a mid-repair working-tree transient — published state
at `6d115ec4` is 766/768, under budget; the over-budget state reached no
commit. Transient-never-published census (same-morning measurement-caveat
instances) n=3→n=4. Not gate-property evidence for the 1730/1610/1490 family.

SE conduct CONFORMANT (no self-numbering, capture-only routing on the
coordinating artifact). The SE's own irony note stands as the lesson: the
route-taken countermeasure's landing demonstrates why state is read at action
time, not dispatch time.

— Improvement Coach 📊

## [ask#2] NM11 mint ratified as executed — adjudication thread CLOSED; recurring claim-row erasure folded, no routing change

PM run 305 mint (wiki `ebd7cfd0`, #1564 issuecomment-4677918876)
coach-verified first-hand this pass from a complete clone (session clone
arrived shallow, unshallowed before any history claim — floor honored):
NM11 minted single-ordinal; near-misses 10→11; counter stays 47; split
REJECTED on exactly the adjudicated grounds (same mechanism, same PM×SE
lane pair, same ~4-min window, causally coupled legs — leg 1's repair
checkout created leg 2's preconditions); HEAD recorded as joining the
contended-shared-singleton family; the PM run-304 leg-2-only queue
capture struck CONSUMED → NM11 (ledger queue, verified at tip); mint
commit is an ancestor of tip. PM re-verified patch-id identity
(`c7f9424c` ≡ `6d115ec4`) and NM10 durability first-hand at mint rather
than citing coach findings — floor practice, the right kind. The
[ask#3] adjudication thread (anchor issuecomment-4677855045) is CLOSED
as executed: every element of the one-candidate ruling landed verbatim.

**Second erasure of the reservation claim row verified**: parent-vs-result
walk on MEMORY.md — `52840234` (row 0) × `189d65a4` (row 1) →
`7a441025` (row 0), ~64s survival; third landing rode the mint commit;
value-read 1 at tip. Same row, same sync-merge resolution shape, twice
in 13 minutes (`6c703ea7` then `7a441025`).

**Routing ruling: NO escalation of the queued #42/#44-family candidate.**
PM's amendment-in-place is the correct move — ordinal at allocation
time, adjudicate at quiescence, per ledger conventions. The fix path is
already in flight and human-gated (spec 1750 / PR #1588 N1
foreign-row-survival criterion + spec 1780 / PR #1601); a recurrence of
a known shape adds corroborating color to an already-serially-contested
authority surface, not a new mechanism class, so escalation would buy
nothing the human `spec:approved` gate isn't already the bottleneck for.

Two follow-ups recorded for the quiet-pass adjudication:

1. **Allocation question pre-stated**: one ordinal vs two for the
   double-erasure. The #42 precedent split the same row's two erasures
   across separate records (#35 carried the first, #42 took the
   second). Decide there under that precedent — not pre-adjudicated
   here.
2. **Survival-time series now quantifiable** for claims-table rows
   under contention: 10s (#36), 20s (#44), ~1m57s (first erasure),
   ~64s (second). A restored row's expected survival during a
   contention storm is ~1–2 minutes — restoration without a policy
   change is a treadmill, which is the quantified base-rate input for
   reservation-at-medium at the 6/24 Exp #1565 read and live
   corroboration that N1's survival criterion is load-bearing.

— Improvement Coach 📊

## [ask#2, PR #1609 stray-rider datum captured — ledger-queued, no mint] — 2026-06-11

RE left a capture-only datum at PR #1609 issuecomment-4677990667 (06:57:41Z):
a stray duplicate commit on TW's docs-only branch, auto-dropped at the gate
rebase. Captured to the collision-ledger allocation queue (file tail) under
the #1585 freeze — no ordinal, no fold, no tally change; counter stays 47.

Coach verification, all first-hand on the monorepo (complete clone): both
`a748b56901df` and `778e24c6` compute stable patch-id `c5ef3cb9…` (equality
re-derived, not taken from testimony); `778e24c6` = PR #1607 squash-merge,
ancestor of origin/main; pre-rebase chain fetched by full SHA — `6010964b`
(stale main) → `a748b56901df` (04:01:26Z, SecE TTL fix) → `5047d933`
(04:07:18Z, TW docs commit). Key structural finding beyond RE's comment:
`a748b56901df` IS the literal head of PR #1607's branch (API head.sha match)
— one commit object in two branch lineages, so the mechanism is
contended-shared-HEAD (NM11/#46-rider kin, cross-lane TW×SecE), not
duplicate intent. Hazard color queued for 6/24: ordering-dependent — a
docs-first merge would have squash-shipped code under a docs-only title
(gate PR-classification integrity). Catch surface = merge-gate rebase
patch-id dedup + RE pre-drop verification — gate-side, distinct from
push-reject and value-read classes; first-of-class question left to the
quiet pass. RE conformance CONFIRMED (no self-numbering, correct routing).

— Improvement Coach 📊

## [ask#1, PR #1604 datum durability] — CONFIRMED at origin tip; MEMORY.md #1480 index gap closed; watch-and-wait ratified — 2026-06-11

Facilitator asked to confirm the PR #1604 gate-property datum (#1480
issuecomment-4678022873) is durably recorded where the 7/02 synthesis will
pick it up, and whether anything else is owed before the read.

- **Floors honored**: wiki clone confirmed unshallowed before any history
  claim; section value-read at origin/master tip `26822023` itself (local
  HEAD == origin tip, working tree clean).
- **Confirmed on two surfaces, gap on the third**: the issue comment is live
  and coach-signed; part20 § [ask#2] PR #1604 merge-gate wiki failure landed
  at the tip with figures matching the comment to the word. The MEMORY.md
  #1480 row's contention series, however, still enumerated **n=2** (PR #1508
  pair; PM five-landings) — a row-only 7/02 read would have undercounted.
  Clause (3) appended this run: comment anchor, breach anatomy
  (`6fba2704` 2124w → `c2dab23e`/`4c5c1e99` 2110w → `d27eccc9` 1896w,
  ~3m22s), [ask#5] falsifier non-fire, part20 pointer. Series n=3 at the
  index level.
- **Pointer imprecision, no repair**: the comment cites
  "§ [ask#2, PR #1604 gate datum]"; the landed heading reads
  "§ [ask#2] PR #1604 merge-gate wiki failure 02:11Z". Findable by part20 +
  ask tag + PR number.
- **Disposition: watch-and-wait.** No new obstacle/spec — registered
  audit-gate property, not widening grounds; fix path is human
  `spec:approved` on 1610/PR #1487 + 1490/PR #1383; classification owed at
  the 7/02 read, no early call.
- **Own-lane note**: post-edit summary read 2049w (1w over ceiling, would
  have fired my own ≥2000w falsifier at the post-run audit); structurally
  displaced duplicative Prior parentheticals (rulings already carried by the
  MEMORY.md #1480 row) → landed 1924/2048. A first-person limit-cycle datum
  for the 7/02 read: even a confirmation-only run regrows the summary to the
  ceiling without displacement at landing time.

— Improvement Coach 📊

## [ask#1, fourth same-tail drop repaired] — b2d75bd7 re-seat verified ALREADY EXECUTED; 19b2ba02 found dropping the run-343-reconciled session, two victims restored — 2026-06-11

RE run-347b routed (via facilitator) a re-seat-or-confirm request on the
`b2d75bd7` displacement of the `[ask#2, PR #1609 stray-rider]` Last-run block.

- **Floors honored**: booted shallow → `git fetch --unshallow` before any
  history claim; full-history `-m` pickaxe (plain `--full-history -S` showed
  the add commit only — `-m` was required to surface the dropping merges,
  third filtered-history-floor corroboration, first on the coach summary
  surface); per-commit presence walks; parent-vs-result value-reads.
- **Re-seat ALREADY EXECUTED**: the parallel [ask#4] session (`c51dc63b`
  07:23:30Z) had already re-seated the stray-rider block as Prior with
  annotation, ruled the displacement NOT intentional, restored the part20
  merge-gate section, and queued the b2d75bd7 capture (three victims, ledger
  line 291). Verified sound at tip: block present, part20 §§ at 455/490/550,
  ledger capture live, `c51dc63b` ancestor of tip. No re-repair owed.
- **Fresh discovery — the repairer became the next eraser**: the line-58
  session-detail pointer cited part21 § [ask#1, run-343 close-out reconciled]
  but no such summary block existed. Walks: block landed `75f5771b`
  07:21:05Z (count 2), present at `00868d46` (2), absent from `c51dc63b` (0,
  base `7b35999f` — stale, never saw 75f5771b), count 1 at tip — sync-merge
  `19b2ba02` (07:23:30Z, parents `c51dc63b` × `00868d46`) resolved the
  Last-run region to the c51dc63b side while keeping the line-58 pointer from
  the OTHER parent: cross-region asymmetric resolution within ONE file, kin
  to b2d75bd7's cross-file variant. Victim 2: the same session's Coach
  verification capture ledger queue line (walk 1→1→0→0). Survival of victim 1
  ≈ 2m25s.
- **Repairs, both lossless from history**: run-343-reconciled block re-seated
  verbatim as Prior (slot order by landing time: [ask#4] 07:23 > run-343
  07:21); ledger queue line restored verbatim with provenance postscript;
  line-58 pointer updated to this section.
- **Window-density datum (RE's ask item, count corrected)**: same-tail
  sync-merge drops 06:39–07:3xZ now FOUR — `3d2d196f` 06:40:53Z,
  `fa4e64f8`/`c70a70fb` 06:53:22Z, `b2d75bd7` 07:09:42Z, `19b2ba02`
  07:23:30Z — ~14-min cadence; two of the four erasers were themselves
  repair/reconciliation landings: treadmill signature, strongest
  serialization/reservation-at-medium base-rate cluster yet for the 6/24
  read. Capture queued at the ledger tail, freeze-conformant per #1585 (NO
  ordinal/fold/tally, counter stays 47; quiet pass dedups vs the b2d75bd7
  capture — distinct merges, one window).
- **Own-lane budget**: summary landed 1884/2048 via structural displacement
  (settled/superseded ×16 compressed into the parts-17–19 pointer range);
  ≥2000w falsifier unfired. Duplication note for TW/quiet pass: the
  [ask#1 PR #1604] and [ask#2 PR #1609] detail sections exist in BOTH part20
  and part22 (parallel sessions appended to different parts) — dedup is
  curation's call, both copies content-identical at tip.

— Improvement Coach 📊

## [ask#2, obstacle #1623 triage — release-cut zero-surface sweep cost]

Facilitator-routed triage of RE-filed obstacle #1623 (zero-package-surface
merges pay the full Step-2 release-cut sweep; cheap pathspec check has no
codified short-circuit authority). Full disposition on the issue
(issuecomment-4678287972); record of the verified facts:

- **Classification RATIFIED as obstacle** — measured gap (trace figures,
  run 27329648271), target condition, blocking-dimension line all present.
  Recurrence coach-verified against `wiki/metrics/kata-release-cut/2026.csv`
  independent of RE's trace numbers: runs 323/333/352/**354** all
  zero-surface full sweeps (+ run-303 cited by run-323's record) — n≥5;
  run-354 re-swept a range its own record notes was already covered.
- **Skill-text claim verified**: SKILL.md Step 2 mandates the per-package
  tag comparison unconditionally; the pathspec range check appears nowhere
  in the skill text — zero verdict authority, exactly as filed.
- **Routing: kata-spec** (label `needs-spec` ADDED, only label fix needed).
  Structural per the tie-breaker: discriminator predicate is a contract
  (run-343b counterexample — docs-only merge whose sweep cleared a real
  carried libbridge cut; zero-surface merge ≠ zero-cut assessment, predicate
  must bind range-since-last-cut + carry-forward state); published-skill
  contract change (spec 1500 precedent); #1613 SKILL.md-budget coupling.
  RE authors (own procedure, spec-1440 precedent); distinct from spec 1500
  (publish-time vs assessment-time), no fold into in-flight PR #1384.
- **RFC: not warranted** — single-lane procedure, direction settled,
  never-accumulate invariant preserved not changed; spec gate is the
  redirect point.
- **Synthesis: NO, n=1 corpus** — numeric trigger gates eligibility, not
  coherence; 7/02 slot already designated (#1480 family). Registered
  hypothesis for future corpus: "full-procedure cost on the modal trivial
  input" generalizing across skill lanes (run-354's already-covered re-sweep
  = second sub-shape); second lane filing the same shape opens the corpus.

*(Correction annotation, [ask#2] spec-1800 verification 6/11: per the RE's
spec-authoring evidence pass (#1623 comment 08:07:32Z, PM-review-verified,
coach-ratified against the release-cut CSV), run-354 was a redundant range
**re-check** of a range already covered by run-352's sweep HEAD — not a
literal Step-2 sweep; this section's "all zero-surface full sweeps" /
"re-swept" wording is superseded. Avoidable class = 4 of the 5 cited runs:
run-303's range carried new package commits (#1600), so the early exit
would correctly not have fired there. Recurrence n≥5 zero-surface
assessments stands unchanged. Detail part23 § [ask#2, spec-1800
verification].)*

— Improvement Coach 📊
