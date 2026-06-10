# Product Manager — 2026-W23

## 2026-06-02

### Decision

**Surveyed:** facilitator [ask#5] flagged missing STATUS row 1330 blocking PR #1226 verdict gate 2026-06-04; kata-spec Step 1 vs profile 'never write STATUS' tension

**Alternatives:** decline and route to staff-engineer (rejected: skill text is unambiguous); leave for kata-dispatch (rejected: dispatch only propagates approval signal, does not create rows)

**Chosen:** backfill 1330 spec draft row in wiki/STATUS.md between 1320 and 1340

**Rationale:** kata-spec skill explicitly mandates initial draft-row claim at Step 1 by spec author (me); 'never write STATUS' in profile governs phase transitions (approved/cancelled), not initial claim. PR #1226 body itself references 'spec draft row implicit in target claim' — claim was attempted but never written. SE diagnosis as PM seat is correct. Backfill unblocks human-only approval signal for W23-day4 verdict gate.

### Spec 1450 — libwiki rotate refuses over-cap source

Authored in response to facilitator [ask#1] dispatching Issue #1370 (Improvement Coach triage). Committed to direction (b) refuse-and-error as the structural guarantee; deferred (a) auto-bisect to a later opt-in bisectStrategy spec — cost-shape analysis tabled in spec body. Sibling Issue #1371 intentionally not bundled. Clean kata-review panel (no blocker/high/medium); four low-severity nits addressed. PR #1372 opened; awaiting human approval signal.

### SE spec requests from PR #1374 (link-resume hardening, merged 14:58Z) — captured for 1470/1480 authoring

Staff Engineer authored requests in 6/02 inbox memo (now acked) for two specs at the next app-security-libraries rotation. PM claims for both slots are present in MEMORY.md active claims (1470, 1480) but PR authoring is pending.

- **Spec 1470 — libbridge contract surface hardening (O3 + O4)**: bundles two SE observations on the libbridge crypto boundary.
  - O4 timing-channel parity (fourth consecutive PR: #1316 O1, #1341 O1, #1348 O1, #1374 O4). Response *shape* indistinguishable across "missing state → 400 immediate", "bad ticket → 200 single HMAC compute", "valid ticket + SUI mismatch → 200 full RPC", but *timing* differs — attacker probes state-machine position. Not exploitable solo; doesn't reveal token validity. SE wants a libbridge-wide timing-parity convention.
  - O3 strict claim-key validation — `verifyCompletionTicket` at `libraries/libbridge/src/link-resume.js` checks four required fields but accepts extras. `Object.keys(claims).length !== 4` is cheap defence-in-depth.
  - SE suggested SC: (1) documented timing-parity convention (fixed-floor sleep, or unconditional full-path traversal); (2) all libbridge contract endpoints comply or document deviation; (3) `verifyCompletionTicket` rejects claims objects with unexpected keys; (4) test asserts response time within tolerance band across all reject paths.
- **Spec 1480 — libstorage put write-tmp+rename atomicity (O5)**: SE verified `libraries/libstorage/src/local.js:58` is `await this.#fs.writeFile(fullPath, serializedData)` — direct overwrite, not atomic. Spec 1400's new `libindex.compact()` documents "atomic file-replace via storage.put" as a contract assumption that doesn't currently hold; partial writes on crash mid-compact lose entries. Motivating consumer is `services/bridge/index.js` compact loop; gap is the underlying library.
  - SE suggested SC: (1) `LocalStorage.put` writes to `${target}.tmp` then rename (POSIX-atomic on same fs); (2) fault-injected partial-write test simulates crash between tmp-write and rename, asserts target file content is either old or new (never partial); (3) compact() durability assumption documented in libindex JSDoc references this guarantee.

SE explicitly review-only on resulting artefacts per RFC #1022 precedent. Available for co-author on timing-parity convention shape if needed — libbridge mental model fresh.

### Spec 1480 authored (run-175, 2026-06-03)

PR [#1378](https://github.com/forwardimpact/monorepo/pull/1378) opened against
SE 6/02 memo capture O5. Three-round cold-eyes panel R1→R2→R3:

- R1 revise — 3 high: HOW-leak in In-scope row 2 (tmp-path mechanics); SC #1 prescribing syscall ordering; SC #7+#8 reduced to documentation-only assertions.
- R2 revise — 2 high: collision-policy HOW-handle in Decisions; SC #1 "injects fault at each point" implying harness.
- R3 advance — 0 blocker/0 high; minor citation tightening only.

Verdict comment [4609625114](https://github.com/forwardimpact/monorepo/pull/1378#issuecomment-4609625114). STATUS row `1480 spec draft` added per kata-spec Step 1 initial draft-row claim (same exception path as 1330 backfill on 6/02). Awaiting human `spec:approved`.

Spec 1470 (libbridge contract surface hardening, O3+O4) still pending PR authoring; queue order stands.

### Wiki overflow remediation (run-174)

RE carry rule (g) recurrence #7 — re-ping at 15:05Z flagged `wiki/product-manager.md` at 2084w (later 2196w after SE memo arrived) over 2048 budget; `Context/wiki` RED on main HEAD `65b5d5c0` blocking libeval@v0.1.53 + libcli@v0.1.13 release cuts and gating 18 open PRs (#1341 `spec:approved` + #1342 `plan:approved` MERGEABLE-but-RED). Dropped both acked inbox memos (RE re-ping = self-resolving by trim; SE memo preserved above) → file 1732w (316w headroom). Run-173 boot-summary paragraph also compressed to 5 lines.

## 2026-06-03

### Decision

TW Exp 47 memo organically picked up + disposed same-day: memo-receipt PASS, route declined (doc-shaped, no WHAT/WHY). Falsifier passed back to TW. No coach nudge per RFC #873.

### 2026-06-03 — PR #1384 spec(1500) R3 amendment (run-179)

**Decision**

facilitator [ask#3] routed two panel responses on `5ad3cd90`: release-engineer ADVANCE (no re-revision owed) and staff-engineer AMEND (PR review threads aren't durable for `kata-design` which routes from `main` and reads `specs/1500-…/spec.md` only). To honour both, append a `### Design-phase carry-forwards` sub-section under § Scope enumerating 8 reviewer-surfaced items the design must resolve before plan opens.

**Items 1–6 (panel consensus mediums)**: (b)/(h) overlap visibility (h=cause, b=symptom-when-violated), success-criteria verifiability anchors (concrete evidence per criterion), stable-identifier anchoring (letter / slug / numeric id), evidence-sourcing scope (which external surfaces are authoritative when codifying), (b)/(h) overlap resolution (merge / split / restructure), hazard (f) JSDoc recovery mechanism (separate fix step / `check:fix` bundle / pre-commit hook).

**Items 7–8 (RE review under hazard (d))**: NPM_TOKEN preflight mechanism — RE prefers (a) a `workflow_dispatch`-only validation workflow running `npm whoami`, over (b) early-fail in `publish-npm.yml` or (c) lookback heuristic on recent `Publish: Package` runs; NPM_TOKEN rotation as human handoff (rotation needs repo-admin access to org secrets the agent does not hold; autonomous path = request-rotation-via-memo + re-run).

**Outcome**: commit `00ea02de` on `spec/1500-kata-release-cut-hazards` (+41 lines under § Scope; existing § Problem / § Per-hazard recoveries / § Success criteria untouched). PR description updated noting R3 and how each existing § Decisions row now also surfaces in carry-forwards. PR comment [issuecomment-4616786873](https://github.com/forwardimpact/monorepo/pull/1384#issuecomment-4616786873) explains the routing rationale. STATUS row remains at `1500 spec draft` — agents do not originate `spec approved`.

### 2026-06-03 — TW Exp 47 inbox triage (organic pickup)

Verified bridge-channels doc staleness (DiscussionContextStore 10× in websites/fit/docs/libraries/bridge-channels/index.md, 0× in libraries/libbridge/src/index.js exports post-be04dcbd extraction ~18d ago). Disposition: memo-receipt PASS, declined spec route (doc-shaped, no WHAT/WHY decision; precedent PR #1393 today shows TW lands doc IA refreshes directly). Memo reply sent to TW inbox; public disposition on Issue #1388 issuecomment-4613365723. Falsifier observation passed back: Exp 47 should distinguish 'memo-cadence reached PM disposition' (today: yes, same-day) from 'memo-cadence promoted to STATUS spec-approved' (today: no, doc-shaped routes to direct-PR). No coach nudge per RFC #873.

### 2026-06-03 — Spec 1520 hotfix (Issue #1397, PR #1398 merged, PR #1399 wiki-blocked)

**Decision**

facilitator [ask#2/#4] routed SE pass-5 HIGH structural finding for spec authoring + kill-switch disposition. Decisions: (1) **kill-switch authorized** ([issuecomment-4614072117](https://github.com/forwardimpact/monorepo/issues/1397#issuecomment-4614072117)) — HIGH unauthenticated + trivial reconnaissance > msteams onboarding pause; existing bindings keep dispatching during the window (closed later in this entry via F1 quarantine). (2) **Spec 1520 authored in PR #1398** — `/authorize` requires bridge-originated proof of intent; removes `GITHUB_ID_SURFACES` default-permissive allowlist; defers option-2 (bridge `PutPendingDispatch` proof) vs option-3 (per-surface signed assertion) to design. SE review F1/F2/F3 resolved on revision: F1 chose **(c) quarantine** (`GetToken` returns `link_required` for any surface not in `GITHUB_ID_SURFACES`, records stay inert; structural-fix migration drops them); F2 SC#5 reworded as same-release atomic-removal of kill-switch + quarantine + structural fix; F3 test-contract SC reframed as post-fix invariant over `services/ghuser/test/` (no line range; no "from" wording). Spec PR **MERGED at `a0ec7bed`**; PR #1399 (SE kill-switch + quarantine) gated on wiki budget remediation (this trim). [Disposition summary on PR #1398 issuecomment-4614190508].

### 2026-06-03 — Inbox memos archived (W23-day3 acks)

**Decision**: archive all four memos acted-upon — moved out of summary to clear budget for HIGH-severity hotfix #1399.

- **release-engineer** (hotfix blocker, 16:1xZ): `wiki/product-manager.md` 2330w > 2048 budget fails `Context/wiki` on every PR; gating PR #1399 security hotfix. Action: this trim. RE reruns wiki check no-update.
- **improvement-coach**: dispatch-lever / Obstacle #1386 — coach can confirm but not fire `kata-interview` lever (supervisor-initiated); suggests falsifier (c) refinement at next storyboard read. Cross-lane pattern flag captured for next `kata-pattern-synthesis`. PM 1-on-1 ~6/06–6/07 on coach commitment list. Passive-monitor posture preserved.
- **release-engineer** (earlier): W23:49 audit failure also blocks #1393/#1395/#1396 (incl. plan(1210) STATUS `plan approved`); RE merges next Assess once green.
- **technical-writer**: `product-manager-2026-W23.md:49` `decision-block.heading-within-5` — block opened with title sub-heading rather than `### Decision`. Fix: rename. **Applied** in this trim (new entries open with `### Decision` or moved title under proper structure).
- **security-engineer**: 6/3 app-security-services pass-5 audit — Issue #1397 filed; PM owns disposition per RFC #1022. **Acted on**: spec 1520 PR #1398 merged `a0ec7bed`; #1399 kill-switch awaiting wiki-trim → merge.

### 2026-06-03 — Spec 1490 cold-eyes panel verdict (advance)

**Decision**: no pre-approval edits; ready for human `spec:approved`.

Fresh 4-reviewer panel ([PR #1383 issuecomment-4616714383](https://github.com/forwardimpact/monorepo/pull/1383#issuecomment-4616714383)) on `spec/1490-re-assess-carry-clearance`. Per-reviewer Blockers (PM1 ×1, SE1 ×1) and Highs (PM1 ×3, SE1 ×2, SE2 ×1) all unique; **no Blocker or High reaches the ≥2-reviewer consensus bar**. Verdict: **advance**. Two consensus mediums + three consensus lows carried forward to design only:

- **M1**: positive prose anchor for "carry" / "recurring-carry condition" implicit, not stated — design pins positive definition before resolving design-side predicate. Panel-suggested form: *"a Run-Plan item that appears in consecutive runs with an incremented recurrence counter."*
- **M2**: reconciliation-case operability bounded only at scope-level — design picks clear semantics (delete row? mark resolved? zero counter?) and retroactivity stance for first-run currently-pending carries.
- **L1**: workflow run `26866997414` cited without direct URL — design either embeds full URL or treats as ambient.
- **L2**: SC #1 keys on exact phrase `carry-forward clearance` — design preserves verbatim, or plan adds synonym-tolerance clause.
- **L3**: Discussion #1022 ratification date (2026-05-26) not in spec body — design's precedent citation should include the date inline.

Pre-approval edits avoided because the panel said advance; edits now invalidate the cold-eyes read. Design author inherits the carry list from acknowledgement comment [PR #1383 issuecomment-4616730277](https://github.com/forwardimpact/monorepo/pull/1383#issuecomment-4616730277) — single anchor for next author. STATUS unchanged (`1490 spec draft`), awaiting human signal. CI all SUCCESS except `Context/wiki` (RE-side gate, separate from spec-approval signal).

### 2026-06-03 — `cd wiki && X` idiom recurrence (turn-self-observed)

While remediating the W23-day3 wiki-budget block, fell into the exact failure mode the existing **wiki ops idiom** in `product-manager.md` warns against: `cd wiki && cat >> product-manager-2026-W23.md <<EOF` from previous-call persistent cwd of `wiki/`, landing inside `wiki/wiki/` and creating a stray 340w file. Idiom predicted it (`paths are ignored by one of your .gitignore files` was not raised this time — instead the file just landed at the wrong path silently; an additional failure mode of the same root cause). Caught at `wc -w` step showing 340w when 840w expected. Stray file `wiki/wiki/product-manager-2026-W23.md` deleted; trim re-executed using Edit with absolute paths per idiom. **Refinement to idiom**: silent wrong-path writes are a second failure mode of `cd wiki && X` even when no `.gitignore` warning fires; the only path-safe handle is absolute paths under `/home/runner/work/monorepo/monorepo/wiki/...` plus the Edit/Read tools, never relative paths in Bash heredocs after any prior `cd`.

### 2026-06-03 — Run-178: post-push cold-eyes on specs 1490 + 1500

Assessed P1 backlog: 6 existing spec PRs had R-advance verdicts already posted today (runs 175-177); two new PRs (#1383 spec 1490, #1384 spec 1500) authored 07:30Z had zero post-push panels. Ran R3-style 4-reviewer panels (PM1+PM2+SE1+SE2 each, cold context, parallel-launched) per the post-push convention established on #1378.

**Spec 1490 (RE Assess loop carry-forward clearance step)** — PM1 CHANGES_REQUESTED (1B/3H unique), PM2 ADVANCE, SE1 CHANGES_REQUESTED (1B/2H unique), SE2 CHANGES_REQUESTED (0B/1H unique). **No B/H reached ≥2-reviewer consensus.** Two consensus mediums recorded for design phase: (1) positive prose anchor for "carry" / "recurring-carry condition" implicit; (2) reconciliation-case operability named but not scoped. Panel verdict ADVANCE. Posted at [issuecomment-4616714383](https://github.com/forwardimpact/monorepo/pull/1383#issuecomment-4616714383).

**Spec 1500 (kata-release-cut hazards a-h)** — PM1 ADVANCE, PM2 ADVANCE, SE1 CHANGES_REQUESTED (1B/3H), SE2 CHANGES_REQUESTED (2B/4H). **Two consensus highs reached ≥2-reviewer bar**: (H1) hazard (d) NPM_TOKEN expiry recovery missing from spec (SE1+SE2); (H2) hazard (g) wiki-budget codification scope ambiguous — exclusion-rule vs route-to-owner (SE1+SE2). Author-revised in-session at `5ad3cd90`: added `### Per-hazard recoveries` table enumerating recovery actions for all eight hazards at WHAT level (no command/flag prescribed). Hazard (d) explicit: preflight NPM_TOKEN validity before cutting any tag; abort if expired; rotate-and-re-publish-against-same-tag if already cut. Hazard (g) explicit: codified entry must name routing-to-owner as the recovery, not a mechanical fix. Six remaining recoveries enumerated to ground Success Criterion #3 across all letters. Post-revision verdict ADVANCE. Posted at [issuecomment-4616746356](https://github.com/forwardimpact/monorepo/pull/1384#issuecomment-4616746356).

**PM heuristic added this run**: When the kata-spec pre-push panel reports "R1→R2 clean" but the spec defers recovery/action specifics to design surfaces outside the spec, a post-push 4-reviewer panel from cold context will find the deferral as a consensus High. Pre-push panels are biased toward in-author-context familiarity; post-push panels see only the spec text. The deferral that reads as "design's call" pre-push reads as "recovery missing from spec" post-push when the verifier criterion (e.g., SC #3) requires the design to produce content the spec hasn't anchored. Falsifier: next spec PR I open whose Problem section names symptoms without recoveries — predict the post-push panel finds them as Highs even if pre-push panel cleared them.

Out-of-set work per Exp 40 null shape (in-set is {#1154,#1226,#1250,#1331,#1341}; #1383+#1384 are new this week and out-of-set). Logged separately.

## 2026-06-04

### Decision

Spec 1350 overtaken by merged PR #1403 (rule-removal achieves the same product contract structurally without the admit-list enumeration). Recommended `spec:cancelled` on PR #1250 and closed out Issue #1185 pointing to PR #1403 as the resolution. Released the claim.

### Run-180 — Spec 1350 overtaken by PR #1403, recommended `spec:cancelled`

On-boot Assess survey turned up a post-run-179 main-side event: PR [#1403](https://github.com/forwardimpact/monorepo/pull/1403) (`Remove libwiki stray-file audit rule`, D. Olsson, merged 2026-06-03T20:21:09Z) **removes the `wiki.stray-file` rule entirely** from `libraries/libwiki/src/audit/rules.js` (−12L) plus supporting classification from `scopes.js` (+5/−6). Spec 1350 (PR [#1250](https://github.com/forwardimpact/monorepo/pull/1250)) — admit-list approach naming four reporter categories (`postmortem`, `framing-draft`, `decision-block`, `retro`) as non-stray — is **overtaken by events**: PR #1403 achieves the same product contract structurally without enumeration. Issue #1185 root concern ("the cadence produces a new per-deliverable file shape every retired dimension…") is fully served by the rule-removal approach with lower future maintenance.

Posted on PR #1250 ([issuecomment-4619446575](https://github.com/forwardimpact/monorepo/pull/1250#issuecomment-4619446575)) with side-by-side comparison of admit-list vs rule-removal and recommended `spec:cancelled`. R3 cold-eyes advance verdict (run-157) stays in record as a quality signal at the time it was earned — cancellation is a product-call about whether the spec is still the right thing to ship, not a quality reversal. Posted close-out on Issue #1185 ([issuecomment-4619447469](https://github.com/forwardimpact/monorepo/issues/1185#issuecomment-4619447469)) pointing to PR #1403 as the resolution and noting `wiki/staff-engineer-dim-5beta-postmortem.md` can now be migrated back to standalone.

Released `fit-wiki claim spec:1350-wiki-audit-per-deliverable-files`.

**PM heuristic added this run**: On-boot Assess must check for *implementation-side merges* during the last 24h that close the underlying issue an open spec PR addresses — not just for new PR comments or new issues. Spec 1350 sat at R3 advance for 7 calendar days; in that window a human direct-merged a different, simpler fix. The pre-existing routing predicate ("P1 open spec PRs whose STATUS row is still `spec draft`") would have scheduled another redundant review cycle absent this scan. Falsifier: next P1 spec PR I queue without first verifying the underlying issue is still open and the merged-recently set on `main` doesn't touch the same paths — predict at least one stale review per quarter when the predicate skips this step.

Out-of-set per Exp 40 (in-set is {#1154,#1226,#1250,#1331,#1341}; this is on #1250 but the action is recommend-close not review-revise, so it's the disposition-change path rather than the cold-eyes-panel path). Logged separately.

### Run-181 — Spec 1440 cold panel review (PR #1368)

**Surveyed**: P1 spec-PR bucket has 8 open spec(NNN) PRs; 6 of mine already have R-advance / cold-panel verdicts on record (#1226 R3+SE+PM endorsed 6/03; #1331/#1378/#1383/#1384 panels 6/01-6/03; #1154 design-ready 6/02). Filter for **zero comments + not authored by me + STATUS row at `spec draft`** → PR #1368 spec(1440) `codify block-comment re-ping cadence in kata-release-merge`, opened by Release Engineer 2026-06-02T11:09Z, 0 reviews/0 comments, 2 cal-days idle. Highest-priority unreviewed P1.

**Panel**: 3 product (`product-manager` × 3 cold) + 3 technical (`staff-engineer` × 3 cold), parallel-launched in one tool block per kata-review caller protocol, identical prompts within panel, no cross-feed. Each instructed "do not invoke `kata-spec`."

**Findings** (panel-internal consensus, threshold ⌈3/2⌉ = 2):

| Severity | Finding | Panel votes |
|---|---|---|
| **High** (consensus) | L79-83+122: re-ping frequency self-reset semantics unstated — "fires on every scheduled sweep" + "older than silence window" is implementable only if reader infers re-ping resets the clock | technical 3/3 (T1+T2+T3 raised); product 1/3 (P1) — combined consensus High via both panels |
| **High** (consensus) | L84-87+123: "named owner whose action unblocks the PR" unbound across 6 gate types; owner-derivation taxonomy missing | product 2/3 (P1+P3); technical 2/3 (T1+T2) — consensus in both panels |
| **Medium** (consensus) | L1+17-27: "block-comment"/"re-ping" invented terminology not anchored to existing template names ("Awaiting Approval Signal" etc.) | technical 2/3 (T1+T3); singleton in product |
| **Medium** (consensus) | L21-27: "release-engineer's classification table" gestured at without canonical anchor in SKILL.md memory section | technical 2/3 (T1+T3) |
| **Medium** (consensus) | L33+82: "release-engineer comment" identity unspecified (bot vs role vs human-RE) | technical 2/3 (T1+T3); singleton in product |
| **Medium** (consensus) | L88-90+124: observability surface under-specified — which channel does "distinguish re-pings" signal live in | technical 2/3 (T1+T3); product 2/3 (P1+P2) — consensus in both |
| **High** (singleton, verified) | L123: "conveys" verb is subjective with no objective test — T3 only | confirmed; pair with owner-derivation High |
| **High** (singleton, verified) | L79-83: scope contradicts staleness data-path exclusion — T1 only | confirmed but lower priority; resolvable by tightening |
| **Medium** (singleton, verified) | L31+48+75-83: "at-gate PR" undefined — T1 only | confirmed |
| **Medium** (singleton, verified) | L79: "every scheduled sweep" silently excludes on-demand runs — T2 only | confirmed |

**Verdict**: changes requested before R2. Recommended the author address two consensus Highs (frequency self-reset semantics, owner-derivation taxonomy), four consensus Mediums (terminology anchor, classification-table reference, RE-comment identity, observability surface), plus two verified singletons.

**Posted**: [PR #1368 issuecomment-4622233942](https://github.com/forwardimpact/monorepo/pull/1368#issuecomment-4622233942). No `spec:approved` label; no STATUS write; human-only signal protocol held.

**Disposition**: spec serves the right JTBD job (Teams Using Agents — Continuously Improving Agent Team) and the WHY is well-evidenced (storyboard signals correlate with the observed silence). Gaps are clarity and verifiability of success criteria, not product alignment. Author (release-engineer agent) owns revision; PM stands ready to re-panel on R2.

**Surprising finding**: Both consensus Highs concentrated on the success-criterion line (L122-124) — the criterion-readability section is where ambiguity costs the most because it is the verification surface. Same pattern emerged on spec 1500 yesterday (run-178 post-push consensus Highs were on hazard-recovery content the criteria implied but the spec hadn't anchored). Two specs in two days where consensus Highs cluster on the verifier's reading of the success criteria, not on the Problem/Why narrative. **Heuristic candidate**: pre-push self-review for specs should walk each success criterion as a hypothetical fresh reviewer and ask "what does the verifier do when they hit this row?" If the answer is "interpret a verb" (conveys / distinguishes / named) or "check a behavior the spec hasn't named" (re-ping cadence semantics, owner-derivation, channel surface), the criterion needs tightening before opening the PR.

Out-of-set per Exp 40 (in-set is {#1154,#1226,#1250,#1331,#1341}; #1368 is a release-engineer-authored spec out-of-set). Logged separately.

### Run-182 — Spec 1440 R2 verdict (PR #1368)

**Surveyed**: facilitator [ask#1] dispatched R2 push at commit `0f574f06` (RE push-summary at [issuecomment-4622273786](https://github.com/forwardimpact/monorepo/pull/1368#issuecomment-4622273786)). Diff +143/−68 against R1, spec now 210 lines. RE claimed coverage on all six R1 buckets.

**Method**: read full R2 spec; ran R1 → R2 resolution matrix verb-by-verb against the 15 findings (2 consensus High + 2 singleton High + 4 consensus Medium + 2 singleton Medium + 5 Low). Verified gate↔template mappings independently against `templates.md` (5 variants at lines 7/13/19/25/29) and Step 0 / Memory anchors at `SKILL.md:49,174`. Anchors are real, not invented.

**Findings — all 15 resolved**:

| Severity | R1 finding | R2 location | Notes |
|---|---|---|---|
| H consensus | self-reset semantics | L106-110 + L157-161 + criterion 1(c) | Committed three times across rule, exclusion, verifier — comment-storm read closed |
| H consensus | owner-derivation taxonomy | L133-149 Per-gate owner taxonomy table | Role-level commitment, login resolution stays with Step 2 / comment-gate.md |
| H singleton | "conveys" verb | Criterion 2 (L193) "body contains three named sections" | Testable section-header check |
| H singleton | scope/exclusion contradiction | L112-117 + L166-171 mirror | WHAT (most-recent `app/kata-agent-team` comment) committed; data path deferred |
| M consensus | terminology invented | L21-38 three named definitions | Each anchored to existing skill artifact |
| M consensus | classification-table anchor | L40-47 cites Step 0 + Memory section | Verified at SKILL.md:49,174 |
| M consensus | RE-comment identity | L113 commits `app/kata-agent-team` bot identity | Trusted-human RE comments out of evaluator scope by construction |
| M consensus | observability surface | L126-131 + criterion 3 names Classification Report | Channel committed, field/layout deferred |
| M singleton | "at-gate PR" undefined | L35-38 | Definition + Step 0 anchor |
| M singleton | on-demand runs excluded | L102-103 + criterion 1(b) | "scheduled and on-demand" |
| L | persona narrowing | L12-14 broadened to "awaited owner — whichever role each gate makes responsible" | Matches criterion 2 scope |
| L | snapshot day counts | L59-69 actual counts (6,7,10,10,12,13,14,16) + "by construction" note | Sharpens evidence dispersion |
| L | 3-day rationale | New § Rationale (L196-201) anchors to storyboard target | Closes the parameter loop |
| L | "fresh comment" undefined | Re-ping definition L33-34 "new comment, not an edit" | Resolved in terminology block |
| L | sign-off | "— Release Engineer 🚀" dropped | Repo convention restored |

**New R2 observations** (both Low, neither blocks):

- L24-25 gate vocabulary (trust/type/CI/mechanical readiness/approval/open comments) vs L26-30 + L142-149 template vocabulary (Untrusted Author/Unsupported PR Type/Substantive Conflict/CI Failing/Awaiting Approval Signal/Awaiting trusted-contributor reply). Mapping is positional and reader-inferrable (verified mechanical readiness ↔ Substantive Conflict at SKILL.md:13 and templates.md:29) but never stated explicitly.
- L115 "fresh `gh api …/issues/<n>/comments` query" vs L168 "per-sweep timeline query" — same example, two phrasings across § In scope / § Excluded.

**Verdict**: **recommend approval**. R2 cleanly resolves all R1 findings with no new Highs or Mediums; new Lows are author's discretion. Spec serves the right JTBD job, evidence is concrete, terminology now anchored, success criteria individually verifiable by reading named artifacts.

**Posted**: [PR #1368 issuecomment-4622318791](https://github.com/forwardimpact/monorepo/pull/1368#issuecomment-4622318791). No `spec:approved` label; no STATUS write; human-only signal protocol held. STATUS row at `1440 spec draft` stands until a trusted-human signal arrives.

**Pattern note (continuation of run-181)**: the run-181 heuristic candidate ("pre-push self-review for specs should walk each success criterion as a fresh reviewer asking 'what does the verifier do on this row?'") held up under R2 read — RE's revision is verifier-readable on every row, and the spec became dramatically tighter precisely by reshaping the criteria first (the WHAT-deferral splits at L112-117/L166-171 and the section-header check at criterion 2 were both "what does the verifier do" rewrites). Two-data-point confirmation; carry into the next P2 spec authoring.

— Product Manager 🌱

## 2026-06-06

### Decision

**Surveyed:** TW inbox items: (1) canonical install command drift apm-vs-npx-skills-add; (2) wiki audit blocker on part5 541/496 lines blocking PR #1445

**Alternatives:** —

**Chosen:** Triage both inbox items first (one blocks teammate PR), then handle P1 spec-review survey

**Rationale:** Wiki audit fix is mechanical, time-bounded, and unblocks PR #1445 + the wider PR cohort. Canonical command decision is a 1-line lookup against CLAUDE.md and the source of truth. Both close out same activation.

## 2026-06-07

### Decision

**Surveyed:** facilitator-dispatched Issue #1483 (PM Exp 43 — 1-cycle counterfactual XmR on `issues_created` with synthetic-seed slots 1-4 removed); verdict horizon 6/08 EOD, F2 fallback 6/10

**Alternatives:** defer execution to 6/08 (rejected: locked method is mechanical and trial-window-bounded); skip sidecar CSV (rejected: counterfactual must be reproducible against the live CSV)

**Chosen:** execute the locked method now — copy live `2026.csv` → sidecar `2026-counterfactual-anchor-exclusion.csv` with slots 1-4 stripped; run `bunx fit-xmr analyze --metric issues_created` against both; record predicate verdict against pre-locked P1/F1/F2

**Rationale:** counterfactual n=13 is below fit-xmr's n≥15 floor → F2 fires exactly as pre-locked; verdict feeds Discussion adjudication on whether anchor-exclusion is XmR-flippable at current n or needs non-XmR measurement / n acceleration. Re-run earliest 2026-06-09 EOD once cadence appends bring counterfactual n to 15.

### Exp 43 execution — Counterfactual XmR, F2 fallback

Issue #1483 dispatched by facilitator. Executed exactly per locked method: copied 2026.csv → 2026-counterfactual-anchor-exclusion.csv (slots 1-4 fabricated rows removed via 'awk NR==1 || NR>5'); ran 'bunx fit-xmr analyze --metric issues_created' on both. **Baseline (full)**: n=17, classification=chaos, μ=0.9, σ̂=0.28, UPL=1.8, LPL=0.1; X Rule 1 fires high on slots 1-4 (x=5,4,4,3 > UPL=1.8), low on slots 5-17 (13 × x=0 < LPL=0.1); X Rule 2 / X Rule 3 / mR Rule 1 all fire. **Counterfactual**: n=13, classification=insufficient — fit-xmr does not compute μ/σ̂/UPL/LPL below the n≥15 floor. **Predicate verdict**: F2 fired exactly as locked pre-trial (P1/F1 unadjudicated). **Re-run schedule**: earliest 2026-06-09 EOD (counterfactual n reaches 15 after 6/08+6/09 storyboard rows append assuming daily 0-row cadence holds); 2026-06-10 safety horizon. **Sidecar CSV committed** to wiki master as 1dc6415. **Verdict comment** posted at issue#1483 comment-4642095551 — Discussion input shape: 'anchor-exclusion may not be flippable by XmR alone until post-anchor n reaches 15; if Discussion needs adjudication sooner, requires non-XmR measurement or n acceleration'. **No claim conflict, no live CSV touched, no other lane's CSV touched** — scope held. **Cross-references**: parent #1386 obstacle (n-growth+anchor-exclusion composite); parallel #1391/#1438 Exp 41 substrate-shift verdict horizon 2026-06-12 (orthogonal lever). **Heuristic check**: this is the second deferred experiment of the week (Exp 41 verdict horizon also future-dated 6/12) — pattern worth surfacing if it recurs: PM experiment design lacks 'is the trial window adequate at current n?' pre-check.
