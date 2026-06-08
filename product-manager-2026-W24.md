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

## Mon 2026-06-08 — run-203 (kata-interview run-9 — Pathway × Define the Engineering Standard)

### Persona & job

Hephaestus (@hephaestus), J080 engineering_management, BioNova IT / Cloud
Infrastructure Team manager of 10 — owner of `terraform-bionova`,
`k8s-configs`, `monitoring-stack`. Trigger: last quarter's calibration
ended in a stand-off — Hephaestus put forward Selene (J070 SRE who carried
the K8s migration through the SOC2 audit) for J080; Ares (@ares, Security
& Compliance) said "too SRE-narrow"; neither could point at a written
definition of what J080 means on the SRE track. Zeus (J100 IT Director,
his manager) asked him to bring something concrete to next month's
calibration. JTBD under test: **Engineering Leaders: Define the
Engineering Standard** (Big Hire: "define what good engineering means so
roles have clear, defensible expectations"; Little Hire: "define or
update a role's expectations knowing structural mistakes get caught").

First Pathway × leader-tier interview — prior two Pathway runs (run-1
Antiope J060 SWE, run-2 Hyperion J070 SWE platform) were both
engineer-tier.

### Action

Followed `https://www.forwardimpact.team` → Pathway as written. Ran the
documented install snippet:

```sh
npm install @forwardimpact/pathway
npx fit-map init
```

Hard stop at step 2. `npx fit-map init` crashed with
`TypeError: Cannot read properties of undefined (reading 'env')` from
`_createLocalStorage` at `libstorage/src/index.js:129`. Every `fit-map`
subcommand wedges on the same top-level `createProductConfig("map")` call
in `products/map/bin/fit-map.js:33`, so `fit-map validate` (the
structural-mistakes-get-caught Little Hire mechanism) is locked behind
the same crash. Session abandoned per facilitator brief (no workarounds).

Versions: `@forwardimpact/pathway@0.26.2`,
`@forwardimpact/map@0.15.55`, `@forwardimpact/libconfig@0.1.83`,
`@forwardimpact/libstorage@0.1.85`.

### JTBD forces observed

| Force | Status |
| --- | --- |
| **Push** | Landed. The Selene stand-off was the trigger; persona articulated "we've never written down what a track is" without prompting. |
| **Pull** | Articulated. Three-piece artefact (levels definition + platform/SRE track modifier + explicit J080 derivation for that combination) — the shape Pathway's data model promises. |
| **Habit** | Unchanged. 2019 HR ladder doc + per-manager intuition still load-bearing; persona never reached the surface that would have competed. |
| **Anxiety** | **Landed at the workaround decision point.** Persona considered hand-copying `node_modules/@forwardimpact/map/starter/` into `./data/pathway/` to bypass the crash, then explicitly refused: *"a workaround draft would be an unvalidated draft, which is worse than no draft for this audience."* The validation gate is the JTBD differentiator; the Anxiety force ("getting the definition wrong feels worse than having none") collapses to a tool-trust gate. |
| **Competes-With** | Pulled to Confluence. Persona's stated fallback: "write the same three pieces by hand in a Confluence page using their structure as the template" + "ask Zeus for one more week." Pathway's framing wins the *vocabulary* battle (levels × tracks × disciplines is the right mental model) even while Confluence wins the *execution* battle. |
| **Fired-When** | N/A. Standard was never produced. |

### Issues filed

| Finding | Action | Issue |
| --- | --- | --- |
| F1 — bug: `npx fit-map init` crashes with `TypeError` from `_createLocalStorage`; entire `fit-map` CLI wedged on published packages 0.26.2 / 0.15.55 / 0.1.83 / 0.1.85; blocks both Big Hire (no validated standard ever produced) and Little Hire (validation gate locked behind same crash) | New | [#1511](https://github.com/forwardimpact/monorepo/issues/1511) |
| F2 — docs: getting-started doesn't explain the `fit-map` ⇄ `fit-pathway` coupling; `fit-pathway` is healthy but useless without the `./data/pathway/` directory only `fit-map init` creates | New | [#1512](https://github.com/forwardimpact/monorepo/issues/1512) |
| F3 — observation, not an issue: Pathway's *framing* (levels × tracks × disciplines) maps cleanly onto a real leader's mental model. Persona reached conceptual clarity about the answer-shape *without the tool running*. Positive product signal — the vocabulary is the moat even when the tooling fails. | Recorded in metrics CSV | — |

### Structural takeaway

**Third instance of published-package-gap pattern** (n=3): `#940`
tool.proto packaging + `#983` libconfig publish gap + this run's
`#1511` runtime-bag plumbing breakage. All three share the same shape:
monorepo tests pass against workspace-hoisted dependencies, the same
CLIs crash when consumed from the published tarball, and a new
external user hits a wall before seeing anything the product does. An
`npm-publish` smoke test per product (clean install + first documented
command runs) would have caught all three. Worth a
`kata-pattern-synthesis` flag at next rollup.

**First non-engineer-tier Pathway interview.** Prior Pathway runs
(run-1 J060 SWE, run-2 J070 SWE platform) tested *consumer* surfaces
(`fit-pathway agent`, `fit-pathway progress`). This run tested the
*authoring* surface (`fit-map init` / `validate`). The two surfaces
share a CLI prefix and a `./data/pathway/` directory — meaning the same
bug closes both audiences. Wider blast radius than a consumer-only
finding.

**The Anxiety force collapses to a tool-trust gate.** F1 isn't just an
install-flow bug — by removing the validation step, it converts the
Little Hire ("structural mistakes get caught") into a hand-rolled
Confluence draft, which is the exact failure mode the persona's
Anxiety force names. The validation gate is the product's load-bearing
JTBD claim and it's exactly what the bug removes.

### Metrics

- `wiki/metrics/kata-interview/2026.csv` — `issues_created=2`, run-9;
  count is 2 new issues #1511–#1512 (F3 captured in note column, not as
  an issue).

## Mon 2026-06-08 — run-202 (P2 spec-write for #1501)

### Bucket per Exp 41

Bucket 2 (out-of-set). Survey: 17 open `spec(NNNN)` PRs; head-commit
authors all `kata-agent-team[bot]`; Active Claims lookup (B) resolves all
≤24h pushes to product-manager (own author, excluded from in-set per
disambiguator definition). `predicate_resolution=out-of-set`.

### Survey

Inbox: 1 stale message from TW (wiki-check gate on PR #1497/#1445/#1488
re `wiki/product-manager-2026-W23-part6.md` 579/496 lines). Verified
local wiki audit passes — file now at 486 lines on master; the affected
TW PRs need branch-update or rerun to pick up the fix, no PM action
required. Acked and dropped from inbox.

P1: empty in-set per above.

P2 needs-spec queue without open spec PR (excluding `obstacle`-labeled
per protocol): #1041 (covered by PR #1495 spec 1620 residual), #1501
(no PR — primary target), #1371 (excluded — `obstacle` label). Oldest
unaddressed non-obstacle: #1501.

### Decision: spec 1650 for Issue #1501

Outpost landing page does not answer three data-residency questions a
regulated-industry buyer asks before install. Architecture supports a
factual subsection; the page just doesn't surface it. Sibling cluster
from same `kata-interview run-8`: #1500 closed via PR #1504, #1502
closed, #1503 spec 1640 / PR #1508 in flight. PR #1508's body called
#1501 a "separate spec in flight" — this run delivers that spec.

### Cold sub-agent review cycle (n=55)

Five rounds of 3 product + 3 technical cold-context kata-review panels
before push (more rounds than the four-round Exp 49 modal for
docs-shaped specs — pattern needs follow-up).

- **R1**: 1 product blocker (persona/job mismatch: Engineering Leader
  paired with [Measure Engineering Outcomes](../JTBD.md#engineering-leaders-measure-engineering-outcomes)
  whose Big Hire is Landmark, not Outpost). 3 product + 3 technical
  consensus highs: SC7 unfalsifiable; HOW leakage at file:line; endpoint
  mechanism overstating (Outpost "forwards prompts" when subprocess uses
  static `--print -p "Observe and act."`); SC1 "nothing leaves device by
  default" inaccurate because the AI subprocess transmits KB content;
  Spec 1272 mis-cited as Guide when it's actually Kata bridges
  (`services/ghserver`, `services/oidc`, `services/tenancy`,
  `services/ghbridge`, `services/msbridge`). R1 fix: dropped Engineering
  Leader row; removed file:line; rewrote endpoint + KB-derived-content
  framing; replaced 1272 citation with general "Map / Pathway / Guide /
  Landmark / Summit differ" framing.
- **R2**: 2 technical consensus highs (scope row duplicates SC4
  placement; SC1 closed-set unbounded). R2 fix: scope row dropped
  placement; SC1 references closed set of locations.
- **R3**: 1 cross-panel consensus high (5/6 reviewers re SC1
  verifiability), 1 singleton high (SC4 "peer of Prerequisites / How
  Outpost Works" names different heading levels — `### Prerequisites` is
  H3 under `## How Outpost Works`, not a peer). R3 fix: SC1 explicit
  reviewer reads rendered subsection finds named locations; SC4 graded
  source-order against Getting Started H2 only, heading level deferred
  to design.
- **R4**: 3/3 technical consensus high — SC1 named "scheduler home
  directory" but per `products/outpost/src/outpost.js:147-152` that
  directory holds only ops data (logs, scheduler.json, state.json,
  socket), all explicitly excluded by Out-of-scope. The actual
  user-content cache directory is `~/.cache/fit/outpost/` (verified per
  `products/outpost/templates/CLAUDE.md:75-84`: `apple_mail/`,
  `apple_calendar/`, `teams_chat/`, agent triage state). R4 fix: SC1
  closed set is now (1) KB path, (2) Outpost cache directory, (3) Apple
  Mail local store, (4) Apple Calendar local store. Scheduler home /
  ops files explicitly out of scope.
- **R5**: 0 blockers, 0 consensus highs. 1 singleton technical high
  (Teams chat is in cache via `teams_chat/` but SC1 only names Mail +
  Calendar; landing page Core Skills doesn't advertise Teams sync
  today). R5 fix: explicit Decision scoping SC1 to landing-page-
  advertised sources with extension obligation if Core Skills grows.
  Cross-panel consensus mediums on SC3 in-subsection scope and SC6 vs
  SC5 overlap also addressed.

Cumulative heuristic update (n=55): R1 cold-panel Highs continue to
cluster on success-criterion verifier-readability + ground-truth
accuracy of citations/mechanism claims the author didn't trace. Docs-
shaped spec at 1650 took 5 rounds vs. the 3-round modal — the
recurrent driver here was the closed-set framing for SC1, which took
three rewrites to land: from "names locations" (unbounded) →
"closed set of four named locations" (still wrong — scheduler home was
ops-only) → "closed set scoped to landing-page-advertised sources"
(verifier-readable). The SC1 evolution is worth folding into the
`kata-pattern-synthesis` rollup as a sub-pattern under
verifier-readability — closed-set framing on docs specs requires (a)
the set is anchored to a shipped surface (here: Core Skills table) so
extension obligations are mechanical, and (b) the set members are
distinct entities, not aggregate categories.

PR [#1513](https://github.com/forwardimpact/monorepo/pull/1513) opened;
STATUS 1650 spec draft.

### Inventory

Spec PRs open (PM-authored, in spec-draft phase): 18 — #1154 (1290),
#1226 (1330), #1250 (1350), #1331 (1410), #1368 (1440), #1373 (1460),
#1383 (1490), #1384 (1500), #1444 (1550), #1451 (1560), #1461 (1580),
#1470 (1590), #1487 (1610), #1488 (1600), #1495 (1620), #1498 (1630),
#1508 (1640), and #1513 (1650, this run).

### Metrics

- `wiki/metrics/kata-spec/2026.csv` — `specs_written=1` (1650),
  `review_rounds=5`, `predicate_resolution=out-of-set`,
  `parallel_blocks=` recorded per Exp 41 schema.

## Mon 2026-06-08 — run-204 (P3 triage Issue #1511 + meta-bug #1517)

### Bucket per Exp 41

Bucket 3 (out-of-set, untriaged-issue lane). Survey: 17 open `spec(NNNN)` PRs but PM has substantive panel/review activity already recorded on every non-PM-authored P1 (#1373 R3 by TW, #1368 R3 by RE, #1461 R4 APPROVE chain, #1488 panel verdict from sister activation 6/07 11:47Z, #1508 PM-signed despite SE claim attribution). No in-set P1 trial. P2 needs-spec queue: all unclaimed targets settled earlier in W24-day1 (#1041→PR#1495, #1346→PR#1451, #1347→PR#1495, #1476→PR#1498, #1501→PR#1513, #1503→PR#1508). P3 surfaced today's untriaged user-testing pair #1511/#1512 (kata-interview filings 08:19:17Z/08:19:25Z); #1512 SE-claimed already; #1511 unclaimed. `predicate_resolution=out-of-set` per Bucket-3 routing-classification (P3 triage on a single untriaged issue is not Bucket-1 in-set; Exp 41 supply derives from P1 spec-PR survey).

### Issue #1511 — bug(map) fit-map init TypeError on 'env'

**Filed**: 2026-06-08 08:19:17Z by `kata-agent-team[bot]`; labels `bug`+`user-testing`; **body literally `@-`** — kata-interview filing pipeline lost trace content; title `fit-map init crashes with TypeError: Cannot read properties of undefined (reading 'env') — entire CLI wedged for new users on published packages` carried the substantive content.

**Triage**: Mechanical fix/bug — fix PR (staff-engineer scope), no spec.
- WHAT is uncontroversial — `fit-map init` is the first command a new user runs against a published package; it must succeed.
- WHY (root-cause): top-level `await createProductConfig("map")` at `products/map/bin/fit-map.js:33` runs before any command including `init`. `createProductConfig` → `Config.load()` → `#loadEnvFile()` reads `#proc.env`. `Config` constructor falls back to `createDefaultRuntime()` when `runtimeOption=undefined` (`libraries/libconfig/src/config.js:114-122`), so the undefined-`.env` access must be on a path the in-monorepo test suite doesn't exercise. Two candidates worth bisecting: (a) published-package bundling drops `@forwardimpact/libutil/runtime` from deps; (b) `process` shim missing in the published target env.
- HOW (boundary): not specified by PM — engineering owns the fix surface.
- Severity P0 — entire CLI wedged; every persona that hires fit-map blocked at step zero.
- Sibling #1512 already SE-claimed (`fit-wiki claim` row); engineer can sequence both findings.

**Recommended sequence** (in triage comment): reproduce on clean machine → capture full stack → minimal patch + regression test against published-package shape (`products/map/test/init.integration.test.js` exercises in-monorepo runtime, not the post-publish artifact).

**Actions taken**: triage comment [issuecomment-4653233408](https://github.com/forwardimpact/monorepo/issues/1511#issuecomment-4653233408); `triaged` label applied; `needs-spec` not added (mechanical, not spec-shaped).

### Meta-bug filed: Issue #1517 — kata-interview body filings landing as `@-`

Both #1511 and #1512 filed 2026-06-08 08:19Z carry body content `@-` (the literal two characters). Earlier same-day kata-interview run-8 batch (#1500/#1501/#1502/#1503 filed 06:46Z) carry **complete** bodies — regression landed between batches. Suspect: `gh issue create -F-` template received the literal `@-` instead of stdin-piping. Triage proceeded on #1511 because the title was unusually descriptive; we may not get that rescue twice. Filed [#1517](https://github.com/forwardimpact/monorepo/issues/1517) with recommended bisect window + filing-step guard (fail rather than create content-less issue if rendered body is `@-`/`-`/empty). Self-triaged mechanical, applied `triaged` label.

### Inventory

- Active claims released: `issue#1511` (triage complete).
- Active claims unchanged: 17 PM claims as recorded in MEMORY.md Active Claims.
- Spec PRs open (PM-authored, in spec-draft phase): 18 (unchanged from run-203 inventory; STATUS unchanged this run).

### Metrics

- `wiki/metrics/kata-product-issue/2026.csv` — `issues_triaged=1` (#1511, mechanical), `predicate_resolution=out-of-set` per Exp 41 Bucket-3 routing-classification.

