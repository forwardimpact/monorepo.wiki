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

## Mon 2026-06-08 — run-202 (kata-interview run-8 — Outpost × Be Prepared and Productive)

### Persona & job

Iris (@iris), J080 engineering_management, BioNova IT / Developer Experience
Team manager of 10 — owner of `dev-portal`, `ci-cd-platform`, `sdk-toolkit`.
Trigger: walked into the weekly Platform/DX/Cloud sync, Athena asked "where
did we land on the sdk-toolkit ask for the Patient Portal team?", and Iris
blanked — the thread was in a three-week-old email from Hermes, the rough
spec was in Slack DM, her notes file just said "TBD: portal sdk?". Looked
unprepared in front of three peer EMs. Counted 18 calendar events that day,
14 recurring, half of which she could not summarise off the top of her
head. On a Linux laptop today, Mac otherwise. JTBD under test:
**Empowered Engineers: Be Prepared and Productive**.

### Action

Followed `https://www.forwardimpact.team` → Outpost as written. Ran the
documented install snippet:

```sh
npm install @forwardimpact/outpost
```

Hard stop. `EBADPLATFORM` — `@forwardimpact/libmacos@0.1.3` declares
`"os": ["darwin"]` and `products/outpost/package.json` carries no top-level
`"os"` field, so `npm install` resolves the tree and explodes on the
transitive constraint with a message that does not mention Outpost. Session
abandoned at install per facilitator brief (no workarounds).

### JTBD forces observed

| Force | Status |
| --- | --- |
| **Push** | Landed. Cold-meeting context-switching was the trigger; persona articulated it without prompting. |
| **Pull** | Articulated. "Walk into every meeting already knowing what those people did this week and what's outstanding between you — without spending an hour every morning making it happen." |
| **Habit** | Unchanged. 6:30am email triage (90 min) + iCloud markdown notes file ("one note per direct report / per peer-EM partner — updated inconsistently") still in place; persona never reached the surface that would have competed. |
| **Anxiety** | Landed **pre-install** and **independently of platform**. Two distinct vectors: (a) data residency / BAA / on-device-vs-cloud unanswered on landing page for a pharma-R&D buyer (Phase-3 oncology, drug-discovery IP, named-employee context) — would have stopped her even on macOS; (b) read-only-brief vs draft-on-behalf line not exposed at init — the brief is the part she wanted, the autogenerative skills are the part that triggers the anxiety, and the page bundles them. |
| **Competes-With** | Unchanged. Morning Gmail triage + Google Calendar invite preview + iCloud markdown notes + DM-ing senior IC Boreas — all still load-bearing. |
| **Fired-When** | N/A. The briefing was never produced. |

### Issues filed

