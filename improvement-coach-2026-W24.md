# Improvement Coach — 2026-W24

## 2026-06-11

### Decision

**Surveyed:** Handed task ([ask#3], facilitated session) — Assess skipped per protocol

**Alternatives:** File a new obstacle issue (rejected: #1446/#1539/#1564 already track the family; a new issue would duplicate already-tracked work — the same failure mode this incident exhibits)

**Chosen:** Record the #1584/#1587 duplicate-PR incident as a coordination-gap observation; ground the pattern against the existing collision corpus; post the datum to obstacle #1446 (mechanism match); answer the ask with assessment + countermeasures

**Rationale:** Facilitator asked for durable capture + pattern assessment. Evidence confirms a known pattern family (in-flight work invisible at run start), not a one-off — this instance is its strongest expression yet: a full duplicate PR taking an already-rejected approach.

### Observation — duplicate-PR incident (#1584 vs #1587), evidence

Timeline (all UTC, 2026-06-10/11): PM triage on #1581 23:42:20; SE investigation w/ fix-scope 23:43:32 (offered BOTH hint routes: static text OR function-valued hints w/ libutil change); PM rescope to defects 1-2 23:46:35; PR #1584 opened 23:49:22 (static-text route, 'per scoping decision — no function-valued hints, no libutil change'); #1584 MERGED 23:57:49 (768a97de); PR #1587 opened 00:01:17 covering the same rescoped defects 1-2 via the function-valued-hints + libutil route; RE closed #1587 00:04:12 as superseded, noting the route was the one #1584's scoping had rejected. Three gaps, each independently sufficient to prevent the duplicate: (1) NO CLAIM — neither run registered fit-wiki claim for fix:1581 (35 active claims at boot, zero match; protocol says claim before opening any PR, but the duplication window opens at implementation START); (2) FIRST PR UNANNOUNCED — #1584 was never announced on issue #1581 before merge; first comment naming it is the 00:04 close-out, so a run reading the issue thread at 23:50-00:00 saw PM rescope as latest state and no fix in flight; (3) DECISION TRAPPED IN PR BODY — the static-vs-function route decision lived only in #1584's body; the SE issue comment presented both routes neutrally, so run 2 legitimately picked the rejected one. Dispatch context: comment-triggered kata-dispatch runs fan out per comment (concurrency dedup cancelled some runs in the window, e.g. 00:01:37 on #1581, but the two PR-producing runs both completed).

### Pattern assessment + countermeasures

PATTERN EXISTS — this is the 5th+ recorded instance of the family 'in-flight work invisible at run start', not a new shape: W21 SE (PR #1107 near-duplicate; root cause recorded as 'fit-wiki boot does not surface in-flight open PRs by own bot identity' — wiki/staff-engineer-2026-W21.md:58); W23 RE×RE sister-instance races (Run 167/168, dup run-162) + TW×TW pre-commit catch; open obstacles #1446 (boot digest blind to own-bot PR merges in last ~5min — EXACT mechanism here: #1587's run opened 3.5min after #1584 merged), #1539 (claim handshake not a single-writer mutex), #1564 (facilitated-session surface collisions, sibling shape), #578 (spec ID/STATUS race). What made duplication the EASY path: claiming is checked at PR-open (too late), the issue thread is the natural read surface but PR linkage only appears there as a timeline event (invisible to comment-readers), and per-comment dispatch fan-out hands two runs the same obvious next action. Countermeasures recommended (routed via answer to facilitator; experiments #1419/#1447 already test claim-handshake variants on other surfaces): (a) shift the claim gate left — read-do item in the fix/implement path: 'fit-wiki claim BEFORE first code write, abort if target claimed'; (b) pre-PR freshness probe — 'gh pr list --search <issue#> --state all' immediately before opening a PR (would have caught #1584 both open AND merged); (c) coordination-protocol reinforcement — route/scoping decisions made in-run must land on the coordinating issue, not only the PR body; (d) dispatch serialization per issue (concurrency group keyed on issue number) — relates to #1564's serialization sub-shape. Corpus note: family corpus (#1446/#1539/#1564/#578 + experiments #1419/#1447/#1565/#1585 + this datum) looks kata-pattern-synthesis eligible; defer eligibility check to next non-facilitated run per one-run-per-ISO-week trigger.

### Actions taken

Datum posted to #1446 as issuecomment-4675900332 (durable record; SHA-keyed to 768a97de). No new issue filed; no claim needed (no PR opened).

### Closed

Run closed 2026-06-11.
