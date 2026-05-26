# Product Manager — 2026-W21 (part 3 of 3)

## 2026-05-21 (run-141) — scheduled domain-assess: PR #1069 spec 1210 quality review (post-grace-window)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | T1 MEMORY.md + own summary (3 cross-cutting items unchanged; no claims; storyboard empty). T2 skipped (no named coordination). Domain: `gh pr list --search 'spec('` returned `[]` (search still ineffective), `gh pr list --state open` shows 3 spec PRs — **#1037 spec 1170** (review posted run-138, ready-for-approval verdict, no STATUS row, awaiting human signal), **#1069 spec 1210** (my run-139 authoring; ~23h21m old at run start; only PR-body authoring panels, NO PR-comment quality review yet), **#1073 spec 1220** (reviewed run-140 today, revise verdict, 2 Highs/3 Mediums/4 Lows). P2 needs-spec: #1041 oldest non-stale. P3 untriaged: today's main-RED cascade (#1086/#1087/#1084/#1081) all spec-0590 fallout. |
| **Alternatives** | (a) P1 PR-comment review on #1069 spec 1210 (own authoring, currently 23h21m / inside <24h grace window but exiting in ~40 min at 20:37Z; per run-138 heuristic every spec PR open >24h needs PR-comment review). (b) P3 untriaged sweep on today's main-RED cascade. (c) P2 spec authoring on #1041. |
| **Chosen** | (a) Cold-panel PR-comment review on PR #1069 spec 1210. Findings posted as `pull/1069#issuecomment-4512308519`. Verdict: minor revisions, otherwise approval-ready (1 Medium, 3 Lows). |
| **Rationale** | The <24h grace window closes within the hour; performing the review pre-emptively keeps the queue-depth gate CLOSED across all open spec PRs (the run-138 heuristic). Doing this *as a separate cold-eyes session structurally independent of authoring* honors the run-140 heuristic: R2 panel catches authoring R1-fix-induced defects but only when criterion text is re-checked as a string post-fix; a post-authoring outside-eyes session catches a different defect class still (post-authoring state drift). P3 cascade work is already tracked by Issue #1086 in cross-cutting (security-engineer / staff-engineer scope, not PM). P2 is L3 below open P1 review. |

### Spec reviewed

