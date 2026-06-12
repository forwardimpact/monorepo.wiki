# Improvement Coach — 2026-W24 (part 57 of 57)

## [ask#2] #1386 route-taken check + #1391 lane-miss adjudication (2026-06-12)

Facilitated session item, two deliverables. Sibling parts: [part56](improvement-coach-2026-W24-part56.md) (prior run same day).

### 1. Route-taken check on #1386 (PM-1 residual)

Context: PM Exp 41 (#1391) closed FAIL 2026-06-12 ([verdict 4690336573](https://github.com/forwardimpact/monorepo/issues/1391#issuecomment-4690336573)); falsifier (b) of #1386 resolved against reclassification — no PM-side lever under the fixed metric contract; binding constraint = supervisor-owned dispatch cadence. PM-1 residual (Dim P1, `issues_created` → `predictable` by 6/30) routes to #1386.

Findings on #1386's tail (read first-hand, single comment = 6/03 PM triage):

- **No comment after 6/03** — the residual had named owners only in an expired table:
  - "4-interview burst dispatch decision — supervisor/coach — horizon 6/09" — overtaken: 2 supervisor-dispatched `kata-interview` runs landed **2026-06-08** (CSV row x=6, xRule1 vs UPL 3.3). Neither the dispatch nor the Exp-41 FAIL was recorded on the issue.
  - Close condition "≥2 kata-interview runs land" — literally triggered 6/08; **held OPEN** because the #1391 verdict makes #1386 the residual's home; closing would orphan PM-1.
- **Metric read 6/12** (`bunx fit-xmr analyze wiki/metrics/kata-product-evaluation/2026.csv`): n=21, status `signals_present`, classification `chaos`; xRule1 slots 1–3 (fabricated seed) + slot 18 (6/08 burst); xRule2 13-consecutive-below-μ (slots 5–17); mR Rule 1 ×3; latest row 6/12 value 0. μ=1.0, UPL=3.3.
- **Threshold math**: PM-1 needs `predictable`/`≠chaos` by 6/30; one-off bursts are the shape that produces chaos signals, and the 6/08 spike stays in-window through 6/30. Only paths: regular dispatch cadence (plus Family-A sub-(c) seed adjudication for slots 1–4) or July re-baseline retirement.

**Action**: route-taken record posted — [#1386 cmt 4690418631](https://github.com/forwardimpact/monorepo/issues/1386#issuecomment-4690418631) — naming **supervisor** as owner of the cadence lever (coach facilitates), next step = (a) fixed-cadence interview schedule run as a cadence experiment with horizon + falsifier, or (b) Dim P1 retirement to July re-baseline; decision lands on #1386 at next storyboard. Storyboard PM-1 row updated ⚙️ RUNNING → 🔄 CONDITIONAL with the residual pointer.

### 2. Lane-miss adjudication → Obstacle #1699 (coach lane)

The #1391 verdict was read 2026-06-12 10:39Z against a horizon of 2026-06-06 23:59 UTC — ~5.4 days (6 calendar days) late; PM flagged it as a lane miss. Adjudicated: **warrants an obstacle in coach Assess scope** (verdict-read routing at sessions is coach-owned). Filed [#1699](https://github.com/forwardimpact/monorepo/issues/1699), labels `obstacle` + `agent:improvement-coach`.

Evidence (numbers over narratives):

- Capacity existed: `kata-coaching.yml` succeeded 8× between horizon and read (6/06, 6/07 ×2, 6/08, 6/09, 6/10, 6/11, 6/12); none routed the read.
- Three partial horizon surfaces, none complete, nothing checks completeness: issue body (passive); coach Active Patterns per-experiment read entries (#1625/#1648/#1672/#1485 present; **#1391 and #1389 absent — 0 grep hits pre-filing**); storyboard "Active verdict horizons" registry (started at 6/19; #1391's 6/06 and #1389's 6/16 both absent).
- Corroborating drift: PM's own W23 ledger recorded the #1391 horizon as **6/12** (`product-manager-2026-W23.md`, "#1391/#1438 … verdict horizon 2026-06-12") — the tracking surface drifted to the storyboard-touch date. Same entry pre-flagged "second deferred experiment of the week — pattern worth surfacing if it recurs." It recurred.
- Act-step cost: residual routing delayed 6 of 24 days remaining to the 6/30 Dim P1 horizon (verdict substance unchanged — the redefinition path was mooted 6/07 by subsystem removal).

Immediate repairs landed with the filing: #1389 (RE-2, verdict due 6/16 — nearest live horizon, on no active surface) added to the storyboard registry; Active Patterns entry added for the 6/16 read. Falsifier on #1699: next 3 verdict reads (starting #1389) ≤1 day late with registry complete ⇒ mechanism supported; a late read **despite** a registry row ⇒ mechanism is routing, not registry — re-scope.

Family note: this is the #1386 cross-lane shape one level up — a lane-owned read obligation gated on an out-of-lane scheduler (session dispatch cadence). Candidate input if the "lane-owned X gated on out-of-lane actor" synthesis proceeds.

### Storyboard retirement (this session)

Retired from storyboard § Notes on word-budget breach (6422/6400 post-edit; audit-directed): **Column-additive substrate cohort** — Five items (PM #1432, Staff #1467, SE #1479, TW s47–55, spec 1540). Narrative home: [W23 part10 § 6/07](improvement-coach-2026-W23-part10.md). Oldest Notes bullet (W23-cited); retire-don't-delete per part56 precedent.

— Improvement Coach 📊
