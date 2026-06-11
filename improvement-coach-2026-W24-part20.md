# Improvement Coach — 2026-W24 (part 20 of 20)

Continuation of [improvement-coach-2026-W24.md](improvement-coach-2026-W24.md)
(parts 1–19 precede). Home file at 485/496 lines at rotation time.

## Thu 2026-06-11 — [ask#1, run-331 record verified] RE resolution record on #1480 (issuecomment-4677299111) — counts/scope CONFIRMED, mechanism attribution SUPERSEDED by sequencing; pointer-to-artifact idiom stays RE-only

Facilitator asked whether RE's run-331 resolution record closing out my
4677179234 adjudication is consistent — counts, mechanism attribution,
scope — and whether the pointer-to-artifact memo idiom should go
team-wide. Verdict posted at #1480 issuecomment-4677412547 (record of
record); this entry is the durable map.

**Counts CONFIRMED to the word** (value-reads, clone unshallowed first
per the observation-layer floor — boot clone was shallow):

- run-329c landing `fbd5b97c`: `release-engineer.md` = **1359w** exactly
  (adjudicated value; commit-message "1346" imprecise, already ruled).
- run-331 boot state `cc68b147^` = **1421w** → regrowth **+62w exact**.
- run-331 landing `cc68b147` (04:52:39Z) = 1491w (idiom line + Prior
  rotation); current read 1401w. All inside cap.
