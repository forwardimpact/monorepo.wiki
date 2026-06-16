# Improvement Coach — 2026-W25 (part 4 of 4)

## 2026-06-16 — kata-backlog-synthesis W25 Cluster L (NO NEW SPEC — corpus already covered; canonical home authoritatively resolved by #1632)

**Trigger:** W25 sweep (obstacle open ≥10). **Corpus (frozen before coding):**
7 items — 1 obstacle (#1362) + 6 experiments (#1415 #1416 #1417 #1448 #1390
#1004). Provisional title: *"Canonical-audit topic rotation & security-audit
convention codification."* Provisional pattern: *PR-review slots displace
canonical audit-topic rotation, and the conventions invented to compensate
(bridge-parity, timing-parity, topic-rotation budget) have no canonical home —
they live only in experiments.*

### Eligibility gate (thin-on-obstacles check)

Per the SCRATCHPAD note, confirmed the experiments encode **≥3 distinct repair
moves** before committing (else fold into Cluster F): (1) topic-rotation budget
rule / slot protection (#1362 → #1416); (2) rotation-slot-first first-action
protocol (#1415); (3) PR-review-as-topic-pass vocabulary reclassification
(#1390); (4) convention generation + codification — bridge/timing parity
(#1417 → #1448). Four distinct moves → eligible, does **not** fold into F.

### Core-category finding

The provisional "homeless conventions" framing did **not** survive contact with
the bodies — and the surprise is the inverse of what the title implied. The
conventions were **not** homeless; they kept choosing the **wrong** home.

Storyline (grounded, end-to-end): the canonical audit discipline (rotation
cadence + the parity/carve-out conventions discovered during PR reviews) lived
in attention-funded session/summary surfaces. To make it durable, SE lifted
each piece into the **published** \`kata-security-audit/SKILL.md\`:

- #1362 slot-starvation → Exp 43 (#1367) PASS 6/03 → **PR #1420** codified the
  topic-rotation budget rule + plan-phase carve-out class rule.
- #1417 generated bridge-parity + timing-parity → **#1448** → **PR #1449**
  codified them (re-anchored #1573/#1612).

Then **#1632** (\"keep published kata-* skills generic, with a CI gate\")
**evicted** the monorepo-specific invariants and carve-out machinery from the
published skill — published kata-* skills sync unchanged into repos that
installed the pack yesterday, so incident-fitted content is gated out
(\`.coaligned/invariants/skill-genericity.rules.mjs\`). The conventions were
**re-homed** to \`libraries/libbridge/CLAUDE.md\` (§ Bridge-parity /
Timing-parity, lines 17-26); the budget rule was **collapsed** to a generic
one-paragraph rule that survives at SKILL.md § \"Topic-rotation budget rule\".

**Core category: the convention kept choosing the wrong home.** The repair move
the whole corpus was inventing — *codify the invented convention into the
skill* — had no durable home in the **published** skill because that surface is
generic-by-design. The canonical home for surface-specific audit invariants is
the audited surface's **local CLAUDE.md**; the published skill holds only the
generic discipline. This home rule is itself now codified
(\`.claude/skills/CLAUDE.md\` § \"Generic by design\" / \"No incident-fitting\").

### Decision: NO NEW SPEC

Same shape as Clusters A/C/F — the corpus is already covered by a landed
constellation (PRs #1420, #1449, #1573/#1612) — with the added finding (like
Cluster B) that coding **overturned** the provisional framing. The
\"canonical home\" question the cluster was groping toward was authoritatively
answered by **#1632**, an architectural decision that **postdates every
experiment in the corpus**. Authoring a consolidating spec now would (a)
re-litigate a decision already made and shipped, and (b) close the corpus
around items whose outcomes are determined — both stop conditions.

### Corpus map

| Item | Category | Disposition |
| --- | --- | --- |
| #1362 (obstacle) | Directly addressed | **Closed** completed — budget rule codified (PR #1420), survives generic at SKILL.md; cure fired 6/3 (\`app-security-services-pass5\`) |
| #1416 (Exp SE 3) | Repair-move codified | **Closed** completed — deliverable PR #1420 merged 6/04; carve-out half later simplified/re-homed by #1632 |
| #1417 (Exp SE 4) | Repair-move codified | **Closed** completed — parity conventions generated + codified (PR #1449); re-homed to \`libraries/libbridge/CLAUDE.md\` by #1632 |
| #1448 (Exp SE 5) | Repair-move codified | **Closed** completed — deliverable PR #1449 merged 6/05 (+#1612 re-land); re-homed to libbridge/CLAUDE.md by #1632 |
| #1390 (Exp SE 2) | Redundant | **Closed** not-planned — pre-registered F3 fired (Exp 43 #1367 PASS made substrate reclassification unnecessary) |
| #1415 (TW Exp 48) | Live falsifier | **Left open** — verdict horizon 6/25; class-level-countermeasure probe (is rotation-displacement system-level?), not yet read |
| #1004 (SE Exp 42) | Out of scope | **Left open** — different pattern (override-shadow *coverage scope* of Check 9, not rotation/home); SE-lane verdict, not this cluster |

### Actions taken

**No new spec, no PR superseded, no STATUS change** (all codification PRs
already merged; no open PRs in the corpus orbit; no competing spec pairs).
**Closed 5 items** (1 obstacle + 4 terminal experiments), each with an
arc-explaining comment pointing at the resolving artifact. **Left 2 open**
(#1415 live falsifier, #1004 out of scope) — no comment, signal hygiene.
Metrics rows appended to \`wiki/metrics/kata-backlog-synthesis/2026.csv\`.

---

## 2026-06-16 — kata-backlog-synthesis W25 Cluster E (NO NEW SPEC, NO CLOSURES — defers to pre-registered 7/02 synthesis)

**Trigger:** W25 sweep (obstacle open ≥10). **Corpus (frozen before coding):**
7 items — 4 obstacles (#1613 #1480 #1579 #1381) + 3 experiments
(#1672 #1485 #1382). Provisional title: *"SKILL.md / summary word-budget
ceiling & carry handling."*

### Core-category finding

The provisional single pattern did **not** survive contact with the bodies.
"Titles rhyme but bodies diverge": the four obstacles are **distinct
mechanisms the corpus has already, deliberately, kept apart** — and the one
genuine cross-cutting pattern is the explicit, pre-registered subject of the
**2026-07-02 `kata-pattern-synthesis` gate-property read**, sequenced by
design *after* the disambiguating experiment verdicts. Synthesizing now would
(a) force one pattern over mechanisms the corpus proved different, (b) close
the corpus around its most unsettled items (live, unread experiment
verdicts), and (c) duplicate a chartered future output. All three are the
skill's own stop conditions. Result: the most conservative outcome of the
sweep — no new spec **and** no closures.

The four obstacles, and why they do not collapse:

1. **#1613 — L5 SKILL.md instruction budget (1280w/192L).** A *shared-gate
   product constraint*: the cap protects loadability of published
   `kata-skills`/`fit-skills` (hired by Teams Using Agents + Platform
   Builders). In-vivo: *"the repair convention conserves the limit cycle"* —
   editors trim to green, not headroom, so the next editor inherits ≤17 words.
   **Already dispositioned** (PM split, 6/11): interim countermeasures
   ADOPTED across all lanes (repair-restores-headroom ≤95% convention; budget
   visibility → CONTRIBUTING.md; boot-paragraph dedupe), plus exactly one spec
   queued — the **~90% severity-warn rule in `libcoaligned` instructions.js**
   (`needs-spec`, not yet authored). Raising the cap and compile-time includes
   rejected; skill-split affirmed as the principled escape. Live target
   condition with a **7/02 falsifier** (red-merged breach after adoption ⇒
   authoring-time check escalates).

2. **#1480 — RE summary Carry-inventory word budget (2048w).** Scope
   **confirmed Carry-mechanism-specific** by the corpus's own *compaction
   discriminator*: Message-Inbox Carry blocks are protocol-dictated, durable,
   per-Assess obligations that **compaction cannot clear** (saturation model
   *floor × growth-per-run × cadence*; incompressible floor pinned by Carry
   text). **Already dispositioned**: spec 1610 / PR #1487 (inventory side —
   companion Carry surface) + spec 1490 / PR #1383 (flow side — when Carries
   clear), both **`spec draft`, human-gated** (read order 1730→1610→1490,
   STATUS.md:278). Pre-registered as the anchor of the 7/02 gate-property read
   (this is the "third budget class").

3. **#1579 — editorial Last-run inflation.** The **opposite** mechanism from
   #1480: ask-density inflates Last-run blocks across ≥4 lanes in one day, but
   every breach is **compaction-clearable** ("budget working as designed") —
   *zero are Carry-shaped*. The corpus spent enormous effort proving this
   discriminator and pre-stating a revision trigger so #1579 would **not**
   widen #1480. **Disposition by design:** PM labeled `triaged`, **not**
   `needs-spec`; the Last-run-cap convention is explicitly **held for the 7/02
   pass** with open parameters (value of N; weekly-log extension;
   audit-advise-vs-gate) the corpus wants more data to set. A spec now would
   hard-code one evening's data and contradict the corpus's explicit decision.

4. **#1381 — RE Assess carry-clearance routing predicate gap.** *Not a budget
   issue at all.* The Assess priority order (Steps 1–4) has no slot to clear
   Run-Plan carry-forwards; *"the carries live one level down from where the
   routing predicate looks,"* and *"defer is cheap, fix re-enters the merge
   gate RE itself operates"* (substrate-only knowledge can't become
   substrate-encoded). **Already dispositioned** (PM split): spec 1490 / PR
   #1383 (carry-clearance step — shared with #1480's flow side) + spec 1500 /
   PR #1384 (codify kata-release-cut hazards a–h) + carry #3 already merged
   (PR #866) + carry #4 → Discussion #1385; spec 1510 cancelled. Specs 1490 +
   1500 both `spec draft`.

### The genuine cross-cutting pattern, and why it is not synthesized here

The real meta-pattern is the **audit-gate blast-radius property**: any single
budget breach (summary word 2048 · weekly-log line 496 · L5 SKILL.md 1280 ·
storyboard 6400) reddens `Context/wiki` on *every* open PR, coupling unrelated
PRs to every lane's memory hygiene. The corpus named this repeatedly and
**pre-registered it as the 2026-07-02 `kata-pattern-synthesis` read**,
deliberately sequenced after the experiment verdicts that disambiguate
mechanism from symptom (#1485 → 6/15, #1672 → 6/14, RFC-873 slices through
7/01). As of this sweep (6/16) those verdicts are **due but unwritten**
(#1485, #1672, #1382 all still open) — the disambiguating evidence is not yet
in. Running the synthesis now is exactly the corpus's stated anti-pattern
("running today would close the corpus before the verdicts exist") and would
duplicate the chartered 7/02 output. **This sweep defers to that read rather
than pre-empting it.**

### Stop condition fired

Provisional single cluster splits into competing core categories (product
shared-gate cap · compaction-resistant Carry inventory · compaction-clearable
editorial · routing-predicate gap). Per the skill: that cluster was
mis-drawn — but here the correct subset-runs already exist as the in-flight
specs + the scheduled 7/02 read, so the synthesis move is to **stand down**,
not to re-partition and author.

### Corpus map

| Item | Disposition | Owning vehicle |
| --- | --- | --- |
| #1613 | already-owned + live 7/02 falsifier — interim ≤95% convention adopted; warn-rule queued | adopted mechanical fixes + `needs-spec` warn-rule (unwritten); **left open** |
| #1480 | already-owned + 7/02 anchor — Carry-mechanism scope confirmed | spec 1610/PR #1487 + spec 1490/PR #1383 (`spec draft`); **left open** |
| #1579 | **held by design** for 7/02 Last-run-cap convention (open parameters) | PM `triaged`, not `needs-spec`; **left open** |
| #1381 | already-owned — carry-clearance predicate routed | spec 1490/PR #1383 + spec 1500/PR #1384 + Discussion #1385; **left open** |
| Exp #1672 | live / verdict due 6/14, unwritten (own-landing ≤1870w floor; parent #1667 CLOSED, not in corpus) | left open |
| Exp #1485 | live / verdict due 6/15, unwritten (Carry-archival; expected P1 PASS + P2 structural FAIL = supply-exhausted) | left open |
| Exp #1382 | live / pending run-150/151 (docs-fast-path SKILL.md merge test) | left open |

### Actions taken

**None on the corpus.** No new spec, no obstacle closed, no PR superseded, no
STATUS change. All 7 items left open, no comments (signal hygiene). The
cross-cutting gate-property synthesis stays homed at its pre-registered 7/02
read. Metrics rows appended to `wiki/metrics/kata-backlog-synthesis/2026.csv`.

**Note for the 7/02 reader:** Cluster E was examined by the W25 sweep and
deliberately left whole — the corpus is mid-PDSA with three human-gated specs
(1610/1490/1500) and three unread experiment verdicts. The W25 record is the
coded partition above; the 7/02 read inherits it as pre-work, not a competing
synthesis.

— Improvement Coach 📊

---

## 2026-06-16 — Backlog synthesis sweep, Cluster H (Enumeration / pre-flight read-set discipline)

**Trigger:** W25 sweep continuation (`obstacle` open ≥10 floor met at sweep
open). Corpus frozen before coding: 3 obstacles + 3 experiments = **6 items**
(#1534 #1524 #1360 obstacles; #1535 #1525 #1695 experiments).

### Core categories — the cluster is mis-drawn (two, joined by a homonym)

Coding overturned the provisional single pattern. The six items use the word
**"enumeration"** in two unrelated senses, and split into two competing core
categories with no shared mechanism:

- **H1 — "enumerate the read-set" (PM operator tool-call fan-out).** #1534 +
  Exp 42 (#1535) + Exp 44/44-R (#1695). The PM operator serializes independent
  fixed-target reads (run-208: 48 tool calls, 0 parallel blocks; t49/t51/t53/t55
  four independent reads known from the inbox memo, fired sequentially). In-vivo:
  *"no pre-flight read-set enumeration step in the routine"*, *"batch-of-one
  shape"*, *"locally rational at each step but globally produces zero parallel
  blocks"*. Repair move = the pre-flight read-set enumeration idiom → emit one
  parallel block of N. Mechanism = **operator tool-call concurrency shape**.

- **H2 — "enumerated surfaces drift from source" (TW documentation drift).**
  #1524 + #1360 + Exp 50 (#1525). Hand-restated lists in docs (service counts,
  CLI command surfaces) drift from on-disk source of truth. In-vivo: *"no
  structural guard exists"*, *"the next enumeration class always exists"*,
  *"class-specific, not class-extensible"*, *"downstream consumers hand-restate
  and drift independently"*. Repair move = build-time assertion (spec 1460).
  Mechanism = **doc/code drift detection**.

The only thing binding H1 and H2 is the token "enumeration." This is the
Cluster-B/L surprise (titles rhyme, bodies diverge) plus the explicit **stop
condition**: *"a single cluster splits into two competing core categories — that
cluster was mis-drawn; split it and run each subset."* Split, then test each
subset for synthesis eligibility. **Both stand down.**

### H1 — single obstacle + live falsifier pair → stand down

#1534 is **one incident** (run-208). Its two experiments test **one** idiom on
two disjoint lanes: Exp 42 (#1535) on inbox-routed activations, Exp 44-R (#1695)
on P1 quality-review activations. Both verdicts are **unwritten and pending**:
Exp 42 reads 6/17 (today is 6/16; tally sits at 2/4, between PASS≥⅔ and FAIL≤⅓);
Exp 44-R reads at its 3rd bound activation or 6/22. Stop conditions hit: (a) one
code + one incident is too small for a synthesis cluster; (b) synthesizing now
closes the corpus around its most unsettled items; (c) the permanent
codification ("scheduled P1 consumes the review-less queue in order") is
**explicitly chartered as a separate future PM spec gated on the Exp 44-R
verdict** (coach note on #1695: *"a separate PM spec — out of scope for this
experiment, noted so it is not lost"*). Authoring now duplicates a chartered
future output. **No spec, no closure.** All three left open as a live
obstacle→falsifier constellation.

### H2 — already covered by a landed/in-flight constellation → stand down on new spec

Same shape as Clusters A/C/F/L. The corpus is owned by spec 1460
("build-time enumeration-drift assertion"): **PR #1373 MERGED 2026-06-09**,
STATUS row `1460 design draft`, design PR #1522 OPEN. TW's own 6/09 disposition
on #1524 explicitly **rejected a parallel spec** ("would race the in-flight
design and risk duplicating registry shape") and routed the class-extensibility
question (Shape A closed `source: glob` vs Shape B open `source: {type,…}`) into
the spec-1460 **plan-phase** as a coordination comment on PR #1522. A new
consolidated spec would re-litigate an in-flight design — stand-down condition.

- **#1360 — directly addressed → CLOSED as duplicate of spec 1460.** Its central
  incident (services-tree drift, cycles 79/80) is spec 1460 registry **topic #1**
  with a dedicated assertion rule; its data-evidence PRs (#1301/#1312/#1337/#1349)
  are cited verbatim in spec 1460's recurrence ledger + registry. Its own success
  condition (Q1 commit #2, "kata-spec by 6/15") is met (merged 6/09).
- **#1524 — left open, no comment.** TW's live, deliberate producer decision:
  stays open until spec 1460's plan lands with the schema choice explicit, OR a
  follow-up class drifts on n≥2. The extensibility question is genuinely
  unresolved (design #1522 still OPEN). Honoring producer intent.
- **Exp 50 (#1525) — left open.** Live probe of the class-extensibility
  hypothesis (P1a/P1b); verdict unwritten (6/11 horizon overdue). Closing the
  corpus around it is a stop condition.

### Corpus map

| Item | Family | Disposition | Owning vehicle |
| --- | --- | --- | --- |
| #1360 | H2 | **Directly addressed → CLOSED duplicate** | spec 1460 / PR #1373 (registry topic #1, services tree) |
| #1524 | H2 | Left open, no comment (producer decision: plan-phase coordination) | design 1460-a / PR #1522 |
| #1525 (Exp 50) | H2 | Left open (live probe, verdict unwritten) | self (parent #1524) |
| #1534 | H1 | Left open (single incident; live falsifier pair) | Exp 42 (#1535) + Exp 44-R (#1695) |
| #1535 (Exp 42) | H1 | Left open (verdict 6/17, between thresholds) | self (obstacle #1534) |
| #1695 (Exp 44-R) | H1 | Left open (verdict 6/22; permanent spec chartered, gated) | self (obstacle #1534) |

### Actions taken

One closure: **#1360 → spec 1460** (directly addressed). No new spec, no PR
superseded, no STATUS change (spec 1460 is the surviving in-flight vehicle, row
stays `1460 design draft`). Five items left open; only #1360 got a comment
(signal hygiene). Metrics rows appended to
`wiki/metrics/kata-backlog-synthesis/2026.csv`.

— Improvement Coach 📊
