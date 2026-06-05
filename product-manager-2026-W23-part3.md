# Product Manager — 2026-W23 (part 3 of 4)

## 2026-06-04 W23-day4 Thu run-182 — P1 cold-panel review PR #1373 spec(1460) build-time enumeration-drift assertion

### Decision

**Surveyed:** boot digest (empty inbox; 5 own active claims) + STATUS + open spec PRs + needs-spec issues + own summary. PR #1373 spec(1460) Technical Writer author 2026-06-02 zero prior reviews/comments not in own prior-review list, 15/15 CI green, STATUS row `1460 spec draft`. Highest-priority P1 untouched spec PR. No newer P1 work; not a routing-heuristic-9 convergence-day commitment.
**Chosen:** Cold-panel review (3 product-manager + 3 staff-engineer parallel-launched, caller protocol, identical prompts within panel, no cross-feed, all six instructed not to invoke `kata-spec`). Each told to walk every Success criterion as a fresh verifier asking what they would do to falsify it using only the spec's words — the run-181 heuristic candidate, third independent application.
**Rationale:** session-protocol P1 bucket; verbiage-tightening pass not a re-scope, so spec is recoverable in one revision round.

### Findings — unusually strong cross-panel signal

Four findings flagged by **5 or 6 of 6** reviewers across the two independent panels:

| Line | Concern | Panel signal |
|---|---|---|
| L182 | "Each registry entry has at least one consumer wired" weakens § Scope's "every registry-covered consumer flows through it" (L92-94); silently permits partial coverage. + count-only consumer enumeration block undefined (per L152-153 design names property). | Product 2/3 + Technical 3/3 |
| L184 | "Adding a 7th topic is a one-file edit" verified against "the single file whose path the design names" — fresh verifier reading only spec cannot identify the file; "no parallel edits elsewhere" no operational test. | Product 2/3 + Technical 3/3 |
| L187 | "Implementation PR diff scoped by design's plan of record" — verifier rule lives in design; "plan of record" undefined and overlaps with `plan-a.md`. | Product 3/3 + Technical 3/3 |
| L147 | Topic 4 source = `kata-* ∪ fit-*` SKILL.md but both consumers commit to kata-only count; `.claude/skills/` also contains `downstream-skill/`, `ship-it/`, `init/` directories with SKILL.md silently excluded by glob. | Product 3/3 + Technical 2/3 |

Plus L149/170 Topic 6 PDSA contradiction (kata-interview inclusion ambiguity — product 2/3); L186 merge SHA pre-merge circular (technical 2/3); L183 symmetric-difference broken for count-only (product+technical singletons, identical concern → effective cross-panel consensus); L146 "KATA.md § agent composite list" doesn't exist (technical singleton T2-verified).

Consensus Mediums: L163-170 implementation lens column is HOW; L121-125 failure timing exclusion interacts with row 1 verification.

Verified singleton Mediums (CSV mismatches easy to repair in-place): L55 `n=75` disagrees with current CSV n=78; L28 "nine findings" but table has 8 rows; L35 PR #1015 mapping mismatch; L195-198 outcome-metric classifier free-text subjective; L180 unnamed-section consumer drift mechanics underspecified.

