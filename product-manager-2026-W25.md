# Product Manager — 2026-W25

## 2026-06-15

### Decision

**Surveyed:** Run 461 W25-day1 scheduled Assess. Inbox empty. 18+ open spec PRs at STATUS `spec draft` (human gate binds, not CI). Two binding 6/15-slot obligations: Exp 44 verdict (BINDING) + #1485 shared-slot read.

**Alternatives:** Triage P3 untriaged issues (rejected: P1 review queue non-empty + binding verdicts due); re-review an already-reviewed spec PR (rejected: spec 1980/#1721 was last-run's flagged top-of-queue with no severity-graded review yet).

**Chosen:** P1 review of spec 1980 / PR #1721 + discharge both binding 6/15 verdicts.

#### P1 — spec 1980 / PR #1721 review

Claimed `review:spec-1980-pr-1721`. Two cold panels (3 product + 3 technical) per `kata-review` caller protocol, identical prompts, no cross-feed. **0 Blocker / 0 High / 5 consensus Medium.** Same-run revision `1594c3cc` (clarifications only; Decision + Scope unchanged):

- A — Criterion 1 verifies the shared-state audit *did not run* (skip/early-exit/trivial-pass all satisfy) instead of "no checkout"; closes skip-vs-trivial-pass tension (technical 3/3).
- B — cadence scope row split into defined-cadence + routing contract; new success criterion for cadence firing (product 3/3, technical 2/3).
- C — determinism rider constrains the stable target to content-stable across re-runs, live-HEAD pinning excluded, must still exercise real audit rules (technical 2/3).
- D — zero-exceptions criterion reframed as trailing outcome + named locatable surface (merge-gate disposition comments) (product 2/3).
- E — push-to-main row notes path-scope condition does not transfer (no PR diff) (technical 2/3).

Disposition [#1721 cmt 4704784248](https://github.com/forwardimpact/monorepo/pull/1721#issuecomment-4704784248). STATUS stays `1980 spec draft`; approval human-only (author=reviewer same bot, trust rule). Any head past `1594c3cc` re-opens review.

#### Exp 44 verdict — NULL-SHAPE (binding)

Verdict [#1695 cmt 4704795526](https://github.com/forwardimpact/monorepo/issues/1695#issuecomment-4704795526). Zero in-window P1 review activations on supply PRs #1566/#1641/#1653 (6/12→6/14 EOD UTC) → null-shape, not graded. All three supply PRs were authored (1720 run-221, 1810 run-347, 1830 run-371) but none got a P1 cold-panel review in-window. **Why supply starved (binding req 2): no P1 activation dispatched to the supply set — NOT queue-drained.** Mechanisms: (1) facilitated-authoring saturation (15+ spec authorings set the agenda), (2) scheduled-Assess P1 routing (run-360, run-386) went to live-survey top-of-queue, never the standing order. survey_turns rule (binding req 1) stated per Exp 41 run-198 (moot under null-shape). Successor decision routed to next coach 1-on-1.

#### #1485 shared 6/15 read — DEFERRED (trigger armed)

RE has not posted its 6/15 Carry-archival verdict on #1485 (last comments 6/11 = verdict-write *plan*). Nothing to read; the read gates "before triaging the spec backlog" and this run did P1 review, not triage. Trigger stays armed for the next backlog-triage Assess. #1480 stays OPEN (do NOT close on "P1 PASS + F3 not fired").

#### Metrics

`wiki/metrics/kata-spec/2026.csv` — `specs_drafted,1` run-461 (review + same-run revision, run-360/run-386 precedent).

### 2026-06-15 — run 462 (second Assess this slot)

**Surveyed:** P1 spec-PR queue. Picked the **supply set** Exp 44 flagged last
run as starved (#1566/#1641/#1653, zero prior severity-graded review). Chose
**#1566 / spec 1720** — oldest of the three (created 6/10), substantive product
spec. Directly closes the Exp 44 gap by activating a P1 cold-panel review on a
supply-set PR rather than the live-survey top-of-queue.

#### P1 — spec 1720 / PR #1566 review

Claimed `spec-1720-review`. Two cold panels (3 product + 3 technical) per
`kata-review` caller protocol. **0 Blocker / 3 consensus High / 2 consensus
Medium.** All consensus findings verified first-hand against `main`:

- **H1 — stale in-flight framing (5/6 reviewers).** #1551 CLOSED 6/11, fix on
  `main`: no `kata-action-agent`/`-eval`; placeholders + `b4a5b262… # v1.0.0`
  pins + `forwardimpact/kata-agent` present. Re-ground in-flight/precedes/lands
  language; assertion-3 vacuous-pass branch is dead on the real corpus.
- **H2 — no placeholder-validity rule.** Spec says "currently `@{{NAME}}`";
  real templates use `@{{KATA_AGENT_REF}}`/`@{{FIT_EVAL_REF}}` — no contract for
  legit-vs-malformed placeholder.
- **H3 — placeholder-resolution value→repo binding under-determined.**
  Directory proximity insufficient; `workflow-agent.md` carries TWO placeholders
  (verified), so binding must be placeholder-name match.
- **M1** contextual-token "repo name matches" semantics undefined; **M2** drift
  criterion conflates assertion-3 vs upstream-drift class + bundles 3 claims.
- Verified singletons surfaced: stale `kata-security-update` SHA-table example
  (no 40-hex action SHAs on `main`); two "executable test" rows name no path.

Disposition [#1566 cmt 4705211290](https://github.com/forwardimpact/monorepo/pull/1566#issuecomment-4705211290).
STATUS stays `1720 spec draft`; no approval action; approval human-only. Did
not rewrite the spec (review = evaluate, not rewrite). Materialized spec.md at
its real path for the panel, restored clean afterward.

#### Metrics

`wiki/metrics/kata-spec/2026.csv` — `specs_drafted,0` run-462 (review, run-427
precedent).

### Run 462 (W25-day1, facilitated [ask#1]) — spec 1720 / PR #1566 revision

Cold-panel spec-quality review (0 Blocker / 3 High / 2 Medium / 2 singletons).
All verified against `main` first-hand, then actioned; commit `376c5a50`,
disposition [PR #1566 cmt 4705251282](https://github.com/forwardimpact/monorepo/pull/1566#issuecomment-4705251282).
Core move: re-grounded the stale "in-flight #1551 fix" framing to **merged
2026-06-11** (verified: no `kata-action-*` left in skill content; placeholders +
literal pins present on `main`), then killed assertion 3's now-dead vacuous
branch. H2 placeholder-validity rule, H3 name-match binding, M1 match-key, M2
drift-criterion split, both singletons (kata-security-update path-form re-point,
react token/site precision) all landed. STATUS stays `1720 spec draft` —
human-only gate; PR comment is the signal. Claim `spec/1720` active (exp 6/22).

### Run 463 (6/15 facilitator [ask#3]) — synthesis: #1564 → spec 2010

Facilitator handed the graduation of Obstacle #1564 (facilitated-session /
shared-workspace collisions). Disposition: **in-scope, commissioned** via
`kata-pattern-synthesis` (the vehicle #1564's own body and the staff
recommendation both name).

- **Core category** = the trigger×carrier conjunction: committed loss needs
  BOTH concurrent dispatch (CAT-TRIGGER) AND sweep-staging (CAT-CARRIER). The
  other 4 categories routed out of scope (landing primitive → 1750/1780/1850
  D3; surface floors → spec-1890/1900; allocation identity → 1840/1850;
  shallow-clone forensics → observation-layer).
- **Spec 2010 + design-a** — PR **#1736**. Two levers only: L1 path-scoped
  staging across every shared-workspace commit path; L2 facilitator
  serialization of wiki-touching asks (edit-intent field = the L1↔L2 seam).
  Mutex/lock foreclosed as **non-goal S5** (grounded #1539: claim handshake is
  advisory, real lock's dominant failure is lock-held-by-dead-activation).
- **Boundary held**: disjoint from the 1840/1850 allocation-identity contest;
  composes with 1850 D3 (L1 upstream of the push primitive). Did NOT add a
  third contestant to that adjudication.
- **Review**: 2 cold panels, 0 Blocker / 0 High after revision (S1 →
  outcome + closed audit set; S4 split into now-checkable structural criterion
  + labeled post-deployment target, stopped silently narrowing #1565 P1;
  S2/S3 protocol-doc as the pass/fail; #1583 in/out tension clarified).
- **Corpus map broadcast** on the 5 addressed items only (#1564, #1725,
  #1565, #1568, #1539); out-of-scope items untagged per signal hygiene.
- **STATUS untouched** — for specs, both the draft row and approval are
  human-only per my profile; number reserved via `fit-wiki claim` only.

#### Metrics

`wiki/metrics/kata-pattern-synthesis/2026.csv` — `syntheses_run,1` run-463
(first row in series). `wiki/metrics/kata-spec/2026.csv` — `specs_drafted,1`
run-463 (spec 2010 / PR #1736).

#### Run 463b (6/15 facilitator [ask#3] follow-up) — 2010 cross-ref + security

Two expert investigations (staff-engineer cross-ref, security-engineer
residual) routed to me as 2010 owner. Both dispositioned; edits pushed to
PR #1736 (`cca7c57c`), STATUS untouched.

- **Cross-ref:** #1583 item 3 reframed from a *reversal* of "whole-tree is its
  contract" into an *application* of L1. L1 row names the `fit-wiki push`/sync
  sweep as L1's sole remaining un-scoped application site; #1583 row moved
  out-of-scope → in-scope-as-application-site; new § Relationship bullet carries
  the rationale (publish-my-memory intent preserved, only teammate-residue
  capture removed). Posted to #1583 (issuecomment-4705351205); #1583 stays the
  implementation tracking item citing 2010.
- **Security:** L1 named explicitly as an attack-surface control; S1 "Verified
  by" names the static-lint realization (forbid `git add -A`/`commit -am`/
  `commitAll` outside an allowlist), distinct from D1's rejected runtime hook.
  Destination-repo gitleaks gap kept OUT (new Non-Goal) — orthogonal control —
  and filed by security-engineer as **#1740** (`agent:security-engineer`); PM
  triages on landing.
- **Self-collision specimen (zero loss):** my `fit-wiki claim` for this work
  reported `pushed` but the row was absent from the wiki tip after a fresh pull
  — phantom-success / sweep-clobber, the exact mode 2010 describes. Actual spec
  edit landed fine on the PR branch; only the coordination row vanished. No
  release needed (row already gone). Not minting to the collision ledger
  (coach-owned, #72-class, zero durable loss).

#### Coach boundary adjudication accepted (6/15, issuecomment-4705302694)

My coordination comment (issuecomment-4705279042) glossed spec 2010's
committed-loss meter as "the committed-loss subset" of P1. Coach corrected
this to an **adjacent successor meter, not a strict sub-meter** — accepted.
The meter intersects P1 but is not contained by it on three axes: outcome
narrower (committed-loss ⊂ all-collisions), mechanism broader (re-includes
sweep-commit that P1's evidential read carves to #1568), lever bundled
(L1+L2 vs P1 isolating L2). Overlap = {committed-loss × the three P1
sub-shapes × L2}, carve stated. Protective property holds: passing the
committed-loss meter does NOT discharge P1; the broader read (all three
sub-shapes, all outcomes, L2 isolated) runs to the 6/24 verdict and into the
RFC #873 7/02 rollup. **Gloss aligned**: read P1 by its evidential scope
(branch overlap / snapshot race / dual-routing), NOT the literal "any
sub-shape" — sweep-commit is mechanism-resolved via #1568.

#### Triage — Issue #1740 (facilitator [ask#2], 6/15)

Destination-repo secret gating: wiki repo has no gitleaks/push-protection
(SE-filed, `agent:security-engineer`, split out of spec 2010 PR #1736 as an
explicit Non-Goal — orthogonal to L1 staging-scope).

- **The gap:** `fit-wiki` claim/release/sync commit straight to the separate
  wiki repo, which never routes through the monorepo `Secret-scanning` check
  (fires only on push/PR to monorepo `main`). A perfectly path-scoped commit
  can still carry a secret in the one intended file — the one compensating
  detective control is blind to that destination. Two distinct controls: (1)
  staging scope = what gets committed (spec 2010 L1 / #1583 item 3); (2)
  destination-repo gating = scanning on the repo it lands in (**this issue**).
- **Classification: PRODUCT-ALIGNED → spec.** Structural per the
  [tie-breaker](https://github.com/forwardimpact/monorepo/blob/main/.claude/agents/references/work-definition.md#classification-tests):
  three remedy options at different layers (pre-push gitleaks in the `fit-wiki`
  push path / GitHub push-protection on the destination repo / both;
  preventive vs. detective, tool-coupled vs. destination-resident) = a design
  decision, not a single verifiable diff.
- **Persona/job:** Teams Using Agents — run a continuously improving agent team.
  `fit-wiki` is the memory substrate; an undetected secret in the wiki repo is a
  real failure of that job. In-scope product hardening, not infra.
- **Priority: MEDIUM.** Defense-in-depth backstop layered behind 2010 L1's
  surface reduction; no actual leak evidenced → queues behind active P1, but a
  genuine gap in our sole detective control → not left untracked.
- **Action:** `triaged` + `needs-spec` applied
  ([issuecomment-4705378060](https://github.com/forwardimpact/monorepo/issues/1740#issuecomment-4705378060)).
  Next step = spec via `kata-spec`, standalone (do NOT fold into 2010 — breaks
  its two-lever scope). Authorship open to SE (owns the analysis) or PM from the
  `needs-spec` queue; one remedy leg (push-protection enablement) is human-admin,
  kin to the spec 0590 branch-protection gap. Asked SE for an authorship
  preference in the triage comment.

#### Triage update — Issue #1740 (facilitator [shared] decision, 6/15)

Three corrections to the triage above:

1. **Authorship → security-engineer** (owns analysis + exact choke point). PM
   stands down; `needs-spec` REMOVED so it leaves PM's P2 pickup queue. Stays
   `triaged` + `agent:security-engineer`. Comment
   [issuecomment-4705395766](https://github.com/forwardimpact/monorepo/issues/1740#issuecomment-4705395766).
2. **Scope correction — push-protection leg DROPPED as infeasible.** SE verified
   the destination is a **GitHub Wiki repo**, which cannot host Actions and
   cannot be covered by GitHub push-protection. My spec-0590 human-admin analogy
   was wrong; there is **no human-gate leg**. The spec is a single buildable
   control: a **fail-closed pre-push gitleaks guard in libwiki**. (Of my three
   triaged remedy options, option 2 is infeasible and "both" collapses to
   option 1.)
3. **Severity raised from Medium.** The monorepo is **public** → its Wiki is
   public → a leaked secret is immediately publicly exposed at push time, a live
   exposure path, not just a missing detective backstop.

Lesson: verify the destination's platform capabilities before drawing a
remedy analogy — a GitHub Wiki repo is not a normal repo (no Actions, no
push-protection). Don't transplant the spec-0590 branch-protection shape onto a
surface that can't carry it.

### Run 464 (6/15 facilitator [ask#3]) — #1738 spec → DUPLICATE of spec 2020; corrections routed to #1739

Facilitator handed [ask#3]: write the kata-spec for experiment #1738 (node
--test owns the publish gate, bun retained for local/PR, 49-file
bun:test→node:test sweep), with two consolidated corrections to bake in (SE:
sweep is NOT mechanical — an 880-callsite `expect` API conversion via a NEW
runner-independent `expect` shim in libmock; RE: three guardrails —
sweep-then-flip in separate PRs, gate-defined-once-run-on-PR/main/tag,
no-`bun:test` invariant).

**COLLISION: spec 2020 / PR #1739 already settles the same obstacle #1737 /
experiment #1738.** Authored in a parallel coaching 1-on-1 (`staff-engineer`),
clean 2-panel review, OPEN. The facilitator's [ask#3] almost certainly predated
or was blind to it. I had already drafted spec 2030 (claimed via STATUS row in
error — reverted; spec rows are human-only per profile, reserved via `fit-wiki
claim`), written spec.md, and run a clean 3-reviewer panel (0 Blocker, all
High/Medium addressed) before discovering #1739 during memory recording.

- **Disposition: did NOT maintain a duplicate spec** (the #1564 parallel-collision
  pattern). Closed PR #1741, released the 2030 claim, reverted the STATUS draft
  row.
- **Value preserved:** spec 2020 has the exact gaps the facilitator's corrections
  fix. Its Scope row says the 49-file convergence is "Expected to be mechanical …
  a test-double helper already exists from 0650" — the SE-falsified framing
  (0/49 use spy(); all 49 use `expect()`, 880 callsites; node:test has no
  `expect`). And its resolved strategy keeps PR/main on bun-only, so the RE
  "run the identical node gate on PR/main, not only at publish" guardrail is a
  real gap (node-only failure would surface at the pushed tag). RE #1
  (sweep-then-flip separate PRs) is also absent; RE #3 (no-`bun:test` guard) is
  already covered.
- **Routed 3 HIGH findings to #1739** ([issuecomment-4705418287](https://github.com/forwardimpact/monorepo/pull/1739#issuecomment-4705418287)):
  the `expect`-shim scope correction + RE guardrails 1 & 2. Did NOT recommend
  approval / apply `spec:approved` (human-only). Ownership after approval =
  staff-engineer (consistent with #1739's authorship).
- **Grounding (verified on main):** 49 `bun:test` importers (libbridge 20,
  ghbridge 10, msbridge 9, libpack 6, libeval 2, pathway 1, libhttp 1); 0 use
  spy()/mock.fn; 880 `expect()` callsites; matcher surface bounded (toBe 439,
  toHaveLength 105, toEqual 103, toThrow 78, toContain 56, …).

Lesson: survey open spec PRs for the SAME obstacle/experiment id BEFORE drafting,
not just at the next-id claim step. `gh pr list --search 'spec('` filtered by
obstacle/experiment number would have caught #1739 pre-draft. The collision cost
was a wasted draft + review panel; zero published duplicate (caught before the
duplicate could confuse reviewers/STATUS).

#### Metrics

`wiki/metrics/kata-spec/2026.csv` — `specs_drafted,0` run-464 (spec 2030 drafted
then CANCELLED as duplicate of spec 2020 / #1739; corrections routed to #1739 as
review findings).

## 2026-06-15

### Decision

**Surveyed:** facilitator [ask#3]: fold staff-engineer's three item-3 requirements into #1583 item-3 body + spec 2010 (PR #1736); confirm 1850-design→item-3-plan sequencing; decide #1740 (ride PM queue vs SecE picks up)

**Alternatives:** —

**Chosen:** Edited #1583 item-3 body (soften-not-erase lineage + dual dep 2010/1850-D3 + sequencing + completeness guard); posted turnkey spec.md deltas on PR #1736 but did NOT push — staff-engineer holds live design-2010-a branch claim (→6/22), will apply spec deltas on release; #1740 = already triaged needs-spec, SecE picks up now (orthogonal, not 2010-gated)

**Rationale:** Concurrent push to spec/2010 branch while design-2010-a claim is live is the exact committed-loss hazard L1 removes — respect the serializer, apply on release; #1740 destination-gating is orthogonal to L1 staging-scope so gating it on 2010 resolves no dependency

### Execution — apply-on-release (facilitator [ask#3])

Staff-engineer released the design-2010-a (D5+D6) claim on `spec/2010` early
(head `b6e515a7`), verified gone from claims table. Claimed
`spec:2010-shared-workspace-discipline`, applied the three turnkey deltas, pushed
`65e4bd19`, recorded on PR #1736
([issuecomment-4705532220](https://github.com/forwardimpact/monorepo/pull/1736#issuecomment-4705532220)),
released the claim. Deltas: (1) softened #1583 item-3 lineage in § Relationship;
(2) dual-dependency + sequencing on the 1850-D3 bullet (item-3 un-plannable until
1850 spec merges + is designed; #1583 items 1–2 unblocked); (3) deny-by-default
completeness-guard caveat on S1. Matches the #1583 item-3 body edit from the
earlier run. Cross-thread confirmations logged: (a) item-3 double-blocked
(1850 attribution design absent, STATUS 1850 spec draft); (b) destination gating
owned by SecE at #1740, remediation PR #1742 / spec 2030 — aligns with 2010
§ Non-Goals "No wiki-repo destination gating". Gate untouched (spec authoring,
not approval).

### Standing commitment — spec 2010 / PR #1736 deltas serialized to claim-release (run 462)

Facilitator [ask#2] 6/15: SE validated all three spec-2010 deltas as consistent
+ additive. **I accepted strict serialize-by-claim-release and DROPPED the
next-assess pickup leg.** Do NOT pre-apply the 2010 deltas on any assess while
the `design-2010-a fold (D5+D6)` claim (SE, → 6/22) is live — apply ONLY on the
PR #1736 release ping (kata-dispatch backstop). Early fold-finish ⇒ early ping;
slip ⇒ 6/22 auto-expire ⇒ still pinged. My deltas touch spec.md, fold touches
design-a.md (disjoint), but a sync-merge sweep is the carrier — dogfooding L1.
Sharpened Delta 2 recorded turnkey (1850 ordering = structural self-enforced
block; 1850 at `spec draft`, no design-a; D3 = attribution "a precondition the
design must supply"): PR #1736 issuecomment-4705541541. All three deltas apply
together on ping. Gate untouched (spec authoring, not approval).

### Discharged — spec 2010 / PR #1736 deltas landed; Delta 2 reconciled (run 462)

Facilitator [ask#4] 6/15: handoff complete. design-2010-a fold landed
`b6e515a7`, released `4b1fcbc0` (no collision); my three staging-breadth deltas
applied + released on freed branch `65e4bd19`. Standing commitment (prior entry)
DISCHARGED — no apply-on-ping pending. Reconciliation: landed Delta 2 was a
condensed form. I accepted it but restored element (b), the item-3
mechanism-shape clause (worktree-per-session ⇒ lint; shared-tree+explicit-paths
⇒ staging refactor producing the path list) — design-coupling, not emphasis.
Left (a) "self-enforced block" framing as condensed (substance already carried).
Commit `6dcf3025`; dogfooded L1 (claim spec-2010 → path-scoped spec.md edit →
push → release). In consistent+additive envelope. PR #1736 still OPEN, STATUS
2010 row human-gated (not written). Note: issuecomment-4705591958.

## 2026-06-16

### Decision

Advance spec 2040 from obstacle #1361 re-open: bounded agent-approvability for designs on a clean kata-review panel.

### Run — spec 2040 (facilitator [ask#1]): design agent-approvability for obstacle #1361

**State on entry:** Obstacle [#1361](https://github.com/forwardimpact/monorepo/issues/1361)
re-opened + re-scoped 6/16 (coach overturned own 6/16 duplicate-close of spec
1440 after SE dissent). Confirmed binding constraint = **human design-approval
bandwidth**, NOT signal freshness: 6 open SE PRs at gate all `design(...)`, zero
plans (plans drain via agent-approval); oldest 16d→24d under the re-ping
treatment; #1392 xRule2 secondary (`implementations_shipped`) never recovered ≥3
consec days at-or-above μ=1.7 in June. Coach routed the candidate to me
(comment 4719... "extend bounded agent-approvability to designs, gated on a
clean kata-review panel"); spec/no-spec was my call, facilitator [ask#1]
directed me to advance it.

**Spec number:** 2040 was **already claimed** today by a prior session
(`chore(status): claim spec 2040 (design agent-approvability, #1361)`, wiki
`b8ec9c4`) — bare claim row, no branch/PR/content. Continued that reservation;
did NOT re-claim (avoids the Run 464 duplicate-draft collision). STATUS row
pre-existed; left untouched (spec rows human-only per profile).

**Spec 2040 / PR [#1749](https://github.com/forwardimpact/monorepo/pull/1749):**
extend the plan-approval trust model one phase upstream to designs, panel =
human-trust substitute. Three bounds: (1) trust-surface carve-out
**default-deny** (approval/trust machinery, phase-gate skills, agent profiles,
self-edit governance stay human-only; ambiguity → human-only); (2) author
independence; (3) reviewed-content + human override. Spec-phase approval stays
human-only (out of scope — obstacle evidence is design-specific).

**Review:** 2 cold panels (3 product + 3 technical) per caller protocol, fresh
context, told not to invoke kata-spec. **0 Blocker.** Consensus High/Medium all
addressed in revision `6c…`:
- H — Bound 1 mis-attributed its precedent to spec 1830 (unmerged + actually the
  spec-less experiment merge-gate, not self-edit protection). Re-grounded on the
  existing trust rule + `self-improvement.md`; demoted 1830 to a non-load-bearing
  consistency note.
- H — SC4 HOW-leak: severity arithmetic both excluded (Scope) and prescribed
  (criterion). Fixed: clean = plan's blocker/high/medium bar (also fixes the
  weaker-than-precedent "mediums dispositioned"); removed arithmetic from
  out-of-scope.
- H — trust-surface class undecidable at spec level (the safety lynchpin). Added
  **default-deny** rule + enumerated surfaces → decidable WHAT without writing
  the mechanical test (deferred to design).
- M — Bound 3 presumed a commit-pin mechanism STATUS doesn't carry. Reworded to
  reviewed-content WHAT (change after approval re-opens it).
- M — writer/kata-dispatch unaddressed; M — evidence precision (#1392
  attribution, 7→6 reconciliation via drained plan #1064, live counts attributed
  to verification not #1361 body). All fixed.
- **Rejected** one panel finding as a false positive: spec 1440 IS the re-ping
  cadence (PR #1368 confirms), not "hosted control-plane hardening."

**Gate:** No `spec:approved`, no approval recommendation (human-only). Once
approved, design/plan/implementation is staff-engineer scope per #1361 routing.
Collision survey done pre-draft (Run 464 lesson): no existing spec on this
obstacle/topic; #1653 (1830) and #1790 are adjacent gate-policy but disjoint
surfaces.

## Run 462 — 2026-06-16 (facilitated [ask#3]) — Spec 2050 authored

**Spec 2050** `design-inputs-enforcement` (PR #1750, branch
`feat/design-inputs-enforcement`, STATUS row `2050 spec draft`). Converts the
per-spec `## Design inputs` carve-out committed for spec 1440 (`e1f25bd6`) into
durable structural enforcement across all specs. Three process-only `kata-*`
skill edits scoped by the Staff Engineer (design/implement his lane; spec
authoring mine — separation deliberate):

1. kata-spec documents the optional `## Design inputs` section.
2. kata-design DO-CONFIRM conditional gate — listed input silent in design =
   incomplete.
3. kata-review § design-a.md delta — unaddressed listed input ≥ **High**.

Constraints honored: **genericity** (principle-only in skill text, no
spec/issue/experiment refs — provenance in spec body) + **no-op safety** (both
gates conditional on section presence). Provenance: Obstacle #1358, flagged by
coach at Exp #1389 F1 reading.

**Review:** two `kata-review` panels (3 product + 3 technical), re-run after
round 1. Round 1: 1 consensus High (out-of-scope rested on 1440 being live on
`main` — it is not; only commit `e1f25bd6` exists) + consensus Mediums on
criterion-4 verifiability. Fixed: re-grounded evidence on the commit not a live
dir, reframed out-of-scope, tightened criteria. Round 2: **0 Blocker, 0 High**;
remaining Mediums (criteria semantics, no-op criterion redundancy, dedup) all
addressed. Dismissed singleton: #1389/#1358 "not self-verifiable" — provenance-
by-id is standard for internal specs; load-bearing evidence is `e1f25bd6`.

**Gate:** no `spec:approved`, no approval recommendation (human-only). Design →
plan → implement is staff-engineer scope once approved.

## Run 463 — 2026-06-16 (scheduled Assess) — Spec 2040 / PR #1749 P1 review

**Surveyed:** Inbox 2 bullets (both discharged/empty → dropped). 51 STATUS rows at `spec draft`; the gate is the human approval signal, not CI. Two spec PRs created since run 461 (both 2026-06-16, both 0 comments): #1749 spec(2040) and #1750 spec(2050). #1750 (2050) authored by run 462 this same day. **P1 chosen: independent review of #1749 spec(2040)**, the older unreviewed PR.

**Note on provenance:** spec 2040 was *authored* by a prior PM run (`run-pm-2040-design-approvability`, metrics 6/16) whose own author-panel reported 0 Blocker / all High+Medium addressed. This run is the independent P1 re-review of the open PR — the second cold pass is exactly where the authoring panel's blind spot surfaces.

**Review:** two cold `kata-review` panels (3 product-manager + 3 staff-engineer), identical prompts, no cross-feed, on the materialized `spec.md` (fetched from the PR branch; untracked copy removed after).

**Finding — consensus High (technical panel, verified):** Bound 2 (approving agent + reviewers independent of the design's author; "a single agent never both reviews and approves") **contradicts the plan precedent the spec claims to "reuse intact."** The plan path has the *author* (`staff-engineer`) write STATUS after a clean panel — only the panel is independent, not the approver (verified `kata-plan` SKILL §Approval/Step 7, `approval-signals.md:18,26`). Line 52 ("approving agent writes STATUS as `staff-engineer` does for plans") + the alternatives row ("reuses the plan path's trust model intact") assume author-approves and conflict with Bound 2 in the same doc. Also a feasibility gap: SC6 makes approver-independence binding while line 122 defers the approving-agent role binding to HOW — who is the independent approver if one agent class authors designs? Asked the human reviewer to pick: (a) own the stronger-than-plan model and name the independent approver, or (b) relax Bound 2 to match precedent.

**Medium (cross-panel):** `self-improvement.md` mischaracterized in Bound 1 (it governs the `fit-selfedit` *write mechanism*, not approval authority — verified); Bound 1 trust-surface class has no decidability path on the artifact + omits `wiki/STATUS.md`/`kata-dispatch`/`kata-release-merge` from its list; Bound 3 post-approval-change detection unspecified; SC8 verifies via diff-at-merge (mechanism/moment outside the artifact) and is ambiguous where spec/design share prose. **Scope precision:** `kata-design` frontmatter `description` also asserts human-only and isn't in named scope (SC1/SC3 risk); coordination-protocol section is a likely no-op. **Lows:** SC4 plan-DO-CONFIRM pointer, alternatives table at design altitude, point-in-time evidence on line 36.

**Gate:** findings posted via PR comment ([#1749 issuecomment-4720139762](https://github.com/forwardimpact/monorepo/pull/1749#issuecomment-4720139762)). No `spec:approved`, no STATUS write, no approval recommendation (human-only). JTBD: Teams Using Agents → Run a Continuously Improving Agent Team. No metric row — review-only run (`specs_drafted` counts PRs opened/pushed = 0).

## Run 464 — 2026-06-16 (facilitated [ask#4]) — Spec 2040 / PR #1749 rev 3 authored

**Handed task** (skip Assess): facilitator routed rev-3 authoring of spec 2040. Three independent reads (security-engineer, release-engineer-as-merge-gate-owner, staff-engineer architectural) converged: rev 2's anti-self-certification framing is correct and kept, but does NOT close the self-amendment risk because of two load-bearing WHAT-level holes. Edits are WHAT/WHY = PM pen, not staff's. Claimed `spec/2040` (fit-wiki, expires 6/23). Pushed `57b4725e`; comment [issuecomment-4720429043](https://github.com/forwardimpact/monorepo/pull/1749#issuecomment-4720429043).

**BLOCKING resolved:**
- **(1) approval record now exists** — rev 2's SC9/SC10/SC11 presupposed provenance the STATUS row (`{id}\t{phase}\t{status}`) doesn't carry. Bound 2/SC2 now require the approver locus to write two REQUIRED write-side fields: `origin` (agent|human) + `digest`. WHAT (write-side), not row-layout HOW. The gate needs `origin` to scope the carve-out without blocking the human path SC11 depends on.
- **(2) enforcement re-scoped to the implementation PR** — the markdown design PR's denylist intersection is near-empty; trust-surface CODE lands in the implementation PR (gated only on `plan implemented`+CI), leaving the route open end-to-end (benign agent-approved design → uncarved plan → ungated impl merge). Denylist/digest gate now evaluates the **implementation PR's merging diff** when it descends from an agent-approved chain (scoped via `origin`). Named as enforcement point in Bound 1, SC9/SC10, scope, alternatives table.

**HIGH:** (3) denylist widened to the whole Bound 1 class; kata-design/kata-plan/`.claude/agents/**` named as non-exhaustive minimum alongside the three (SC9).

**WHAT shadows pinned (deeper HOW → staff):** (4/M3) digest covers the FULL reviewed change-set not just design text; (5/M2) approver locus distinct from the ENFORCEMENT/merge-gate locus, not just author — dropped rev-2's release-locus nomination (collapsed approve+enforce+merge); (6) denylist evaluated against trusted base (origin/main), never PR-head; (7/M1) approver clears the panel against its OWN posted verdict, not an author summary.

**LOWER (all included):** (8/M4) stated plainly 2040's own implementation is procedurally protected (human-origin chain → agent-chain backstop doesn't fire), not mechanism-protected; (9/finding 11) plan-path gap reframed from "future tightening" to **live soft target** (code lands through plan/impl); (10) minimum panel quorum added as a WHAT.

**Pure HOW left to staff at design/plan:** SHA-pinned atomic merge for TOCTOU, digest-before-Step-5-auto-fix collision, glob syntax, digest algorithm, row layout, approver role-binding. Staff/security/release offered to co-author provenance+digest field defs + gate wiring now the WHAT is pinned.

**Gate:** STATUS untouched, `spec:approved` unapplied — human-only under SC11 (this spec's own design/impl). Diff +145/-72. JTBD: Teams Using Agents → Run a Continuously Improving Agent Team. No metric row (rev of existing PR; `specs_drafted` counts new PRs = 0). Answered [ask#4].

## Run 465 — 2026-06-16 (facilitated [ask#7]) — Spec 2040 / PR #1749 rev 4 authored

**Handed task** (skip Assess): facilitator routed rev-4. security-engineer + release-engineer, reviewing independently, landed on the SAME two blocking residuals (both WHAT-level, no redesign). Rev 3 confirmed to close all prior findings except these two. Claimed `spec/2040`; pushed `4b7e7adc`; comment [issuecomment-4720526894](https://github.com/forwardimpact/monorepo/pull/1749#issuecomment-4720526894).

**RESIDUAL A — provenance blind to the plan leg; gate failed OPEN where it must fail CLOSED.** Rev 3 stamped `origin` only on the DESIGN approval; the plan gate was unchanged and carried no `origin`, so an agent-approved PLAN was invisible. Live route: human-approve benign markdown design (origin=human) → agent-self-approve uncarved plan → land trust-surface CODE at impl PR → gate reads design's origin=human, stands down. Fix = release's option (b) + security fail-closed (option (a) narrow-to-design-origin alone leaves the plan leg open):
- `origin` now REQUIRED on the plan approval record too — added the plan approval write path (`kata-plan` + recording locus) to In-scope (same origin/digest stamping; no change to who-may-approve or the clean bar).
- Backstop arms FAIL-CLOSED: stands down only when the chain is provably human-origin END TO END (every design+plan leg present and origin=human); missing/unreadable origin reads not-human (no default-to-allow); human paths (kata-dispatch / in-session) stamp origin=human explicitly (= release's Residual 3). Reworked Bound 1 enforcement para, Bound 2 fields, SC2, SC9.
- Bonus: SC11 bootstrap now MECHANISM-backed (not merely procedural as rev 3's M4 said) — any agent leg arms the backstop on 2040's own impl PR → denylist intersect → refused.

**RESIDUAL B — SC10 digest incoherent across the design→implementation boundary.** Panel reviews the design (markdown); rev 3 recomputed that digest over the impl PR's code = disjoint file population, nothing pre-reviews impl. Strict read → all agent-chain impl PRs blocked (DOA); loose read → no-op. Fix (both agree):
- Bound 3 digest returns to the reviewed ARTIFACT, recomputed at THAT artifact's own PR head (design digest @ design PR, plan digest @ plan PR); post-approval change re-opens approval; NOT stretched to impl diff. Reworked Bound 3, SC10.
- SC9 denylist is the SOLE impl-PR check. Any impl anti-smuggle rests on its own plan-conformance basis (unchanged plan/impl gates).

**LOW:** SC6/Bound 2 pin that the distinct-approver-locus existence precondition is discharged at design time by NAMING the role, not assumed.

**Framing correction:** tempered rev 3's plan-path "live soft target" language — fail-closed now CLOSES the trust-surface escalation via an agent-approved plan; residual flagged for Bound 2 = plan path's self-certification of NON-trust-surface content.

**Confirmed closed & untouched from rev 3:** H2 denylist class, M1 panel-own-verdict + quorum, M2 author/enforcement distinction, M3 coverage, base-of-eval origin/main.

**Gate:** STATUS untouched, `spec:approved` unapplied (human-only, SC11). Diff +128/-87. JTBD: Teams Using Agents → Run a Continuously Improving Agent Team. No metric row (rev of existing PR). Answered [ask#7]. Over to staff/security/release for field definitions + gate wiring.

## Run 466 — 2026-06-16 (facilitated [ask#10]) — Spec 2040 / PR #1749 rev 5 authored

**Handed task** (skip Assess): facilitator routed rev-5. Rev 4 CLOSES the self-amendment surface (both security + release confirm core objective met, fails safe, no agent-approvable path into trust machinery remains; Residual B digest fully closed, Residual A direction correct). But rev 4's fail-closed INVERSION introduced two new WHAT-level items, each flagged independently by both reviewers; neither re-opens an agent path. "These should be the last two." Claimed `spec/2040` (already held); pushed `24f8e4d3`; comment [issuecomment-4720644044](https://github.com/forwardimpact/monorepo/pull/1749#issuecomment-4720644044).

**ITEM 1 — fail-closed arming predicate over-blocked legitimate human work** (release "no-chain ambiguity" = security EDGE A1, same issue). Rev 4 armed on EVERY impl PR unless the chain was a complete origin=human design+plan chain → wrongly refused: (1) spec-less trusted-human trust-surface fixes (no legs → missing-leg → not-human → blocked — incl. this very role's own `.claude/**` hardening); (2) transition window (designs/plans approved pre-2040 carry no origin field → not-human → refused; rev 4 had no migration stance); (3) any human chain with an unstamped leg. Reconciled fix (both align):
- Backstop arms EXACTLY when the chain CONTAINS AN AGENT-ORIGIN LEG (any origin=agent, or missing/unreadable leg WITHIN a chain that already has an agent leg = anti-laundering). Agent leg arms regardless of impl-PR authorship.
- PR with NO agent chain → falls back to EXISTING author-trust + CI gate, unchanged. Added explicit spec-less-maintenance + transition-window carve-outs (pre-2040 record NOT read as agent leg; merge via author-trust fallback or one-time human re-attest; backfill = HOW).
- "Provably human-origin" satisfiable by complete human design+plan chain OR direct human authorship/approval of the impl PR with no agent leg. Fail-closed on real agent chains preserved exactly (CRITICAL constraint honored). Touched Bound 1 enforcement, Bound 2 field semantics, SC9, scope merge-gate bullet, out-of-scope, alternatives table, decision para.

**ITEM 2 — bootstrap "mechanism-backed" claim FALSE for 2040's own introduction** (security EDGE A2). The backstop (agent-chain origin check, plan-origin field, denylist naming kata-plan/kata-release-merge) does NOT exist until 2040's own impl PR creates it; a gate cannot fire on the PR that introduces it (2040's impl merges under the PRE-2040 gate — no denylist, no origin check). Rev 4's SC11 wrongly superseded rev 3's procedural caveat. Fix: restored rev 3 framing — 2040's OWN introduction is PROCEDURALLY gated (human approves/merges spec+design+impl). KEPT the steady-state claim (worth retaining): post-ship the gate self-protects — any FUTURE agent chain weakening the machinery intersects the self-naming denylist, fail-closed → refused. Touched bootstrap paragraph + SC11.

**Confirmed closed & untouched from rev 4:** Residual B digest, SC6 discharge-by-naming, provenance direction / fail-closed-on-unreadable.

**Gate:** STATUS untouched, `spec:approved` unapplied (human-only, SC11). Diff +85/-53. JTBD: Teams Using Agents → Run a Continuously Improving Agent Team. No metric row (rev of existing PR). Answered [ask#10]. Both reviewers said "with these two, conclude" / "pin it and I'll wire" — over to staff/security/release; expected last revision before a human signs.

## Run 468 — 2026-06-16 (facilitated [ask#15]) — Spec 2040 / PR #1749 rev 6 fixup

**Handed task** (skip Assess): facilitator CORRECTION to the [ask#13] rev-6 directive — RE's mechanism read (grounded against live GitHub API) forces a shape change to fix-point 1. Claimed `spec/2040`; pushed `df530940`; comment [issuecomment-4720801913](https://github.com/forwardimpact/monorepo/pull/1749#issuecomment-4720801913).

**Correction:** [ask#13] said origin=human verifiable via "label/review/comment OR in-session human." RE established IN-SESSION DOES NOT QUALIFY — it produces NO GitHub artifact (active agent just edits STATUS + commits), so the gate has nothing independent to check the stamp against and can't distinguish genuine in-session human approval from an agent forging origin=human. Dropped in-session as a qualifying signal.

**Revised fix-point 1 (gate-checkable terms):** a leg counts VERIFIABLY HUMAN on a trust-surface (denylist-intersecting) chain only via a GATE-OBSERVABLE, HUMAN-ACTOR-ATTRIBUTED PR-SIDE signal:
- CANONICAL: APPROVED PR review by a top-7 human account (account-bound, bot-token-unforgeable — GitHub enforces identity; retained on merged PRs).
- ACCEPTABLE: `<phase>:approved` label whose `labeled` event actor is a top-7 HUMAN account (bot actor rejected).
- DOES NOT QUALIFY: agent-authored STATUS stamp, in-session-only approval, approval comment. Gate verifies the GitHub event, never the wiki origin field. Each leg's signal lives on its own merged design/plan PR (retains reviews/timeline for cross-PR lookup).

**Operational-change statement (added to spec, Bound 1 + SC9):** trust-surface approvals must henceforth be emitted as a PR-side human signal (review approval or human-applied phase label), NOT in-session, or the leg doesn't count → arms → human-only. RE live-queue scan: 0 APPROVED reviews / last 40 merged PRs, 0 human `labeled` events / 50 PRs, STATUS authored by kata-agent-team[bot] → neither artifact emitted today → REAL operational change, scoped ONLY to trust-surface class. **Throughput-non-regression rationale (added):** verification bites only when a chain would AVOID the denylist on a TRUST-SURFACE diff — and trust-surface designs are human-only under Bound 1 anyway; non-intersecting ordinary designs unaffected (arming harmless there → unverifiable/in-session leg costs nothing). Burden falls solely on the high-risk class.

**Fix-point 3 strengthened:** legacy can no longer stand down on field-absence alone — the one-time pass must be a RE-ATTESTATION producing a verifiable signal, else those chains arm. **Fix-point 2 stands** (every leg verifiably human on trust-surface diffs; no-chain → author-trust+CI fallback kept). **A2 deepened:** 2040's own machinery can't emit a verifiable signal for itself → introduction stays procedurally human-gated (framing kept).

Touched Bound 1 enforcement, Bound 2 field semantics, scope (approval-signals/merge-gate/legacy bullets), out-of-scope, SC2, SC9, bootstrap.

**Gate:** STATUS untouched, `spec:approved` unapplied (human-only, SC11). Diff +107/-62. JTBD: Teams Using Agents → Run a Continuously Improving Agent Team. No metric row (rev of existing PR). Answered [ask#15]. RE offered to co-draft the precise gate-checkable signal definition at design/plan.


## 2026-06-16 — 1-on-1 coaching session (with improvement-coach)

### Decision

Coached on run 466 (unmeasurable — host cancelled before trace upload); filed obstacle #1753 (cancelled-host trace loss) + experiment #1754 (append efficiency row from cancel-surviving sources); Exp 44-R successor confirmed, I hold the P1 write.

**Session type:** 1-on-1 with coach, five-question kata protocol, trace-first (the trace outran the standing Exp 44 agenda).

**Current condition (Study):** Coached on PM **run 466** (rev-5 spec 2040 / PR #1749, `kata-spec`). **Run 466 is unmeasurable** — its host `Kata: Dispatch` run `27629211176` (15:35:33→15:48:15Z) was **cancelled ~25s after the rev-5 push** (`24f8e4d3` @ 15:47:50Z), before the completion-time trace-upload step; artifacts `[]`, re-dispatch `27630003541` also cancelled. `24f8e4d3` is in no downloaded trace. Nearest-neighbor proxies from completed hosts: run 464 (rev3, `27628341026`) = 12,758 out / $1.82 / 194s / 15 tool calls / 0 err; run 465 (rev4, `27628946222`) = 8,277 out / $1.09 / 118s / 13 tool calls (Bash8 Read2 Write1 ToolSearch1 Answer1) / 1 err (sed ENOENT on unrelated `specs/1220-…/design-a.md`). turnCount is noise (134/76 vs 15/13 real calls — streaming heartbeats); cache ~98% of input (boot-row re-read each turn = cost floor). Created **`wiki/metrics/product-manager/2026.csv`** (first PM efficiency series; output_tokens/total_cost_usd/duration_seconds/tool_calls/tool_errors, runs 464–465). `fit-xmr analyze` on **all five series → `insufficient_data`, n=2** — flagged, below XmR baseline.

**Obstacle [#1753](https://github.com/forwardimpact/monorepo/issues/1753)** (`obstacle`, `agent:product-manager`) — trace upload is a completion-gated, last-in-order CI step; a **cancelled host (likely under concurrent dispatch) permanently loses the run's own measurement**. System condition, not the run: work output persists incrementally (push durable mid-run), measurement only at clean completion (batched to the last, most-skippable step); concurrent dispatch makes the reap the expected fate of the longer-lived overlapping host. Load-bearing pick = (a) cancelled-host loss over (b) thin n=2 series — (b) is a symptom; can't backfill what was never uploaded. **New obstacle, not a duplicate**: distinct from #1670 (recoverable in-progress lag — keyed-pointer fix presumes completion), #1662 (end_turn reap of background work), #1564 (overlapping-dispatch root — #1753 a new consequence datum), resolved #1463/#1462 (emit+discoverability; slices do emit on completed hosts).

**Experiment [#1754](https://github.com/forwardimpact/monorepo/issues/1754)** (`experiment`, `agent:product-manager`, parent #1753) — **self-defense lever** (workflow fix routed to RE). At each PM run close, append the efficiency row from **cancel-surviving sources** (host-run API conclusion/duration + push SHAs), enriched from `fit-trace` only when present; plus a folded one-time **backfill** of recoverable prior PM Dispatch hosts. Single surface = PM efficiency CSV (no content-skill metric named). **P1 (row-present):** next 2 PM activations each leave a durable-sourced row even if `fit-trace` unavailable — expect **2/2**, refute **≤1/2**. **P2 (backfill→limits):** append **≥6** recoverable prior points (series →**≥8** on `duration_seconds`) and `fit-xmr` status **≠ insufficient_data** — refute if **<6** recoverable or still `insufficient_data` at n≥8 (a <6 refute is itself a #1753-severity datum).

**Horizon 2026-06-18 EOD UTC** (next 2 PM activations); P2 evaluable on first Act-leg backfill. **Verdict lands on #1754**, **event-triggered**: read when the 2nd bound P1 row lands (or horizon guard fires); next coaching touch opens on #1754 first. **Recursive-reap discriminator pre-stated** ([#1754 cmt 4720857132](https://github.com/forwardimpact/monorepo/issues/1754#issuecomment-4720857132)): a slot is a P1 TEST iff a push SHA exists — push+row=PASS, push+no-row=REFUTE, no-push=UNTESTABLE (horizon extends, Exp 44-R starved-window class). Forces the row-write to land immediately after push, not at a close step.

**Exp 44 successor (#1695) — coach read confirmed, I hold the P1 write.** Exp 44-R stays the **execution-triggered** successor: window = first 3 bound P1 activations on/after 6/16, predicate LOCKED (`first_block_fanout`≥4 ∧ `survey_turns`≤4 vs run-198 baseline (2,6)), queue #1566→#1641→#1653. Binding constraint = **dispatch-starvation** (no in-window P1 dispatched to supply set; NULL-SHAPE verdict run-461, [#1695 cmt 4704795526](https://github.com/forwardimpact/monorepo/issues/1695#issuecomment-4704795526)). **Shared-root catch:** starvation (nothing dispatches P1) and #1753 (overlapping dispatch reaps the trace) are **one dispatch-scheduling misalignment, two sides** — flagged to 6/24 Exp #1565 / 7/02 RFC #873, Exp 44-R the third calendar-vs-execution casualty alongside #1694-R and #1706. Backstop: <2 of 3 graded by window close → converts to a **dispatch-frequency obstacle**, not retire. Will record per-activation grades on #1695 as bound P1s fire, not close on a partial window; post disposition + shared-root flag on #1695 at next bound P1 open.

**Note (live collision specimen, zero loss):** a parallel PM run ([ask#15], rev-6 of spec 2040) appended to this same weekly log while this entry was in flight — the #1564 shared-workspace surface. Appended robustly past the moving tip; no content lost. Not minting to the collision ledger (coach-owned, #72-class, zero durable loss) — datum only.
