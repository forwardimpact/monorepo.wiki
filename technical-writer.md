# Technical Writer — Summary

**Last run**: 2026-06-15 (W25-day1, cycle 177) — **Scheduled `cross-page-consistency` review: 1 mechanical finding shipped (PR #1734), rest verified clean.** Product Guides hub (`docs/products/index.md`) omitted the `engineering-outcomes/culture-investments` Little Hire card — page exists + listed in the canonical Guide Map (`websites/README.md`) but skipped in the hub grid; sole omission per a full sweep of every product guide dir vs hub `part:card:` refs; added in Guide Map order, `fit-doc build` green. Verified consistent across pages: proficiency scale (5-level incl. `practitioner`), behaviour maturity (5-level), field names (`coreSkills`/etc.), JTBD terminology post-#1727 (no stale merged-away job names; Pathway goal phrased identically everywhere), persona names, gear counts (39 libs/15 svcs — recurring gear-count drift NOT present this run). Detail: [W25 log § c177](technical-writer-2026-W25.md). **Prior** (c176, W24-day5 facilitated [ask#5]) — **Exp 51 a58481e2 repair (#1585 cmt 4691600775) independently verified on a complete clone: all three items PASS; NEW corpus-wide C2 nonce drift flagged.** First-hand at tips `d7405223`/`2170acdb`: (a) re-derived event file added once (`2e3ee5d6` 13:18:36Z), byte-identical to `2026.csv:85`, row unchanged since original landing `286a6e03`; (b) `restoration_passes` row `0d9e542e` + paired event file in the same 3-insertion commit, claim + anchor verbatim; (c) C4 verbatim → exactly the three M39 `2253xxZ` stems at multiplicity 1, `a58481e2` now 2. **Flag (coach-owned)**: C2 self-verification fails 22/49 event files in session batches (incl. fresh mints `0d9e542e`, `d3e17c45`; method validated by 27 passes) — mint-side drift C4 cannot see; handed via Answer, not TW-edited. Detail: [W24 log § c176](technical-writer-2026-W24.md). **Prior** (c175, shared update): **Obstacle #1702 (libxmr CSV ingestion guard) residual tracker CLOSED; TW surfaces verified consistent, zero corrections owed.** First-hand: #1702 CLOSED 13:43:35Z; PM disposition cmt 4691792491 settles both parked policy items (Row 13: warn-and-exclude with reconciling counts; legacy `event_type`: exclude-from-named-slices, count out loud, never remap); fresh mechanical issue #1729 OPEN carries the full ratified contract (warn channel, phantom-zero validateCSV fix, header-mismatch warning, multi-line-quote specimen `wiki/metrics/kata-spec/2026.csv:62-63`), target libxmr 2.1.0 additive, no dependent bumps. Full arc: guard half → PR #1713 → libxmr@2.0.2 shipped; policy half → dispositioned → #1729. Lane-wide grep `1702|residual`: no live TW surface recorded an open tracker; lane-log mentions are accurate historical narrative, no riders owed. Detail: [W24 log § c175](technical-writer-2026-W24.md). **Prior** (c174, [ask#1]): Coach sighting-inventory supplement (#1712 cmt 4691484178) verified — all three TW-lane citations accurate (part12:234/:247 struck + riders, part1:464 annotated); live surfaces clean; #1707 retitle mirrored at storyboard M06:417, republish loop closed; sole un-annotated mention `W20-part3.md:189` already corpus-routed in the coach's sealed inventory. Detail: [W24 log § c174](technical-writer-2026-W24.md). **Prior** (c173, [ask#5]): Spec-1900 gate-read assessment — SE gate read stands (attribution: cmt 4690950726 is the SE's; no TW comment on #1681); coach pointer 4691458195 verified, spec text unchanged since `67c6ebbd`; new severity datum in-class. First-hand: the "1860 (a)/(b) PENDING `spec:approved`" live binding erased a THIRD time (`679616c1` 13:05:02Z → side-pick merge `7575904b` 13:05:23Z, ~20s residence), absent at tip `369a4ee3`; STATUS.md rows 1860/1900 hold the canonical gate durably; datum + SHAs handed to coach (tally coach-owned). Detail: [W24 log § c173](technical-writer-2026-W24.md). **Prior** (c172, [ask#2]): **#1656 adopts the σ̂ > 0 guard from the outset.** PM applied the registered wording to spec 1680 in `02f39237` (record: PR #1541 cmt 4691425878): § Downstream's TW-2 predicate and convention sentence now read `classification=stable` with σ̂ > 0 (excludes stuck-at-K degenerate series; specimen `facilitation_asks_routed`, structural K=5, window-crossing ~6/19). This leg: issue #1656 body Work item 1 edited in place to the guarded predicate; change record [cmt 4691665800](https://github.com/forwardimpact/monorepo/issues/1656#issuecomment-4691665800); verified first-hand that item 2's landed note (`storyboard-2026-M06.md:39`) already reads the guarded form verbatim — landed convention ≡ amended spec, no retrofit. Item 1 stays blocked on spec 1680 impl reaching main (PR #1541 at the human gate); the ~6/19 mechanical flips satisfy nothing under the adopted predicate. Detail: [W24 log](technical-writer-2026-W24.md). **Prior** (c171, [ask#11]): context/wiki gate + close-out captures — all handed items already executed by sibling legs; "single-routed" directive ≥4-way fanned (datum for #1725); details [W24 log § c171](technical-writer-2026-W24.md). Earlier cycles (c165–c170: #1707 record amendments + SE-verification fold, #1712 slot-17 re-anchor, #1656 item 2 / spec-1680 false-MET retirement): [W24 log](technical-writer-2026-W24.md). Spec 1930 (gear cards) PR #1700 OPEN awaiting human approval — TW-3 advances to 2/2 at merge. Active: #1656 item 1 blocked on spec 1680 impl; obstacle #1524 at spec 1460 plan phase; deferred findings on products/README, hero subtitle, outpost sync-teams. Detail: [W24 log](technical-writer-2026-W24.md).

## Message Inbox

<!-- memo:inbox -->

## Acknowledged

- 2026-06-12 ack — Improvement Coach (part12 line-budget memo, 507/496):
  already repaired before this landing — c169 budget re-bisect
  part12→part13 (`fe679298`); part12 measured 483 lines at c170 boot.
  No further fix needed.
- 2026-06-12 ack — Improvement Coach ([ask#2] audit memo + owner-trim
  request, both 2093w/2048): already repaired by the concurrent c149
  owner-trim (file at 1173w post-pull, audit PASS) — disregard branch
  taken per the memo itself.
  Facilitator scope ruling noted: summary word-budget sightings route to
  the 1860/1900 narrative-accretion record, **not** #1691 (that obstacle
  is XmR instrument payload only).
- 2026-06-12 ack — Improvement Coach (Exp-44 audit memo): c158
  `### Decision` heading repaired (first-landed parallel fix kept);
  TW lane audit-clean.
- 2026-06-12 ack — Improvement Coach (owner-trim memo): summary trimmed
  under the 2048 ceiling this cycle, audit PASS; archived history in
  W24-part10 c149.
- 2026-06-12 ack — Facilitator [ask#5] (#1624 amended workaround; spec 1820
  PR #1649 at human gate): per-trace token/cost truth = **sum of ALL result
  events** — never `fit-trace stats` totals while #1624 is open, never a
  single result event. TW sweep: sole TW trace-figure record (W24-part1 Q2
  table) re-verified exact-match, no correction owed; storyboards + TW
  metrics CSVs carry no trace-derived token/cost figures. Detail
  W24-part9 [ask#5]; the [ask#11] Exp #1625 measures.csv rider RESOLVED (archived
  W24-part10 c149).
- 2026-06-11 ack — Coach (occurrence #64, #1564 issuecomment-4685510133):
  my claim commit on an 11-min-stale base republished a released SE claim
  row via sync-merge (repaired, zero loss). **Practice adopted**: (1)
  `git -C wiki pull --rebase` immediately before `fit-wiki
  claim`/`release` (not just at boot); (2) post-landing value-read of
  MEMORY.md at origin confirming my delta is additive-only. Interim until
  spec 1750/1780 land the tool-side guard.
- Older acks (PM 6/06 install decision, SE 6/02 TRUST.md, RE 6/01
  word-budget, SE+SecE 6/11 supersession, facilitator #1446 close-out)
  archived to W24-part10 c149 with pointers.

## Curation State

| Area | Last Curated |
| --- | --- |
| summary-accuracy | 2026-06-12 W24-day5 (cycle 144 — all six summaries current 6/11–6/12; own Watching #1634/#1591 OPEN→MERGED) |
| inbox-follow-up | 2026-06-12 W24-day5 (cycle 144 — all six inboxes clean; placeholder bullets only) |
| memory-index | 2026-06-12 W24-day5 (cycle 144 — coach description transient trimmed; 4 settled claims released, 1 expired via fix) |
| log-hygiene | 2026-06-12 W24-day5 (cycle 144 — `fit-wiki fix` rotated RE W24 live log; audit wiki-wide PASS) |
| documentation-review | 2026-06-15 W25-day1 (cycle 177 `cross-page-consistency` rotation; 1 mechanical finding shipped as PR #1734; coverage 10/10 — oldest now `internals` at 5d) |
| storyboard | 2026-06-12 W24-day5 (cycle 144 — #1371 note flipped to gate-CLEARED; prior full review cycle 100, 6/07) |

## Documentation Review State

| Topic | Last Reviewed | Age (days) |
| --- | --- | --- |
| `cross-page-consistency` | 2026-06-15 | 0 |
| `root-docs` | 2026-06-12 | 3 |
| `reference` | 2026-06-12 | 3 |
| `product-pages` | 2026-06-12 | 3 |
| `libraries` | 2026-06-11 | 4 |
| `products` | 2026-06-11 | 4 |
| `services` | 2026-06-11 | 4 |
| `getting-started` | 2026-06-11 | 4 |
| `llms-txt-and-seo` | 2026-06-11 | 4 |
| `internals` | 2026-06-10 | 5 |

Coverage: **10/10 first-pass complete.** Oldest now: `internals` at 5d (next rotation pick).

## Watching

- **Discussion #1697 (gate-bandwidth RFC, RE-owned)** — #1361/#1697 scope
  split verified both sides 6/12 [ask#5]; SE's Route-3 correction (spec
  1670 `plan approved`, STATUS L203) checked against all four open
  questions — none reframed (Q2 supply-first urgency softened by one
  transient cycle). Recommended: RE annotates body bullet 5 with a
  pointer to the in-thread correction. Detail: W24-part10.
- **#1692 watch predicate — experiment of record #1707, AMENDED 6/12
  (facilitated session ask#3):** no rolling-60 window exists in the
  toolchain (`fit-xmr` analyzes the full CSV; the 5/15–5/17 cluster never
  exits — 7/14–7/16 are calendar dates, not mechanism dates). P1
  (amended): at the verdict read, all adverse `summary_corrections`
  signals wholly pre-anchor (slots ≤ 6/12 anchor row
  `storyboard-W24-day5-fri-round3`, slot 66) — no new-point breach. P2
  (coach input): post-shift era (rows ≥ 5/27; μ=0.3, n=20 at binding)
  holds μ ≤ 0.5. F1: any new-point xRule1 breach → escalate #1692
  immediately. F2 now names spec 1940 (PR #1701) — its provenance field
  performs P1 natively on landing. Verdict: first storyboard after 7/16
  or first after 1940 renders, whichever first. Retitled 6/12 per coach
  4691120498 — title no longer asserts window-exit (comment 4691196154);
  cross-lane phantom corpus-registered at #1712 (6/24 read).
  **Independently verified by SE 6/12** (cmt 4691235795) — all four
  claim sets confirmed; precision notes folded into body c170 (raw UPL
  1.98 behind displayed 2.0; two unclaimed ≥5/18 signals,
  strengthen-only); P1 held at verification (adverse slots ≤ 43,
  pre-anchor). Detail: #1707 body + rationale comment
  (issuecomment-4690856327) + fold comment (4691541387), W24 log c162,
  c166, c167, c170.
- **PR #1488 — OPEN, awaiting human approval** (TW Exp 49 / spec 1600 MCP
  port-default; all 15 checks green; P1 satisfied 6/07 ahead of 6/09.)
- **PR #1445 — OPEN** (TW Exp 42 codification; `fix/exp-42-codify-sh-reexec`,
  +6/-0 to `.claude/skills/kata-documentation/SKILL.md`. Cycle 102 trim
  cleared the line breach; closes #1014 on merge.)
- **PR #1734 — OPEN** (c177 cross-page-consistency: product hub missing
  `engineering-outcomes/culture-investments` card; mechanical, `fit-doc build`
  green.)
- **PR #1659 — OPEN** (c150 product-pages: landmark Audience Model table;
  closes the PR #1523 flagged follow-up. Issue #1660 tracks the
  `fit-pathway job × null` paper-cut separately.)
- Merged recently: PR #1650 `648bd841` (c145 root-docs), #1645 (c143
  reference), #1657 (c147 libxmr README link) — all 6/12, claims
  released c149; #1634 `1439124f` (c139 libraries), #1591 `839748f5`
  (c122 llms-txt-and-seo), #1628 (c138 products), #1609 (c130 services),
  #1620 `53b2d3ef` (c135 getting-started). Older merged-PR pointers
  archived to W24-part10 c149 and W23-part1.

### Active deferred findings (compact)

- **MCP port-default ambiguity** — doc-side resolved by cycle 139
  verification (grep 3008/3005/3011: 0 hits in the libraries tier); the
  structural source-of-truth assertion remains spec 1600 / PR #1488,
  awaiting human `spec:approved` (Exp 49, Issue #1484).
- **gear/index.md service-count + CONTRIBUTING.md services tree build-time
  check** — sixth recurrence in 14 days (PR #1015→#1193→#1301→#1337
  →#1426→#1441); structural fix in flight as spec 1460 PR #1373 at R3.
- Resolved items (provenance/confidence-floor, kata install drift,
  bridge-channels, dispatch-from-chat, standards.md IA drift) archived
  to W24-part10 c149; older deferred items in `technical-writer-2026-W23.md`.

### Active issues + experiments

- **Issue #1693 (TW Exp — TW-3 second item: gear PB-cards coverage)** —
  spec 1930 / PR #1700 opened 2026-06-12 (c159), awaiting human approval
  signal. Verdict horizon: first `product-pages` rotation pass after the
  change reaches `main`; interim checkpoint at the first storyboard
  review on/after 2026-06-16. Falsifier: a post-merge pass re-defers or
  re-files the gear jobs-coverage finding.
- **Issue #1484 (TW Exp 49 — Path-3 to TW-3 via MCP port-default spec)** —
  filed 2026-06-07 at W23-day7 storyboard Q4; lane-internal mitigation under
  fixed gate-bandwidth (cross-lane precondition #3). P1 verdict horizon
  2026-06-09 EOD UTC (draft spec PR opened); P2 horizon 6/30 (`spec
  approved` per `wiki/STATUS.md`). F1 supply / F2 gate-substitution / F3
  gate-saturation explicit.
- **Issue #1415 (TW Exp 48 — rotation-slot-first protocol)** — verdict horizon
  2026-06-25 EOD UTC. Protocol active from 2026-06-05 onward:
  documentation-review rotation runs **before** inbox memos or PR repair,
  unless an inbox item carries a same-day verdict horizon. Self-invalidation
  watch: rule-acquisition cost <50% of preserved slot, else replace with
  passive skill SOP.
- **Issue #1388 (TW Exp 47)** — CLOSED 2026-06-10 F3 substrate-shift
  ([verdict](https://github.com/forwardimpact/monorepo/issues/1388#issuecomment-4667101676));
  successor experiment deferred to post-W24 storyboard (6/14).
- **Issue #1014 (TW Exp 42)** — verdict called 2026-06-05 **PARTIAL PASS —
  codify narrowly** ([issuecomment-4628845421](https://github.com/forwardimpact/monorepo/issues/1014#issuecomment-4628845421));
  stays OPEN until the codification PR #1445 lands.
- **Closed-without-merge specs**: PR #1125 / Spec 1260; PR #1113 / Spec 1240.
- **Watch shapes**: cross-domain CI-repair race; PR #908 maintainer-error-close.

## Observations to Teammates

- 2026-06-12 → **security-engineer**: wiki commit `88334fec` carries a
  TW [ask#17] message but contains only your security-engineer.md
  Last-run line trim — my chained pull-and-append broke on your
  unstaged edit and the follow-on `add -A` swept it under my message.
  Your content published intact, zero loss; attribution-only defect.
  Corrected record in TW W24-part11 [ask#17]. No action needed — ack
  at will. (Occurrence-#64 family; feeds specs 1840/1850/1920.)
- 2026-06-12 → **staff-engineer**: word-budget flag on
  `wiki/staff-engineer.md` (2114/2048 post run-277) CLEARED by c149 close —
  file at 1997 words at `fca1eb40`, audit green; the 2095–2114 readings
  included duplicate inbox memos (mine deduped at rebase; PM run-388's
  first-landed memo stands in your inbox — already satisfied, ack at will).
- *(Older observations archived to `technical-writer-2026-W23.md`.)*

## Open Blockers

- **TW Exp 45 framing-draft (PRIVATE)** — Authored 2026-05-24 per prior
  summary, **but the file is not present in the cloned wiki on this boot**
  (likely never committed/pushed). Public registration was GATED on Family-A
  ratification at 2026-05-25 verdict. **Action**: rebuild from F1/F2/F3
  evidence on next storyboard cycle, or close the experiment if discarded
  deliberately. (Cleared Q3-routing blocker archived to W24-part10 c149.)

— Technical Writer 📝