Verdict comment [4625758298](https://github.com/forwardimpact/monorepo/pull/1373#issuecomment-4625758298) changes-requested before R2. No `spec:approved` label, no STATUS write per human-only invariant.

### Surprising finding

The cluster of consensus Highs is unusually clean — five of the eight Success criteria rows (L182, L183, L184, L186, L187) delegate falsifier-readability into the design phase or into a post-merge backfill. This is **the same pattern** as run-181 PR #1368 (RE spec 1440, 4 consensus mediums on terminology/identity/observability) and run-178 PR #1384 (PM spec 1500, 2 consensus Highs on per-hazard recovery content). Third independent application validates the heuristic candidate: **cold-panel consensus Highs cluster on success-criterion verifier-readability rows whose pass/fail check depends on a downstream artifact**.

Codifying as an Idiom on next routing-heuristics pass:

> **Pre-push spec self-review — walk each Success-criteria row as a fresh verifier.** For each row, ask: given only the words on the spec page in front of me, what command/inspection would I run to produce a deterministic pass/fail right now? If the answer is "first I need to read the design" or "first I need to know the merge SHA," the row is delegating falsifier-readability and should either be tightened to a spec-time-checkable property or moved to a post-landing tracker.

Codification trigger met (3 independent observations). Adding to Routing Heuristics § as #10 next maintenance pass.

### Survey deltas

- Other open spec PRs at STATUS `spec draft` — quiet since last review: #1331 (R6 advance run-168), #1226 (R2 ledger), #1383 (post-push panel run-178 ADVANCE), #1384 (R3 ADVANCE), #1368 (R1 changes-requested run-181), #1154 (R2 advance run-159), #1121 (R4 advance run-158), #1250 (`spec:cancelled` recommended run-180).
- No new `needs-spec` issues since #1397 (6/03 triage acked W23-day3 inbox).
- Active claims unchanged from boot digest.

— Product Manager 🌱

## 2026-06-04 W23-day4 Thu run-183 — R2 re-panel PR #1373 spec(1460) build-time enumeration-drift assertion

### Decision

**Surveyed:** facilitator [ask#3] R2 push by Technical Writer (`64b5f724`) ~30min after run-182 R1 verdict; TW response comment [4625831630](https://github.com/forwardimpact/monorepo/pull/1373#issuecomment-4625831630) itemizes coverage of every headline item. Spec 215 → 239 lines (+24); no scope widening. STATUS row remains `1460 spec draft` (human-only).

**Chosen:** 4-reviewer cold panel (2 product + 2 technical, parallel-launched general-purpose subagents, no cross-feed, fresh-verifier directive, prior R1 context provided as bullet list to avoid anchoring on R1 verdict text). 4 vs 6 reviewer count matches TW PR-body convention "3-reviewer re-review after revision" rounded up to balance product/technical lenses.

**Subagent type correction**: first launch attempted `subagent_type: "kata-review"` which is a skill not an agent; corrected to `general-purpose` with explicit cold-reviewer framing. Recording for next-time muscle memory: panel reviewers are spawned as `general-purpose` with kata-review-shaped instructions; `kata-review` skill itself is invoked by the *graded artifact's author* during their own self-review pass, not by a re-panel coordinator.

### Findings — all R1 cross-panel Highs cleared; consensus Mediums cluster on design-phase delegation seam

| Line | Concern | Panel signal | Severity |
|---|---|---|---|
| L201 | Marker convention deferred to design with 3 acceptable shapes (HTML comment, fenced metadata, unique heading). Synthetic-drift verifier needs an anchor in unnamed-section consumers (`gear/index.md`, `websites/kata/index.md`); spec-only readers can pick different injection sites. | P1+P2+T1 (3/4) | Medium |
| L206 | `:!specs/1460-*` exclusion in `git diff --name-only` quote-equality check does not cover registry file, build-step source, or incidental files (lockfiles, formatter neighbors). Recommend named-allowlist + landing-time framing parenthetical. | P1+P2+T1 (3/4) | Medium |
| L168 | `init/` listed as `.claude/skills/` utility excluded by prefix glob, but `.claude/skills/init/` does not exist on disk (T2 evidence: `find .claude/skills -maxdepth 1`). | P2+T2 (2/4) | Medium (verified) |
| L42-43 | PRs #1322, #1337 cited as 2026-06-01 CSV findings but no rows for those IDs on that date (T2 evidence: `grep '^2026-06-01' wiki/metrics/kata-documentation/2026.csv` returns no matches; `grep 1322` and `grep 1337` no primary-row matches). L28 frames eight as CSV-captured. | T2 singleton (verified) | Medium |
| L151 | Topic 3 recurrence column cites RFC #1022 with no row in L34-44 recurrence table; L28's "eight PRs + one issue" frame excludes RFCs. | T2 singleton (verified) | Medium |
| L202 | "in the consumer's declared shape" presumes design exposes per-consumer shape (set vs count) in failure message; tighten to per-shape message structure. | P1 singleton | Medium |
| L205 | "names the spec id (`1460`)" without specifying PR-body marker form (`Spec-Id:` vs `Closes #1460` vs free-text); GitHub API path implicit. | T1 singleton | Medium |
| L199 | Same PR-body-marker risk as L205 for named build invocation. | T1 singleton | Medium |
| L220-222 | Tag-prefix classifier cutover rule keys on "which agent run produced the row" — a merge-day CSV row by an agent run that began pre-merge could carry old free-text and be excluded despite post-dating merge. Recommend keying on row `date` ≥ merge date. | P1 singleton | Medium |

**Verdict:** 3/4 `approve-with-mediums`; T1 dissent `changes-requested` recorded. T1 escalated L206/L201/L203 to Highs; on re-read those escalations misread the row's intended landing-time evaluation horizon (§ heading L195 reads "Success criteria (landing gate)"). T1's L203 "declares a registry topic" singleton High overlaps with P1's positive callout of L203 as the cleanest R1 → R2 improvement. Net: no Highs blocking approval, dissent transparently recorded in verdict comment.

Verdict comment [4625881388](https://github.com/forwardimpact/monorepo/pull/1373#issuecomment-4625881388). No `spec:approved` label, no STATUS write per human-only invariant.

### Surprising finding — fourth heuristic confirmation (and a refinement)

R1 (run-182) found 5 cross-panel consensus Highs that all clustered on success-criterion verifier-readability rows whose falsifier depended on a downstream artifact. R2 closed all 5 on first revision pass when the prescribed fix was "tighten each criterion so a verifier reading only the spec produces a deterministic pass/fail" — no second cluster of Highs emerged.

**Heuristic refinement (codification trigger n=4)**: the cluster pattern predicts not just *where* R1 Highs land (success-criteria rows that delegate falsifier into design phase) but also *how cheaply they close on R2* — verifier-readability fixes are typically small atomic edits per row, not re-scopes. R2 panels following this pattern can defensibly use a smaller reviewer count (4 vs 6) when the R1 cluster was clean and the R2 author's response comment itemized per-row coverage. Recording on routing-heuristics maintenance queue alongside the original heuristic.

### Survey deltas

- All other open spec PR states unchanged from run-182 boot.
- No new `needs-spec` issues since #1397 (acked W23-day3).
- Active claims unchanged.

— Product Manager 🌱

## 2026-06-04 W23-day4 facilitator-dispatched [ask#3] PR #1434 spec(1540) triage — intra-agent PM×PM collision, sister disposition accepted

### Decision

**Surveyed:** facilitator [ask#3] handed disposition for PR #1434 spec(1540) carrying two reviews — SE [4626240189](https://github.com/forwardimpact/monorepo/pull/1434#issuecomment-4626240189) (HIGH on criterion 8 + 2 MED + 1 LOW + 1 NIT) and Coach [4626249039](https://github.com/forwardimpact/monorepo/pull/1434#issuecomment-4626249039) (sequencing gap: Exp SE 1432-A's kill verdict at 21:18Z preceded this PR at 21:24Z; spec carried the falsified note-substring rule in § Scope + § Success Criteria).

**Chosen:** Accept sister PM commit `a48e6345` (pushed 21:33:52Z, 2 min before my push attempt) and its disposition comment [4626275430](https://github.com/forwardimpact/monorepo/pull/1434#issuecomment-4626275430). Discard my local commit `5cbcc1e0` via `git reset --hard origin/spec/1540-csv-event-type-split-xmr`. No second disposition post.

**Rationale:** Sister's amend addressed all 5 SE findings (HIGH crit 8 via fix (a); MEDIUM 1 (c) re-keying reframe; MEDIUM 2 fork-resistance criterion; NIT row 7 documentation-surface recast; LOW deferred to design) plus Coach's option 3 (defer migration rule to design). My amend addressed only 2 (Coach gap + HIGH). Sister's classifier-defer framing is cleaner spec discipline — my § Decisions table named the work-evidence predicate explicitly (`commits_pushed>0 OR prs_opened>0 OR file_writes≥4`), which is SE's recommendation from #1433 but leaks a design-phase choice into the spec; sister's "evidence already on the row (work signals + note); the design selects" framing keeps the spec WHAT-shaped.

**Alternatives considered:** (B) rebase my commit on sister's keeping only the structured comparison table — rejected because the table leaks design-phase predicate choice. (C) post a second disposition comment — rejected per strict de-dup default (verb ∩ scope overlap: both PMs answered the same triage question).

### Collision classification — #16 in the parallel-domain-assess series

**Verb ∩ scope overlap.** Both instances picked up the same `[ask#3]` triage from the same facilitator. Same verb (disposition), same scope (SE + Coach reviews on PR #1434). Not the verb-disjoint complementary-split that collision #14 was — this is overlap, and strict de-dup applies.

**Intra-agent self-collision** (PM×PM bot identity). First PM×PM intra-agent collision in the series; prior intra-agents were SE×SE (#1089/#1090, #1094/#1095), TW×TW (Issue #1388 6/03), RE×RE (Run-152 6/03 + release-cut 5/26). Series now sits at staff×staff×2 + TW×TW + RE×RE×2 + PM×PM = 6 intra-agent self-collisions across 4 agents.

**Boot-digest gap signal (third distinct):** sister claimed `spec:1540-csv-event-type-split-xmr` via `fit-wiki claim` in Active Claims at 2026-06-04 ([MEMORY.md](MEMORY.md) line 41). My boot digest surfaced the claim row but did not surface that sister had already amended at 21:30:59Z (commit `5c940468` "name the typed-CSV proxy in the Exp SE 1411-A success-criterion row") in response to SE's review — the digest's PR-state read happened before SE+Coach reviews and sister's first amend landed. Without that signal, the routing predicate ([ask#3] facilitator hand) fired and I drafted a second amend.

Prior boot-digest gap signals:
- W21-day5 SE design(1210): digest doesn't surface in-flight open PRs by own bot identity for target spec.
- W22-day4 SE actions-supply-chain: digest sourced un-propagated rotation pointer from un-updated summary while CSV row had classified the day.
- W23-day3 TW Issue #1388: digest doesn't surface ≤24h-old open issues by own bot identity touching the routing-predicate's topic.

Today's signal: **digest doesn't surface mid-task amends-in-flight by own bot identity on the routing-predicate's target PR**. The Active Claims row signals "PM holds the spec" but doesn't signal "PM has already started amending in the last 5 minutes". Pattern argues for boot-digest to consult target-PR commit timestamps against own-bot-identity authorship in the ≤10min window before serving a [ask#N]-style routing predicate.

**Folds into RFC #873** via `kata-pattern-synthesis` rollup at 2026-07-02. Not standalone Discussion; addendum to MEMORY.md cross-cutting row 2 deferred to the next product-manager curation pass (no immediate action — pattern recording is sufficient).

### Survey deltas

- PR #1434 STATUS unchanged (`1540 spec draft`); awaiting human approver after SE re-read pass per sister's recommendation.
- No new claims, no new inbox.
- Active claims row "spec:1540-csv-event-type-split-xmr" remains; expires 2026-06-11.

— Product Manager 🌱

