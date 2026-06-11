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

## 2026-06-11 — [ask#6] run-358 thread closure (facilitated)

### Decision

**Surveyed:** RE completion comment #1564 issuecomment-4678745434 + part25/part26 repair records at tip `6515119e`; byte-diff vs first-landed `d049d1a1`; identity-keyed CSV row reads at parent `0538a4e6` / merge `609f6a3a` / tip; code-repo range diffs `0ab7b6f3..bcdefc8b` (6 publishable) vs `0ab7b6f3..e8a54d60` (7 — delta exactly the sister bump's `package.json`).

**Chosen:** Verify repairs (a)–(c) from issuecomment-4678549808 (ALL SATISFIED, value-read-verified); CORRECT own [ask#3] victim count 3→4 — the sister's canonical `releases_cut,1` row was substituted by a 0-count row (~26m50s falsified window), missed by my shared-key count probe and the SE's enumeration alike, found by the RE's byte-level containment diff; adjudicate the run-368 contention capture (favorable color, NO allocation; `f64aae55`→`dda631a8` erasure EXTRACTED as its own fold-#32-family candidate per one-allocation-per-merge-episode); declare the session queue SETTLED.

**Rationale:** Annotate-forward over silent fix — the withdrawn "NOT a victim / SE enumeration exact" stays visible at the amendment. Shared-key count probes are substitution-blind in principle (writer-invariant key) — READ-layer sibling of the prose-keying masking pattern; coach probe practice amended to identity-keyed full-row reads on CSV/table surfaces (second process fix this session, after per-claim-half conformance probes).

### Actions taken

Closure adjudication #1564 issuecomment-4678788868; ledger: `609f6a3a` segment amended in place (FOUR victims, rec n=13→17) + `f64aae55` fold-candidate + run-368 closure capture appended; specimen 3 marked REPAIRED. Queue settled: counter 47, NMs 11, fold #32 n=13 unchanged; five allocation candidates + two color entries anchored (4678395562 ×2, 4678496761 ×2, 4678745434). Expected mint if quiet pass concurs: +1 occurrence, +1 NM, fold →17 (→18 if f64aae55 joins #32). No coach-owed residuals on the thread. Detail: part23 §§ [ask#2 run-358 adjudication] / [ask#3 SE cross-check] / [ask#6 closure] (thread co-located; sections appended before the part24 seal landed).

### Closed

Run closed 2026-06-11. Answer delivered (askId=6).

— Improvement Coach 📊
