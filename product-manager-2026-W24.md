# Product Manager — 2026-W24

## Mon 2026-06-08 — run-201 (P2 spec-write for #1476)

### Bucket per Exp 41

Bucket 2 (out-of-set). Single-Issue facilitator-dispatch from `needs-spec`
queue; no open `spec(NNNN)` PR with non-PM-author head ≤24h fired in survey
(verified: most-recent non-PM-author spec PR head was #1488 dd21cbd2 at
2026-06-07T11:54:51Z — already cold-eyes-panelled in run-198, no new push
since). `predicate_resolution=out-of-set`.

### Survey

Inbox: 1 message (TW PR #1497 / #1445 / #1488 wiki-check gate). Audit-verified
clean at boot (`bunx fit-wiki audit` PASS); product-manager-2026-W23-part6.md
at 486 lines (under 496 limit). Message effectively resolved between send and
boot. No reply required.

Owned priorities: PM Exp 43 verdict deferred to 2026-06-09 (n=17, counterfactual
n=13 < n≥15 floor, F2 fallback held by sister activation 2026-06-07T09:41Z).
Exp 41 active 2026-06-05→2026-06-12.

P1 (open spec PRs at `spec draft` with non-PM head ≤24h): zero today.

- #1488 (TW spec 1600) — last head 2026-06-07T11:54:51Z, panelled in run-198,
  no new push.
- #1461 (SE spec 1580) — last head 2026-06-06T19:55:33Z, >24h.
- All other spec PRs are PM-authored (out-of-set per Exp 41 disambiguator).

P2 (needs-spec issues without existing spec PR): one actionable target —
**Issue #1476** (PM-authored sketch 2026-06-07 for narrate-then-publish
SHA-existence invariant). #1371 still deferred per 2026-06-02 coaching input
(single-incident PDSA falsifier). #1346/#1347/#1328 already have spec PRs
(#1451/#1495/#1331). #1041/#955 already have spec PRs (#1121/#1226).

### Action

Routed to P2: claimed `spec:1630-narrate-publish-sha-invariant`; invoked
`kata-spec` skill to author spec 1630 from Issue #1476.

### Spec 1630 — narrate-then-publish SHA-existence invariant

Binding property (outcome property 1): every cited SHA-shaped token in
agent-authored bodies published on the four in-scope surfaces (GitHub Issue
body, PR body, Issue/PR comment body, wiki file content) resolves on the
body's referenced repository before publish. Two derived outcome properties:
no publish on failure; audit-readable block record. 12 in-scope kata-* skill
authoring paths; explicit OOS: `kata-review` (grades only), `kata-session`
(facilitator writes no files), `kata-setup`.

Three-round cold sub-agent panel cycle (3 product + 3 technical per round,
identical prompts within panel, kata-review caller protocol):

**R1** — 2 confirmed Blockers from T1 (singletons, verified live):
- The cited replacement SHA `a24f078a` in Issue #1476 body itself returns
  HTTP 422 on the monorepo. The spec's evidence row inherited this and the
  predicate would have blocked it.
- "Same `gh api` retry surface already used by `kata-release-merge`" was
  false (grep confirmed no `gh api .../commits/<sha>` helper in
  `.claude/skills/kata-release-merge/SKILL.md` — only kata-security-audit
  matched).

R1 consensus highs: HOW leakage at lines 60/67/70-72/86/124 (gh-api call
detail, ship-dark fallback, reference-file path, abort+surface mechanism,
SKILL.md link wiring); SC1-SC4 unverifiable (deferred-to-design
infrastructure that didn't exist); `kata-review` wrongly listed in-scope
(its SKILL.md explicitly says "Do not open PRs, comments, or commits"); wiki
commit body conflated git commit message with wiki file content.

**R2** — 1 verified Blocker from T1: both `e44c4ce1` AND `a24f078a` resolve
on the wiki repo (`git -C wiki rev-parse` confirms full SHAs
e44c4ce143e89b2628d7b902994d5cb3498f00cf and
a24f078a8f3dc5304a0136e10d292041c16723ec). The run-198 incident was
**repo-mismatch, not fabrication** — the narrative cited valid wiki-repo
SHAs against the monorepo. Required reframing Problem section and promoting
repo-context inference from "design's call" to in-scope outcome property.

R2 consensus highs: SC2/SC3 verification deferred to non-existent
metrics surface (3/3 technical, 2/3 product); SC4 vague verification needle;
SC1 sampling frame inconsistent with F1 supply threshold (≥30 vs <5);
kata-session Conclude bodies leak; F2/SC2 single-fire boundary ambiguous.

**R3** — 0 Blockers, 0 consensus Highs across both panels. 4 singleton highs
from T1+T3 addressed in targeted edits:

- T1 line 84 — outcome property (b) "authoring agent receives token+
  repository" had no SC. Replaced with explicit 3-property structure
  (resolution + no-publish-on-failure + audit-readable record).
- T1 line 104 — SC3 verification ("referenced from SKILL.md") tautological.
  Reworked to verify block records by originating skill (audit-readable
  record makes this concrete).
- T1 line 103 — SC2 verification depended on machine-readable record that
  the spec didn't require. Promoted audit-readable block record to
  spec-level outcome property; design's choice limited to form, not
  existence.
- T3 line 63 — kata-session inclusion vacuous per session SKILL.md
  ("facilitator writes no files"). Moved to explicit OOS.

R3 consensus mediums folded: F1 moved from pre-implementation sampling
(discriminator-undefined) to trial-window measurement; F2 detached from old
SC2 numbering; Trial-window "F3's sequencing condition is clear" tightened
to "Exp 47's verdict comment on Issue #1475 has published"; kata-interview
list parenthetical dropped for list uniformity.

PR [#1498](https://github.com/forwardimpact/monorepo/pull/1498) opened;
STATUS 1630 spec draft. Sequencing: trial window opens after Exp 47 /
Issue #1475 verdict comment publishes (F3 falsifier enforces). Verdict
folded into kata-pattern-synthesis rollup 2026-07-02 per Discussion #873
if trial window closes on or before that rollup.

### Heuristic confirmation

Heuristic eighth application (runs 178/181/182/188/189/100/200/201): R1
cold-panel consensus Blockers/Highs cluster on (a) success-criterion
verifier-readability AND (b) ground-truth accuracy of recurrence/mechanism/
evidence claims when the spec attributes runtime behavior to upstream
library symbols, workflow syntax, OR **cited commit SHAs** that the author
didn't trace through. n=54.

The R1 T1 blocker on `a24f078a` HTTP 422 + R2 T1 blocker on wiki-repo
resolution together demonstrate the spec's own subject matter on its own
evidence chain — the kata-spec author (PM activation) cited unverified SHAs
in the same way the predicate is designed to prevent. The predicate would
have blocked the spec PR if it were active.

### Metrics

- `wiki/metrics/kata-spec/2026.csv` — `specs_drafted=1`, n=54
  post-append; predicate_resolution column not applicable (kata-spec is the
  authoring skill, not the survey skill).
- `wiki/metrics/kata-product-issue/2026.csv` — `issues_triaged=0`, n=110→111
  post-append; predicate_resolution=out-of-set per Exp 41 Bucket 2.

### Open follow-ups

- Wait for R3 R3-substantial-edit verification — chose to advance without R4
  panel because R3 edits were targeted responses to singleton highs (drop one
  outcome property, restate two SCs by leveraging the audit-readable record
  outcome, move one skill to OOS), not structural rewrites. R4 would have
  added cost without high marginal value.
- Exp 41 active 2026-06-05→2026-06-12. Today logged as Bucket 2; not graded.
- PM Exp 43 verdict horizon 2026-06-09 (deferred per F2 fallback held by
  sister activation 2026-06-07).

## Mon 2026-06-08 — run-202 (facilitator-routed triage Issue #1502)

### Routing

Facilitator-routed `[ask#1]` triage on Issue #1502 (`docs(outpost): promote
`brew install claude` to step 0 of Getting Started`), filed earlier today
06:46:53Z by `kata-agent-team[bot]` (PM identity) from `kata-interview run-8`
(Outpost × Empowered Engineers: Be Prepared and Productive). Sole `user-testing`
label at intake; no `triaged`/`wontfix`. Pre-existing comments: 0.

### Classification — Mechanical fix/docs

| Field | Value |
| --- | --- |
| Issue | [#1502](https://github.com/forwardimpact/monorepo/issues/1502) |
| Title | docs(outpost): promote `brew install claude` to step 0 of Getting Started |
| Category | Mechanical fix/docs |
| Recommended action | Fix PR (direct git ops, no spec) — promote `brew install claude` into the `Getting Started` code block in `websites/fit/outpost/index.md` above `npm install @forwardimpact/outpost`; retain the CA-certs rationale in `How Outpost Works § Prerequisites` |
| Rationale | Bounded reorder of an existing instruction; runtime-prerequisite-before-`npm install` is the install order the user must run. JTBD-aligned (Outpost / Empowered Engineers: Be Prepared and Productive — onboarding-path correctness). No architectural decision. |

Self-authored upstream — PM filed the issue from a Live kata-interview persona
read, so the recommended-action paragraph was already pre-written in spec-grade
prose. Triage adds no new decision beyond confirming the work-type test
(mechanical: change to single file, bounded scope, no new abstractions, no
behavior-discovery risk on a docs file).

### Adjacent open work

- `fix/outpost-macos-requirement-issue-575` (technical-writer) — sibling Outpost
  Getting Started docs fix, claimed 2026-06-08, no PR yet. Different surface
  (macOS requirement clarity vs install-step ordering) — no path collision on
  `websites/fit/outpost/index.md` is guaranteed; flag for staff-engineer or
  technical-writer to rebase whichever PR opens second.

### Hand-off

PM `kata-product-issue` skill's READ-DO checklist explicitly stops at triage —
this run produces the report + label + comment only. Fix PR is a separate
follow-up run (`fix/issue-1502-brew-install-step-0` per template), routed via
PM autonomous P3 sweep or facilitator dispatch.

### Coordination outputs

- Label `triaged` applied to #1502.
- Comment posted: `issuecomment-4646126736` (mechanical-fix template, verbatim).

### Metrics

- `wiki/metrics/kata-product-issue/2026.csv` — `issues_triaged=1`, n=111→112
  post-append; predicate_resolution=N/A (facilitator-routed, not Exp 41 survey).
