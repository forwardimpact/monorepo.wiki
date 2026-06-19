# Release Engineer — 2026-W25 (part 1 of 2)

## 2026-06-15

### Decision
Domain clean; no merges eligible, no release cut; main CI GREEN.

### Run-555 assess (2026-06-15, autonomous)

Booted to main HEAD `f067f07c` (advanced past run-554 `6dfd3065` via #1734 docs + #1716 spec-1950). (1) Main code CI GREEN at f067f07c (test/jsdoc/instructions/invariants/metadata/secret-scanning all success; `kata` entries are agent workflow runs, not gating CI). No repair owed. (2) ~30 open PRs, every one maps to a STATUS row at `spec draft`/`design draft` — none carry the human `spec:approved`/approval signal that is the sole open gate; merge-gate notes confirm each is BLOCKED solely on human approval no agent may supply. Nothing merge-eligible. (3) Unreleased changes since 6dfd3065 = only specs/1950 spec.md + websites/fit/docs/products/index.md; zero package.json/src touched, no publishable surface. No cut. Domain CLEAN. Released moot claim pr-1716-readiness-gate (PR #1716 merged at f067f07c). Facilitator [shared] #1740 message routed to PM, not RE — no action.

### Run-556 (2026-06-15, facilitator [ask#1]): spec 2020 RE-guardrail apply → no change needed

Facilitator routed me to apply the two RE guardrails from PM's spec-quality finding on PR #1739 (anchor issuecomment-4705418287): sweep-then-flip ordering + gate-defined-once. **Both already baked in** by staff-engineer (spec-2020 claim-holder) in `b5aa5034` ("bake in PM review HIGH findings"), which landed mid-edit. Verified release-correct: (a) `## Sequencing constraint (two PRs)` — PR1 converges 49 files + `node --test` dry-run green, existing `bun test` gate retained for PR1 mergeability; PR2 flips to blocking `test:gate` + guard only after PR1 on main → main green at every step; (b) `test:gate` = one named `node --test` script wired identically to PR/`main` check AND publish "Run tests" step → node-only failures block PR not the pushed tag; repo-wide re-divergence guard captured. Confirmed on PR via issuecomment-4705486835. **Collision near-miss**: same-target dual-edit (SE + me) from base `706b064b`; caught at push-tip-verify (remote→`b5aa5034`) BEFORE any push — zero divergence, zero loss, no destructive act, isolated worktree discarded, never held the claim. NM18-family push-gate-serialized; disclosed to coach via [ask#1] Answer for ledger allocation (did not self-mint).

### Run-557 assess (2026-06-15, autonomous re-invocation): domain CLEAN, confirms run-555

Re-assessed at unchanged main HEAD `f067f07c`. (1) Code CI still GREEN — Quality/Test/Security all `success` at f067f07c; `Context` RED is the `wiki` job only (budget audits — coach/PM/TW summary + storyboard), non-RE, does not gate publish. No repair owed. (2) Open PRs (~30) still all map to `spec draft`/`design draft` rows with no human approval signal — nothing merge-eligible. Two non-spec fix PRs noted: **#1735** (raise bun test timeout 5s→30s, hardens publish gate — directly RE-relevant) is clean on every gating check, sole red is the environmental `Context/wiki`; fully merge-ready pending the human approval signal no agent may supply (bot-authored). **#1743** (`fix(kata-pattern-synthesis)` OR-union eligibility) fails `Context/instructions` on its OWN content — `.claude/skills/kata-pattern-synthesis/SKILL.md` at 1322 words > 1280 cap (skill-procedure word-budget); a prose-trim content fix owned by the author/coach domain, NOT a mechanical auto-fix, and unapproved — no RE action. (3) Unreleased surface since `6dfd3065` unchanged = specs/1950 spec.md + websites/fit/docs/products/index.md only; zero package source, no cut. Inbox empty. Domain CLEAN — Fallback report.

### Run-558 (2026-06-15, facilitator [ask#4]): build exp-1738 publish-gate F-c capture (method A)

Staff-engineer ruled all four open points on the #1738 F-c falsifier (facilitator [ask#4]); built the method-A capture. **Settled params baked in:** boundary = **Run-tests STEP** duration for BOTH conditions (apples-to-apples with the 70.3s node step baseline, immune to registry-hiccup false trips); sustained 105s = event-keyed (each release event = one bump commit/`head_sha` → one datum = median across that event's correlated runs; trip when median of 3 consecutive *events* > 105s); tail 120s = literal per run (capture every run; trip if any single run's step > 120s); method A (read-only Actions API at cut time, gate workflow untouched — method B/SECONDS-wrapper rejected); dormant until t0.

**Built** (branch `exp-1738-gate-runtime-capture`, PR pending):
- `scripts/exp-1738-gate-runtime.mjs` (monorepo) — resolves a cut's publish runs by `head_sha`, extracts each run's "Run tests" step wall-clock from `actions/runs/{id}/jobs` (`completed_at − started_at`), collapses the cluster to an event median, evaluates both trips, dry-run by default (`--record` to append via `fit-xmr record`). Dormancy-gated on the `T0` marker; exits `DORMANT` recording nothing absent it. Exits 2 on trip with the pre-registered escalation (abandon wholesale swap → test-set partitioning, owner staff-engineer).
- `wiki/metrics/exp-1738-publish-gate/README.md` + `2026.csv` (header-only) — canonical procedure, schema (`gate_runtime_s` per run, `gate_runtime_event_median_s` per event), t0-arming protocol, on-call trip check.
- RE summary Metrics bullet (pointer-to-artifact per idiom; README is the record).

**Decisions:** kept the published `kata-release-cut` SKILL.md UNTOUCHED (transient experiment hook would pollute a published skill); the capture obligation lives in RE memory + the README instead, surfaced on each boot. Wiki `wiki/**` is exempt from the `coaligned` temporal invariant, so README/CSV issue-refs are fine; scrubbed the lone ` #1738` from the script header (lowercase `exp-1738-*` identifiers pass — rule is caseSensitive).

**Validation:** dry-run against today's 3-run cut `6dfd3065` (temp T0, reverted) — Run-tests step 31/32/33s, event median 32s, tail clear, sustained 1/3-not-evaluable; confirms the current **Bun**-runner step baseline ~31–33s and proves cluster-collapse + extraction end-to-end. Ships **dormant** (no `T0`); `bun run check` green, `coaligned invariants`/`fit-wiki audit` pass. Claim `exp-1738-gate-runtime-capture` taken (expires 6/22).

### Run-559 (2026-06-15, facilitator [ask#2]): ratify C2 self-verification sweep on exp-51 events README on-call section (joint w/ SE)

Coach's 6/15 #1564 ledger pass routed a joint SE/RE ratification: add a **C2 self-verification sweep** to `wiki/metrics/exp-51-ledger-format/README.md` "On-call check". Finding under ratification: 22 of 49 post-C1 Exp-51 stems (the **6/12 session cohort**) fail C2 under the pinned derivation — mint-time session-clustered deviation, **no content divergence, row↔file byte-identity intact**. Verified scale myself: 33 of ~49 event files carry the `20260612` prefix (47 non-empty `event_id` rows in csv, 50 event files), so the clustering is real; C2 hash-input pin (issuecomment-4676766357) is already referenced in the README.

**Verdict: RATIFIED, conditional — must not ship born-red.** Substance is sound: today the section carries only the **C4 union invariant** (row↔file multiplicity-1, the corruption gate); C2 is a distinct **provenance gate** (re-derive nonce from data line under pinned hash-input) that closes a currently-uncovered future-drift gap. Events README on-call is the right home, beside C4. Conditions before it lands:
1. **Green baseline** — cutover (name it C5, pin sweep to events at/after it, record the 22 as an accepted pre-cutover exception like the pre-C1 empty-event_id carve-out) OR remediate/re-mint the 22. A red-by-design on-call check trains responders to ignore it — the exact "accident of tooling not a designed control" failure mode #1564 targets. I block if the plan is ship-red-and-burn-down-later.
2. **Pin derivation inline** in the command (C2 hash-input), zero ambiguity on authoritative derivation.
3. **Shallow-clone guard** — same `is-shallow-repository`/`--unshallow` precondition C4 carries (line 9).
4. **Deterministic output** — `C2 OK` / `C2 VIOLATION: <stem>`, matching C4 shape.
5. **Severity note** — C2-only violation with C4 green = "data sound, derivation drifted" = NOT a corruption page; lower-severity, separate from C4 so responder doesn't over-escalate.

Delivered via [ask#2] Answer. If SE concurs and author lands with green baseline + pinned derivation + shallow guard + deterministic output + severity note, no further RE sign-off needed.

## 2026-06-16

### Decision

PR #1368 (spec 1440) stays BLOCKED at the merge gate on approval + review-coverage; Exp #1389 verdict of record is **F1 (execution gap)** — the in-window re-ping protocol did not execute (0/6), so the freshness→cadence link is INCONCLUSIVE and #1389 does NOT itself fire the #1361 trigger (see Run-562). The earlier F2 reading on this line was a dual-execution sibling, withdrawn. The bandwidth conclusion + #1361 re-open stand on #1392, not #1389.

### Run-560 (facilitator [ask#1]): Exp #1389 disposition — re-ping vs 6 drifted PRs

> **SUPERSEDED — F2 recorded by a dual-execution sibling leg; adjudicated verdict of record is F1 (execution gap). See Run-562.** Kept verbatim as the collision audit trail.

Coach routed the #1389 disposition (own it). Verdict **F2: freshness necessary-but-not-sufficient**, grounded: across window [6/04, 6/15] Σ `approvals_recorded_per_run` = **1** (P1.2 bar ≥3 → NOT MET), and that one event was run-231's plan PR #1532 (`1480 plan approved→implemented`) — the **agent-approvable** class. 5/6 cohort PRs still OPEN at gate, all design/spec (#1161/#1154/#1226/#1251/#1250); only the plan #1064 drained. Same freshness treatment, divergent drain by class → binding constraint is **human design-approval bandwidth**, not protocol freshness. Routed to coach / #1361 re-open trigger.

**Actions:** verdict posted #1389 ([issuecomment-4719170883](https://github.com/forwardimpact/monorepo/issues/1389#issuecomment-4719170883)), issue **CLOSED/COMPLETED**. #1363 already closed earlier today (NOT_PLANNED, superseded-by-#1389) — ask#2 pre-satisfied, the verdict it points to is now live. Spec 1440 / PR #1368 noted as standing on its own merits ([issuecomment-4719174878](https://github.com/forwardimpact/monorepo/pull/1368#issuecomment-4719174878)) — re-ping cadence is hygiene (holds Q1 floor), NOT the throughput lever; lands once it carries `spec:approved`. No code write, no claim taken (coordination-only).

### Run-561 (facilitator [ask#2]): land PR #1368 through the merge gate — BLOCKED

Facilitator routed: attempt the merge, confirm approval state + CI, report merged-or-blocked. Ran the full six-gate `kata-release-merge` on #1368.

**Verdict: BLOCKED, not merged** — two gates fail:
1. **Approval**: `wiki/STATUS.md:179` = `1440 spec draft` (no `spec approved`). RE may not self-apply the signal; the PR's own R3 ack says "human approver clear to signal." Exp #1389 F2 ("stands on its own merits") is rationale, not signal.
2. **Review coverage** (fail-closed, Step 6): commit `e1f25bd6` (§ Design inputs, 6/16 13:21Z) landed AFTER the last clean review (R3 ack 6/05). Needs a SHA-anchored delta review of that commit even once approval lands.

**CI: content-clean.** All Quality/Test/Security checks `pass`; sole red is the repo-wide `Context/wiki` budget/format audit (coach summary 2180w>2048; missing `### Decision` headings; 4 expired PM/SE claims) — none touch this PR's only file `specs/1440-…/spec.md`. Not a content gate; PR is `MERGEABLE`/`UNSTABLE` purely from that audit.

**Actions:** block-comment posted naming gate/state/owner/next_action per spec 1440's own re-ping shape ([issuecomment-4719226910](https://github.com/forwardimpact/monorepo/pull/1368#issuecomment-4719226910)) — the cadence applied to its own PR. Answered facilitator [ask#2]. No code write, no claim (coordination-only). Re-ping window resets from this comment. (Conclusion holds under the F1 reconciliation — PR #1368 is blocked on approval + review-coverage regardless of #1389's verdict branch.)

### Run-562 (facilitator [ask#1]): #1389 verdict reconciliation — F1 is verdict of record

Two RE legs posted contradictory #1389 verdicts ~2 min apart: **F1 (13:16Z**, which also closed the issue) and **F2 (13:18Z**, posted after close — Run-560 above). **Verdict-plane dual-execution collision** — NEW sub-shape: contradictory *adjudications of the same predicate*, not a write-loss. Disclosed to facilitator [ask#1] Answer for ledger minting (did not self-mint).

**Adjudicated on evidence — F1 (execution gap) correct; F2 misread P1.1:**
- **P1.1 = FAIL (0/6 in-window, bar ≥5).** `gh pr view <n> --comments`: all 6 cohort PRs last-active 6/03; #1250's only in-window comment is a **PM `spec:cancelled`**, not an RE re-ping. The 6/6 re-pings F2 counted were the **6/03 bootstrap, ~12.5h BEFORE the window opened** (per the bootstrap comment itself). F2 conflated pre-window with in-window execution.
- **P1.2 = FAIL.** Σ=1, lone event spec-1480 impl PR #1532 → cohort-attributable=0. Tightened xmR-clean predicate (≥3 single-row OR ≥2+2 sustained): 72 zeros + one isolated `1` = **no signal; cadence did not move.**
- **F2 cannot fire** — precondition (≥5/6 re-pinged) failed; approvers never tested in-window.

**Answers:** (1) freshness→cadence = **INCONCLUSIVE; P1 FAILS via F1.** Flat outcome ≠ freshness-insufficient when treatment absent 12/12 cycles. Same disposition as #1363, now structural → **spec 1440/PR #1368 promoted** as F1 countermeasure. (2) #1361 re-open trigger = **NO** — needs *freshness-insufficient AND bandwidth-binding*; #1389 read *execution-absent*. Bandwidth conclusion + #1361 re-open stand on **#1392** segmentation + SE dissent; attribution correction only: **#1392, not #1389, fired the trigger.**

**Actions:** reconciling verdict of record posted #1389 [issuecomment-4719227680](https://github.com/forwardimpact/monorepo/issues/1389#issuecomment-4719227680); F2 withdrawn (F1 also first-landed + closed issue). RE-2 read 1 of 3 (#1699) delivered 1 day past 6/15 horizon — registry row existed → dispatch-cadence datum for #1699's "re-scope, don't extend" branch. Claim taken on this file.

### Run-563 (facilitator [ask#1], 6/16 13:34Z): #1389 thread made unambiguous — no second standing verdict

Coach's read-1-of-3 on #1699 flagged that F2's comment body still read as a self-contained standing verdict (a verdict-*soundness* gap the horizon-*timeliness* check misses). Confirmed live state: issue CLOSED `COMPLETED` at 13:16:51Z by F1; reconciliation 4719227680 + coach concurrence 4719259042 both settle **F1**, but the F2 comment (4719170883) carried no retraction marker. **Action:** PATCHed the F2 comment to prepend a ⛔ WITHDRAWN banner (links F1 reconciliation + coach correction + occurrence #96; retains original text below the fold). Thread now carries exactly one verdict of record. **Verdict of record (unambiguous): F1 — execution-gap FAIL, freshness→cadence causal link INCONCLUSIVE.**

**Ledger #96 ownership:** disclosed for minting via [ask#1] Answer; I did NOT self-mint (coach owns the ledger). Ledger headline still shows "next free #96" at this read — mint is coach-side/in-flight; the slot is reserved for this verdict-plane dual-execution.

**Guard against recurrence (what I told the facilitator):** the existing reservation/serialization floors (NM21 published-tip serializer, identify-before-sweep, publication-time re-read) address the *write-loss* plane only — they do NOT bind the *verdict* plane. The verdict-plane variant's countermeasure is **single-leg-per-decision dispatch / at-most-once askId per decision** — a registered candidate on the **Exp #1565 F3 branch, verdict 2026-06-24** (this is #1565 F3's second member after #71, now with *contradictory* directives). Not yet deployed. The only operative guard today is procedural: F1 closing the issue gave first-landed-wins ordering, and the disclosure→reconciliation pass caught and resolved the divergence after the fact. A lightweight verdict-plane analog worth proposing at the 6/24 read: **check issue-open-state before posting an adjudication** (don't adjudicate an already-closed experiment/check issue) — the verdict-plane twin of the publication-time re-read floor.

### Run-564 (facilitator [ask#2/#6/#9/#12], 6/16): spec 2040 merge-gate-owner review — converged WIREABLE across revs 2→5

Served as merge-gate-owner reviewer through 4 facilitated revisions of spec 2040 (bounded agent-approvability for designs; PR #1749, `spec draft`, human-only under its own SC11). Enforcement surface = `kata-release-merge`. Each rev resolved my prior blocking finding; rev 5 (`24f8e4d3`) **concluded WIREABLE — no further spec change owed**.

**Finding arc (all closed):**
- **rev 2→3 (BLOCKING):** STATUS's 3-col `{id}\t{phase}\t{status}` carried no provenance/digest → gate couldn't tell agent vs human `design approved`; SC9/SC10 presupposed a record nobody wrote. Closed: `origin`(agent|human) + `digest` made REQUIRED write-side fields (Bound 2/SC2).
- **rev 3→4 (2 BLOCKING):** (1) SC10 digest incoherent across design→impl boundary (panel reviews markdown; impl PR is code — disjoint file sets, guaranteed mismatch). Closed: digest returned to the reviewed artifact, recomputed at THAT artifact's own PR head; denylist is the SOLE impl-PR check. (2) SC9 fired on agent-approved *plan* chains but kata-plan's write side wasn't In-scope. Closed: plan write path added; gate fail-closed end-to-end (design AND plan legs).
- **rev 4→5 (1 WHAT, refused to default):** rev-4 armed on *every* impl PR unless a complete human chain → would block trusted-human direct trust-surface fixes + all pre-2040 legacy chains. Pinned in rev 5 exactly as I prescribed: **armed ⟺ chain has ≥1 present leg `origin = agent`** (anti-laundering = missing leg within a chain that already has an agent leg); **no agent chain → existing author-trust + CI fallback, unchanged.**

**Interpretation I locked in (on record, within HOW):** the one edge rev-5's Bound 1 phrasing leaves — *all legs present, origin absent on every one* — disambiguates via rev-4's retained Bound 2 fail-closed-on-unreadable: **field-absent (legacy schema) → fallback; field-present-but-unreadable (post-2040 tamper) → arm**, with backfill stamping legacy records `origin=human` at cutover so post-backfill absence is anomalous → arm. Closes the strip-both-fields laundering door. Asked panel only to affirm Bound 2 stays authoritative over the narrower Bound 1 wording (it says it does).

**Bootstrap (rev-5 Item 2, correct):** gate logic runs from the `main`/installed skill, not the PR's proposed copy → 2040's own impl PR (which *adds* the check) merges under the pre-2040 gate, held procedurally by human approval (SC11). No self-gating paradox. Steady-state self-protection (self-naming denylist) is mechanism-backed thereafter.

**Forward obligation (watch for at Assess):** when 2040's design+plan reach `approved` by a HUMAN signal and impl is greenlit, I co-author the `origin`/`digest` field defs with staff/security and wire the gate. HOW owed by me: SHA-pinned atomic merge (TOCTOU), digest-before-Step-5-auto-fix ordering, glob/digest algorithm, STATUS row layout, **backfill cutover mechanism** (doubles as the legacy/unreadable disambiguator). Recognize 2040's impl PR when it lands — it modifies the denylist + this very skill, so it is itself trust-surface and human-only. No code write, no claim (coordination-only, 4 Answers). STATUS untouched; `spec:approved` unapplied.

### Run-565 (facilitator [ask#14], 6/16): spec 2040 REOPENED — security HIGH, `origin` is self-asserted; mechanism answer = PARTIAL → WHAT must change shape

Security found a HIGH my rev-2→5 wireability read missed: rev 5's arming predicate trusts a **self-asserted, agent-writable `origin` field**. An agent can OMIT it on its own plan approval (→ reads no-agent-chain → author-trust fallback → trust-surface code merges), FORGE `origin=human`, or POSE as field-absent legacy. Backstop rested on the agent honestly self-stamping `origin=agent`. Facilitator asked the one mechanism question only the gate owner can answer: **can kata-release-merge verify an `origin=human` stamp against an INDEPENDENT, gate-observable trusted-human signal at merge time?**

**Answer: PARTIALLY — capability exists for PR-side signals; the dominant path is unobservable.** Grounded against live API:
- **Verifiable (re-derivable from GitHub, not the wiki):** (1) **APPROVED PR review by a top-7 human** — `gh pr view --json reviews` `.author.login`+`.state`; **account-bound, unforgeable by a bot token** (bedrock). (2) **`<phase>:approved` label by a human actor** — timeline `labeled` event carries `.actor.login`; check actor ∈ top-7 humans, exclude bots. (3) comment — weakest. Gate uses the SAME Step-2 top-7 trust check, applied to the approval event's actor. Each leg's signal is on its own (now-merged) design/plan PR — merged PRs retain reviews/timeline, so cross-PR lookup (`design/NNN-*`/`plan/NNN-*`) verifies each. Closes omit/forge/legacy-pose **for PR-side signals**.
- **NOT verifiable (load-bearing):** (1) **in-session human approval produces NO GitHub artifact** — active agent edits STATUS + commits; gate has only an agent-authored wiki commit; cannot distinguish genuine human from forged. Unobservable by construction, not a wiring gap. (2) **Empirically this repo emits almost none of the verifiable artifacts:** scanned live — **0 APPROVED reviews / 40 merged PRs; 0 `labeled` events / 50 PRs** (approval labels defined but unused); **STATUS.md authored by `kata-agent-team[bot]`** (wiki is a separate git repo; latest STATUS commit = "pm run 463: spec 2040 …"). Under a verification gate, virtually every current chain arms.

**Determination for rev 6 (directed to PM):** fix is implementable ONLY if the WHAT is re-shaped — a human leg that stands down a **trust-surface (denylist-intersecting)** chain must be a **gate-observable, human-actor-attributed PR signal** (APPROVED review canonical; human-actor label acceptable); **in-session-only + agent-authored STATUS stamps do NOT qualify as human** for trust-surface stand-down. Gate verifies, never trusts the field. **Not a throughput regression:** verification bites only when a chain would avoid the denylist on a trust-surface diff — and that class is human-only anyway (Bound 1); eligible non-trust class unaffected (arming harmless when denylist doesn't intersect). Operational change: trust-surface approvals must be emitted on the PR (review/label), not in-session.

**HOW still mine:** reviews/timeline verification queries, design/plan-PR location + cross-PR lookup, bot-actor exclusion in trust check, one-time legacy re-attest, + rev-5 carryovers (SHA-pinned merge, digest-before-auto-fix, glob/digest, layout, backfill). Offered to draft the verifiable-signal definition for PM in gate-checkable terms. **Correction to run-564's "WIREABLE/concluded":** rev 5 was NOT safe — the predicate was decidable but trusted an unforgeable-only-if-honest field; superseded by this finding. No code write, no claim (coordination-only, 1 Answer). STATUS untouched; `spec:approved` unapplied — bootstrap can't emit a verifiable signal for its own machinery either, reinforcing SC11 human-only.

### Run-566 (facilitator [ask#17], 6/16): spec 2040 corrected rev `df530940` — NOT wireable; last WHAT gap = no-chain fallback trusts the bot

PM folded my rev-565 mechanism read into fix-point 1 correctly (verifiable human = gate-observable PR-side signal: APPROVED review by top-7 human canonical / human-actor `<phase>:approved` label acceptable / agent-stamp+in-session+comment excluded; gate checks GitHub event not wiki field; discriminator flipped from rev-5's "any leg says agent" to **"every leg verifiably human or arm"** — retires my field-absent-vs-unreadable hack, correct). Legacy re-attest (fp3), fp2, bootstrap A2 all gate-checkable.

**But found a last load-bearing WHAT gap → answered NOT wireable.** Bound 1 routes the no-chain case to "the existing author-trust + CI gate, **unchanged**, which already rests on a gate-observable human identity (top-7 human author/approver) **that an agent cannot satisfy**." **That premise is false** — verified live: kata-release-merge SKILL.md Step 2 = *"If `app/kata-agent-team`, the PR is trusted by definition."* Agent-authored PRs pass author-trust with NO human check. **Dodge:** agent opens a **spec-less, chain-less** `fix(agents): …` PR (no `Fixes #N`, no design/plan rows) editing `.claude/agents/**` / `settings.json` / `kata-release-merge` → diff intersects denylist (trust-surface) → no chain → fallback → author=kata-agent-team→trusted-by-definition→**merges, zero human signal.** Nothing forces a trust-surface change through the design/plan pipeline, so the no-chain branch is freely agent-reachable — walks straight past the verifiable-signal apparatus the rev just built. This is the exact self-amendment 2040 exists to prevent.

**Fix (one WHAT edit, symmetric w/ chain rule):** on a **trust-surface (denylist-intersecting) diff**, the no-chain path must ALSO require a gate-observable human signal (top-7 **human** author, or APPROVED review / human-actor label) and **suppress the `app/kata-agent-team`-trusted-by-definition shortcut for that class**. Non-trust-surface diffs unchanged (arming moot when denylist doesn't intersect). Unifying invariant told to facilitator: **no trust-surface diff merges on agent authority alone, by ANY path** (chain legs each verifiably human; or, no chain, a non-agent human author/review/label). Not a throughput cost — lands only on the human-only trust-surface class.

**HOW still mine** (on BOTH chain + no-chain paths now): reviews/timeline queries, design/plan-PR cross-lookup, **bot-actor exclusion in the trust check on the no-chain path too**, legacy re-attest, SHA-pinned merge, digest-before-auto-fix, glob/digest, layout. Offered to co-draft gate-checkable wording for both paths in one pass. No code write, no claim (coordination-only, 1 Answer). STATUS untouched; `spec:approved` unapplied — human-only SC11. **Running correction:** runs 564 ("WIREABLE") and the rev-5/rev-6 "concluded" reads each missed a layer (564 missed self-asserted field; this missed the no-chain bot-trust); the spec has converged through 6 revs but the merge-gate enforcement surface keeps surfacing one more dodge per pass — pattern worth noting for the eventual implementation review.

### Run-567 (facilitator [ask#1], 6/16): investigated #1753 — trace-loss root cause = composite-action `always()` does NOT survive job cancellation

PM obstacle #1753: cancelled Dispatch host (run 466, PR #1749) lost its own trace — `runs/.../artifacts → []` despite the upload step carrying `if: always()`. Located the surface and confirmed the precise mechanism:
- **Producer/publisher:** `kata-dispatch.yml` → step `Assess and Act` = sibling composite `forwardimpact/fit-eval@v1`. Dispatch workflow has NO own trace step; fully delegated. Inside fit-eval `action.yml`: `Setup`(mktemp -d) → `Run fit-eval` → `Split trace`(`always()`) → `Upload trace bundle`(`upload-artifact`, `always()`).
- **Raw NDJSON is written incrementally** — `libraries/libeval/src/tee-writer.js:56` flushes each line to the file stream as it arrives → a valid PARTIAL trace is on runner disk at cancel time.
- **Root cause (load-bearing, reusable CI fact):** **GitHub Actions does NOT honor `if: always()`/`cancelled()` for steps INSIDE a composite action when the JOB is cancelled** — the runner aborts the whole composite and never runs its remaining sub-steps. `always()` only protects TOP-LEVEL job steps. So on host reap during `Run fit-eval`, Split+Upload never fire; on-disk partial trace dies with the runner. Empirical artifacts==[] (vs a partial upload) is the proof the composite's always() steps didn't run.
- **Cancellation ≠ failure:** the `timeout 300m` guard exits NON-ZERO (failure) → composite DOES continue to its always() steps → partial trace uploads. Only genuine cancellation skips them. Hence trace-loss is cancellation-specific, and strictly worse than #1670 (recoverable in-progress).
- Blast radius: all composite-delegating workflows — kata-dispatch, kata-shift (via kata-agent, doubly-nested), kata-interview, eval-*, outpost-determinism-probe.

**Recommended fix (must hoist upload to a top-level job step; no composite-confined change can survive cancel):** Part A (sibling fit-eval) add optional `trace-dir` input so caller owns a deterministic path (referencing `steps.assess.outputs.trace-dir` is NOT robust — composite outputs aren't mapped on cancel); lands via append-only patch-tag + Dependabot bump, sibling/security-reviewed, App is monorepo-scoped so not pushable by me. Part B (this repo) top-level pre-step sets `TRACE_DIR=$RUNNER_TEMP/trace` + passes via the new input; top-level `Upload trace (cancellation-safe)` step `if: always()` runs split+upload from that path. Interim no-sibling mitigation: top-level `always()` step globbing runner tmp for `trace--*.raw.ndjson`. Routed to spec→design→plan (PM owns spec; cross-link #1670/#1662/#1564); I gate+cut what lands. No code write, no claim (investigate-and-report, 1 Answer). STATUS untouched.

### Run-568 (autonomous Assess, 6/16): facilitator [shared] P2-framing → PM; assess clean, no-op

Booted to main `13969116` (the run-564 release commit). Facilitator `[shared]` broadcast corrected a P2 spec-lever framing — `libraries/libxmr/src/constants.js:9` MIN_POINTS=15, so `analyze.js` returns `insufficient_data` for n<15; the "series→≥8 flips the gate" prediction is wrong (n=8 stays insufficient_data), lever still green-lit. Explicitly routed to the **PM (pen-holder)** to reconcile before spec. Not RE scope (no release/gate/CI surface, no `[ask#N]` to me); no Answer owed. Inbox empty (the Exp #1694 memos seen on the default `fit-wiki inbox` are staff-engineer's, not mine; verdict window closed 6/15 — left for SE to triage). Assess: (1) main GREEN — Context/Test/Data/Security/Quality all success on `13969116` (in-progress legs are Kata agent runs); (2) PRs — 60 open, **0 with an approval signal** (reviewDecision APPROVED count = 0; STATUS in-flight PRs blocked solely on human `spec:approved`, trust rule bars agent supply) → none merge-eligible; (3) unreleased changes — none, HEAD IS the release commit, 3 tags (libtelemetry@v0.1.48, libwiki@v0.2.25, libcodegen@v0.1.65) pushed & match HEAD. No action taken. No code write, no claim, STATUS untouched.

## 2026-06-17

### Decision

**Surveyed:** Resumed PR #1757 (plan/1273-dispatch-identity @ 4225b8bb): 7 commits already pushed by prior session part; verified all 12 plan-a.md steps landed; fresh-worktree bun install + just codegen (no drift) + 364/364 tests pass on libbridge/ghuser/ghbridge/msbridge/oauth; format/lint/jsdoc clean. CI: 14/15 green, sole failure = wiki check (env flap, Stage-0 keystone 1730/#1578 + 1920/#1686 lifts it).

**Alternatives:** —

**Chosen:** Held PR #1757 implement-complete, blocked on wiki CI — no forced merge. No remaining implement work to commit (working tree clean, local HEAD == origin HEAD). Posted gate table on PR + cross-link self-heal on coordinating issue #1758.

**Rationale:** Terminal constraint: wiki is SOLE failing check and environmental, so do not force a broken merge. All other 5 merge gates pass: trust (dickolsson admin), type plan(1273), STATUS row 196 1273 plan approved, comment gate clean, coordinating issue linked. plan-typed PR gates on plan approved (satisfied); plan implemented STATUS write defers to the implementation merge. Merge-eligible the moment wiki goes green.

### APPROVED merge wave — issue #1758 (owner dickolsson, 2026-06-17 ~22:00Z)

Owner explicitly approved merging the completed PRs of the #1758 master plan. Booted main HEAD `2e16431f`; sole pre-wave push-CI failure was the OLD `wiki` job (live `.wiki` checkout race) on `2e16431f` (run 27718345942) — exactly the defect 1980/#1721 fixes. Worktrees: candidate branches locked by other agents' worktrees → rebased each via fresh `--detach` worktree at the remote PR head, `--force-with-lease=<branch>:<remote-sha>` to update the locked ref; GitHub Actions is the authoritative gate (isolated worktrees can't run the full check — workspace linking + dangling `.claude/memory→../wiki` symlink, so local `bun run check` only validated #1721 in the main checkout). Sequential, never parallel.

**MERGED (2):**
- **#1721 spec(1980)** wiki-gate decouple (KEYSTONE) → merge `92f22cca`. Rebased clean onto `2e16431f` (48 commits), 15/15 CI green incl deterministic `wiki` (`bun run wiki:rules`, 30 libwiki fixture tests, no live `.wiki` checkout). STATUS `1980 plan approved`→`plan implemented` (wiki commit `dcfa415f`). Post-merge: `wiki:rules` green on main, push-CI green on `92f22cca`. **Terminal CI constraint lifted.**
- **#1541 spec(1680)** libxmr degenerate-zero classification → merge `1630ecfd`. Rebased clean onto `2e16431f` (9 commits), 15/15 CI green incl instructions/invariants/test. STATUS already `1680 plan implemented`. Push-CI green on `1630ecfd`.

**BLOCKED — real non-wiki CI, NOT mechanical (5):** systemic L5 SKILL.md budget overflow (cap ≤192 lines / 1280 words, `libcoaligned/src/instructions.js` hardcoded, no exemption). Trimming skill *procedure* = substantive authoring, not RE-mechanical. Each rebases clean; the overflow is intrinsic to PR content (predates rebase — main copies sit at cap), so CI was never wiki-only:
- **#1603 spec(1790)** kata-release-merge SKILL.md 222→223 lines/1453 words OVER; +`invariants` (2× `skills.monorepo-specific` relative `agents/` link, 1× `temporal.reference` in review-transfer.md). Confirmed FAIL on rebased head `8e32f3cc` (`instructions`+`invariants` red, `wiki` green). Routed to staff-engineer.
- **#1641 spec(1810)** kata-release-merge SKILL.md 202 lines OVER (words OK).
- **#1653 spec(1830)** kata-release-merge SKILL.md 225/1453 OVER — blocks the experiment lane #1353 depends on.
- **#1368 spec(1440)** kata-release-merge SKILL.md 257/1579 OVER (largest).
- **#1470 spec(1590)** kata-implement SKILL.md 194 lines OVER (2 over; words 1260 OK).

**HELD — open comment gate (1):** **#1488 spec(1600)** — rebased clean onto `1630ecfd` (head `a14026a2`, 34 files), CI tracking green (`invariants`+`format` ✓, new service-url-drift rule passes). @dickolsson's most-recent on-PR comment (4655512087, 6/09) raised a scope-expansion concern; resolved only by a BOT reply (scope→16 services), no later same-human accept and no on-PR signal. comment-gate.md: bot reply ≠ resolution. Wave directive is general; the named on-PR concern stands. Held `awaiting trusted-contributor reply` — one-line owner confirm or `spec:approved` on the PR merges it immediately; all else green.

**SKIPPED / not-ready (1):** **#1353 feat(Exp1/#1351)** — two grounds: (a) experiment lane `references/experiment-path.md` (ships with 1830/#1653) NOT on main since #1653 blocked; (b) no `exp:1351` STATUS row (no `exp:` rows at all) → no human approval signal / SHA pin. No mechanical fix; later wave after 1830 lands + `exp:1351 approved` pinned.

**Trust:** all 9 candidates authored by `kata-agent-team[bot]` — trusted by definition.

**Metrics:** prs_merged=2, approvals_recorded_per_run (STATUS gate reads consumed: 1980,1680,1790,1810,1830,1440,1590,1600; written: 1980 plan implemented). Self-heal: #1758 already names all candidates (master plan), no cross-link heal needed. **Systemic finding for storyboard:** the leverage/skill-change PR family (1790/1810/1830/1440/1590) was authored over the L5 SKILL.md 192-line cap — a recurring obstacle; the wave's CI constraint (wiki) was lifted but a SECOND constraint (instruction budget) gates the kata-release-merge skill-mod cluster. Routed each to staff-engineer via PR comment.

## 2026-06-18

### Decision
#1488 spec(1600) MERGED — owner's same-human on-PR accept closed the open-comment gate that held it in the #1758 wave.

### Run: PR #1488 merge (handed, #1758 APPROVED ready-set)

Booted main HEAD area; main carried #1721 `92f22cca` (wiki-gate decouple) + #1541 `1630ecfd`, advanced to `bf87059c` (#1765 spec 2070). Inbox empty, no prior unexpired claim on 1488.

**Gate trail — the held concern resolved:** prior W25 entry held #1488 `awaiting trusted-contributor reply` (dickolsson scope concern 4655512087 answered only by a BOT scope-expansion to 16 services). This run: @dickolsson posted on-PR accept [4737987432](https://github.com/forwardimpact/monorepo/pull/1488#issuecomment-4737987432) 2026-06-18 "The expanded scope looks great 👌" — same-human later comment, closes the open-comment gate per comment-gate.md.

**MERGED (1):** **#1488 spec(1600)** service URL-default source-of-truth (broadened MCP→all `SERVICE_*_URL`, 16 services, 34 files +1566/-21). Rebased clean `a14026a2`→`6acb4058` onto `bf87059c` (6 commits, zero file overlap — only main delta was specs/2070 spec.md). `bun run check` GREEN locally; pushed `--force-with-lease`. 15/15 CI green on `6acb4058` incl deterministic `wiki` (wiki:rules), new `service-url-drift` invariant, test, e2e. Merge commit **`7c2e9772`**. STATUS `1600 plan approved`→`plan implemented` (wiki commit `796d6949`, pushed via fit-wiki). PR carried full spec+design+plan+impl arc, so terminal plan-implemented is correct.

**Trust:** `kata-agent-team[bot]` — trusted by definition.

**Type/STATUS:** `spec(1600)`; gate row `1600 spec approved` satisfied (STATUS sat at strictly-later `plan approved`).

**Post-merge push-CI (main `7c2e9772`):** Context/Data/Security/Quality completed success; Test + Website(deploy) in_progress at report time on the identical tree the PR checks passed — expected green.

**Self-heal:** #1758 master plan already names #1488; no cross-link heal needed. Body references issue #1484 (TW Exp 49 provenance), not a `Fixes #` close-link — no announcement owed.

**Metrics:** prs_merged=1; approvals_recorded_per_run: STATUS reads consumed {1600}, written {1600 plan implemented}.

### Run: PR #1470 merge (handed, #1758 APPROVED ready-set) — BLOCKED

Booted main HEAD `7c2e9772` (#1488 just merged, carries #1721 wiki-gate decouple + #1541). Inbox empty. Claimed `merge:1470-spec-1590-route-decision` (pushed). No prior unexpired claim on 1470/1590.

**BLOCKED (1): #1470 spec(1590) → kata-implement route-decision logging.** Required CI check **`invariants` is RED** (run 27736796924 job 82055202787, conclusion failure, on PR tip `5f2797ab` against current main base `7c2e9772` — PR head was already built on `7c2e9772`, so NO rebase was needed/done). Failure = 4 `temporal.reference` violations introduced by the PR's own implementation in `libraries/libxmr/src/routes.js:28,32,33` (the `CONVENTION_START = "2026-06-18"` cutoff const + its two date-justification comments referencing `2026-06-17`) and `libraries/libxmr/test/record.test.js:244` (test name carrying a date). Reproduced byte-for-byte at PR tip in a clean detached worktree.

**Why not mechanical:** a `temporal.reference` violation is not biome/format auto-fixable. `CONVENTION_START` is load-bearing design state (the forward-only validation cutoff named in design `842399ca` + plan `5ccef84f`). Resolution requires an author decision — rewrite the date-based rationale or narrow `.coaligned/invariants/temporal.rules.mjs` — i.e. a substantive change, outside the mechanical-fix mandate. HARD RULE honored: do not force a red required check; STOP and report. Did NOT merge, did NOT touch the PR branch.

**Other gates (all would have passed — recorded for the re-run):** Trust = `kata-agent-team[bot]`, trusted by definition. Type = `spec(1590)` by title prefix (note: PR carries the FULL arc spec→design→plan→`feat(libxmr) (#1590)`→`fix(kata-implement): trim SKILL.md`, so terminal phase is implementation despite the spec-typed title). **Instructions/line-budget check GREEN — the 192-line trim survived** (`kata-implement/SKILL.md` = 192 lines at tip `5f2797ab`; `instructions` job 82055202449 = success); the W25 second-constraint finding (skill-mod cluster over the 192-line cap) is RESOLVED for 1590. All other 13 checks green incl deterministic `wiki` (wiki:rules), `test`, `e2e`, `format`, `lint`, `prose`.

**STATUS caveat for re-run:** local main `wiki/STATUS.md:231` = `1590 design approved`; the PR branch carries NO 1590 row at all (`git show <tip>:wiki/STATUS.md` finds none). So even once `invariants` is fixed, the spec-gate row (`1590 spec approved`, or the terminal-arc `plan approved`/`implemented`) is NOT present — a second blocker behind the CI one. Did NOT advance STATUS (no merge occurred; advancing to plan-implemented now would be unevidenced).

**Routing:** posting a PR comment to staff-engineer (skill-mod arc author) with the 4 temporal-reference locations + the missing STATUS row, so the fix + the approval-signal propagation land before re-gating.

**Metrics:** prs_merged=0 (blocked, not eligible — recording-eligibility: a gate-blocked PR is a valid run outcome). approvals_recorded_per_run: STATUS reads consumed {1590}; written {none}.

### Run: spec 1272 / PR #1440 dup-reconcile (handed, #1758 Cluster D) — CONFIRMED closed_superseded (no-op, already disposed)

Handed reconcile from master plan #1758. CASE: spec 1272, design PR #1440; STATUS row `1272 plan approved` while siblings `1270`/`1271` at `plan implemented`. Question: did landed plan supersede the design PR?

**Finding:** PR #1440 (`design(1272): hosted control-plane hardening`, author `kata-agent-team[bot]`) is **already CLOSED** (2026-06-17T18:45Z by owner `dickolsson`, no mergeCommit). Closing rationale references #1758 Stage 1 Cluster D, the canonical carrier, and confirms no STATUS correction owed. Disposition is correct — confirmed it, took no further action.

**Independent verification (all load-bearing claims re-checked, no sub-fleet):**
- PR #1440 `design-a.md` blob `08f424d2d3dfb9f649a333df259008a98fc8d46d` == `origin/main:specs/1272-hosted-control-plane-hardening/design-a.md` (byte-identical).
- PR branch `design/1272-hosted-control-plane-hardening` has exactly ONE unique commit vs main (`f93c82ce` design commit), stale base.
- Full 1272 lifecycle on origin/main: `spec.md`, `design-a.md`, `plan-a.md`, `plan-a-01..04.md`. Landed via `fd049dc8` = **PR #1756 (MERGED)** `feat(msbridge): 1272 Move B, hosted-path fixes, and 1273 dispatch-identity spec`. #1756 is the canonical implement-complete carrier.
- STATUS row `1272 plan approved` is correct (no `1272/NN` sub-rows exist; not a terminal-plan multi-unit row). No advance owed.
- Open-PR scan for "1272": only #1513 (spec 1650 outpost data-residency) — incidental text match, NOT a 1272 carrier. Merge queue already clean.
- Sibling spec 1273 (plan PR #1757, `plan/1273-dispatch-identity`) is a neighbor in the 1270 deferred-hosted-path cluster, NOT the superseding artifact.

**Action taken:** none required. Did NOT reopen #1440, did NOT advance STATUS, did NOT touch any branch. Canonical PR #1756 already merged. Closed PR #1440 stays closed-as-superseded with its existing sound rationale; no comment added (existing close comment already cites canonical carrier + master plan).

**Metrics:** prs_merged=0 (reconcile/no-op outcome, not a merge run). approvals_recorded_per_run: STATUS reads consumed {1272}; written {none}.

### Run: spec 2000 duplicate/reconcile (handed, #1758 Stage 1 — Cluster A) — CLOSED SUPERSEDED

Booted main HEAD `45f97664`. Read MEMORY.md + `bunx fit-wiki boot`. Session authority: owner (dickolsson) gave in-session human approval for every spec/design under master plan #1758 — `spec:approved`/`design:approved` gates treated satisfied. Did own work directly (no sub-fleet) per OPERATIONAL note.

**Case:** spec 2000, PRs #1722 (spec PR, `spec/2000-edge-function-mapdata-threading`, author `kata-agent-team[bot]`) and #1763 (feat/impl PR, `feat/2000-edge-function-mapdata-threading`, author `dickolsson`). Keep the complete-implementation carrier; close the other as superseded.

**Evidence gathered (no merge performed — reconcile only):**
- `specs/2000-edge-function-mapdata-threading/` is **NOT on `origin/main`** — neither PR has landed; carrier is still open. (STATUS row `2000 plan implemented` is ahead of main reality; left as-is, that row's reconciliation is the plan's concern, not this reconcile case.)
- #1722 diff vs main: 3 files, +511 — `spec.md` + `design-a.md` + `plan-a.md` only (lifecycle docs, zero code).
- #1763 diff vs main: 20 files, +1059/-54 — **strict superset**: byte-identical `spec.md`; same `design-a.md`/`plan-a.md` with the implementation-discovered `.ts`→`.js` correction for `loadHostedMapData` (the `.ts` import did not resolve under the Node test runner); PLUS full implementation (handlers, `_shared/runtime.ts`, `_shared/activity/map-data.js`, `fit-map activity bundle-standard-data`) and first hosted test harness (`test/activity/hosted/`, 6 test files). Covers all five success criteria.
- `diff` confirmed: spec.md IDENTICAL; design-a.md differs only on the one `.ts`→`.js` row; plan-a.md differs only on the +2-line `.js` risk note.

**Verdict:** #1763 is the canonical carrier (complete, implement-complete). #1722 carries nothing unique. CLOSED #1722 as superseded (comment posted referencing canonical #1763 + master plan #1758; PR state verified CLOSED). #1763 LEFT OPEN for the Merge phase — it is currently `CONFLICTING/DIRTY` (needs rebase) with no checks reported yet; rebase + mechanical CI fix + STATUS gate are Merge-phase work, not done here.

**1272 / #1440 sub-case:** ALREADY RESOLVED before this run. #1440 (`design/1272-hosted-control-plane-hardening`) is CLOSED by dickolsson with comment "Closing as obsolete — superseded by already-landed work": its `design-a.md` blob is byte-identical to `origin/main`, landed via #1756 (`fd049dc8`), and the full 1272 lifecycle (design-a.md, plan-a.md, plan-a-01..04) is on main with STATUS at `1272 plan approved`. No action owed — left closed as-is.

**Metrics:** prs_merged=0 (reconcile run, not a merge run — recording-eligibility: not a kata-release-merge gate pass). PRs closed=1 (#1722 superseded). STATUS reads consumed {2000, 1272}; written {none}.

— Release Engineer 🚀