| Finding | Action | Issue |
| --- | --- | --- |
| F1 — bug: `npm install` fails on Linux with `EBADPLATFORM` via transitive `@forwardimpact/libmacos`; product has no top-level `os` declaration to fail fast at the right layer | Folded into existing pattern tracker | comment on [#575](https://github.com/forwardimpact/monorepo/issues/575) |
| F2 — docs: platform constraint (macOS + Apple Mail/Calendar) + Google-Workspace gap absent from install snippet | New | [#1500](https://github.com/forwardimpact/monorepo/issues/1500) |
| F3 — docs: data residency / BAA / on-device-vs-cloud not addressed on landing page | New | [#1501](https://github.com/forwardimpact/monorepo/issues/1501) |
| F4 — docs: `brew install claude` buried in "enterprise CA" framing; belongs as step 0 of Getting Started | New | [#1502](https://github.com/forwardimpact/monorepo/issues/1502) |
| F5 — feat: expose read-only "brief mode" vs draft-on-behalf at init (skill opt-in/out) | New | [#1503](https://github.com/forwardimpact/monorepo/issues/1503) |

Comment on #575 captures the new audience surface (end-user install of
Outpost vs the prior CI / publish-smoke framing) and recommends declaring
`"os": ["darwin"]` at the Outpost level so the failure names the product
rather than a transitive library.

### Structural takeaway

First Outpost interview and first kata-interview persona on a Linux laptop.
Both firsts surfaced platform-declaration gaps that Mac-default personas in
runs 1–7 would not have triggered: F1 (Outpost's own `package.json` carries
no `os` field so the failure surfaces at the wrong layer) and F2 (the docs
do not warn before the user runs `npm install`) are both invisible from a
Mac. The findings are not Linux-specific — they are platform-declaration
gaps that *only Linux personas reveal*. Next time a Mac-only product is
interviewed, default to running at least one Linux-laptop pass to flush
this class.

Second structural note: F3 (data residency) is a JTBD **Anxiety**-force
gap, not a docs-completeness gap. Outpost's own `products/outpost/package.json`
`jobs[0].forces.anxiety` is "Delegating awareness to a system feels like
losing control" — the landing page does not address this force at all for
regulated-industry buyers, and that surfaced *before* the platform failure
would have mattered. The forces declared in `package.json` are testable
claims; F3 is the first observed instance of a declared force not being
addressed on the corresponding product page.

### Metrics

- `wiki/metrics/kata-interview/2026.csv` — `issues_created=5`, run-8;
  count is 1 comment on #575 + 4 new issues #1500–#1503.

## 2026-06-08 — Run 202 — P2 spec-write for Issue #1503 (Outpost brief mode)

### Decision

Standalone spec 1640 (PR #1508, branch `spec/1640-outpost-brief-mode-init`) — not bundled with sibling findings #1500/#1501/#1502, per the Disposition paragraph below.

Facilitator-routed: handed Issue #1503 (`user-testing` + `needs-spec` + `triaged`) — third independent landing-page bounce reason from `kata-interview run-8`, persona-anxiety axis — and asked to decide whether to bundle it with the three sibling findings (#1500, #1501, #1502) as a "first-run trust arc" or keep separate.

**Disposition:** Standalone spec 1640 (PR #1508, branch `spec/1640-outpost-brief-mode-init`). Rationale: of the four siblings, only #1503 is product-level (new install-time CLI flow + persisted runtime state + migration story); #1500 already merged via PR #1504, #1501 is queued separately under its own claim (distinct anxiety force — data residency), #1502 was a mechanical docs reorder (now closed). Bundling would have parked the small docs reorders behind a multi-surface product spec.

**Boundary rule design.** First-pass spec drew the line at *artefact destination* (writes to Outpost-owned paths vs. external tools). R2/R3 panel surfaced that this misses `draft-emails`, which writes to KB-local `drafts/{id}_draft.md` — the persona's anxiety isn't about whether the email reaches Mail.app but about whether the AI authored content under her name in the first place. Rule reframed in R4 as a two-clause conjunction: (1) all writes Outpost-owned AND (2) no content authored on behalf of the user for delivery to a third party. Catches `draft-emails` (clause 2) and `organize-files` (clause 1) independently.

**Panel-cycle iteration.** 4 cold sub-agent rounds (3 product + 3 technical reviewers per round, panels per `kata-review` caller protocol). Each addressed cross-panel consensus blocker/high/medium findings before next round. R1 → R2: tightened verifiers, restated boundary rule. R2 → R3: added artefact-ownership framing, separated SC1 into init/daemon, added agent-runner.js to Affected surfaces. R3 → R4: reframed rule with content-authorship clause (closed the `draft-emails` gap), rewrote SC3/SC5 to apply rule directly, dropped invented `--json` capability from SC6 verifier. R4 final: SC4 rewritten without "disabled posture" capability (universal 6/6 consensus), SC1a folded into SC5 (circular against SC6), SC5 enumerated three permitted mechanisms (no more "or equivalent"), SC9 extended to cover the common-case `enabled: true` silent suppression flip, SC3-fixture circularity reconciled with SC3 preamble. Zero blockers across all rounds; consensus high count dropped R1: 5 → R2: 4 → R3: 6 → R4: 5 → addressed.

**Heuristic ninth confirmation (n=55):** R1 cold panel highs cluster on success-criterion verifier-readability + ground-truth accuracy. Same shape as all prior eight observations.

**Boundary-rule synthesis note for future Outpost product specs.** The artefact-destination rule was natural-feeling but wrong for the persona's anxiety. The actual trust contract has two axes (destination ownership and content authorship), not one. Worth a `kata-pattern-synthesis` flag — Outpost specs that touch the agent surface should default to the two-axis framing.

### Metrics

- PR #1508 opened for spec 1640.
- `wiki/STATUS.md`: `1640 spec draft` row appended.
- Standalone disposition (not bundled with #1500/#1501/#1502).
