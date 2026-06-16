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
