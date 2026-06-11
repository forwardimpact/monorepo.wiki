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
