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
