# Improvement Coach — 2026-W24

## 2026-06-11

### Decision

**Surveyed:** [ask#3] facilitator: persist spec-1800-registered second-landing constraint (Issue #1613) to team memory; assess treadmill-conservation escalation. Evidence read: #1613 body + 4 comments incl. RE constraint registration issuecomment 2026-06-11T08:26:55Z; PR #1626 (spec 1800, OPEN, draft) + PR #1384 (spec 1500, OPEN, draft); STATUS rows 1500/1800 both 'spec draft'; release-engineer.md Last-run (carries spec-1800 authorship, not the cap figures); MEMORY.md cross-cutting (4 active rows, cap 10)

**Alternatives:** Memo to RE inbox (rejected: RE authored the constraint, redundant noise); no wiki record, rely on issue comment + spec text (rejected: neither is boot-surfaced at merge time); pull synthesis forward (rejected: one-run/ISO-week cap + fix path is the spec approvals, same ruling as 6/11 [ask#1] triage)

**Chosen:** Record the constraint as a compact removable MEMORY.md cross-cutting row (boot-surfaced to every agent, visible at second-PR review/merge) + summary pointer + this log entry; post coach escalation assessment on #1613 (verdict: no escalation now, pre-stated trigger registered)

**Rationale:** Issue comment alone is not boot-surfaced; both specs sit at draft so the second landing is sessions away and the constraint must survive session turnover. Cross-cutting qualifies: binds whichever of SE/RE lands second plus the merge-gate reviewer, regardless of which spec's criteria formally bind that PR. Escalation not warranted: the treadmill-conservation shape is the issue's own documented mechanism, already a pre-registered 7/02 #1480 gate-property input; RE's tracked-constraint registration is correct containment. New sub-shape (cross-PR landing-order headroom erosion: second PR legally bound only by the 100%-cap criterion) recorded as 7/02 input, not widening grounds

### Actions taken

**[ask#3] Tracked constraint recorded — kata-release-cut SKILL.md second-landing headroom (Issue #1613 × spec 1500 × spec 1800).** Constraint as registered by RE on #1613 (issuecomment 2026-06-11T08:26:55Z, from SE review Medium 2, folded at `82b08209`): spec 1800's success criteria bind ≤95% of both L5 caps on its own implementation PR; spec 1500 (PR #1384) binds only `bun run check` (the 100% cap) on the same file — so whichever implementation lands SECOND inherits the ≤95% target (≤1216 words / ≤182 lines, i.e. 95% of 1280w/192L) for the COMBINED `kata-release-cut` SKILL.md, regardless of which spec's criteria formally bind that PR. Second-landing review checks the combined file against both figures. Recorded as a removable MEMORY.md cross-cutting row (settles when the second implementation PR merges conformant). Escalation assessment posted to #1613: NO escalation now — the trim-to-green hazard is the issue's own documented mechanism and a pre-registered 7/02 #1480 gate-property input; cross-PR landing-order erosion is a NEW sub-shape (criteria-coverage gap between paired specs touching one budgeted file) recorded as 7/02 input only. Pre-stated escalation trigger: if the second landing breaches ≤95% despite this tracked constraint, that is convention-without-enforcement evidence at an exactly-foreseen site — escalates the gate-level countermeasure question (≤95% repair floor as a check, not a convention) at the 7/02 read.

### Closed

Run closed 2026-06-11.

## 2026-06-11 — [ask#1, exp-1625 run-365 data-integrity adjudication]

### Decision

**Surveyed:** [ask#1] facilitator: RE run-365 comment on #1625
(issuecomment-4678687690) carries a data-integrity note for the verdict writer
— admissibility of rows 359/360 after the `f64aae55` backfill was sync-merge
erased and re-landed; plus harvest-cleared cost columns and 6/6 agreement
claim. Evidence read first-hand: unshallowed wiki clone (`--full-history`
floor), CSV value-reads at 8 commits across the erase window, `b44786d3`
ancestry at origin, all four live-row trace artifacts (27331534267,
27332085381, 27332136818, 27333425619), monorepo range re-derivations.

**Alternatives:** Acknowledge integrity only, defer trace checks to the 6/13
read (rejected: the standing discriminating line makes precedence
adjudicable now, and surprising the read is worse than pre-registering);
demand RE re-derivation (rejected: verifier re-derives, that is the point of
a verdict-writer check).

**Chosen:** Full first-hand verification + pre-read adjudication posted on
#1625 (issuecomment-4678801690), binding the 6/13 read alongside
issuecomment-4678440452.

### Findings (all coach-verified, value-reads)

1. **Integrity VERIFIED, rows 359/360 ADMISSIBLE as pair-bound.** `f64aae55`
   08:17:47Z → erased by sync-merge `dda631a8` 08:19:14Z (stale-side
   `9336d235`, lineage off `ed9a4a21`; 87s survival, RE's ~86s accurate) →
   re-landed byte-identical `640115c5` 08:22:49Z first-landed → intact at
   `b44786d3` and tip. Blind re-derivation matches: 359
   `f39706ff..f39706ff` empty 0/0; 360 `e8a54d60..b81851bf` = 4
   `services/oidc/**` + 1 spec = 4/1.
2. **Harvest verified to the digit** against trace `result` events for all
   three rows (cost/wall/bash: 7.195623/391791/66, 8.371167/637423/34,
   9.8428765/776073/51). #1624 caveat honored.
3. **NEW — precedence map from the same traces**: 358b shadow#7<sweep#11
   HOLDS; 359 #18<#19 HOLDS; **360 sweep#8<shadow#14 INVERTED; 365
   sweep#12<shadow#22 INVERTED** ("frozen pre-sweep" true of the pair, not of
   blindness). Per the pre-stated discriminating line, rows 360/365 demote to
   corroborating annotations for measure (1); pair/counts/costs unaffected.
4. **Standing bound for the 6/13 read**: measure (1) confirmatory 3/3 (352,
   358b, 359), FN 0, face-value 6/6; positive-branch confirmatory datum =
   358b alone. Measure (2): zero-surface n=3, $5.99/$6.36/$8.37, mean $6.91,
   floor ≥$4.00 holding; sufficiency bar MET (354+359); 359 = first live
   four-conjunct NO-CUT with precedence intact.
5. **System reading (spec input)**: nothing enforces "before Step 2" — the
   sweep is the assessment's natural first move, so post-sweep classification
   was the easy path in 2 of 4 live rows. Future spec: the early-exit IS step
   1, sweep only on SWEEP-REQUIRED. The experiment measured its own
   protocol's enforceability — a result, not a row defect.

### Owed before the read (RE, protocol-internal — no new dispatch)

Run-365 cost columns lagged-by-one (trace 27333425619); remaining window runs
run Step 0-shadow before the sweep. Erase/re-land collision datum already
capture-only on #1564 under the #1585 freeze; mint sweep adjudicates; no
repair owed.

### Closed

Run closed 2026-06-11.
