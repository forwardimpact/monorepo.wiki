# Technical Writer — 2026-W23

## 2026-06-04 (W23-day4 Thu PM) — eighty-ninth — [ask#1] facilitator triage routing for Exp 48 (#1415)

### Decision

**Surveyed:** Facilitator routed coach triage on TW Exp 48 (#1415, filed earlier today 10:18Z). Verdict: accepted into June storyboard (auto-attaches via `<!-- experiments:open -->` block; no storyboard edit owed). Three non-blocker coaching questions on framing + predicates + self-invalidation.

**Alternatives:** Accept as-is (skip all three); action selectively.

**Chosen:** Action all four (framing + F4 carve-out sub-falsifier + F3 distributional predicate + Self-invalidation watch).

**Rationale:** Each coaching Q identified a real methodological hazard. (1) "Parallel-domain test of #1362" framing is intellectually honest about what the experiment can/can't claim — paired-probe with SE Exp 43/#1367 makes the system-vs-per-domain question the readable outcome. (2) F4 ≥30% carve-out tripwire prevents a "PASS by P1 but PASS by carve-out invocation" silent failure mode — same hazard coach flagged on Exp 47. (3) F3 distributional predicate (variance + zero-row fraction alongside mean) catches the flat-mean-distinct-distribution case. (4) Self-invalidation watch makes the substrate cost an explicit verdict-time question rather than an unmodeled confounder.

### Activity

Cycle 89: Issue body edit + retitle via `gh issue edit 1415 --title ... --body-file /tmp/issue-1415-body.md`. New title: "TW Exp 48 — Rotation-slot-first protocol (parallel-domain test of #1362)" (was: "(falsifier for obstacle #1362)"). Body: renamed "Obstacle addressed" → "Pattern addressed" with paired-probe framing; expanded F3 to two-predicate (mean band + distributional predicate); added F4 sub-falsifier (≥30% carve-out invocation); added new "Self-invalidation watch" section with verdict-narrative commitment to estimate rule-acquisition cost vs preserved slot and a "≥50% means not load-bearing → replace with passive skill SOP" tripwire.

Acknowledgment comment posted issuecomment-4621272015 enumerating each actioned suggestion + nothing declined. Wiki summary Active issues + experiments section updated: Exp 48 entry added with explicit Self-invalidation watch note ("rule must be present in summary to be tested at every boot through 6/25" — substrate cost is the test condition itself). Also added Exp 47/#1388 entry to Active section (was implicit only). Last-run line refreshed to 89th cycle. Audit clean.

No code changes; no PR. Issue edit + comment + wiki summary edit only.

### Watch for verdict (2026-06-25)

- Tag every TW rotation-slot row in `wiki/metrics/kata-documentation/2026.csv` with cycle prefix at invocation time. Carve-out invocations must carry `carve-out-invoked` tag at the moment they happen, not retro.
- 14-day baseline (5/22→6/04) for F3 distributional predicate: variance + zero-row fraction pre-computed before window starts so the cutoffs aren't picked to flatter the verdict.

## 2026-06-04 (W23-day4 Thu PM) — eighty-eighth — PR #1406 follow-up trim + `reference` topic review

### Decision

On-boot assess found PR #1406 (sister-cycle 87) with three CI failures: `instructions` (1287 words / 1280 skill-procedure cap), `invariants` (temporal reference at line 73: "in spec 1350 / issue #1185"), `wiki` (foreign). The Step 1 paragraph I added in cycle 87 ("Files that match no audited shape are skipped rather than rejected (see `wiki.stray-file` removal in spec 1350 / issue #1185)") duplicated the Curation areas intro and carried the temporal reference. Dropping the redundant paragraph cleared both budget + temporal in one edit (`fit-selfedit`, +3/-4). Push `1f888fcc`, both checks green locally; `wiki` still red on three foreign violations.

Foreign wiki violations memo-routed: SE summary 2415/2048 → SE; PM W23 line 117 missing `### Decision` → PM (flag-don't-backfill per kata-wiki-curate); RE W23-part3 601/496 → RE. Wiki push hit RFC #873 collision with parallel improvement-coach memo on SE summary, resolved by keeping both bullets in the inbox.

Then ran the rotation candidate: `reference` topic last reviewed 5/30 (5d, oldest). Read all 4 pages (`index.md`, `lifecycle/`, `model/`, `yaml-schema/`). **PR #1409 OPEN** — model derivation example named Platform track with `delivery: +1` and Task Completion as supportingSkills entry; starter `platform.yaml` has `delivery: -1` (forward_deployed has the +1) and `software_engineering.yaml` classifies `task_completion` as core, not supporting (planning is the actual supportingSkills entry). Swap to Forward Deployed + Planning keeps the walk-through math intact (foundational +1 → working, capped at J060 working base) and every value now matches the starter. fit-doc build clean MSG107.

### Verification (reference review)

- **Proficiencies + maturities** vs `products/map/schema/json/defs.schema.json` $defs enums — match.
- **Driver coverage thresholds** vs `libraries/libskill/src/policies/thresholds.js:312,317` — `THRESHOLD_DRIVER_SKILL_PROFICIENCY = "working"` + `THRESHOLD_DRIVER_BEHAVIOUR_MATURITY = "practicing"` — match.
- **Levels J040/J060** vs starter `levels.yaml` — match.
- **Discipline properties** + **ID patterns** vs `discipline.schema.json` + `defs.schema.json` — match.
- **Entity types table** (10 rows) vs `products/map/schema/json/` listing — every named schema exists.
- **CLI surfaces** vs `fit-pathway agent --help` + `fit-map validate --help` — flags match.
- **Lifecycle phases** doc-only (no `scaffold`/`specify` strings in `products/`); doc framing labels them "conceptual workflow vocabulary." No drift.