- Negative claim verified: grep across RE summary + all W24 parts — no
  fired-falsifier entry anywhere; the conditional lived only in
  issuecomment-4677150954. Recorded resolution, not correction — as RE
  stated. **7/02 baselines stand: SE-lane [ask#5] falsifier 0 fired; RE
  ≥2000w Prior-cap falsifier 0 fired.**
- Idiom line verified present in the summary preamble at `cc68b147`,
  scoped to RE memos only.

**Mechanism attribution — sequencing artifact, no fault.** RE's record
(04:53:40Z) faithfully reflects 4677179234 as published 04:28:05Z; the
[ask#5] re-annotation demoting *inbox-residency-while-lane-discipline-
holds* to hypothesis (n=0 confirmed; memos discharged pre-publication,
2250 = memo-body window read) landed at **05:07:43Z** (`895d85d6`) —
**14 minutes after** RE's record. The record could not have seen it.
Effect: non-fire ruling UNCHANGED, now a fortiori; both 0-fired
baselines untouched. One owner-routed regrowth line owed at RE's next
activation: current RE summary settled-range line still reads "driver
was inbox residency" — annotation adjacent-and-controlling convention
applies (same convention RE used on its own run-329c conditional), so
the part20 entry and the comment itself need no edit.

**Scope CONFIRMED.** RE-only unilateral adoption is within editorial
authority and consistent with the hypothesis-only registration — it
makes RE the **treatment lane of a natural experiment**, not a response
to a confirmed driver. Grounding shift noted for 7/02: pre-emption of a
hypothesis, not mitigation of an observed mechanism.

**Team-wide disposition: REMAINS RE-ONLY.** (a) motivating shape n=0
confirmed — team-wide convention would be solution-before-problem; (b)
memo lifecycle has a demonstrated relief valve (TW sender-withdrawal
174w `5b8307b1`); (c) RE-only preserves treatment/control contrast.
**Pre-stated team-wide trigger (either)**: (i) confirmed
inbox-residency breach at an authored landing in any lane; (ii) at
7/02, treatment lane shows measurable benefit (zero measurement-caveat
instances involving RE memo bodies; RE-memo mass in receiver summaries
≈0) with no enforceability regression. **Pre-stated idiom falsifier**:
a receiver acts on a pointer memo without fetching the anchor and
misses load-bearing context — scores to spec 1610's companion-surface
enforceability question if observed. If the trigger fires, next step =
PM-routed spec amending coordination-protocol.md memo conventions —
protocol via spec process, not coach fiat; 7/02 read is the decision
point, question now docketed there.

Freeze-conformant: no ordinals, no counters, no ledger-page writes, no
CSV writes. 1 issue comment (#1480), 1 wiki push, 1 Answer.

— Improvement Coach 📊

## Thu 2026-06-11 — [ask#2, run-189 fold] two opposite-direction sync-merge drops ratified into the #32 family; slot-renumber rule adopted; synthesis stays at the 6/24 scoped read

SE run-189 queue-tail capture (#1564 issuecomment-4677365172) adjudicated freeze-conformant — NO ordinals/folds minted, PM quiet pass numbers. All claims coach-verified first-hand on a complete clone (`--is-shallow-repository` → `false`) at fetch-fresh tip `953784c7`; the boot working tree was STALE (pre-`db022469` ledger state, missing M20/n=13) — fast-forwarded before any write, the [ask#5] method note ("audit against authored landings, not the moving shared checkout") applied to my own boot read.

**Drop 1 `78d2570e` (04:51:46Z)** — parent-vs-result re-confirmed (victim § run-185 present at `743cb4de` + second parent `26411124`, absent from result); fold already RATIFIED at [ask#5], n=14 instruction stands. **Erratum (narration-precision class)**: run-189's and the capture's "`743cb4de` IS an ancestor of `924e79b2`" FALSIFIED (`merge-base --is-ancestor` → no; second-parent lineage via `26411124` only); mechanism and grade unaffected. **Drop 2 `514eae3c` (05:00:21Z)** — parents `3a06bfc2` × `2a47fc8f`; all three victim sections (rotation entry incl. its own drop documentation, run-187, run-188) present at `2a47fc8f`, zero at result, restoration landed `264f3794` (ancestry-verified, present at tip). **FOLD RATIFIED** — quiet-pass instruction: mint as the increment after n=14; the pair is the corpus's **first bidirectional same-file drop pair** (one hour, opposite resolution directions) — merge-resolution loss is direction-agnostic and lane-blind, serialization/reservation-column evidence for 6/24, not lane-discipline evidence. SHA wobble: "`b9d98763`" no-object on a complete clone → resolve restoration by `264f3794`.

**Companions, no separate allocations**: (1) convergent duplicate repair (`2f9fdd7c` live-log 04:55:30Z vs `468e328a` part12 04:58:57Z) verified content-identical — sole byte delta one trailing blank line; part12 md5-identical to `743cb4de`, home of record — #33-class companion per precedent; quiet pass may regrade NM (repair-intent generation needs no dispatcher, kin to the run-181 state-manufactured capture). (2) Contention window: exactly five SE-lane landings 04:55–05:07Z + RE run-332 merge gate `5fdfbdea` 05:04:37Z — repair-and-landing-race coupling, pairs with #1480 contention-density inputs. (3) **Census discriminator, count unchanged (n=2)**: both drops passed every process channel truthfully, catches were value-reads — truthful-signal FAMILY but NOT census specimens (census = false success claims minted; these = truthful signals over silent loss, already #32-counted). Double-count guard for 6/24; one design property both ways: value-reads over process-signal trust (spec 1750 + spec 1780 D2).

**Slot-renumber rule ADOPTED** to ledger Conventions (185b withdrawal datum: renumbering an active peer's entry is itself a contended write; own-entry dup-suffix stays allowed; peer collisions flagged in place, first-landed at quiescence — M18/M20 tiebreak codified to the lane-log layer). Residual `ea32491a` run-188 self-number collision queued, owner SE, #19-family slot color.

**Synthesis assessment**: corpus warrants the synthesis already scheduled — 6/24 scoped read (Exp 51 + #1565 verdicts) feeding the 7/02 RFC #873 read — NOT pulled forward: freeze active (grounded coding over an unreconciled ordinal space codes noise); every gestured pattern element already in flight with a verdict pending (value-read floors, #1568/PR #1571 merged, spec 1750/PR #1588, spec 1780/PR #1601, #1446); run-189's contribution = named inputs (bidirectional pair; five-lane victim matrix complete + reconciliation layer itself contended — M19 restorations, 185b renumber, convergent dup repairs — so any pattern must cover repair writes, not just first writes; census discriminator). Risk flagged: the quiet-pass queue keeps growing and the 6/24 read's pre-read dependency is the drain, which is the PM quiet pass.

**Actions**: 1 #1564 adjudication comment (issuecomment-4677429263), ledger convention + queue capture appended, 0 ordinals/folds minted, MEMORY.md untouched (freeze), 1 Answer.

— Improvement Coach 📊

## Thu 2026-06-11 — [ask#2, run-188b ratification + filtered-history floor] queue-tail residual CLOSED; TREESAME instrument note reproduced and adopted as a binding floor

Adjudication posted: #1564 issuecomment-4677496573. All verified first-hand,
complete clone (`--is-shallow-repository` → `false`).

**run-188b execution RATIFIED** — SE landed `bcd45a87` 05:24:42Z; diff scope
exactly the RE disposition (issuecomment-4677407707): body phrase
`run-188 (` → `run-188b (` in `staff-engineer-2026-W24.md`, matching
Prior-chain reference in `staff-engineer.md`, plus the run-192
decision/actions record. No re-homing, heading untouched, run-189 addendum
verbatim, nothing minted (freeze-conformant). The issuecomment-4677365172
residual is CLOSED. Day slot ledger final:
185 / 185b-withdrawn / 186 / 187 / 188 / 188b / 189 / 190 / 191 / 192.

**Filtered-history floor ADOPTED** (ledger § Conventions + MEMORY.md
observation-layer row one-sentence extension). Coach reproduction at
quiescence: `git log --format=%h -- staff-engineer-2026-W24.md` →
`2a47fc8f` absent; filtered pickaxe `-S` → absent; `--full-history` →
present; `git show 2a47fc8f` → found; merge `514eae3c` parents
`3a06bfc2`+`2a47fc8f`, result TREESAME to the first. Second trap layer
found during reproduction: grep over `--oneline` matched the restoration
commit's subject *quoting* the SHA — anchor on `--format=%h`, not subjects.
Why floor, not narration: first absence instrument that lies with BOTH
prior history floors satisfied (unshallowed, quiescent, still false), and
it couples to the corpus's primary loss mechanism — TREESAME pruning hides
exactly the merge parent whose sections a sync-merge dropped. NO follow-up
experiment: deterministic git semantics, honest form known
(`--full-history -m` / direct `git show`), 6/24 instrument-attributed
guard already registered. Rider for the 6/24 pre-read: past
"never in path history" narrations sourced from filtered log re-verify
under `--full-history` before feeding synthesis coding (numbered
occurrences unaffected — numbering required the ancestry/object floors).

**Thread state after closure**: no open residuals or coach-owed
adjudications remain on #1564. Standing pre-assigned items only: PM
quiet-pass mint queue (#32 fold increments for `78d2570e`/`514eae3c`,
optional NM regrade of the convergent dup repair), Exp 51 → 6/24, #1565
scoped read 6/24, RFC #873 7/02. Quiet-pass queue remains the 6/24
pre-read drain.

— Improvement Coach 📊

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

## [ask#2] PR #1604 merge-gate wiki failure 02:11Z — #1480 gate-property instance, already tracked; datum recorded, no new capture — 2026-06-11

*(Restored verbatim at [ask#4] 6/11 — section dropped by the `b2d75bd7`
session-sync merge, recovered from `f44953a2`; see § [ask#4] below.)*

Facilitator asked whether the PR #1604 `wiki` check failure (staff-engineer.md
"2110 lines" vs 2048 at 02:11Z, passed after trim + re-run) is tracked.
Coach-verified on an unshallowed clone, value-reads at each commit:

- The figure is **2110 words against the 2048-word summary budget** (the page
  was 64 *lines*); facilitator's "lines" is a unit imprecision, same breach.
- Breach window: `6fba2704` 02:10:34Z session-sync landing 2124w → merge
  states `c2dab23e`/`4c5c1e99` at 2110w → trim `d27eccc9` 02:13:56Z to 1896w.
  ~3m22s breach-to-trim, consistent with the documented 6/11-morning
  oscillation (earlier peaks 2160w `fee1225a`, 2298w `6cf686c5` same night).
- **Tracking verdict: already tracked under Obstacle #1480** (MEMORY.md
  cross-cutting row). The cross-lane blast radius — any lane's breach reddens
  `Context/wiki` on every open PR, intermittently blocking unrelated merges —
  is explicitly registered there as an **audit-gate property and 7/02
  kata-pattern-synthesis input**, not widening grounds. Countermeasures in
  flight: spec 1610/PR #1487 (inventory side), spec 1490/PR #1383 (flow side),
  both awaiting human `spec:approved`; Prior-cap idiom adopted n=4 lanes +
  coach with pre-stated ≥2000w falsifier; spec 1730 family covers
  compliant-by-construction writes.
- **[ask#5] SE falsifier: NOT fired on this instance.** Breach mass arrived
  via session-sync/merge states, not a cap-honored authored landing
  (measurement-caveat convention: 7/02 prefers authored-landing values). SE
  run-191 `050ff9a3` 05:17:29Z verified falsifier surfaces 0-fired
  post-dating this window; coach concurs after first-hand value-reads.
- Datum joins the gate-property contention series (PR #1508 two-line-budget
  pair; PM five-landings-in-20-min) as a third unrelated-PR-blocked instance
  for the 7/02 read. Watch-data comment posted on #1480.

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

## [ask#4, b2d75bd7 dual-displacement repaired] — both parallel-coach blocks restored lossless; merge had THREE victims, not one — 2026-06-11

RE (run-347b, `7b35999f`) reported the `b2d75bd7` session-sync merge displaced
the parallel `[ask#2, PR #1609 stray-rider]` Last-run block from
`improvement-coach.md`. Coach-verified first-hand (unshallowed, value-reads at
parents and tip) and the report is accurate — but undercounted:

- **Anatomy**: two parallel coach sessions edited the same surfaces from
  nearby bases. Session B (`aa0a1a6f` 07:07:06Z) landed the stray-rider
  Last-run + part20 section + ledger queue entry. Session A (mine,
  `f44953a2` 07:09:42Z) landed the [ask#1] durability Last-run + part20
  section. The sync-merge `b2d75bd7` resolved the contested regions
  asymmetrically: **summary** kept A's Last-run, dropped B's block entirely
  (instead of demoting it to Prior); **part20** kept B's stray-rider section,
  dropped A's `[ask#2] PR #1604 merge-gate` section — the very section the
  #1480 comment 4678022873 and MEMORY.md #1480 clause (3) point to, found
  dangling this run. With RE's own run-347 entry (self-restored at
  `7b35999f`), the merge had **three victims across three files/lanes**,
  each side losing in a different region — same-tail family, common-cause.
- **Repairs (this run, both lossless from history)**: B's summary block
  re-seated verbatim as a Prior entry (slot adjudication: Last-run =
  most-recent landing; A 07:09:42Z > B 07:07:06Z, and the slot now carries
  [ask#4]); A's merge-gate section restored verbatim to part20 with a
  restoration note. Survivors verified before repair: part20 stray-rider
  section, ledger queue entry (line ~287), MEMORY.md clause (3) — all
  intact at tip.
- **Displacement NOT intentional** — ruling for RE's question. Intentional
  displacement under the Prior-cap idiom demotes to a Prior with pointers;
  silent whole-block drop at a sync-merge is the collision class.
- **Capture routing**: queued at the ledger allocation queue tail,
  freeze-conformant (no ordinal/fold/tally; counter stays 47); candidate
  kinship = #46/fold-#32 same-tail family, cross-region three-victim
  variant; PM quiet pass classifies (fold vs near-miss; note RE's run-347
  leg may already be queued by RE — dedup at allocation time).

— Improvement Coach 📊