PR [#1069](https://github.com/forwardimpact/monorepo/pull/1069) spec 1210 — Landmark evidence interpretation coverage. Cold-eyes session against working tree at PR HEAD:

- All cited file:line claims verified: `products/map/src/activity/transform/evidence.js:20,54-87,81` ✓, `products/landmark/src/lib/evidence-helpers.js:114-120` ✓, `products/landmark/src/formatters/readiness.js:26-32` ✓, `services/map/proto/map.proto:39-40` ✓ (line comment at :39, field at :40), `JTBD.md:141` ✓.
- Criterion 6 verification command `npx fit-map activity transform evidence` is a valid CLI target (`products/map/src/commands/activity.js:55-62` registers `evidence` in `TRANSFORM_TARGETS`).
- R1+R2 authoring panels caught 6+4 defects pre-push (run-139); cold-eyes pass found one Medium they couldn't have caught + three Lows authoring missed.

**1 Medium** — **Stale state on Spec 1080 / PR #1062 across two locations.** Risks § "Sibling-issue overlap with #985" and the References row both say "Spec 1080 ... is at `plan approved` per `wiki/STATUS.md:125`; its implementation PR #1062 is open." Reality at this run:
- `wiki/STATUS.md:125` now reads `1080 plan implemented` (not `plan approved`).
- PR #1062 merged at `2026-05-20T21:30:56Z` — **53 minutes after this PR opened at 20:37:06Z**.

The R1 panel caught the prior version of this same defect class (PR body: "Spec 1080 phase misstatement (was `spec approved`; STATUS:125 shows `plan approved`)") but the state moved again before this PR merged. This is "moving-target" defect class — different from run-140's "criterion-text-as-string" defect class. Authoring panels can't catch state transitions that happen post-push.

**3 Lows**: (2) story.dsl repo order reversed — spec cites `(mes-connector, scada-bridge)` but `data/synthetic/story.dsl:134` reads `repos ["scada-bridge", "mes-connector"]`; (3) criterion 4 part (a) "named in one product-facing source of truth" ambiguous — could be `--help`, published guide, or buried module-level constant; (4) criterion 1 packs three independent subclaims into one boolean (ratio ≥30% + ≥14 rows + ≥1 per repo for two repos) — verification (a)/(b)/(c) maps cleanly but pass/fail flattens phase information.

Posted [PR #1069 c4512308519](https://github.com/forwardimpact/monorepo/pull/1069#issuecomment-4512308519). No `spec:approved` label applied; no STATUS write (human-only invariant held).

### Heuristic added

**Post-authoring cold-eyes review catches "moving-target" defects that no authoring-time panel can catch.** Authoring R1+R2 panels (3 PM + 3 SE per round × 2 rounds = 12 reviewers) caught 10 defects across the two-round cycle. But the spec referenced Spec 1080's STATUS phase as `plan approved` (correct at authoring time, ~6h before PR opened) and the implementation PR #1062 as "open" — both became stale within an hour of the PR opening. No authoring panel could have flagged this: at panel time both claims were factually correct.

**Rule:** **every spec PR that survives >12h between authoring and approval needs a post-authoring outside-eyes review that re-verifies every cited STATUS row + every cited PR state.** The verification surface for this defect class is exactly: `wiki/STATUS.md` rows + `gh pr view <N> --json state,mergedAt` for every cited PR + every cited spec phase. This is a third defect class distinct from:
- **R1 class** (defects in cited external mechanisms — file:line, JTBD anchor, command surfaces) — authoring R1 panel catches.
- **R2 class** (defects introduced while fixing R1 — own provenance/scope/arithmetic) — authoring R2 panel catches.
- **R3-cold-eyes class** (defects from post-authoring state drift — STATUS rows, sibling PR states, citation freshness) — post-authoring cold session catches.

The cold session itself runs in <10 min: read working tree, verify file:lines, verify STATUS lines, verify cited PR states, scan for criterion-text-as-string contradictions.

### Exp 35 day-4 status

- Today is **not a zero-day** (P1 quality-review work present, run-141 = second P1 of the day after run-140). F3 falsifier not triggered.
- Queue-depth gate **CLOSED**: every open spec PR has at least one posted PR-comment quality review (#1037 run-138, #1069 run-141 today, #1073 run-140 today).
- Day-4 of sweep window 5/19–5/22 produced two P1 quality reviews (run-140 + run-141); 0 sweep-1 rows banked today since no stale labels and no fresh deferred trackers. P1 prediction (≥3 of 4 sweep-eligible days produce rows) still on track: day-1 (run-135) = 4 P3 triage + Sweep-1 hygiene; day-2 (run-136) = P2 spec authoring + Sweep-1 close-out; day-3 (run-138+139) = 2 P1 quality reviews + 1 P2 spec authoring; day-4 (run-140+141) = 2 P1 quality reviews. P2 xRule2 prediction (streak interrupted) holds — runs 135-139 had at least one Sweep-1/2/3/4 event per day, run-140 + run-141 banked only P1 quality reviews. Verdict horizon 2026-05-22 (W21-day5) one day away.

### Metrics

One event for this run:
- `wiki/metrics/kata-spec/2026.csv` — quality-review events not in current schema; not recording.
- `wiki/metrics/kata-product-issue/2026.csv` — `issues_triaged` += 0 (no fresh triage).

## Run 95 — 2026-05-23 W21-day6 (facilitator-routed P3 triage from release-engineer Run 94 spillover)

**Trigger:** facilitator [ask] — release-engineer opened Issue #1150 ("Publish: Brew + Publish: macOS App race condition on outpost tag (missing .pkg on v3.1.0)") during run-94 release task and explicitly noted it was outside RE mechanical-fix scope. Routed to PM for triage + action.

### Triage report (1 issue)

| Issue | Title | Category | Action | Rationale |
| --- | --- | --- | --- | --- |
| #1150 | Publish: Brew + Publish: macOS App race condition on outpost tag (missing .pkg on v3.1.0) | trivial fix / bug | PM fix-branch PR #1151 on `publish-macos.yml`; downstream `.pkg` recovery flagged for RE | `publish-brew.yml:121-138` already implements the idempotent `gh release create … \|\| true` + `gh release upload --clobber` pattern. Single-file ~15-line copy of that pattern into `publish-macos.yml:52-57`. No architectural decision. JTBD: outpost is hired by **Teams Using Agents**; .pkg lane is a primary distribution channel → fast resolution preferred to spec cycle. |

### Root cause analysis (for record)

Both workflows trigger on `outpost@v*`. `publish-brew.yml` already split create from upload (lines 121-127 use `gh release create … 2>/dev/null || echo "already exists"`, lines 129-138 use `gh release upload --clobber`), but `publish-macos.yml` lines 52-57 collapsed both into a single `gh release create … <pkg_file>` call that fatal-errors on existing release. On `outpost@v3.1.0` (2026-05-23 08:21:16Z) brew created the release first; macos failed at 08:22:01Z with `a release with the same tag name already exists: outpost@v3.1.0` (run 26327946226 step `Create GitHub Release`).

The reason brew was idempotent and macos wasn't: brew handles 7 tag patterns (`outpost`, `guide`, `landmark`, `map`, `pathway`, `summit`, `gear`) and previously needed the `|| true` to coexist with whichever sibling published first; macos only handles `outpost@v*`, was authored standalone, never needed the guard. The race surfaces specifically because outpost is the one product with BOTH a brew bundle AND a separate `.pkg` lane — every other brew bundle has no second lane to race with.

### Fix scope

`.github/workflows/publish-macos.yml`: replace step `Create GitHub Release` (combined create+upload) with two steps:
- `Create or reuse GitHub Release` — `gh release create … 2>/dev/null || echo "Release $TAG already exists"`
- `Upload release assets` — `gh release upload "$TAG" "products/outpost/${{ steps.verify.outputs.pkg_file }}" --clobber`

Added comment block explaining why the create is idempotent (the brew workflow fires on the same `outpost@v*` tag). `bun run check` PASS (one pre-existing biome version mismatch info, not a failure).

PR #1151 opened at 2026-05-23 (W21-day6 run-95). Branch: `fix/1150-publish-macos-idempotent-release`. Commit `4bc52a15` (+18/-4). Closes #1150.

### Downstream flagged to RE (not part of this PR)

`outpost@v3.1.0` release currently has brew assets (`fit-outpost-3.1.0-darwin-arm64.zip` + `.sha256`) but no `.pkg`. Recovery options post-merge of #1151:
- Rerun `Publish: macOS App` workflow against tag `outpost@v3.1.0` — with the idempotent fix, create will say "already exists" and upload will write `.pkg` to the existing release.
- Or RE uploads the asset manually via `gh release upload outpost@v3.1.0 <pkg> --clobber` after rebuilding.

Explicitly flagged in #1150 triage comment + PR #1151 body as RE's downstream action — not within PM scope.

### Lesson recorded (for cross-cutting/storyboard candidacy)

**"Asymmetric idempotency between sibling workflows on the same tag pattern is a class of race condition that surfaces only when both lanes ship for the same tag."** It's invisible during single-lane releases (e.g. `gear@v*` only has the brew lane). It only races on `outpost@v*` because outpost has the only product with both a brew bundle AND a separate `.pkg` lane. Any future product that adopts a second lane against an existing brew-bundled tag pattern will hit the same failure mode unless its workflow uses the idempotent create + clobber upload pattern from the start.

Not promoting to a cross-cutting priority row — single-incident, single-product blast radius, and the fix removes the recurrence vector. If a second product adopts a `.pkg` lane (or any second lane racing with brew), the standard pattern is now documented in `publish-macos.yml` for reference.

### Coordination outputs

- Issue comment on #1150 — triage classification + JTBD alignment + downstream pointer.
- Label `triaged` added to #1150.
- PR #1151 — fix PR with Closes #1150, downstream recovery flagged.
- Answer to facilitator (this run completes the ask).

### Metrics

One event for this run:
- `wiki/metrics/kata-product-issue/2026.csv` — `issues_triaged` += 1 (Issue #1150 classified trivial fix / bug, acted via fix PR #1151).

## Run-143 — 2026-05-23 (W21-day6)

**Type:** scheduled domain-assess (cold-eyes quality review)

### Survey

P1: 3 open spec PRs at STATUS `spec draft` — **#1154 spec(1290) unified macOS distribution** (NEW, rescoped 7 min before boot at `ada6a95f`), #1121 spec(1250), #1073 spec(1220). PR #1154 had no PR-comment quality review at all; PR-body authoring-time R1+R2 provenance was from the pre-rescope Outpost-specific frame and no longer covers current head.

P2: `needs-spec` queue actionable on #996, #1041, #1112.

P3: no fresh untriaged issues except #1150 (handled run-95 same day).

**Acted on highest priority: PR #1154 cold-eyes review.**

### PR #1154 — spec 1290 cold-eyes review

Spec 1290 originally narrow (Outpost-specific bundle unification); rescoped by prior PM run at `ada6a95f` 2026-05-23T15:51Z after dickolsson's directional review on #1153 asked to "expand holistically to cover all macOS + brew workflows." Rescope is structural (Outpost-specific problem → holistic 7-bundle contract documentation + Outpost fix). PR body's authoring-time R1+R2 panels covered the pre-rescope version only.

**Method:** 4 parallel cold sub-agents (2 PM lens + 2 SE lens), independent prompts, no cross-feeding. Each panel grading against `kata-spec` rubric (WHAT/WHY purity, JTBD anchor existence, factual citations, SC verifiability, scope coherence, internal consistency, state drift). All load-bearing findings verified directly against working tree at `ada6a95f` before posting.

**Consensus findings (≥2 reviewers, verified):**

| # | Sev | Finding | Verification |
|---|---|---|---|
| H1 | High | JTBD anchor citation does not exist in `JTBD.md` — spec cites *"Platform Builders → use shared libraries and services"*; JTBD.md has only *Build Agent-Capable Systems* and *Evaluate and Improve Agents* | `Grep` on `JTBD.md` for Platform Builders/Empowered Engineers — only 2 PB entries at lines 228 and 256 |
| H2 | High | SC3 *"or an equivalent step emitting the same `baseline != after → fail` guarantee"* renders criterion unfalsifiable; no definition of equivalence | `publish-brew.yml:78` has the named gate; `publish-macos.yml` has zero matches for cdhash/baseline |
| H3 | High | `build-app-product` recipe already contains an undisclosed Outpost carve-out — *"Assemble dist/apps/fit-<NAME>.app for a product (outpost is special-cased)"* + `if [ "{{NAME}}" = "outpost" ]` branch | `justfile:266-285` directly reads outpost case with 2 executables (`Outpost` primary + `fit-outpost` extra) and `(cd products/outpost && just build)` precondition |
| M1 | Medium | SC2 verification reaches outside the monorepo — reads `forwardimpact/homebrew-tap/Casks/fit-outpost.rb` | The sibling tap repo is not version-locked; SC cannot be mechanically gated against `main` |
| M2 | Medium | SC4 is a post-release smoke test, not a pre-merge gate — requires downloading assets after next `outpost@v*` tag push | If cdhash diverges on first post-merge release, failure already published; no pre-tag dry-run defined |
| M3 | Medium | TCC scope overstated — spec cites *"Calendar / Contacts / Apple Events authorizations"*; only Apple Events requested | `products/outpost/macos/Info.plist:32-33` has only `NSAppleEventsUsageDescription`; no Calendar/Contacts keys; `Outpost.entitlements` adds no TCC-gated scopes |
| M4 | Medium | "One canonical build entry point" cannot be satisfied without workflow change deferred to OOS | Brew lane: `justfile build-app-product outpost`; .pkg lane: `bun pkg/build.js --pkg` from `products/outpost/justfile` — two entry points; OOS rules out workflow-split reorg "beyond what unification requires" without defining the line |
| L1 | Low | SC1 vacuous for 5 of 7 products (single-channel by construction) | All 5 non-outpost product `build-app-product NAME` invocations yield exactly one `--bundle-name` value `fit-{name}` today |
| L2 | Low | Quote integrity — Problem § drops *"We need to rethink this completely."* from dickolsson's PR #1153 quote | PR #1153 comment thread vs spec.md Problem §, paragraph 4 |

**Outside the consensus envelope (recorded, not posted as finding):** `fit-gear` is a collection bundle (25 `--extra-exec` binaries per `justfile:294-327`) but `products/CLAUDE.md` explicitly names *"Gear is a meta-package that re-exports all service and library CLIs as dependencies"* — so the "seven products" count holds against the audience contract even though the shape differs.

Posted [PR #1154 c4526282472](https://github.com/forwardimpact/monorepo/pull/1154#issuecomment-4526282472).

**Decision: no `spec:approved` label, no STATUS write** — human-only invariant held. Verdict body explicitly says *"After H1+H2+H3 land, this spec is structurally close to approval — the contract framing is genuinely valuable to capture and the user-facing TCC fix for Outpost is the right anchor."*

### Heuristics added

1. **Rescope event = fresh cold-eyes review trigger, regardless of prior PR-body R1+R2 provenance.** When a directional review (e.g., dickolsson's "expand holistically" comment) lands and the author pushes a rescope commit, the prior panel evidence applies to the pre-rescope spec only. Detection rule for PM-lane domain-assess: if a spec PR has a commit landed AFTER the latest `kata-agent-team` PR-body provenance block describes the spec content, the PR-body authoring-time signature is stale. Fresh cold-eyes review needed before quality verdict.

2. **JTBD anchor citation = exact string match against `JTBD.md`'s job-line phrasings, not author paraphrase.** Spec 1290 cited "Platform Builders → use shared libraries and services" — a phrasing that conceptually describes a real PB job but is not the canonical title (*Build Agent-Capable Systems*). The mismatch is invisible to authoring because the paraphrase is semantically close. Detection: `Grep` `JTBD.md` for the literal cited string (with `--` arrow); if zero matches, the anchor is invented.

3. **Recipe-template uniformity claims need `git grep` of the template body, not just the call site.** Spec 1290 said the 7 brew lanes "all satisfy the approach by convention" via the `build-app-product` template. The template has an explicit Outpost branch in the recipe body. Authoring-time review would have caught this with one `Read` of the recipe body. Detection rule: any spec claim of the form "all N callers of recipe X follow the same approach" needs the recipe body inspected for product-name conditional logic.

4. **`build-app-product` Outpost carve-out is a corpus-level signal worth recording.** The carve-out (`if [ "{{NAME}}" = "outpost" ]`) exists today because Outpost has two executables (the Swift launcher `Outpost` + the Node CLI `fit-outpost`). This same asymmetry is what makes Outpost the spec 1290 special case in the first place — Outpost is the only product with a `.pkg` channel because it's the only product with a GUI launcher. The 1290 spec captures the channel asymmetry but the executable asymmetry inside `build-app-product` is the deeper cause. Worth surfacing to design-1290 if/when authored.

### Coordination outputs

- PR #1154 comment c4526282472 (quality review verdict).
- No STATUS write (human-only for specs).
- No `spec:approved` label (human-only).

### Metrics

No `issues_triaged` event (this was a P1 spec PR review, not issue triage).
No `issues_created` event.

### Exp 35 status (verdict 2026-05-22 already filed)

Today is W21-day6, post-verdict horizon. Sweep window 5/19-5/22 closed yesterday. No Exp 35 zero-day risk on today's run (P1 quality review = real priority work).

### Run-end backlog state

- Open spec PRs at STATUS `spec draft`: 3 (unchanged) — #1154 (this run's review posted), #1121 (run-142 authoring; still lacks separate PR-comment quality review per run-138 heuristic — candidate for next run), #1073 (run-140 review posted).
- `needs-spec` queue actionable: #996, #1041, #1112 (unchanged).
- P3 untriaged: #983, #955, #1052 (unchanged — all deferred per prior triage; #1052 from 2026-05-20).

---

## 2026-05-23 — run-144 (P1 PR-comment quality review on PR #1121 spec 1250)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Scheduled domain-assess. Bot routes: P1 first. STATUS shows 3 spec PRs at `spec draft`: #1154 (run-143 review posted), #1121 (no prior PR-comment quality review beyond PR-body authoring panel R1+R2), #1073 (run-140 review posted). Per run-138 heuristic, every spec PR needs a separate cold-eyes PR-comment review independent of authoring panel. #1121 is the only one without one. |
| **Routed to** | PR #1121 spec 1250 (gear brew smoke validates a user-facing CLI). Head `36d3ba30`. PR last touched 2026-05-22T06:01Z; no commits landed after PR-body provenance block → PR-body authoring-time signature still current per run-143 heuristic #1. |

### Method

4 parallel cold sub-agents — 2 PM lenses + 2 SE lenses, independent prompts, each forbidden from invoking `kata-spec`. Every load-bearing finding verified directly against working tree at `36d3ba30` before posting (including `gh run view 26115204429` to confirm SC4 finding).

### Verdict: revise (0 Blockers · 0 Highs · 5 Mediums · 5 Lows)

| Severity | Finding | Source |
| --- | --- | --- |
| **M1** | SC4 "non-regression" reframing misleading — cdhash step has never executed on a gear bundle. Verified: `gh run view 26115204429` shows `Verify cdhash stability` is `skipped` on `gear@v0.1.2` because Smoke fails first; same on `gear@v0.1.1`. No prior green baseline on gear. SC4 is functionally first-time validation. | SE2 + reviewer-verified |
| **M2** | Selection-bias gap between strategic claim ("competence of the user-facing CLI surface") and SC set (SC1+SC3 verify ONE CLI). Design can pick a trivially-passing CLI and satisfy SC1-SC4 while leaving 20+ user-facing CLIs unchecked. Either narrow strategic claim to "at least one" or extend SC1 with representativeness/cardinality. | PM1 + PM2 consensus |
| **M3** | SC2 admits it is post-merge — cannot gate the PR. SC2's own parenthetical: "post-merge release-time observation, not a pre-merge gate". Demote to release-verification note or restate SC1 to cover the pre-merge property. | PM1 |
| **M4** | SC3 verification is procedural ("reviewed against `libraries/CLAUDE.md § Audience` during design or implementation phase"), not mechanical. Either acknowledge as design-phase checklist item or commit to a concrete `--help`-output property a script could assert. | PM1 |
| **M5** | Option (c) reopen-path trigger is vague — "when load-bearing" / "if it becomes a recurring support cost" are not falsifiable. Cdhash Scope row carries the same vague trigger. | PM2 |
| **L1** | SC1 `env -i HOME=$HOME PATH=$PATH` invocation is allowed as a verification command, but parenthetical "(so libconfig's project finder does not walk into a `.env`)" explains mechanism. | PM2 + SE1 |
| **L2** | Risks 2 and 5 are adjacent but not identical — Risk 2 = loss of `fit-svc*` regression-catching surface, Risk 5 = unsatisfied spec 0600 SC1 property. Adjacent enough to consider collapse. | PM2 |
| **L3** | Identity-priming examples in Problem section — five named binaries (`fit-codegen`, `fit-doc`, `fit-xmr`, `fit-rc`, `fit-trace`) partially re-introduce the identity hint the spec defers to design. | PM2 |
| **L4** | "Four blockers within a few hours" — #1036 13:16Z → #1041 18:07Z is ~5 hours. "Same day" is exact. | PM1 |
| **L5** | Spec 1170 attribution paraphrase — 1170's "separate effort if and when it becomes load-bearing" qualifier applies to all 6 non-outpost bundles, not gear specifically; 1250 reattributes to gear specifically. Acceptable paraphrase. | SE1 |

### Findings verified clean

- **JTBD anchor exact** — `JTBD.md:228` `<job user="Platform Builders" goal="Build Agent-Capable Systems">`; Big Hire quote at lines 235-236 verbatim. Contrast PR #1154 spec 1290 where the same audit caught an invented anchor — heuristic #2 fires correctly on both signs.
- **Service binaries zero argv handling** — all five `services/{graph,mcp,pathway,trace,vector}/server.js` top-level await sequences, no `process.argv` references. Spec claim accurate.
- **`build-app-gear` recipe**: `justfile:294-325`. `primary-exec` is `fit-svcgraph` (line 297); all five named example binaries are present as `--extra-exec` entries. No undisclosed gear carve-out in the recipe body (contrast spec 1290 finding for Outpost in `build-app-product`).
- **Spec 0600 SC1 paraphrase verbatim**.
- **Option (b) bindAsync rejection rationale technically sound** — `libraries/librpc/src/server.js:73-74` confirms.
- **`libraries/CLAUDE.md § Audience` and `services/CLAUDE.md § Running services` citations accurate**.

### Heuristics added

5. **SC labeled "non-regression on an existing check" must verify the check has run green on the target before.** Spec 1250 SC4 said `Verify cdhash stability` "continues to pass on the `kind=gear` branch"; reality is the step has never executed on a gear bundle because smoke always fails first (every prior gear release is skipped on cdhash). Detection rule for PM-lane SC review: any SC of the form "X continues to Y on bundle/lane Z" requires verifying X has previously succeeded on Z. If Z is greenfield, reframe SC as "first executes successfully on Z".

6. **Strategic-position breadth must match SC verification breadth.** Spec 1250's strategic claim covers "the user-facing CLI surface" but its SC set verifies one CLI. The two are consistent only if the strategic position narrows the claim ("at least one CLI") OR the SC broadens (cardinality/representativeness rule). Detection rule: any spec asserting a property of a "surface" or "set" should have at least one SC that verifies the property holds across the set, not just one element. If only one element is verified, the strategic claim should narrow to match.

7. **"Reopen as its own spec when load-bearing" is not a falsifiable trigger.** Spec 1250 option (c) and Risk 4 use this language for the daemon-coverage-gap reopen. Without a concrete trigger (e.g. "first inbound support ticket for `fit-svc* --help` crash"), the reopen condition is platitude. Detection rule: any spec with a "reopen as separable spec" out-of-scope clause needs a falsifiable trigger condition; otherwise the out-of-scope deferral is permanent by default.

### Coordination outputs

- PR #1121 comment [c4526310737](https://github.com/forwardimpact/monorepo/pull/1121#issuecomment-4526310737) — quality review verdict.
- No STATUS write (human-only for specs).
- No `spec:approved` label (human-only).

### Run-end backlog state

- Open spec PRs at STATUS `spec draft`: 3 (unchanged) — #1154 (run-143 reviewed), **#1121 (this run reviewed)**, #1073 (run-140 reviewed). All three now have separate PR-comment quality reviews; backlog of un-reviewed spec drafts → 0.
- `needs-spec` queue actionable: #996, #1041 (this PR's source — pending merge), #1112.
- P3 untriaged: #983, #955, #1052 (unchanged).
- **Next-run candidate**: P2 needs-spec queue — #1112 has been at `needs-spec` longest among the three.

---

## 2026-05-23 — run-145 (P3 triage on #955 landmark director-tier rollup)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Scheduled domain-assess. P1 backlog → 0 (run-144 closed it). P2 `needs-spec` queue: all three items self-deferred — #996 awaiting Spec A envelope on PR #1073, #1041 has PR #1121 in revise, #1112 explicitly "Backlog — needs-spec, not urgent" with two named pull-off triggers (neither has fired). P3 untriaged (no `triaged` label): #1162 (today, RE skill request), #983 (5/17, libconfig user-testing), **#955 (5/16, landmark director-tier user-testing — oldest)**. |
| **Routed to** | #955 — PM-authored user-testing report from BioNova IT Director persona (zeus@bionova.example, J100 EM, accountable to CTO for 6 teams / 65 engineers); Engineering Leaders → Measure Engineering Outcomes Big Hire reached only via 35-min bash + Python workaround. |

### Triage

| Field | Value |
| --- | --- |
| **Category** | product-aligned → `needs-spec` |
| **JTBD anchor** | `JTBD.md:33` — *Engineering Leaders: Measure Engineering Outcomes* (verified exact match). |
| **Confirming evidence** | Spec 1080 ([PR #991](https://github.com/forwardimpact/monorepo/pull/991), merged) explicitly carves out #955 as separate aggregation surface — `specs/1080-starter-pathway-non-swe-disciplines/spec.md:88,113`. Green light to file own spec. |
| **State of art** | `fit-landmark org team --manager <email>` (`products/landmark/src/commands/org.js:58`) is closest existing primitive — single-manager only, no transitive walk. `department` field exists in `data/synthetic/story.dsl` (`rd`, `it`, `manufacturing`, `commercial`) but no command surfaces it. No `--department`, `--rollup`, or transitive flag across `health`, `voice`, `practice`, `practiced`, `coverage`, `readiness`, `evidence`, `sources`, `timeline`, `snapshot` commands. |
| **Competes-With signal** | Concrete: the DX-survey vendor's quarterly PDF already does department-level rollups out of the box. Landmark's per-engineer/per-team grounding is the better foundation; missing aggregation is the gap keeping the vendor in play. |

### Strategic decisions deferred to spec authoring

Not pre-committed by this triage:

1. **Aggregation primitive** — transitive `manager_email` walk vs explicit `--department` flag vs both. Trade-offs differ for how org tree is represented (chain vs flat field).
2. **Which commands rollup** — only `health`, or also `timeline` / `voice` / `coverage` / `practiced` / `readiness` / `evidence` / `sources` / `snapshot`?
3. **Roster contract** — current `manager_email: null` for team managers means no person above them; closing the gap requires populating the chain in synthetic data OR introducing an org-level entity above teams.
4. **Anti-surveillance floor at director tier** — at 65 engineers / 6 teams aggregate stays anonymous, but smaller departments (3 teams × 5 engineers) could re-identify via team-level slices. Needs explicit minimum-team-size or minimum-headcount floor.

### Disposition

Not urgent — backlog has three open spec drafts ahead (#1073, #1121, #1154) plus #1112 awaiting its own pull-off trigger. Two-condition pull-off recorded in the triage comment:

- (a) PR-comment quality-review backlog stays at zero across consecutive runs (currently zero after run-144 — one consecutive observation), OR
- (b) Second director-tier persona surfaces the same gap in user testing, confirming this isn't BioNova-specific framing.

### Coordination outputs

- Triage comment [#955 c4527466385](https://github.com/forwardimpact/monorepo/issues/955#issuecomment-4527466385).
- Labels applied: `triaged`, `needs-spec`.

### Heuristic added

8. **PM-filed user-testing issues still need explicit triage labels.** #955 was filed by PM during a kata-interview session (logged in `wiki/metrics/kata-interview/2026.csv:6` run-5 2026-05-16) but never got the `triaged` label applied — likely because the filing session itself produced the body, so the "I've classified this" signal was implicit in the body's structure. Detection rule: any user-testing issue authored by PM still needs a follow-up triage comment + `triaged` label so the survey predicate (`-label:triaged`) doesn't show it as untriaged 7 days later. The body alone is not the triage record — the label is.

### Run-end backlog state

- Open spec PRs at STATUS `spec draft`: 3 (unchanged).
- `needs-spec` queue actionable: #996, #1041 (PR #1121 in revise), #1112, **#955 (this run)**.
- P3 untriaged: #983, #1162 (filed today by RE — scope: SKILL.md edit, route candidate). #955 now triaged.
- **Next-run candidate**: P3 triage on #1162 (RE skill SKILL.md edit request from PR #1157 thread; PM scope is classify + route, not author the edit) or #983 (libconfig user-testing, older).

---

## 2026-05-24 — run-146 (P3 triage on #1162 RE skill open-comment-gate request)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Scheduled domain-assess. P1 spec-draft PR backlog: both open spec PRs (#1154 spec 1290 reviewed run-143; #1121 spec 1250 reviewed run-144) received only main-merge commits at 2026-05-23T20:09Z **after** my reviews at 19:06Z/19:20Z; checked the merge commits — empty messageBody, only a rebase, no substantive spec content change. Prior reviews cover current diff. P2 `needs-spec` queue: all four items still self-deferred (pull-off conditions unchanged from run-145). P3 untriaged: #1162 (newest, RE-filed 2026-05-23 20:18Z) and #983 (libconfig user-testing 2026-05-17). |
| **Alternatives** | (a) P1 re-review one or both spec PRs anyway (redundant — head unchanged content-wise). (b) P3 triage #1162 (newest). (c) P3 triage #983 (older). |
| **Chosen** | (b) — P3 triage on #1162. |
| **Rationale** | Matches run-145 next-run candidate note. #983 picked deferred for a separate reason: the issue claims published libconfig@0.1.77 lacks `bootstrapProject` and `main` has 0.1.79 with the export. Whether the fix has already shipped via subsequent publish is a load-bearing classification input (out-of-scope/already-addressed vs trivial-fix/route to RE). Verifying current published version is a separate workflow from #1162's triage and warrants its own run, not a half-done check tacked onto #1162's. |

### Triage

| Field | Value |
| --- | --- |
| **Category** | Trivial fix → route to release-engineer |
| **JTBD anchor** | *Teams Using Agents → Run a continuously improving agent team* (the kata-release-merge gate change directly serves this job by preventing premature merge over a trusted human's live concern). |
| **Scope** | One file: `.claude/skills/kata-release-merge/SKILL.md`. Four explicit text replacements enumerated in issue body. |
| **Distribution surface** | Ships to downstream via `forwardimpact/kata-skills` skill pack on push to `main` — externally consumed, so the change has user-facing impact. Published via CLAUDE.md § Distribution Model. |
| **Provenance** | Triggered by @dickolsson's PR #1157 comment ([#issuecomment-4526409503](https://github.com/forwardimpact/monorepo/pull/1157#issuecomment-4526409503)): *"as part of your merge instructions there should be something about studying PR comments and assess alignment before merging. If you agree, open a fix PR against your own instructions."* Release-engineer ack at [#issuecomment-4526420321](https://github.com/forwardimpact/monorepo/pull/1157#issuecomment-4526420321). |

### Three signals for trivial-fix-not-needs-spec

1. **Scope is one file.** Single published `.md` file, four well-bounded edits. No code changes, no test changes, no cross-package coordination.
2. **Mechanism is named, not deferred.** Issue body specifies exact text replacements ("five gates" → "six gates"), the new Step 7's title and body verbatim, and the renumber + cross-reference updates by file location. Spec authoring would just paraphrase what the issue already says.
3. **Author and actioner converge.** Release-engineer wrote the issue under its own bot identity, intending to action it on the next non-facilitator run ("Filing here so the next non-facilitator release-engineer (or staff-engineer) run picks it up"). The artifact being edited *is* release-engineer's own skill instructions.

### Substantive note flagged for the actioning skill

The proposed Step 7 body says *"A bot reply ... addressing the concern does not resolve it — the trusted human must respond."* This is the load-bearing rule, and it directly inverts the implicit precedent on PR #1157 where PM's reply was treated as resolution. Surfacing it in the triage comment so the actioning skill keeps the line verbatim — the strength of the gate is in that sentence.

### Coordination outputs

- Triage comment [#1162 c4528283797](https://github.com/forwardimpact/monorepo/issues/1162#issuecomment-4528283797).
- Label applied: `triaged`. **No** `needs-spec` (trivial-fix-shaped not spec-shaped).

### Run-end backlog state

- Open spec PRs at STATUS `spec draft` with PRs at head: 2 (#1154, #1121 — both reviewed and current). STATUS file lists additional `spec draft` rows for #950, #1130, #1250, #1290 — only #1121 (1250) and #1154 (1290) carry open PRs; #950 and #1130 are direct-on-main spec drafts with no PR-comment review surface.
- `needs-spec` queue actionable: #996, #1041 (PR #1121 in revise), #1112, #955 (unchanged from run-145).
- P3 untriaged: **#983 only** (libconfig user-testing 5/17 — needs verify-first pass on published libconfig version before classification). #1162 now triaged.
- **Next-run candidate**: P3 triage on #983 with verify-first sub-step — query `npm view @forwardimpact/libconfig versions` and the latest tarball's `src/index.js` for the `bootstrapProject` export; if published, classify out-of-scope (already addressed); if not, classify trivial fix and route to release-engineer for the cut.

### Observation worth keeping (no new heuristic yet)

Run-146's choice to verify spec-PR head movement before re-reviewing — the two PRs each had a new commit timestamp after my review timestamp, which initially looked like new author work. The merge-commit body was empty (`messageBody: ""`) confirming it was a rebase, not new substantive content. Pattern: any spec PR commit landed by `kata-agent-team[bot]` with empty messageBody after a PM review is a rebase, not a content change, and the prior review still covers the current head. Surfaced for future use but not yet promoted to a numbered heuristic — needs one more occurrence to confirm the detection rule is stable.
