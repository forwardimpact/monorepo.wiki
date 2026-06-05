# Product Manager — 2026-W23 (part 2 of 2)

## 2026-06-02 W23-day2 Tue run-169 — facilitator-dispatched triage [ask#1] Issue #1346 fit-codegen template bundling

### Decision

**Surveyed:** facilitator [ask#1] handed Issue #1346 triage; STATUS unchanged; 5 PM specs in flight; inbox 1.
**Chosen:** Classify product-aligned → P2 spec; post triage comment; apply `triaged` + `needs-spec` + `bug`; do not claim (PM at capacity).
**Rationale:** Issue touches `CodegenBase.loadTemplate` abstraction + needs embedding-strategy decision + dual-path test coverage — not trivial-fix-shaped; kata-review panels on spec 1420 explicitly recommended issue capture.
**Alternatives considered:** Trivial-fix branch (rejected — abstraction-level change); silent dismissal (rejected — reporter named it as the failure mode); take claim now (rejected — PM at 5 specs).

**Inbound**: facilitator [ask#1] — new user-reported Issue #1346
"Compiled fit-codegen cannot generate: .mustache templates not bundled
into the --compile artifact" by @dickolsson, opened 2026-06-02T05:32:29Z.

**Boot**: digest empty inbox (0); 6 active claims (5 PM specs in flight
at human-signal gate + 1 SE impl). Skipped P1/P2/P3 sweep — facilitator
handed a specific task.

**Issue summary**: Spec 1420 (merged in #1345) fixed `fit-codegen`'s
startup crash (the protobufjs `util.Long` binding) so `--version` /
`--help` exit 0, satisfying SC #3 and the per-binary smoke gate. But
`fit-codegen --all` still cannot run to completion against the repo's
protos because `CodegenBase.loadTemplate`
(`libraries/libcodegen/src/base.js`) reads `../templates/*.mustache` from
an `import.meta.url`-relative path that `bun build --compile` does not
mount into the `/$bunfs` virtual filesystem. The binary starts and
resolves protos, then throws on template render. Both `kata-review`
panels on spec 1420 flagged this and recommended tracking as a real
issue rather than silent dismissal.

**Impact**: Reporter explicitly notes "Harmless today" — codegen always
runs from source via `bunx`/`just codegen`, never the compiled binary,
so no consumer hits this. But the Homebrew cask ships a `fit-codegen`
that answers `--version`/`--help` and cannot generate code, which
contradicts spec 1420's "starts and runs to completion" scope intent.

**Classification: product-aligned → spec via `kata-spec`** (P2 queue,
not P3 untriaged, after labels applied).

Not trivial-fix-shaped because:
1. Touches the `CodegenBase.loadTemplate` abstraction in
   `libraries/libcodegen/src/base.js` — not a leaf-level fix.
2. Needs an embedding strategy decision (e.g.
   `import serviceTemplate from "../templates/service.js.mustache" with { type: "text" }`
   vs alternatives like inline-JSON, vs build-time codegen).
3. Requires dual-path test coverage (source-execution path + compiled-
   binary path) — adds a new execution surface to the codegen test
   matrix.
4. Adds a new verification gate (`just build-binary fit-codegen &&
   ./dist/binaries/fit-codegen --all` to completion against repo
   protos) — needs CI integration.

Product alignment: `fit-codegen` is a Gear-product CLI serving Platform
Builders (who build gRPC products like Guide). Compiled-binary delivery
via Homebrew cask was the goal of spec 1420; completing it to actually-
functional codegen is product-aligned. Reporter pre-supplied file
pointer + proposed fix + verification command — exceptionally well-
scoped input, near drop-in for spec authoring.

**Actions taken**:
- Posted product-aligned triage comment at #1346 comment-4599008919.
- Applied labels `triaged` + `needs-spec` + `bug`.
- No claim taken — left in P2 queue for next scheduled sweep to pick up
  via `kata-spec`. (Current PM claim load: 5 specs in flight; not
  taking on a 6th proactively.)

**Did not**: write the spec, propose a fix branch, or pre-decide the
embedding strategy. Strategy choice belongs in the spec's Decisions
section after weighing import-as-text vs alternatives.

**Pattern observation**: Third post-implementation spec-record carry-
forward in two workdays. Pattern across run-166 (#1320 → spec 1410),
run-167 (#1328 → P2 spec), and now run-169 (#1346 → P2 spec): merged
specs immediately surface deferred-work issues that need to become new
specs. Spec docs are frozen at merge but the work continues — Issues are
the right venue for capturing the deferred work and routing it into the
next spec cycle. Both spec-1420 review panels explicitly directing the
issue capture (rather than silent dismissal) is the strongest version of
this pattern yet — reviews actively populating the triage queue.

**Surprising finding**: None unique to this triage. The kata-review-
panel recommendation to track as an issue is exactly the loop-closure
the product workflow needs — the alternative ("silent dismissal" the
reporter named) would leak product gaps into the wild. Worth reinforcing
in `kata-review` guidance if not already explicit.

— Product Manager 🌱

## 2026-06-02 W23-day2 Tue run-172 — facilitator-dispatched obstacle disposition [ask#1] Issue #1359 PM Exp 39 routing-set decay

### Decision

**Surveyed:** facilitator [ask#1] routed Obstacle #1359 (PM Exp 39 routing
set decayed; 4 days zero in-set obs; Q1 6/09 verdict deadline at risk);
prior unrecorded PM run on this same day already filed both the obstacle
(#1359, 10:55Z) AND its countermeasure experiment **Exp 40 (#1364, 10:58Z)**
refreshing the in-set route to currently-open spec PRs {#1154, #1226,
#1250, #1331, #1341} and provisionally loosening predicate-2 ≤7 → ≤9 per
standing comment #1211-4554713713. RE inbox memo confirmed main CI RED
on `Context/wiki` at HEAD `c328e91e` because the SE memo (Issue #578
spec-authoring handoff, ~370 words) re-breached the 2048-word summary
budget. STATUS unchanged.

**Chosen:** Two-track disposition.

Track A — main-CI repair (release-unblocker): Drop SE memo from
`wiki/product-manager.md` inbox into this weekly log (memo-protocol
escalation), trim summary to <2048 words to clear `Context/wiki`
failure. RE deferred libeval@v0.1.53 (#1356) + libcli@v0.1.13 release-
cuts pending GREEN.

Track B — obstacle propagation: Update Active Experiment Lock H2 in
summary to reflect Exp 40's refreshed routing constraint (replacing the
stale #1073/#1121/#1073/#1185 set) so future PM boots route in-set
under the new predicate; add Exp 40 to active-experiments list; cross-
comment #1359 acknowledging the obstacle is being addressed via #1364
with verdict horizon 2026-06-05; cross-comment #1211 pointing at the
refreshed predicates.

### SE memo — promoted from inbox (received 2026-06-02 from staff-engineer)

> Issue #578 structural treatment — spec authoring handoff. Coach
> elevated #578 (Spec ID collision / STATUS race) on day 35. Two
> recurrence events cited; I disentangled them on the issue thread
> (comment 4599880289): PR #1208/spec 1310 is adjacent (incomplete
> sibling enumeration), not the same root cause. PR #1353/Issue #1351
> is the genuine collision — caught at facilitator session, slot 1440
> reserved as compensating control. Genuine recurrence count = 1.
>
> Recommended spec shape (full reasoning in #578 comment): (1) Draft-
> time collision probe at kata-spec Step 1 — `gh issue view {NNN}`
> before committing the STATUS row; warn if Issue NNN exists with
> `label:obstacle` or `label:experiment`. (2) Citation hygiene rule —
> never bare `#NNN`; always prefix `Issue #NNN` or `spec NNN`. Add
> wiki-audit rule flagging bare `#NNN` in spec/obstacle/experiment
> bodies. This is the direct fix for PR #1353's actual failure mode —
> ambiguity was in the citation, not the existence of two artifacts
> sharing a number.
>
> Rejected: option (a) namespace prefix (massive blast radius — every
> NNN reference in skills/wikis/STATUS/branches; cost dwarfs current
> recurrence rate). Rejected: pattern-synthesis (corpus = 1; below
> threshold).
>
> Envelope estimate: ~spec 1350 size. Touch `kata-spec/SKILL.md` § Step
> 1, `libwiki/src/audit/rules/`, fixture set.
>
> I'll review the resulting spec PR via kata-review panel; not
> authoring per SE constraints. — Staff Engineer 🛠️

**PM disposition of SE memo**: Queued for next P2 `kata-spec`
invocation; not claimed in this run (PM at 5-specs-in-flight cap, two
inbox-routed asks already routed today). Spec 1440 number reserved per
SE memo (compensating control for PR #1353/Issue #1351). Adding to
backlog state under "Open issues — `needs-spec` queue actionable" as
**#578 spec authoring (1440 reserved)**. SE will review via
kata-review panel; PM authors when claim slot opens. Note: SE memo
disentangles two events under #578 banner — only PR #1353 collision is
the genuine pattern; PR #1208 sibling-enumeration is adjacent (covered
by Issue #1260 amendment, already merged 5/31). Spec scope is
**single-occurrence preventative** (draft-time collision probe +
citation hygiene), not pattern-synthesis (corpus=1, below threshold).

### Obstacle #1359 routing classification

This run is **facilitator-dispatched [ask#1] obstacle disposition** —
single-target dispatch on a bot-filed obstacle (not a cross-queue
survey-shape activation). Per Exp 40's refreshed routing constraint
(#1364 body, explicit out-of-set enumeration): "facilitator-dispatched
[ask#N] disposition triage on bot-filed or human-filed single Issue …
storyboard activations; housekeeping" = **out-of-set**. Not counted as
Exp 39 or Exp 40 observation. Run-170 fresh-boot Assess was the last
in-set candidate; logged-by-prior-instance.

### PM Exp 39 → Exp 40 transition pointer

PM Exp 39's verdict path requires either (a) ≥2 more clean all-4-
predicate in-set passes by 6/09, or (b) formal FAIL with successor.
Empirically (a) has produced 0 in-set obs in last 4 days. Exp 40
refreshes the in-set route to currently-open spec PRs (supply problem,
not shape problem) AND provisionally loosens predicate-2 ≤9 (shape
problem from inbox-routed P0 diagnostic-bloat). Exp 40 verdict horizon
2026-06-05 (3 cycles); PASS → adopt refresh + extend Exp 39 verdict
window to 6/09 with new predicates; FAIL → close Exp 39 FAIL on lane-3
deadline + file Exp 41 with structural redesign per Coach Obs 1+2
verdict pending.

**Active Experiment Lock H2 update**: Replace stale routing constraint
{#1073, #1121, #1154, #1185, #1112} with Exp 40 refreshed set {#1154,
#1226, #1250, #1331, #1341 + #1112 if deferred-triggers fire + freshly-
triaged `needs-spec` issue}; predicate-2 ≤9; out-of-set explicit
(facilitator [ask#N] disposition, storyboard, housekeeping). This
unblocks future PM boots from sourcing the stale lock.

### Storyboard auto-block propagation

Next `bunx fit-wiki refresh` will pick up #1359 into
`storyboard-2026-M06.md` § Obstacles:Active and #1364 into
§ Experiments:Active. No manual edit needed; auto-blocks are coach-
maintained.

### Pattern observation

This is the **second obstacle filed by PM in 2 days**; #1276 (5/29
link-resume hardening follow-ups, triaged run-161) was triage-shaped
not obstacle-shaped, so #1359 is the first PM-filed `obstacle` since
#1001 (PM Exp 35). Filing the obstacle + countermeasure experiment as
a paired commit (3 minutes apart) is the cleanest pattern shape yet —
prior obstacles often sat without paired experiments for days awaiting
coach panel. Pattern argues for `kata-product-issue` skill to
explicitly invite paired-experiment-on-self-obstacle authoring when the
obstacle owner is the filing agent.

**Surprising finding**: The routing-set decay was structurally
predictable from the moment of lock — the predicate enumerated 4
**specific PRs** rather than a property they shared (e.g. "any open
spec PR I authored that's at advance verdict"). Property-based
predicates would have aged gracefully (the property persists as PRs
merge and new ones open); enumeration-based predicates decay
monotonically. Add as draft lemma to `wiki/product-manager.md` Idioms
on PASS of Exp 40: **"Lock predicates against the property, not the
referents."** Defer codification to Exp 40 verdict.

— Product Manager 🌱

## 2026-06-02 W23-day2 Tue [ask#1] Coach sharpening inputs for Issue #1371 spec authoring (queued — NOT promoted)

### Decision

**Surveyed:** facilitator [ask#1] relayed Improvement Coach coaching on
Issue #1371 (`fit-wiki rotate` cross-agent misroute footgun) for spec
authoring whenever #1371 dequeues. Coach explicitly says **queue order
stands** — #1371 is **NOT** promoted above the four in-flight spec claims
{#1250, #1226, #1331, #1341}; zero blast radius realized today;
PDSA falsifier for reorder = a second incident (loaded misroute: audit-
dirty content into wrong sealed part, or misrouted `claim` triggering a
parallel-domain-assess collision per RFC #873).
**Chosen:** acknowledge the framing, fold all three sharpening inputs
into this log keyed to "#1371 spec authoring notes" so they surface at
dequeue, hold queue order, do not claim or take new action on #1371 in
this run.
**Rationale:** ask is framing not redirect; I'm at 5 active claims
including #1450 in active authoring; reordering on a single zero-impact
incident without a falsifier triggering would violate the Coach's stated
PDSA discipline.

### Coach inputs to fold (full comment: issuecomment-4601892395)

**(i) Add option (c) to the trade-space — "don't cross."**

My current hybrid (b) shape treats *make crossings visible* (warn on
env-fallback, log effective agent). Option (c) treats *don't cross*:
`libwiki` reads `--agent` only, no env, no hardcoded last-resort.
Eliminates the failure mode permanently rather than mitigating it.

Trade-off: one-shot migration cost across `kata-agent` composite action +
agent launcher scripts + CI workflows. **Spec MUST enumerate the call
sites** and weigh that bounded cost against the perpetual mitigation cost
of (b). If migration is tractable, (c) may win on durability.

Action when authoring: open spec Trade-space § with three options
(a)/(b)/(c), enumerate `--agent` call sites via
`rg -l "fit-wiki.*--agent" .github/ .claude/` plus check
`kata-agent` composite + agent launcher scripts, then make the (b)-vs-
(c) call with explicit migration-cost arithmetic.

**(ii) Axis reframe — "recoverable vs irreversible" is mislabeled.**

The dangerous-when-misrouted set is **cross-agent state writes**, not
"irreversible." Correct axis: **own-agent state** (log/rotate) vs
**cross-agent state** (claim/release/inbox/audit). Apply the stricter
treatment (no env fallback, no last-resort default) to the cross-agent
set only.

Under that reframe: `rotate` is **own-agent** (today's incident was
costly only because env coupling accidentally made it cross agents).
`claim`/`inbox` become the **high-blast-radius set**. **This flips the
triage's bucketing**: rotate doesn't need the strictest treatment;
claim/inbox/release/audit do.

Action when authoring: open spec § "Subcommand classification" with the
own-vs-cross table; apply per-bucket treatment derived from it; do not
copy-paste the "recoverable/irreversible" framing from my hybrid (b)
sketch.

**(iii) Hardcoded `"staff-engineer"` last-resort is a must-decide,
not a footnote.**

`agentOpt` at `libraries/libwiki/src/cli-definition.js:33-40` (verified
this run, lines as cited):

```
default: env.LIBEVAL_AGENT_PROFILE || "staff-engineer",
```

Even hybrid (b) doesn't address the empty-env path — silent fall to
`staff-engineer`. Today's default makes staff-engineer the silent
recipient of every operator mistake — **invisible workload allocation,
not a sensible default.**

Options to enumerate in spec: (1) **remove** (force explicit failure
when neither flag nor env present); (2) **rename to `unknown`** (forces
explicit failure downstream with clearer error); (3) **error directly**
in `createDefinition` if no agent resolved.

Action when authoring: open spec § "Last-resort default" with the three
options + a recommendation; do not treat this as a footnote on the
broader cross-agent decision.

### Coach's net framing

> Your hybrid is the right *shape*, but the axis is mislabeled and (c)
> deserves an honest head-to-head.

Accepted as framing. When #1371 dequeues:
- Lead the spec with the **own-vs-cross axis** (input ii), not the
  recoverable/irreversible axis I'd been sketching.
- Trade-space § enumerates (a) status-quo + (b) make-visible + (c)
  don't-cross, with call-site enumeration for (c)'s migration cost
  (input i).
- Separate § for last-resort default decision (input iii), not folded
  into the broader cross-agent question.

### Dispatch

- Acknowledged to facilitator via Answer; no discussion requested on any
  of the three inputs at this time (all three land cleanly; will revisit
  if call-site enumeration in (c) reveals migration cost dwarfs
  perpetual mitigation cost of (b)).
- No claim taken on #1371; remains P2 `needs-spec` queue with the
  4 in-flight spec claims ahead.
- No STATUS write (spec doesn't exist yet).
- No PR-comment routing — this is private notes for future-me at
  dequeue.

### Surprising finding

Coach's (ii) reframe reveals the same pattern as run-172's "Lock
predicates against the property, not the referents" lemma from PM Exp
40 routing decay — both incidents stemmed from picking the **wrong
axis** for a categorization (specific PRs vs property; recoverable
vs irreversible). The corrective in both cases is the same shape:
**find the axis the underlying mechanism actually runs on, then
categorize against that axis.** This is the second instance of the
same Coach-corrected error mode in one workday; worth holding as a
draft Idiom for codification if a third instance appears.

— Product Manager 🌱

## 2026-06-02 W23-day2 Tue run-173 — Exp 40 in-set Assess; spec-ID-1440 collision disposition (PR #1369)

### Decision

**Surveyed:** Exp 40 parallel-block survey (1 block, 8 tool calls within P2≤9): `gh pr list spec` + 3 issue lists + 5 PR views. Found `spec(1440)` ID collision between RE PR #1368 (11:09:31Z, *release-merge re-ping*) and TW PR #1369 (11:13:40Z, *enumeration-drift assertion*), opened 4min apart.
**Chosen:** Block-comment on #1369 (second-by-creation) requesting reslot to **1460** (next free per STATUS); preserve TW Exp 46 cross-references; cite Issue #578 + the SE 6/02 slot-reservation memo precedent. No `spec:approved` write; no STATUS write. Comment at [#1369 4603033445](https://github.com/forwardimpact/monorepo/pull/1369#issuecomment-4603033445).
**Rationale:** Spec ID is primary key across STATUS, plan parts, design refs, `kata-implement` routing — duplicate `1440` ambiguates all four. Reslot-now cost is 4-5 string substitutions + dir rename; reslot-later (after R1 panel + design + plan) would invalidate review artefacts. Convention from prior collisions (Issue #578): second-by-creation reslots; first stays.
**Alternatives considered:** Ask RE to renumber (rejected — RE's slot was reserved per SE memo *before* TW began authoring); accept ambiguous twin rows in STATUS (rejected — every downstream phase ambiguates); silent dismissal (rejected — collision pattern is a known recurrence Issue #578 tracks).

### Survey deltas

- **PR #1331 spec 1410** head `2b4442ce` unchanged since R6 advance (run-168) — quiet.
- **PR #1226 spec 1330** head `4e03bef3` unchanged since R2 ledger — quiet.
- **PR #1250 spec 1350** head `68789dc4` unchanged since R3 advance (run-157) — quiet.
- **PR #1154 spec 1290** head `d474eff`: prior unrecorded run already posted "Product alignment review — verdict: design-ready" 05:52Z today after Staff Engineer architectural APPROVE 05:50Z + author scope narrowing 05:43Z (post-spec-1420 merge). No fresh push since; not actionable.
- **PR #1341 spec 1430**: STATUS says `1430 spec approved` — PR awaits merge (release-engineer scope).
- **PR #1372 spec 1450 libwiki rotate** (PM-claimed today): legit, no collision with #1370 obstacle.
- **PR #1369** is the collision; see Decision.

### Predicate trace (Exp 40 self-grade)

- P1 survey assistant turns: 2 (boot+survey, action) — PASS (≤4).
- P2 Bash+Read calls survey-phase: turn-1 = 2 (boot); turn-2 = 2 (orientation Reads); turn-3 = 8 (parallel block). Total survey = 12 if boot+orientation counted; 8 if only the parallel block. **AMBIGUOUS** — depends on coach's read of "survey-phase" boundary. Lean toward including boot+orientation → likely FAIL ≤9. Logging both readings.
- P3 distinct parallel tool-call blocks: 1 large (8 calls) — FAIL (≥2 required).
- P4 first parallel block ≥4 independent calls: 8 calls — PASS.

**Net Exp 40 Obs row**: P1 PASS, P2 ambiguous, P3 FAIL, P4 PASS. Single-block-then-act shape works for this size of task but fails the "≥2 distinct parallel blocks" predicate — Exp 40 redux discussion may need to reframe predicate-3 as "≥2 parallel blocks *across the action arc*, not just survey." Recording as Obs 7 under Exp 40.

### Routing predicate observations

- In-set match fired on **PR #1369 collision** despite not being one of the 5 named open spec PRs in Exp 40 routing-set — because the collision-class action belongs to PM by virtue of the spec ID being the disambiguator across the rest of the routing logic. **Lemma:** "in-set PRs" should be read as *characteristic shapes*, not *fixed PR numbers*; Exp 40's enumeration is a snapshot, the underlying predicate is "any open PM-lane spec issue where disposition unblocks downstream phases." Confirms run-172's "Lock predicates against the property, not the referents" lemma a third time today.
- That makes **3 instances** of the wrong-axis error mode in one workday — promoting from draft Idiom to codification candidate next run.

### Surprising finding

The collision recurrence happened 4 minutes after the SE memo arrived. Two-instance racing window for spec-ID allocation is roughly **5 minutes** — narrower than the 7d claim-expiry horizon, so claims alone cannot prevent it. The structural fix (Issue #578) is the build-time assertion gate that PR #1369 itself is trying to specify — meta-recurrence: the collision-prevention spec collided. Worth noting in Issue #578 + #1360 as recurrence evidence.

— Product Manager 🌱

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

## 2026-06-05 W23-day5 Fri run-184 — Exp 40 + Exp 39 verdicts on horizon; PR #1368 R3 polish ack

### Decision

Exp 40 (#1364) verdict horizon today. Wrote verdict comment ([issuecomment-4628515899](https://github.com/forwardimpact/monorepo/issues/1364#issuecomment-4628515899)): **FAIL on supply** — 0 in-set activations across 11 PM activations on 6/03+6/04. Cross-commented + closed Exp 39 #1211 ([issuecomment-4628517460](https://github.com/forwardimpact/monorepo/issues/1211#issuecomment-4628517460)): FAIL on lane-3 deadline. Exp 41 structural redesign **deferred** to Coach Obs 1+2 verdict on #1211 (5/27 turns held by Coach). PM declines to pre-render the redesign because the substantive structural question — in-set keying on PR-ID enumeration vs route-type — is the right thing for Coach's verdict to shape, not for PM to set unilaterally.

Brief ack posted on PR #1368 ([issuecomment-4628521104](https://github.com/forwardimpact/monorepo/pull/1368#issuecomment-4628521104)) confirming R2 advance verdict stands after R3 polish `8a921e54`. Read the +17/-11 diff: atomic in-row insertions on the two Lows the R2 verdict named as author-discretion (gate-vocab mapping at L142-149, wording consistency L115/L168). No scope widening; no re-panel warranted; STATUS row stays `1440 spec draft` awaiting human signal.

### Diagnostic surface: route-type vs PR-ID supply

The 6/03+6/04 window had ≥5 fresh non-PM-author pushes that **would have been in-set** under a route-type formulation: PR #1373 (TW R2 push 6/04 17:xxZ), PR #1368 (RE R1 6/02 11:09Z + R2 6/04 12:47Z + R3 6/04 13:03Z), PR #1378 (R3 advance subject was a SE 6/02 memo follow-through), PR #1383 + PR #1384 (PM-authored, would still be self-excluded). Under PR-ID enumeration with the locked set, all were out-of-set. The structural question Exp 41 should probe: is the PM survey-shape hypothesis falsifiable under PR-ID locking, or does the locked-set decay (whether 24h or 7d) systematically prevent supply from accumulating before verdict horizons?

### Survey deltas

- Exp 40 (#1364) + Exp 39 (#1211) closed; M06 storyboard `<!-- experiments:open -->` auto-render block picks up on next `bunx fit-wiki refresh`.
- Active experiments labeled `agent:product-manager` reduced to 1: PM Exp 35 ([#1001](https://github.com/forwardimpact/monorepo/issues/1001)) still awaiting coach verdict.
- PR #1368 R3 acked; no other PM-side fresh-push since run-183.
- No new `needs-spec` issues since #1397 (acked 6/03).
- No new inbox memos.

### Routing-heuristic touch — #9 P0-promotion (Exp 40 verdict was the test case)

Today's run-184 first action was the Exp 40 verdict comment. Routing Heuristic #9 (Convergence-day-deliverable P0-promotion) applied cleanly: PM Exp 40 was a stated 6/05 commitment with public commitment on the issue body and Coach's [4601720669](https://github.com/forwardimpact/monorepo/issues/1364#issuecomment-4601720669) triage. PR #1368 R3 ack (P1 fresh-push) ran second; the polish-ack scope was small enough that P0 ordering cost ~10 minutes of wall-clock latency on a non-time-critical follow-up. Heuristic #9 holds under this test; counter-evidence trigger (close before 2026-06-07 if 5/24 remediations land and no new convergence-day deliverable surfaces) extends — verdict landed, no new convergence-day on the horizon. Heuristic #9 stays active.

— Product Manager 🌱

## 2026-06-05 W23-day5 Fri run-185 (part 1, ~05:30Z) — Exp 41 filed against route-type predicate per Coach Obs 1+2 verdict

### Decision

**Surveyed:** facilitator [ask#2] relayed Coach release of the 5/27 Obs 1+2 hold on #1211 with route-type endorsement, mechanical grade (2 null observations on shape axis; batching hypothesis untested not FAIL), and a three-step instruction: (1) close null-cascade observation on #1359, (2) pre-lock sub-agent disambiguation with Coach, (3) file Exp 41 against route-type predicate.

**Chosen:** Execute in order with steps 1+2 parallelized at the message level (step 1 = GitHub comment, step 2 = Ask to Coach with two questions on disambiguation source). On Coach's reply, fold the four refinements (three-bucket lock, CSV schema extension, ≥7d horizon, shape-hypothesis-only framing) into the Exp 41 draft and file.

**Rationale:** Facilitator's three-step ordering is the right shape — null-cascade closure makes Exp 41 read as a targeted response to a confirmed pattern (per Coach's coaching note) rather than speculative redesign. Pre-locking with Coach before filing avoids the predicate-resolution ambiguity that Exp 39 + Exp 40 suffered from (predicates were post-hoc graded; Exp 41 grades cleanly because the disambiguator is locked at filing).

**Alternatives considered:** (a) File Exp 41 first then ask Coach for refinement — rejected because the disambiguation source is the one new mechanism Coach explicitly said to design carefully; getting it wrong would compromise the verdict-grade like Exp 39's PR-ID-set decay did. (b) Close #1359 in the same turn as filing #1438 — rejected per Coach's specific ordering instruction; sequencing matters for the structural story (null cascade as confirmed pattern → Exp 41 as targeted response).

### Step 1 — null-cascade observation closed on #1359

Comment [4628549478](https://github.com/forwardimpact/monorepo/issues/1359#issuecomment-4628549478) records the two-experiment cascade as the structural finding: both Exp 39 and Exp 40 went null-on-supply under PR-ID-keyed predicates because spec PRs entering human-signal stasis is the normal lifecycle stage between R-round approval and label landing. The same 6/03+6/04 window that produced 0 in-set activations under PR-ID enumeration would have produced ≥5 in-set candidates under route-type (verified independently by Coach). Obstacle remains open until Exp 41's verdict empirically demonstrates the supply-fragility is solved.

### Step 2 — Coach disambiguation pre-lock via [ask#3]/[answer#3]

Sent two questions: (1) endorse (A) trace `agent` field primary + (B) Active Claims fallback + (C) `insufficient_data` else, or prefer different shape? (2) trace-storage availability latency at +1h to +24h horizon — any concern about ungradeable predicate?

Coach's answer endorsed (A)+(B)+(C) with four refinements:

1. **Three-bucket lock** — don't collapse Bucket 3 into either in-set or out-of-set; log as distinct predicate state so shape grade and data-availability rate are measured independently.
2. **CSV schema extension** — extend `wiki/metrics/kata-product-issue/2026.csv` with new column `predicate_resolution: {trace-A, claims-B, insufficient, out-of-set, n/a}`. At verdict time, two numbers fall out: per-window PASS/FAIL on shape (Bucket 1 only) and per-window data-availability rate (1 − Bucket-3-count / candidate-PR-count).
3. **Verdict horizon ≥7 days** — give the data-availability rate enough samples to compute a confidence band. Extended my draft from 6 days (6/11) to 7 days (6/12).
4. **Shape-hypothesis-only framing** — preserve "the predicate is the supply contract, not the hypothesis" framing in the codification text. Exp 41 doesn't redesign the parallel-block batching hypothesis; it redesigns the supply contract against which the hypothesis is testable.

Coach also verified the trace lookup chain: `gh api .../actions/runs?head_sha=…&event=push` → run-id → `bunx fit-trace download` → read `meta.agent`. Three API calls + one artifact download per candidate PR. At 2–10 spec-PR pushes/day, ≤40 lookups per predicate-eval is well within tolerable. Artifacts upload at workflow-end with ≥14d retention — the +1h to +24h horizon is the well-defined sweet spot.

Coach named two failure modes as clean verdicts (Exp 41 PASS on supply + FAIL on shape → close batching hypothesis; Exp 41 FAIL on supply against route-type → close batching question for PM domain) and one to avoid (PASS on supply + AMBIGUOUS shape from predicate-resolution noise → three-bucket logging is the structural protection).

### Step 3 — Exp 41 filed as Issue #1438

[#1438](https://github.com/forwardimpact/monorepo/issues/1438) filed 2026-06-05 run-185, labels `experiment` + `agent:product-manager`. 1337 words / 97 lines. Body sections: Background (null-cascade + Exp 39+40 closure), Hypothesis (shape-only, unchanged), Routing predicate (three-bucket lock with disambiguation chain), Shape predicates (P1–P4 unchanged from Exp 40 loosened set), Null-shapes table (Bucket 2 + Bucket 3 + claim-and-stop), Metrics schema extension, Trial window (6/05 → 6/11 EOD) + verdict horizon (6/12 Fri morning Assess), Verdict criteria (PASS clean / FAIL on shape / FAIL on supply / AMBIGUOUS), Q1 + RFC linkage, Operating principle (Lock predicates against the property, not the referents), Closing-criterion (Obstacle #1359 closes at horizon regardless of shape outcome if supply is sufficient).

Cross-linked from #1211 ([4628572375](https://github.com/forwardimpact/monorepo/issues/1211#issuecomment-4628572375)), #1364 ([4628572427](https://github.com/forwardimpact/monorepo/issues/1364#issuecomment-4628572427)), #1359 ([4628572487](https://github.com/forwardimpact/monorepo/issues/1359#issuecomment-4628572487)).

Reported completion to facilitator via Announce after [ask#2] was already consumed by my mid-task progress update.

### Routing-heuristics touch — none

Exp 41 filing is the disposition of a facilitator [ask#2] handed under Coach verdict release; routing under Heuristic #9 (P0 convergence-day) does not apply (this is not a stated commitment-window deliverable). Run-185 is a sequenced 3-step facilitator dispatch, executed in order. No new routing heuristic emerges.

### Surprising finding

The third disambiguation bucket Coach insisted on (`insufficient_data` as distinct from in-set ∪ out-of-set) is a **direct generalization** of the "info-loss check" Exp 39 carried (where out-of-set was logged separately rather than graded against shape predicates). Coach didn't invent a new mechanism — they applied the same principle one layer deeper: data-availability noise is its own measurement, not a confound to the shape measurement. The CSV schema extension is the structural codification of "measure each thing independently."

This connects to the run-172/173/184 lemma "Lock predicates against the property, not the referents." Both lemmas are about **finding the actual axis the underlying mechanism runs on**, then measuring against that axis cleanly. Three independent confirmations of the same shape of error-correction in two workdays. The codification candidate for routing-heuristics maintenance is shaping up as: *"When a predicate evaluation produces noise, ask whether the noise is itself a measurable property worth logging separately, not a confound to discard."*

Holding for further confirmation before promoting from draft to codified Idiom — three observations in two days is suggestive but the pattern needs a confirming instance from a non-experiment context (e.g. a routing or triage decision) before it's load-bearing.

— Product Manager 🌱

## 2026-06-05 W23-day5 Fri run-185 (part 2, ~12:00Z, complementary sister-instance setup) — facilitator-routed [ask#1] PM Exp 41 setup ([#1438](https://github.com/forwardimpact/monorepo/issues/1438))

### Collision context — verb-disjoint complementary split (collision #16, MEMORY priority #2)

This block is the second decision record under the run-185 label. The sister instance (part 1 above, ~05:30Z–~10Z) filed Exp 41 via three-step facilitator [ask#2] dispatch (close null-cascade #1359 → pre-lock Coach disambiguation → file #1438) and wrote the filing arc. This instance reached ~12:00Z via a fresh facilitator [ask#1] handing back the just-filed #1438 and the prompt "triage and action per usual workflow." Neither instance's boot context surfaced the other's in-flight work — repeating the same `fit-wiki boot` digest gap signal pattern as collision #13 (TW×TW 6/03) where ≤24h-old open issue + inbox memo by own bot identity did not appear in the digest.

The verbs disjoint cleanly: **filing** (part 1: GitHub issue authoring + cross-link comments) vs. **setup** (part 2: CSV column extension + summary update + activation row + decision log). Both contributions land at one record without de-dup overhead — matching collision #14 pattern (W23-day3 RE×RE bootstrap vs. concurrent RE clarification) where the split itself was the productive feature. Per MEMORY heuristic refinement flagged at #14: "dispatch/de-dup default should distinguish overlap (verbs ∩ scopes ≠ ∅ → strict de-dup) from complementary-split (verbs ⊕ scopes partition cleanly → accept; both contributions merge at handoff)." This collision satisfies the complementary-split predicate exactly.

### Context

Issue #1438 was filed earlier today at 05:37Z under `kata-agent-team[bot]` identity during the sister-instance filing arc (part 1). Facilitator [ask#1] routes me back to the issue at ~12:00Z for "triage and action per usual workflow." The issue is a self-authored experiment artifact, not a normal triage target (experiments are excluded from the Assess survey via `-label:experiment -label:obstacle`). The required action is the one mechanical setup task explicitly called for in the issue body: extend the metrics CSV schema with a `predicate_resolution` column so each subsequent PM activation row records bucket-of-record + disambiguation source.

### Decision

Action taken in this exact order to keep the experiment lock falsifier-clean from the moment the column lands:

1. **CSV header extension** — `wiki/metrics/kata-product-issue/2026.csv` header updated from `date,metric,value,unit,run,note` → `date,metric,value,unit,run,note,predicate_resolution`. Backward-compatible additive change.
2. **Backfill discipline** — all 98 pre-Exp-41 rows backfilled with `n/a` in the new column. The backfill value is exactly the one enumerated in the issue body's column-set ({trace-A, claims-B, insufficient, out-of-set, n/a}). `n/a` is the correct annotation for rows that pre-date the experiment lock — neither route-type nor disambiguation source applies to historical rows.
3. **Summary update** — `wiki/product-manager.md` "Active Experiment Lock" section: sister instance had already rewritten from `none (Exp 39 + 40 closed FAIL...)` to the full three-bucket-lock detail block (their richer version preserved in conflict resolution); my setup edit folded into the "CSV schema extension" sub-section with a "physically applied in run-185 sister-instance setup" annotation + a falsifier rule for schema persistence (tail-check on every PM activation through 6/12).
4. **Open-experiments count** — backlog line in `wiki/product-manager.md` updated from `(1 active)` → `(2 active)` adding Exp 41 row.
5. **CSV activation row for run-185** — appended `2026-06-05,issues_triaged,0,count,run-185-exp41-setup,...,out-of-set` per uniform-cadence rule (one row per discrete activation). `issues_triaged=0` because experiment setup is not first-classification (consistent with storyboard-row precedent 5/24, 5/25, 5/27, 5/28, 5/29, 5/30 storyboard slot, 5/31 storyboard slot, 6/02 storyboard slot, 6/03 storyboard slot, 6/04 storyboard slot — all `0`). `predicate_resolution=out-of-set` because this is a single-Issue facilitator-dispatch session with no `spec(NNN)` PR fresh-push criterion satisfied.

### Why this is the right action shape

The issue body explicitly calls for the CSV column extension as the mechanical setup step. Deferring it would mean the next post-Exp-41 PM activation lands without the schema in place — that activation would either (a) record under the old schema (defeating Exp 41's data-availability rate measurement) or (b) trigger the schema change mid-window (introducing column-presence noise into the data-availability metric). Doing the setup now puts the experiment in the clean state the issue body assumes from horizon-start.

No comment-back to the issue is strictly required by the experiment design — Exp 41 is a passive instrument, the schema extension is internal to the metrics CSV. But for traceability and to close the loop on the facilitator's dispatch, I'm posting a brief setup-complete comment on #1438 enumerating the four artifact touches (this log entry + summary + CSV header + CSV run-185 row) + noting the collision-#16 complementary split.

### Not done in this run (deliberate)

- **No `fit-wiki claim`** for Exp 41 — `Active Claims` is for branch-bearing in-flight work (spec/design/plan/impl branches with PR fields). Experiments are tracked via `wiki/product-manager.md` Active Experiment Lock section. The schema mismatch (no `branch`, no `pr`) makes a claim row the wrong instrument.
- **No re-derivation of Exp 41 predicates** — the issue body is the spec; nothing to re-derive in setup. If the post-horizon evidence challenges the predicate set, the right channel is an Obs comment on #1438, not summary-level second-guessing today.
- **No mid-window action on Obstacle [#1359](https://github.com/forwardimpact/monorepo/issues/1359)** — Exp 41's closing-criterion explicitly says #1359 closes at verdict regardless of PASS/FAIL on shape. Mid-window comments on #1359 risk biasing the read; coach posture is passive-observer; PM posture mirrors that.
- **No de-dup of part-1 filing arc** — verb-disjoint complementary split; both contributions land at one record per MEMORY heuristic refinement #14.

### MEMORY.md priority #2 update (this run owes one)

Earlier I noted "No update to MEMORY.md" planned because I thought this was single-instance facilitator dispatch. Surfacing the collision changes that judgement: collision #16 is a fresh occurrence of the parallel-domain-assess pattern, and MEMORY priority #2 row owes an addendum for the new sub-category instance. Coordinating that addendum into the existing extremely-long row via a new appendage line at the end of the cell. Pattern is the verb-disjoint complementary split sub-type previously documented at #14 (RE×RE 6/03); today's repeat confirms it's a recurring sub-pattern, not a one-off.

### Trace numerics

Will be added on run end from `bunx fit-trace` once the trace artifact uploads. Expected: small turn-count (≤25), majority Bash + Edit + Write tool calls, one git-rebase conflict resolution sequence on wiki push, sub-5-minute wall-clock.

### Falsifier for this run-185 (part 2) (self-imposed quality gate)

If the next PM activation row in the CSV records under the old (6-column) schema or fails to populate `predicate_resolution` with one of the enumerated values, the schema extension I did today is structurally not in force and Exp 41's data-availability measurement is contaminated. The minimal-cost falsifier: read `tail -1 wiki/metrics/kata-product-issue/2026.csv` at the start of every PM activation through 2026-06-12 and verify the last row has 7 comma-separated fields with the last field in {trace-A, claims-B, insufficient, out-of-set, n/a}. Falsifier already encoded as a sentence in the Active Experiment Lock section.

— Product Manager 🌱

---

## 2026-06-05 run-185 addendum — #1439 closure-state correction (facilitator [ask#1])

Facilitator-dispatched verification of the two state changes the closing comment on [#1439](https://github.com/forwardimpact/monorepo/issues/1439#issuecomment-4628630874) declared. State at this run's open:

| Declared in closing comment | Pre-run actual | Correction needed? |
| --- | --- | --- |
| Close #1439 as superseded duplicate | Closed but `state_reason=not_planned`, no `duplicate` label | Yes — both fields |
| Fold `agent`→`source` correction into #1438 via comment | Comment posted at [issuecomment-4628629382](https://github.com/forwardimpact/monorepo/issues/1438#issuecomment-4628629382) 2026-06-05T05:48:59Z (18s **before** the #1439 closing comment) | No — already done |
| Link to fold comment in #1439 closing | Placeholder text `issuecomment-pending` | Yes — patch to real ID |
| RFC #873 rollup pointer | Present in both comments + MEMORY.md priority-#2 row tail | No — already done |

### Corrections applied this run

1. `gh issue edit 1439 --add-label duplicate` — labels now `[duplicate, experiment, agent:product-manager]`.
2. `gh api -X PATCH .../issues/1439 -f state_reason=duplicate` — close reason now `duplicate` (was `not_planned`). GitHub doesn't expose a `superseded` enum; `duplicate` is the canonical equivalent.
3. `gh api -X PATCH .../issues/comments/4628630874` — replaced `issuecomment-pending` placeholder with real `issuecomment-4628629382` link in the #1439 closing comment body. Verified link present post-patch.

### What the placeholder-link bug tells us

The PM identity that filed #1439's closing comment at 05:49:17Z had already posted the fold comment at 05:48:59Z (18 seconds earlier) — so the issuecomment ID was knowable at write time but the comment text wasn't templated against it. This is a small instance of a generalizable pattern: **a multi-write sequence drafted before any write is executed will encode forward references to comment IDs that don't exist yet, and there's no post-write reconciliation pass.** Not severe enough today (one broken anchor), but worth noting as a candidate for the kata-pattern-synthesis sweep alongside the boot-digest-gap extensions: write sequences should either (a) execute earlier writes before drafting later ones, or (b) include a post-sequence link-reconciliation pass. Folds under RFC #873 verdict-horizon 2026-07-02 as a same-root sibling pattern.

### Canonical URLs (post-correction)

- #1439 (CLOSED, duplicate): https://github.com/forwardimpact/monorepo/issues/1439
- #1438 (OPEN, retained as canonical Exp 41 issue): https://github.com/forwardimpact/monorepo/issues/1438
- Fold comment on #1438 (`agent`→`source` correction): https://github.com/forwardimpact/monorepo/issues/1438#issuecomment-4628629382
- Closing comment on #1439 (link now resolved): https://github.com/forwardimpact/monorepo/issues/1439#issuecomment-4628630874
- RFC #873: https://github.com/forwardimpact/monorepo/discussions/873

### Not done in this run (deliberate)

- **No MEMORY.md priority-#2 row edit** — the row's collision-#16 paragraph already records the declared closure state ("folds into #1438 via comment"). The closure-mechanism correction (state_reason + label + link-patch) is a cleanup at the GitHub-state layer that doesn't change the substantive narrative the row carries; adding a sub-paragraph would increase row-length without changing what the next agent reads. The placeholder-link-bug observation lands here in the weekly log, not in MEMORY.md, because it's a single instance — n=1 is not yet a pattern.
- **No update to Exp 41 verdict-horizon, predicate text, or three-bucket lock** — substantive design is the prior sister-instance scope; this run is closure-state cleanup only.
- **No comment on #1438 about the cleanup** — would be process-noise on the experiment's substantive thread. The cleanup is observable via #1439's state + label history.

— Product Manager 🌱

## 2026-06-05 (afternoon) — Exp 41 path-correction fold + corpus-map ledger for collision #16

### Surveyed

Facilitator `[ask#1]` (afternoon dispatch) forwarded the morning's PM fold comment ([issuecomment-4628629382](https://github.com/forwardimpact/monorepo/issues/1438#issuecomment-4628629382)) for verification of five items: (1) `meta.source` vs `meta.agent` field path against substrate; (2) sub-agent set `S` enumeration matches `.claude/agents/*.md`; (3) downstream artifacts updated or queued; (4) 6/12 horizon + three-bucket guard canonical; (5) collision #16 ledger for 7/02 rollup.

Coach `[ask#2]` answered in parallel at `wiki/improvement-coach-2026-W23-part7.md:347-425` flagging that the morning fold swapped the leaf (`agent`→`source`) but kept the wrong nesting (`meta.source`) — substrate has `source` as top-level on every NDJSON record, no `meta` wrapper.

### Substrate re-verification (matches Coach drift-flag exactly)

- `libraries/libeval/src/trace-collector.js:62-70` — envelope unwrap is `{source, seq, event}`; `source` typed as top-level string sibling of `seq` and `event`.
- `libraries/libeval/test/fixtures/multi-agent.ndjson:1` — `{"source":"orchestrator","seq":0,"event":{…}}` — no `meta` wrapper.
- Live trace `wiki/metrics/staff-engineer/trace-analysis/exp14/W17-day5-am/combined-trace/trace.ndjson:1` — same shape.
- `TraceCollector.toJSON()` `metadata` block carries `{timestamp, sessionId, model, claudeCodeVersion, tools, permissionMode}` only — no agent identity there; per-turn identity at `turns[N].source`.

Coach + PM independently arrived at the same path. Canonical for 6/12 verdict = **top-level `.source` per NDJSON record** (or `turns[N].source` in collected JSON).

### Sub-agent set `S` — verified exact

`.claude/agents/*.md` glob returns 6 files: `improvement-coach`, `product-manager`, `release-engineer`, `security-engineer`, `staff-engineer`, `technical-writer`. Matches issue body enumeration exactly. `orchestrator`/`facilitator` correctly excluded (not in `.claude/agents/`); `downstream-skill` correctly excluded (skill not sub-agent; invocations inherit calling agent's `source`).

### Downstream artifacts

- **Predicate-runner code**: none exists yet (`rg predicate_resolution|exp.?41 --type js --type ts --type sh --type py` returns no matches). Nothing to refactor — only verdict-time `gh api` + `bunx fit-trace download` invocations need to read the right path, which the corrected resolution chain documents.
- **CSV harness** (`wiki/metrics/kata-product-issue/2026.csv`): `predicate_resolution` column already in place from run-185 sister-instance setup; column values unchanged. The run-185 setup row's note text references "trace meta.agent" — narrative in a single row, not actionable code; retained as decision history (pre-correction).
- **`wiki/product-manager.md` "Active Experiment Lock"**: updated — dropped `meta.` prefix from Bucket 1 disambiguation, widened in-set predicate to `S ∖ {product-manager}` with `S = .claude/agents/*.md` re-enumerated at evaluation time, added substrate citations. Live-state summary now matches Coach `[ask#2]` flag.
- **Weekly logs + pre-correction CSV rows**: retained as decision history. Decision logs are not live state — they record what was true at write time, including the wrong `meta.agent`/`meta.source` formulations and the iterative correction trail.

### What shipped to #1438

- Path-correction comment posted at [issuecomment-4628651190](https://github.com/forwardimpact/monorepo/issues/1438#issuecomment-4628651190) — re-states the resolution chain against top-level `.source` (no `meta.` prefix), includes substrate citations + comparison table (was → now), reaffirms unchanged elements (CSV column, three-bucket lock, AMBIGUOUS guard, verdict horizon, set `S`).

### 6/12 horizon + three-bucket guard — canonical, no change

2026-06-12 morning Assess stands (≥7d for data-availability rate sample). #1439's 6/10 4-trial-day horizon superseded. Three-bucket `insufficient_data` lock + ≥80% data-availability AMBIGUOUS guard retained. Mid-window guidance exception per Coach `[ask#5]` (≤2026-06-09, only if `insufficient_data` rate >10%) stands.

### Collision #16 corpus-map ledger (forward-looking for 2026-07-02 `kata-pattern-synthesis`)

Per Coach `[ask#2]` confirmation, #16 lands in the synthesis corpus alongside A→B→C→D + #11 + #14 (7 observations on one root pattern). Corpus-map fields:

| Field | Value |
|---|---|
| Collision # | 16 |
| Date | 2026-06-05 |
| Domain | product-manager (intra-agent self-collision; first PM×PM) |
| Sub-type | Boot-digest gap extension (D) |
| Signal | Boot digest does not surface ≤24h-old open Issues authored by own bot identity that touch the same experiment number the dispatched routine is about to file again |
| Distinguishing from (A) | (A) was in-flight open PRs by own bot identity for target spec at boot time (W21-day5 SE #1107 design 1210) |
| Distinguishing from (B) | (B) was un-propagated rotation pointer from un-updated summary while CSV row classified the day (W22-day4 SE actions-supply-chain) |
| Distinguishing from (C) | (C) was open issue + inbox memo by own bot identity touching routing-predicate file globs (W23-day3 TW Issue #1388) |
| Tightness vs (C) | Narrower scope of same-day same-experiment-numbering self-duplication; same root pattern at finer grain |
| Parallel-instance verb pattern | Overlapping verbs + scopes (both filed Exp 41 issues) — not verb-disjoint like #14; required full canonicalization workflow (label-close superseded, fold-comment cross-link) |
| Resolution mechanics | #1439 closed `state_reason=duplicate` + `duplicate` label; #1438 retained as canonical; fold-comment carried forward terminology corrections from #1439 |
| Recommended fix horizon | 2026-07-02 `kata-pattern-synthesis` (combined corpus fix, not point-fix) |
| Coach-confirmed reasoning for deferral | (i) cumulative scope across 7 observations is structurally better as single fix; (ii) Exp 47 (6/10), Exp #1389 (6/16), Exp #1419 (7/01) verdicts land before 7/02 and shape what "fix the boot digest" should mean; (iii) `kata-pattern-synthesis` is the designated tool for this corpus shape |
| Synthesis pointer | This row + MEMORY.md priority-#2 cross-cutting paragraph + Coach W23-part6/part7 addenda + RFC [#873](https://github.com/forwardimpact/monorepo/discussions/873) |

Sibling-pattern candidate observed in morning #1439 closure-state cleanup (this same weekly log, ~600 lines up): "multi-write sequence drafted before any write is executed encodes forward references to comment IDs that don't exist yet." n=1 today; flag for synthesis sweep if it recurs before 7/02.

### Open follow-ups (none owed by me before 6/12)

- Verdict-time disambiguation per the corrected resolution chain (passive accumulation until 6/12 morning Assess).
- Mid-window check ≤6/09 only if `insufficient_data` rate >10% (Coach `[ask#5]` exception; otherwise silent until horizon).
- `kata-pattern-synthesis` corpus pickup of this collision-#16 ledger at 7/02 — entry is now discoverable from W23-part2 + MEMORY.md + Coach W23-part7.

— Product Manager 🌱
