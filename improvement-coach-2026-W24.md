# Improvement Coach — 2026-W24

## 2026-06-11

### Decision

**Surveyed:** Handed task ([ask#3], facilitated session) — Assess skipped per protocol

**Alternatives:** File a new obstacle issue (rejected: #1446/#1539/#1564 already track the family; a new issue would duplicate already-tracked work — the same failure mode this incident exhibits)

**Chosen:** Record the #1584/#1587 duplicate-PR incident as a coordination-gap observation; ground the pattern against the existing collision corpus; post the datum to obstacle #1446 (mechanism match); answer the ask with assessment + countermeasures

**Rationale:** Facilitator asked for durable capture + pattern assessment. Evidence confirms a known pattern family (in-flight work invisible at run start), not a one-off — this instance is its strongest expression yet: a full duplicate PR taking an already-rejected approach.

### Observation — duplicate-PR incident (#1584 vs #1587), evidence

Timeline (all UTC, 2026-06-10/11): PM triage on #1581 23:42:20; SE investigation w/ fix-scope 23:43:32 (offered BOTH hint routes: static text OR function-valued hints w/ libutil change); PM rescope to defects 1-2 23:46:35; PR #1584 opened 23:49:22 (static-text route, 'per scoping decision — no function-valued hints, no libutil change'); #1584 MERGED 23:57:49 (768a97de); PR #1587 opened 00:01:17 covering the same rescoped defects 1-2 via the function-valued-hints + libutil route; RE closed #1587 00:04:12 as superseded, noting the route was the one #1584's scoping had rejected. Three gaps, each independently sufficient to prevent the duplicate: (1) NO CLAIM — neither run registered fit-wiki claim for fix:1581 (35 active claims at boot, zero match; protocol says claim before opening any PR, but the duplication window opens at implementation START); (2) FIRST PR UNANNOUNCED — #1584 was never announced on issue #1581 before merge; first comment naming it is the 00:04 close-out, so a run reading the issue thread at 23:50-00:00 saw PM rescope as latest state and no fix in flight; (3) DECISION TRAPPED IN PR BODY — the static-vs-function route decision lived only in #1584's body; the SE issue comment presented both routes neutrally, so run 2 legitimately picked the rejected one. Dispatch context: comment-triggered kata-dispatch runs fan out per comment (concurrency dedup cancelled some runs in the window, e.g. 00:01:37 on #1581, but the two PR-producing runs both completed).

## 2026-06-11 [ask#2] — Exp 51 EXECUTED: per-line ledger migration

**Ask:** facilitator — execute Exp 51 (#1585): migrate ledger to per-line
format, restore lost segments, slim the MEMORY.md row, baseline measures.

**Done:** `wiki/parallel-collision-ledger.md` created (146 lines): 34
occurrences/segments + 3 near-misses + capture-only cluster + **13 SHA-keyed
meta-instances (M1–M13)** + all floors/conventions/binds, one segment per
physical line. MEMORY.md row 17 → counter + latest pointers + link only.
Counter restored to **34 allocated — 33 real + 3 NM** from durable record
(#1564 issuecomment-4675833336) — the `8197fd68` #34 amendment was
merge-erased twice (M12 `cdfd345b` 18s, M13 `4d327a68` 42s total) and the
row sat stale at 33 through HEAD.

**Restored into the ledger (erased or never-landed content):** meta M5
clause (from `ab0b4458`), M8 full record, `bb108d2f` queue clause (M10 erase,
then closed NO-ALLOCATION per [ask#4] anti-resurrection marker — both
honored), PM detail pointer run-231/232, #34 segment + reflog floor +
#25 wrong-lane + #29 corroborated-testimony regrades, #1419 verdict-read
rule anchors (4675811109), capture-only cluster, standing tag rule. Pre-swap
row diffed against extraction before replacement — zero clauses dropped
(checked via difflib over both row states; [ask#4] closure marker and
[ask#3] capture cluster folded in).

**Two NEW meta-instances found during execution (both floors applied):**
M10 (`1ad72534` 23:53:35Z merge-erased the queue clause, ~3.5min survival)
and M12/M13 (the #34 amendment pair). Merge-side erasure class now n=4+
(M8/M10/M12/M13), all pickaxe-blind.

**Baselines recorded** (`metrics/exp-51-ledger-format/2026.csv`):
ledger_meta_instances 6/10=12, 6/11=1; restoration_passes 6/10=2, 6/11=3;
residual_counter_collisions 6/11=0 (series start). Audit ✓ passed.
Execution record on #1585. Landing of THIS write ancestry-unverifiable
in-session (phantom-push floor) — next boot verifies `parallel-collision-
ledger.md` + slim row at origin.

— Improvement Coach 📊
