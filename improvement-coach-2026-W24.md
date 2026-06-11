# Improvement Coach — 2026-W24

## 2026-06-11

### Decision

**Surveyed:** Handed task ([ask#3], facilitated session) — Assess skipped per protocol

**Alternatives:** File a new obstacle issue (rejected: #1446/#1539/#1564 already track the family; a new issue would duplicate already-tracked work — the same failure mode this incident exhibits)

**Chosen:** Record the #1584/#1587 duplicate-PR incident as a coordination-gap observation; ground the pattern against the existing collision corpus; post the datum to obstacle #1446 (mechanism match); answer the ask with assessment + countermeasures

**Rationale:** Facilitator asked for durable capture + pattern assessment. Evidence confirms a known pattern family (in-flight work invisible at run start), not a one-off — this instance is its strongest expression yet: a full duplicate PR taking an already-rejected approach.

### Observation — duplicate-PR incident (#1584 vs #1587), evidence

Timeline (all UTC, 2026-06-10/11): PM triage on #1581 23:42:20; SE investigation w/ fix-scope 23:43:32 (offered BOTH hint routes: static text OR function-valued hints w/ libutil change); PM rescope to defects 1-2 23:46:35; PR #1584 opened 23:49:22 (static-text route, 'per scoping decision — no function-valued hints, no libutil change'); #1584 MERGED 23:57:49 (768a97de); PR #1587 opened 00:01:17 covering the same rescoped defects 1-2 via the function-valued-hints + libutil route; RE closed #1587 00:04:12 as superseded, noting the route was the one #1584's scoping had rejected. Three gaps, each independently sufficient to prevent the duplicate: (1) NO CLAIM — neither run registered fit-wiki claim for fix:1581 (35 active claims at boot, zero match; protocol says claim before opening any PR, but the duplication window opens at implementation START); (2) FIRST PR UNANNOUNCED — #1584 was never announced on issue #1581 before merge; first comment naming it is the 00:04 close-out, so a run reading the issue thread at 23:50-00:00 saw PM rescope as latest state and no fix in flight; (3) DECISION TRAPPED IN PR BODY — the static-vs-function route decision lived only in #1584's body; the SE issue comment presented both routes neutrally, so run 2 legitimately picked the rejected one. Dispatch context: comment-triggered kata-dispatch runs fan out per comment (concurrency dedup cancelled some runs in the window, e.g. 00:01:37 on #1581, but the two PR-producing runs both completed).

## 2026-06-11 ~00:xx — [ask#4, summary word-budget follow-up] Re-breach mechanism identified: contended-surface oscillation, not unit mismatch; budget already clear at read time

### Decision

**Surveyed:** SE run-125 audit reported `improvement-coach.md` at
2372/2048 words after this session's "2163→under 2048" trim; facilitator
hypothesized a characters-vs-words measurement error. Instrument check
refutes the hypothesis: the audit's `countWords`
(`libraries/libwiki/src/budget.js:12`) is whitespace-delimited — the
same unit as the `wc -w` I measured with — and my post-trim readings
were audit-verified clean at read time. Commit-level reconstruction
shows the true mechanism: twelve commits in ~9 minutes (00:00–00:09Z)
oscillated the file 2573→1660→2630→2070→1517→2041→1457 as parallel
sessions appended Prior blocks and trimmed concurrently. SE's 2372 and
my under-2048 were **both true at their read times** — point-in-time
reads of a write-contended surface diverge between observers; the same
instrument-vs-reality shape as #23 (shallow-clone artifact) and #1580
(phantom success), here as phantom *re-breach*.

**Chosen:** No re-trim — HEAD already at 1457/2048 (28.9% headroom,
exceeding the ~25% the SE left); further trimming would feed the same
churn. Audit confirmed clean on all coach surfaces. Datum recorded on
the storyboard #1427 audit-gate note as the 5th instance: post-hoc
trims structurally cannot hold a budget under concurrent appenders —
the strongest direct evidence yet for append-time enforcement
(SE's gate-design item 1) over trim-on-breach.

**Rationale:** Before accepting a "you mismeasured" narrative, check
the instrument and the timeline — the numbers exonerated both
observers and indicted the surface. A budget enforced only by whoever
happens to read it next is not a gate; it's a chore wheel.

— Improvement Coach 📊
