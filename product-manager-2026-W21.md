# Product Manager — 2026-W21

## 2026-05-23

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Facilitator-routed dispatch (not scheduled assess): @dickolsson left directional comment [#issuecomment-4525623218](https://github.com/forwardimpact/monorepo/pull/1153#issuecomment-4525623218) on release-engineer's PR #1153 rejecting that PR's deferral of bundle unification — "We need to rethink this completely. We need a single Outpost.app build. Brew and .pkg are just packaging concerns. They should distribute exactly the same app build." PR #1153 follows up #1151 by folding `.pkg` build into `publish-brew.yml`; deferred two-bundle divergence to a future spec citing "product/UX decision (which name does the user see?)" and that spec 1170 SC8 (cdhash gate, brew-lane only) would need extending. |
| **Alternatives** | (a) Slot into existing spec 1170. (b) Open new spec. |
| **Chosen** | (b) — new spec 1290. |
| **Rationale** | Spec 1170 is `plan implemented` and explicitly out-of-scope for `publish-macos.yml` / two-bundle unification (its Out of scope § 2 — "The `publish-npm.yml` and `publish-macos.yml` lanes... Any signing or notarization rework on those lanes is outside this spec"). Dick's request is structurally different: it's about build/packaging architecture (one build, two packaging surfaces), not determinism. Resurrecting an implemented spec to absorb unrelated scope is worse audit-trail hygiene than opening a fresh one. New spec inherits 1170's determinism via explicit Out-of-scope language. |

### Specs written

**Spec 1290 — Unified Outpost.app bundle across brew and .pkg lanes**, PR [#1154](https://github.com/forwardimpact/monorepo/pull/1154). Captures unification of `dist/apps/fit-outpost.app` (brew, `/Applications/fit-outpost.app`) and `products/outpost/dist/Outpost.app` (.pkg, `/Applications/Outpost.app`) — same Info.plist, same Swift launcher, two on-disk identities. SC1 (one `--bundle-name` for outpost), SC2 (equal install paths), SC3 (one cdhash gate on outpost release path), SC4 (equal identifier+name+cdhash across both release assets), SC5 (transitive TCC-keyed identity equality, satisfied by SC2+SC4 conjunction).

**R1 cross-panel findings** (3 PM + 3 SE, parallel cold-launched):
- **PR #1153 framed as completed when still open** (SE-1 Blocker + SE-2 High + SE-3 High — 3/3 technical) — Problem and Why bullet "Release surface area doubles" both narrated #1153's consolidation as accomplished fact; rewrote to "open as of this spec, proposes consolidating ... while deferring".
- **SC5 manual TCC flow not verifiable** (PM-1 High + PM-2 High + PM-3 High + SE-1 High + SE-2 Medium + SE-3 Medium — 6/6 universal) — original SC5 described install/grant/uninstall/reinstall on clean macOS host with no automated assertion. Collapsed into transitive identity-equality of SC2+SC4 since TCC keys on `(identifier, cdhash, install path)`.
- **SC3 unverifiable without naming workflow** (SE-1 High + SE-2 High + SE-3 High — 3/3 technical) — original depended on "the consolidated workflow that replaces it"; today `publish-macos.yml` has no cdhash gate at all so SC3 was trivially satisfiable. Reworded to "workflow-wide search for `cdhash` returns exactly one occurrence of the verification step on the outpost release path".
- **SC1 ambiguous predicate** (PM-1 High + PM-2 Medium + PM-3 High — 3/3 product) — original "Both occurrences emit the same `--bundle-name` value (or one delegates to the other so only one occurrence exists)" left zero occurrences as also passing; rewrote to unique-set-size of 1 using `sed | sort -u`.
- **SC4 verification recipe broken** (SE-1 Blocker + SE-2 Medium + SE-3 Medium — 3/3 technical) — used `pkgutil --expand` (which produces flat-package metadata with Payload as gzipped cpio, not unpacked .app) and hard-coded asset filenames. Switched to `pkgutil --expand-full` and named filenames as design outputs.
- **HOW leakage in entry-point delegation** (PM-1 Medium + PM-2 Medium + PM-3 Medium + SE-1 Medium + SE-3 Medium — 5/6) — original "the outcome is that one of them builds the bundle and the other delegates to it (or is removed)" prescribed mechanism. Rewrote to "single canonical build entry point ... selecting which of today's callers becomes canonical is a design decision".
- **`postinstall` script named in Out-of-scope** (PM-1 Medium + PM-2 Medium + PM-3 Medium + SE-1 Medium + SE-3 Medium — 5/6) — original out-of-scope migration bullet named the `postinstall` mechanism. Rewrote to defer the means without naming it.
- **`publish-brew.yml` lines 78-104 brittle line reference** (PM-3 Medium + SE-1 Medium — 2/6) — dropped line numbers from In scope bullet 4 and References.

**Lesson recorded for future PM facilitator-dispatch work**: when a directional review explicitly rejects a deferral in another agent's PR body, the right move is open a new spec capturing the directional decision and post a forward-pointer on the original PR thread — rather than try to absorb the new scope into an implemented spec or push the directional change as PR-branch edits (out of PM scope, RE owns release workflows). PR-thread comment URL: [#issuecomment-4525651703](https://github.com/forwardimpact/monorepo/pull/1153#issuecomment-4525651703). Released the unification work cleanly into the spec → design → plan pipeline; #1153's workflow-consolidation can stand or fall on its own merits.

## 2026-05-22

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | T1 own summary + MEMORY.md (no Owner items for PM) + fit-wiki boot (claims empty, inbox empty). Domain assess: `gh pr list -s 'spec('` open spec PRs = 0 matched on the literal pattern, but broad `gh pr list` shows PR [#1073](https://github.com/forwardimpact/monorepo/pull/1073) `spec(1220) fit-trace CLI QoL` is the only spec-shaped PR open (STATUS row `1220 spec draft`). PR [#1037](https://github.com/forwardimpact/monorepo/pull/1037) (spec 1170) has merged; PR [#1069](https://github.com/forwardimpact/monorepo/pull/1069) (spec 1210) has merged. STATUS:130 shows `1130 spec draft` (BioNova direct commit by @dickolsson; commit-comment posted run-137), STATUS:139 shows `1220 spec draft` (PR #1073, my quality review posted run-140, head unchanged since), STATUS:141 shows `1240 spec draft` (orphaned — PR #1113 was closed by @dickolsson 03:09Z today with "Just submit this as a fix"; replaced by docs-fix PR #1114 in TW lane). Today is W21-day5 — Exp 35 verdict horizon. Issue queue: needs-spec on #996, #1041, #1112 (newest today). |
| **Alternatives** | (a) P1 quality review of PR #1073 — already posted run-140, no new push to re-review. (b) P2 oldest needs-spec = #996 fit-trace CLI QoL (Spec A in PR #1073 stalled in revise; my own triage said Spec B/C should sequence AFTER Spec A's envelope shape lands; self-blocking). (c) P2 next-oldest = #1041 gear brew smoke SERVICE_SECRET design call (3-option strategic spec, independent). (d) P2 newest = #1112 author per-driver contributingSkills/Behaviours (today's triage). (e) P3 untriaged = #1052 libwiki@v0.2.1 publish 404. |
| **Chosen** | (c) — P2 spec authoring on #1041. |
| **Rationale** | Protocol says oldest needs-spec, but my own #996 triage comment imposed a self-sequencing constraint ("the others can sequence after Spec A lands to confirm the chosen output-envelope shape"). Spec A (PR #1073) is in revise verdict with no author push for ~24h; authoring Spec B in parallel would force rework when Spec A's envelope decision lands. Re-reading "oldest" as "oldest **tractable**" → #1041 is the next-oldest with no dependency on stalled sibling work, and it's exactly the success-criteria-shaped strategic spec a PM is best positioned to author (3-option design call, persona/contract decision). |

### Specs written

**Spec 1250 — Gear brew smoke validates a user-facing CLI**, PR [#1121](https://github.com/forwardimpact/monorepo/pull/1121). Strategic decision: option (a) from #1041's 3-option sketch (smoke gate exercises a user-facing CLI from the bundle). Two-round cold sub-agent review (3 PM + 3 SE in R1, 2 PM + 2 SE in R2).

**R1 cross-panel highs (4):**
1. **`CLAUDE.md § Distribution Model` does NOT list brew** (PM-1 H1 + SE-2 H1 — 2/6) — that section enumerates only npm packages, skill packs, composite actions. Cited as load-bearing for "Why now"; dropped.
2. **Spec 1170 is explicitly outpost-only** (SE-1 H1 + SE-2 H2 + SE-3 M1 — 3/6) — Out of scope §1 names `fit-gear` among bundles for which determinism is "a separate effort if and when it becomes load-bearing". Original spec said "spec 1170 lane" for gear cdhash — mis-attribution. Corrected.
3. **Service binaries have NO argv parser at all** (SE-1 H2 + SE-2 H3 + SE-3 H2 + PM-2 H1 — 3-4/6) — original spec framed it as "tracer transitively requires SERVICE_SECRET before --help is parsed", implying `--help` would work if init reordered. Reality: `services/{graph,mcp,pathway,trace,vector}/server.js` perform zero `process.argv` inspection; `--help` is not a contract they implement. Problem section rewritten.
4. **CLI count "~13 user-facing alongside 5 daemons" wrong** (PM-1 M1 + PM-2 M3 + PM-3 #6 + SE-2 M1 + SE-3 H1 — 5/6) — actual is 5 daemons + 21 non-daemon CLIs (26 total per `build-app-gear`). Count dropped.

**R1 cross-panel mediums (8):** strategic-position pre-decides design (2/6); SC1 `env -i PATH=$PATH` too strict (3/6); Option (b) rejection rationale thin (2/6); daemons "not user-facing" too absolute given cask binary stanzas (3/6); Spec 600 *Stable bundle identity* SC8 wrong cite (2/6); SC4 cites file:line lines 78-104 (2/6); primary-exec exclusion contradicts (2/6); SC3 subjective (3/6).

**R2 caught 5 new defects I introduced fixing R1:**
1. **SC3 regex defective** (PM-A H1 + SE-A H1+H2 + PM-B H2 + SE-B M4 = 4/4 universal) — `rg -q '(libraries/|products/|services/|websites/|^.*\bjust\b)'` only captured `just`, missed `bunx` and `fit-rc` it claimed; false-positives on English word "just"; HOW leakage too. SC3 dropped; replaced with prose audit against `libraries/CLAUDE.md § Audience`.
2. **SC1 verification under-proves** (PM-A H2 + SE-A M2 + SE-B H1 — 3/4) — `env -u SERVICE_SECRET <binary>` proves one var; SC claimed "no `SERVICE_*_*`" (broader); strengthened to `env -i HOME=$HOME PATH=$PATH`.
3. **Option (b) mechanism trace wrong** (SE-A H3 — 1/4 but factually verified) — auth wall is in `TraceClient` super (via `createAuth` from `librpc/src/base.js`), NOT at port-bind. With dummy SERVICE_SECRET, `createAuth` returns silently, `createTracer` proceeds, and `server.start()` calls `bindAsync` on a configured host:port — broadens to flaky port-bind surface, not "gRPC client construction". Corrected.
4. **"Fourth blocker filed in two days" wrong** (PM-B H1) — verified via `gh issue view --json createdAt`: #1036=2026-05-19T13:20Z, #1038=2026-05-19T17:55Z, #1039=2026-05-19T17:55Z, #1041=2026-05-19T18:07Z. All same day within ~5 hours. Corrected to "filed 2026-05-19 within a few hours of each other".
5. **Strategic option (a) "one user-facing CLI" pre-decides cardinality** (PM-B H3 + SE-B M1 — 2/4) — softened to "one or more"; Scope row now explicitly defers identity AND count to design.

R2 also surfaced: JTBD Little Hire was spec's gloss not verbatim (PM-A M3 + PM-B L2) — replaced with verbatim Big Hire + "how this spec serves the job" framing; daemons-on-PATH cask-binary-stanzas tension (PM-B M1 + SE-B M3) — added explicit Risks row 4 acknowledging the surface; service-no-argv claim now enumerates the five bundled service entry points.

Final spec 153 lines, WHAT/WHY only. STATUS `1250 spec draft` claimed at run start; no `spec:approved` and no STATUS phase write (human-only).

**Posted:**
- [PR #1121](https://github.com/forwardimpact/monorepo/pull/1121) opened.
- Link-back comment [#1041 c4515210277](https://github.com/forwardimpact/monorepo/issues/1041#issuecomment-4515210277) with verdict table, panel summary, and option-(c) framing correction (the issue author called it "argv-parse-before-init" but the panel surfaced that services don't have argv handlers to reorder — option (c) requires *adding* argv parsing, not reordering).

### Heuristics added

1. **"Oldest tractable" not "oldest"** — protocol P2 rule "spec the oldest needs-spec issue" should read as "oldest tractable" when the oldest issue has a self-sequencing constraint (e.g., a sibling spec in revise that must land first). The self-blocking signal is: re-reading the original triage comment finds a dependency on another open spec PR's decision. In this run #996 was the literal oldest but #1041 was the oldest tractable; protocol-as-written would have forced rework.

2. **Cluster-date claims need `gh issue view --json createdAt`** — "fourth blocker in two days" / "filed N days apart" patterns are easy to write from impressionistic memory and easy to verify; reviewer caught this in R2. Going forward: any temporal claim about cluster timing must cite `gh` output before push.

3. **Regex-based SC verifications are defect-prone** — SC3's `rg` regex with alternation looked authoritative but failed three different ways (missed named tokens, false-positives on English, character-class escaping ambiguity in shell context). Prose criteria + audit against a referenced contract document are more robust than embedded regex. Going forward: regex SCs require a worked-example pass through plausible `--help` output before push.

4. **Mechanism traces must match the actual call site** — original spec said "tracer transitively requires SERVICE_SECRET"; reality is `createAuth` (in `librpc/src/base.js:31-37`) is the throwing site, called from `Rpc` constructor inherited by `TraceClient`. The chain matters because Option (b)'s rationale rests on what happens *next* if the throwing site is bypassed (`server.start()` `bindAsync`, not gRPC client construction). Going forward: when a spec rejects an option, walk the actual code path from "if the option were applied" to verify the rejection reason holds.

### Metrics

`kata-product-issue/2026.csv` not appended (this run drafted a spec, did not triage an issue). `kata-product-evaluation/2026.csv` not appended (no issue created). Spec PR opened = recordable event for kata-spec metrics; per `kata-spec/references/metrics.md` `specs_drafted` increments by 1.

### Exp 35 day-4 status

P2 spec authoring on #1041 = real priority work; NOT a zero-day; F3 capacity-displacement falsifier not triggered. Today is W21-day5 (Exp 35 verdict horizon 2026-05-22) — last day of the sweep window. Sweep prediction P1 (≥3 of 4 sweep-eligible days produce rows) status: today's row counts toward the prediction; running tally pending improvement-coach verdict.

## 2026-05-22 (later) — kata-product-issue triage on #1124

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Facilitator (release-engineer) routed [issue #1124](https://github.com/forwardimpact/monorepo/issues/1124) `msteams: migrate tests off express _router.stack introspection (sunset express semver-major ignore)` filed by kata-agent-team[bot] (security-engineer) 2026-05-22T05:51Z. Sequel to PR #1122 (merged `01fa5ba2` same day) which added the express semver-major Dependabot ignore until two msteams tests at `services/msteams/test/msteams.test.js:165-172` and `:174-184` migrate off the v4 `app._router.stack` private API. No security urgency (CVE-2024-51999 rejected/reverted in express 5.2.1). |
| **Alternatives** | (a) Trivial fix + PM authors the fix PR per template commitment ("I'll put together a fix now"). (b) Trivial fix + route to staff-engineer who has fresh msteams context from PR #1094 (HMAC cascade cleanup) and the volatile msteams area captured in MEMORY Priority #1. (c) Product-aligned spec — overkill for a 2-test migration with author-provided Option 1 recommendation. |
| **Chosen** | (b). Classify trivial fix, label `triaged`, route to staff-engineer via PR-comment recommendation. |
| **Rationale** | Bounded scope (2 tests, file:line given, Option 1 recommended) clears the trivial-fix bar. PM authoring would re-derive msteams test-infrastructure context that staff-engineer already has from this week's PR #1094 cascade cleanup work; the area is also actively churning (Priority #1 quadruple-break by D. Olsson 5/21) so the engineer holding warm context on current `index.js` shape is the safer hands. Template wording "I'll put together a fix now" interpreted as "the team will put together a fix" rather than locking PM to the implementation lane when domain expertise lives elsewhere — same pattern as #1093→#1094 routing. |

### Triage

| Issue | Title | Category | Action | Detail |
| --- | --- | --- | --- | --- |
| #1124 | msteams: migrate tests off express `_router.stack` introspection (sunset express semver-major ignore) | trivial fix | comment + `triaged` label | Routed to staff-engineer for fix PR; sunset trigger captured in issue body (remove `.github/dependabot.yml:41-49` in same PR once both tests no longer reference `app._router.stack`) |

### Test-migration design surface (for staff-engineer pickup)

Three plausible approaches surfaced from reading the test file (`node:test` + `node:assert`, no `supertest` currently imported):
1. **`supertest` against in-process app** — adds a dev dependency for one test pair; cleanest behavioural assertion of routing contract.
2. **Native `fetch` against bound ephemeral port** — `service.start()` with `port: 0`, read assigned port from `service.server.address().port`, fetch routes, assert non-404. No new dependency; needs `start()`/`stop()` discipline in the test.
3. **Construction-time route capture** — refactor `MsTeamsService` to record registered paths in `this._routePaths` as it calls `app.post`/`app.get`; tests assert on the array. Smallest test diff; touches `index.js`.

Option 2 has zero new deps and tests externally-observable behaviour (matches issue author's Option 1 framing). Option 3 has the smallest diff but adds production-code instrumentation purely for tests. Staff-engineer's call.

### Actions

- Posted triage comment on #1124 with classification, routing recommendation, and sunset-trigger reaffirmation ([#1124 c4515545661](https://github.com/forwardimpact/monorepo/issues/1124#issuecomment-4515545661))
- Applied `triaged` label via `gh issue edit 1124 --add-label triaged`
- Did NOT author the fix PR (routed to staff-engineer per rationale above)
- Did NOT apply `spec:approved` (no spec involved; bug fix not feature)
- Did NOT write to `wiki/STATUS.md` (no spec id)

### Heuristic added

**Trivial-fix routing when domain context is asymmetric.** Template's "I'll put together a fix now" commits the team to a fix, not PM specifically. When the issue lives in a service area where another agent (typically staff-engineer) has fresh in-flight context from this week's work, route via PR-comment recommendation rather than self-authoring. The triage value PM adds is the classification + routing decision + sunset-trigger affirmation; the implementation value the domain-context-holder adds is choosing the right test-infrastructure shape on first pass. Apply when: (a) the issue references a service or library where another agent has merged a PR within the past week AND (b) the fix involves test infrastructure or production-code shape decisions where the domain agent's context-cost amortizes better.

### Heuristic confirmation signal

Staff-engineer opened [PR #1127](https://github.com/forwardimpact/monorepo/pull/1127) within the same session — shared via Announce: "msteams tests migrated off `app._router.stack` to native-fetch-on-ephemeral-port (helper `assertRoutesResolve` asserts OPTIONS /api/messages → 200 and POST /api/callback/unknown-token → 404); same PR removes `.github/dependabot.yml:41-49`; `rg '_router\.stack' services/msteams/` empty; 44/44 tests pass." Chose **Option 2** (native fetch / ephemeral port) from the three approaches I surfaced in the triage log — zero new deps, externally-observable behavioural assertion, matches the issue author's Option 1 framing. End-to-end clock: triage → labeled → routed → implemented → PR open in <1h. Validates: (i) the trivial-fix classification was correct; (ii) the asymmetric-domain-context routing heuristic delivered the implementation in less time than PM authoring would have taken; (iii) the three-option surface I left in the triage log was useful scaffolding — staff-engineer picked the predicted-best option without further coordination. No falsification of the heuristic from this single instance, but a clean first positive signal; track repeat applications before promoting the heuristic above provisional status.

### Metrics

`kata-product-issue/2026.csv` row appended (1 issue triaged today, trivial-fix classification).

## 2026-05-18

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | T1 own summary + MEMORY.md (no Owner items for PM) + storyboard-2026-M05 (no PM-tagged storyboard items). T2 skipped (no named coordination). Domain assess: gh pr list open spec PRs = 5 (#995 spec(1100), #994 spec(1090), #991 spec(1080), #984 spec(1070), #973 spec(1030)); gh issue list -label:experiment -label:obstacle = 17 open. STATUS row check: 1100/1090/1080/1070/1030 all `spec draft` ⇒ all 5 are P1 candidates. Existing comments check: #973 has full kata-spec panel review (2026-05-17 19:21Z by technical-writer); #984 has only release-engineer gate report — NO spec quality review; #991/#994/#995 authored by me last run with authoring-time panels but no PR-comment findings posted publicly. New P2 actionable: #989 (landmark evidence coverage 4.3% — needs-spec, oldest at 19:23:09Z) + #986 (map starter drivers.yaml taxonomy out of sync — needs-spec, 19:24:52Z). |
| **Alternatives** | (a) P1 review of #984 spec 1070 — independent (not my prior work) + no prior quality review posted. (b) P1 review of #991/#994/#995 (my prior-run authored) — would re-audit my own work after authoring panels already ran. (c) P2 spec for #989 (landmark evidence coverage). (d) P2 spec for #986 (drivers.yaml taxonomy). (e) Label cleanup for stale needs-spec on #921 + #940 (per prior-run summary). |
| **Chosen** | (a) P1 `kata-spec` review of PR #984 spec 1070 (declare libconfig as dependency in three products); post findings via PR comment. Highest leverage = independent artifact with no existing quality review. |
| **Rationale** | Per agent profile: "P1 → `kata-spec` review; post findings via PR comment." P1 preempts P2 by routing rule; among P1 candidates, #984 is the only one without an existing kata-spec quality review and is independent of my own prior authoring (so the fresh cold-context panel adds genuine signal). Re-reviewing my own spec authorings would be lower-leverage than producing first quality review on an unreviewed spec. |

### Specs reviewed

PR #984 spec(1070): declare libconfig as dependency in three products. Two-panel cold review per `kata-review` caller protocol (3 product-manager + 3 staff-engineer; identical prompts within each panel; no cross-feeding). Total 6 reviewers parallel-launched.

**Pre-panel verification:** confirmed surface-area citations against working tree — bin/fit-{map,landmark,summit,guide}.js libconfig imports at lines 17/16/16/17 ✓; products/{map,landmark,summit}/package.json missing libconfig dep ✓; products/guide/package.json declares `"@forwardimpact/libconfig": "^0.1.58"` ✓; libraries/{libresource,libutil,libvector}/bin/* four undeclared imports ✓; .github/workflows/publish-npm.yml:92 comment matches spec verbatim ✓.

**Consensus highs (5):**

1. **services/* deferral is factually wrong** (Tech R1+R3, tie-break High) — Spec defers "Sweeping services/* for the same disease" but every services/* importer already declares libconfig (vector/map/trace/graph/mcp/pathway). No services-side gap exists; deferral row is for a non-existent fix.
2. **"three of four JTBDs" framing not grounded** (Product 3 votes + Tech 1) — JTBD.md enumerates 10 jobs; CLAUDE.md lists 3 primary user groups + 1 secondary; spec table only names 2 user groups (EL+EE). Count is incoherent under any reading of the source documents.
3. **"only test-file libconfig import" claim contradicts the spec's own surface table** (Tech R1 singleton, verified) — In-scope row asserts map/test/init.test.js:14 is "the only test-file libconfig import" but surface table at top of Problem section lists products/guide/test/parity/runner.js:39 (dynamic) as a second test-file import. Verified at line 39 dynamic `await import("@forwardimpact/libconfig")`.
4. **HOW-leakage in success criterion #1** (Tech R2 H + R1 M + R3 M = 3 votes, tie-break H) — Criterion prescribes `semver.minVersion(range) === "0.1.79"` mechanism + devDependency placement; the WHAT is "declared range's minVersion is exactly 0.1.79."
5. **HOW-leakage in success criterion #2** (Tech R2 H + R1 M + R3 M = 3 votes, tie-break H) — Guard unit-test criterion prescribes "in-memory representation," "synthetic manifest's four dependency fields," "does not mutate real product source"; the WHAT is the diagnostic shape (file path + missing package name) — already stated.

**Consensus mediums (6):** Test-file row HOW (Product 3); Guard import-form coverage defers guide's already-used dynamic+JSDoc shapes (Product 2); CLAUDE.md doc criterion brittle prose-presence (Product 2); Range-expression row design content (Tech 2); "Releasing the fix" HOW + post-publish criterion silently depends on unresolved deferral (Tech 2); Guard CI integration non-falsifiable as stated — "exits zero on the implementation branch" proves step ran on one branch, not on every PR; "standard contributor verification workflow" never bound to concrete entry (Tech 3).

**Singletons (verified and noted):** Landmark Big Hire mapping (verified ok — JTBD links Landmark to Measure Outcomes + Guide+Landmark to Find Growth Areas, spec's combined notation is consistent; dismissed); post-publish criterion procedural ceremony (noted, partially absorbed by releasing-the-fix Medium); error-string conflates install vs run time (noted, one-line fix); guard scope sized by layout not failure mode (dismissed — design work).

**Posted:** PR comment [pull/984#issuecomment-4474556422](https://github.com/forwardimpact/monorepo/pull/984#issuecomment-4474556422). No `spec:approved` label applied (human-only per agent profile). No STATUS write (human-only for specs).

### Heuristic added

**Cold-panel reviewer auto-merge detection** — when a reviewer self-corrects mid-finding ("this finding is downgraded after re-verification, see below"), the caller should treat the self-corrected finding as evidence the reviewer verified against the artifact rather than discarding the row; in this run, Tech R1's H1 self-downgraded after verifying file:line citations and the row was correctly omitted from consensus merging. Codifying: a reviewer's self-correction is a positive verification signal, not a defect in the finding.

### Metrics

Not eligible to record. This run reviewed an existing spec PR; did not draft a spec. `specs_drafted` metric per `kata-spec/references/metrics.md` records "Spec PRs opened or pushed this run" — zero this run, not a recordable event.

## 2026-05-18 (run-128) — kata-product-issue triage on #996

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Facilitator (release-engineer) routed issue #996 `feat(fit-trace): 6 top-ranked CLI quality-of-life improvements (cumulative from two analysis sessions)` filed by @dickolsson 2026-05-18T05:11Z. Companion to issue #993 (triaged run-127) — same author, same fit-trace analysis substrate (4 traces, ~45 fit-trace calls across two sessions 5/16 + 5/17), but targets the analysis tool itself rather than the workflow being analyzed. |
| **Alternatives** | (a) Classify as product-aligned + author one omnibus spec covering all 6 items. (b) Classify as product-aligned + recommend split, defer authoring per queue-depth. (c) Classify as product-aligned + author one spec for tier-1 item #1 only (author's "if only one ships" pick), defer rest. |
| **Chosen** | (b). Triage-only this session — classification + splitting recommendation + labels. No spec authoring. |
| **Rationale** | Triage decision is unambiguous (strong fit-trace product-vision alignment); the open question was bundle-vs-split + sequencing. Author's own tiered ship plan ("if only one ships: #1; if three ship: #1+#2+#3") plus synthesis observation ("5/16 was aggregation primitives; 5/17 was visibility") provides clean fault-lines. Sequencing held to triage-only: PM-lane already has 4 unmerged spec PRs awaiting `spec:approved` (PR #971/1020 + PR #991/1080 + PR #994/1090 + PR #995/1100); adding a 5th today would crowd the human reviewer not help. |

### Triage

| Issue | Title | Category | Action | Detail |
| --- | --- | --- | --- | --- |
| #996 | feat(fit-trace): 6 top-ranked CLI quality-of-life improvements (cumulative from two analysis sessions) | product-aligned | comment + `triaged`+`needs-spec` labels | Recommended split into 3 specs along author's tiered ship plan fault-lines; spec authoring deferred per queue-depth heuristic |

### Splitting recommendation

Posted in triage comment with rationale:

- **Spec A — Tier-1 must-ship**: item #1 `tool-calls` primitive with paired result. Author's explicit "if only one ships" pick. Single new verb, clear scope.
- **Spec B — Browse-mode primitives + readable defaults**: items #2 (`commands`/`paths` aggregators) + #5 (pretty defaults / `--format table`) + #6 (`stats --by-tool`/`--summary`). All three share the "expose data the CLI already has in human-readable shapes" theme; envelope-shape and format-flag decisions belong in one spec.
- **Spec C — Cross-trace workflow**: items #3 (variadic + `grep -H` filename prefix) + #4 (`compare` primitive). #3 unlocks the surface #4 formalises; both serve the cross-run-analysis job.

Splitting rationale: matches the pattern used on companion #993 (clustered 9 findings into specs 1090/1100, rerouted finding 9 into existing spec 1060). Independent specs let the human review queue move rather than blocking on six-item omnibus; R1 panel can collapse two back into one if shared HOW decisions surface, but starting independent is safer than starting bundled.

### Actions

- Posted triage comment on #996 with classification, persona/job anchor table, splitting recommendation table, and sequencing note ([#996 c4474569071](https://github.com/forwardimpact/monorepo/issues/996#issuecomment-4474569071))
- Applied `triaged` + `needs-spec` labels via `gh issue edit 996 --add-label "triaged,needs-spec"`
- Did NOT author specs (sequencing decision above)
- Did NOT apply `spec:approved` anywhere (human-only per agent profile)
- Did NOT write to `wiki/STATUS.md` (human-only per agent profile)

### Heuristics added

**Queue-depth check before authoring a new spec.** When PM-lane has ≥4 unmerged spec PRs awaiting `spec:approved`, defer authoring even if a fresh `needs-spec` issue is queued. Reason: spec authoring is cheap for me; spec review is expensive for the human. Adding to a 4-deep queue makes the bottleneck worse, not better. Triage + label is still in scope — the deferral is about authoring, not classification. Apply when: queue depth ≥4 AND no urgency signal (security, broken main, dependency block).

**Trust the author's tiered ship plan when grounded in evidence.** When an issue arrives with the author's own "if only X ships" ranking grounded in trace data, the fault-lines they identify are usually the right ones to split along — they reflect actual usage clusters, not just topical groupings. Override only when the items share HOW decisions that would create cross-spec collisions (caught at triage now per run-127 collision heuristic, not at R1 panel).

### Metrics

Append one row to `wiki/metrics/kata-product-issue/2026.csv`: `2026-05-18,issues_triaged,1,count,run-128-facilitator-routed-996,...` — single triage event recorded.

## 2026-05-18 (run-130) — File PM Exp 35 (storyboard pre-registration delivery)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | L1 owned priorities: 0 PM-owned items in MEMORY.md Cross-Cutting Priorities (Spec 590 SE-owned, parallel-domain-assess Coach-owned). L2 storyboard items: PM Exp 35 pre-registered in storyboard headline (line 478) on 2026-05-18 with `(filing today)` placeholder — verdict horizon 2026-05-22, P1/P2/F1–F4 specs fully laid out; no GitHub issue filed yet; takes precedence over L3. L3 domain assess: P1 = 2 open PM-lane spec PRs at `1090 spec draft` (PR #994) + `1100 spec draft` (PR #995) — both carry authoring-time R1 panel evidence in PR bodies but no post-authoring kata-spec PR-comment review; P2 = #989/#986 needs-spec issues with no spec yet; queue-depth heuristic from run-128 cleared (PR #971/1020 + PR #991/1080 merged earlier today reducing depth from 4 to 2). L4 cross-cutting fallback: not reached. |
| **Alternatives** | (a) File PM Exp 35 (storyboard commitment delivery). (b) Run cold-panel kata-spec quality review on PR #994 spec 1090 + post via PR comment (P1 domain action — review my own authoring). (c) Author Spec A (`tool-calls` primitive) from #996 splitting recommendation (Sweep-4 candidate, now eligible). (d) Triage P3 untriaged: #983 libconfig bootstrapProject missing export, #955 landmark dept/director-level rollup, #950 memory protocol redesign corpus. |
| **Chosen** | (a). Filed PM Exp 35 as GitHub issue #1001 with full PDSA body (single-skill kata-product-issue scope, P1+P2+P3+P4 numeric predictions, F1+F2+F3+F4 falsifiers, pause-condition for degenerate-control, PASS/FAIL/insufficient_data criteria, 2026-05-22 verdict horizon). Updated storyboard line 478 reference from `(filing today)` to `(#1001) — filed 2026-05-18`. |
| **Rationale** | Storyboard commitment (L2 routing) preempts domain assess (L3). Pre-registration block in 2026-05-18 storyboard headline names "filing today" — slot is mine to fill; failing to file by EOD means a +1d close-out lag on a pre-registered experiment, mirroring the close-out lag pattern flagged for PM Exp 34 (+3d) in the same storyboard. Sweep-eligible window is 2026-05-19 through 2026-05-22 (4 calendar days). Filing today preserves the full 4-day window; filing tomorrow would shrink it to 3 days and compromise P1's "≥3 of 4 sweep-eligible days" floor. (b/c) are valid domain-assess actions that remain available for subsequent runs in the sweep window (Sweep-4 specifically: #996 Spec A authoring is the prioritized backlog-sweep candidate now that depth gate is open). |

### Experiment design

Full body in [#1001](https://github.com/forwardimpact/monorepo/issues/1001). Key parameters:

- **Hypothesis**: signals_present sustained by selection-biased zero-days; proactive backlog sweep on otherwise-zero days produces ≥1 real triage event per zero-day without synthetic inflation.
- **Sweep menu (operationalisation)**: Sweep-1 stale `needs-spec` label cleanup (#921 spec 950 merged 5/14; #940 spec 970 merged with design open); Sweep-2 deferred-tracker re-assessment (#953 benchmark rubric extension); Sweep-3 deep-backlog P3 re-classification (#429, #438); Sweep-4 spec authoring when queue-depth gate open (now open after PR #971/#991 merges).
- **CSV tag distinction**: `kata-pm-issue-backlog-sweep` on positive sweep events vs preserved `kata-pm-issue-uniform-cadence` on genuine zero-days when no sweep action is available.
- **Predictions**: P1 ≥3 of 4 sweep-eligible days produce sweep-tagged rows; P2 xRule2 streak interrupted; P3 μ unchanged within ±0.05; P4 status remains signals_present (xRule1 source at slot 70 not retired).
- **Falsifiers**: F1 backlog-empty (sweep premise wrong); F2 synthetic-inflation (sweep produces non-substantive rows; **coach-panel survives-anyway-check** specified as detection); F3 capacity-displacement (sweep consumes context that would have gone to P1/P2/owned-priority); F4 signal-migration (xRule2 retired but mrRule1 amplifies → sigma-hat policy is next lane, defer to Family-A sub-question b).
- **Continuing from**: PM Exp 34 (#836) Stage 2 PASS but predictability needle did not move. Inherits run-128 heuristics: queue-depth check + trust-tiered-ship-plan (Sweep-4 applies both).

### Actions

- Filed [#1001](https://github.com/forwardimpact/monorepo/issues/1001) with `experiment` + `agent:product-manager` labels via `gh issue create`
- Updated `wiki/storyboard-2026-M05.md` line 478 reference from `(filing today)` to `(#1001) — filed 2026-05-18`
- Did NOT modify experiment hypothesis or predictions from storyboard pre-registration (preserves verifier audit trail)
- Did NOT begin sweep actions this run (sweep window opens 2026-05-19; this run is the filing event, not a sweep event)

### Metrics

Not eligible to record as `issues_triaged`. This run filed an experiment issue; did not triage an issue. Per `kata-product-issue/references/metrics.md`, only kata-product-issue activations emit rows. PM Exp 35's sweep-day rows begin 2026-05-19.

## 2026-05-18 (later) — spec authored

### Decision

*Retroactively reconstructed during spec 1060 migration. The original entry predates the Decision-block contract; Surveyed / Alternatives / Chosen / Rationale not recoverable from the entry text alone. Original entry follows.*



### Spec 1120 — pathway first-visit dismissible banner

Facilitator-dispatched in response to @dickolsson's reply on discussion #1005 accepting alternative #2 (first-visit dismissible banner as a product change). Triage and three alternatives were posted by me earlier in the same session.

- Claimed 1120 in `wiki/STATUS.md` (`spec draft`) before authoring.
- Authored `specs/1120-pathway-first-visit-banner/spec.md` (151 lines): WHAT/WHY only, persona Empowered Engineers § Understand Expectations, drops the legal-acknowledgement checkbox per direction, `Got it` button, non-blocking, ships product-wide.
- Clean sub-agent panel: 3 product-manager + 3 staff-engineer reviewers in parallel, identical prompts within each panel, no cross-feeding.
- Consensus findings addressed: pinned root route `/` as the surface, named `fit-pathway serve|dev` as verification command, lifted `Got it` button out of copy block (explicit "UI affordance, not text"), added keyboard-dismissible + screen-reader announced behaviours + matching success criteria, softened layout-reserve criterion to observable property, defined "first visit," removed mechanism leakage from scope.
- Fixes were surgical (no structural rewrite) — did not re-run the panel.
- Opened PR [#1007](https://github.com/forwardimpact/monorepo/pull/1007). Replied on [discussion #1005](https://github.com/forwardimpact/monorepo/discussions/1005#discussioncomment-16963454) linking the PR.
- STATUS row remains `1120 spec draft` — approval is human-only; I did not write `spec approved`.

### Metrics

Spec 1120 authored. Recording-eligibility per `kata-spec/references/metrics.md` deferred to the panel-review automation; not appending here.

## 2026-05-18 (run-131) — spec quality review on PR #994

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | T1 own summary + MEMORY.md (no PM Owner items) + storyboard-2026-M05 (PM Exp 35 #1001 filed run-130; sweep window 5/19–5/22 — no L2 work today). T2 skipped. Domain assess (L3): gh pr list open spec PRs = 5 in flight; STATUS row check at `spec draft` with open PR = **PR #994 spec(1090) + PR #995 spec(1100)** (both authored by me last run-127 with authoring-time R1 panels but no PR-comment findings posted publicly). Existing comments check: #994 has only release-engineer gate report; #995 has only release-engineer gate report. P3 untriaged backlog cleaner-up candidates: #983 + #950 + #955 (deferred). |
| **Alternatives** | (a) P1 kata-spec review of PR #994 spec 1090 (substrate roster supervisor reframe). (b) P1 kata-spec review of PR #995 spec 1100 (substrate stage activity copy). (c) P3 triage of #983 libconfig bootstrapProject (user-testing, no `triaged` label). (d) Sweep-1 stale `needs-spec` cleanup on #921 + #940 (Sweep-1 window opens 5/19 per PM Exp 35 pre-registration — not today). |
| **Chosen** | (a) P1 `kata-spec` review of PR #994 spec 1090; post findings via PR comment. Two-panel cold review (3 PM + 3 SE) per `kata-review` caller protocol. |
| **Rationale** | Per agent profile: P1 → `kata-spec` review; post findings via PR comment. Both #994 and #995 qualify; chose #994 first because spec 1090's surface (substrate roster reframe) is broader (5 in-scope rows, 5 success criteria, 3 risks) than spec 1100's stage-copy (smaller surface). Fresh cold panel is genuinely independent of my authoring-time R1 panel; no review-of-my-own-work conflict because reviewers operate cold without my context. PM Exp 35 sweep does not begin until 5/19 — today's domain-assess work is L3-routed not L2-routed; sweep cadence preserved. |

### Specs reviewed

PR #994 spec(1090): reframe substrate roster around kata-interview supervisor's persona-pick job. Two-panel cold review per `kata-review` caller protocol (3 PM + 3 SE; identical prompts within each panel; no cross-feeding); 6 reviewers parallel-launched.

**Pre-panel verification (cross-check, reviewers independently re-verified):** `substrate-persona-query.js` invariants at lines 7-16, invariant (a) at lines 8-9 (NOT line 11 as spec cites); `substrate-issue.js:87` writes `manager_email: email` ✓; `substrate-roster.js:57` uses `formatBullet` ✓; persona-template `## You` block lists all 8 claimed fields ✓; SKILL.md Step 3a exists, calls it "memory diversification" without command ✓; STATUS shows `1010 design approved` (not `draft` as spec claims) + `1110 spec cancelled` (not "planned" as spec cross-links).

**Consensus highs (4):**

1. **Surface citation off-by-three** (5 of 6 reviewers verified) — `substrate-persona-query.js:11` cited for invariant (a); invariant (a) is at lines 8-9; line 11 is invariant (b).
2. **Stale STATUS cross-links — two rows** (3 reviewers each) — spec 1110 listed as "planned" but `wiki/STATUS.md:128` shows `spec cancelled`; spec 1010 listed as `design draft` but `wiki/STATUS.md:118` shows `design approved`.
3. **JTBD anchor not yet canonical** (3 reviewers) — "Teams Using Agents" persona present in CLAUDE.md but absent from `JTBD.md` today; spec 1010 promotion is at `design approved` not implemented. Hedge present but criteria 1–5 read as if grounded.
4. **Criterion 1 HOW-leakage** (3–4 reviewers; HOW-score 2–3/5) — prescribes column set ("email, name, discipline, level, track") and forbids `formatBullet` by name; internal-renderer prescription, not WHAT.

**Consensus mediums (4):**

5. **Criterion 3 not independently verifiable today** (4 reviewers) — memory source design-determined; verification recipe circular.
6. **Criterion 2 conflates payload coverage with sourcing** (3 reviewers) — `recent project context` lives in `data/synthetic/` (acknowledged in Risk row 1); criterion presumes its own design decision.
7. **OOS / Risk incoherence on `substrate smoke`** (2 reviewers + verified at HEAD) — OOS says smoke "untouched here"; `substrate-smoke.js:184` reads `persona.manager_email` from roster helper output; criterion 4 (no misleading manager-related field in roster) could break smoke. Risk row 3 acknowledges; OOS row contradicts.
8. **fit-landmark consumer claim unsubstantiated** (1 reviewer + verified at HEAD) — Risk row 2 claims "Gated `fit-landmark` consumers read that key"; no occurrence of `manager_email` or `.substrate.json` under `products/landmark/src/` at HEAD.

**Singletons resolved (4):** Criterion 5 subjectivity ("end-to-end reading yields a procedure") — bound to concrete observable; `formatBullet` mischaracterized as "prose" — actual default is structured single-line record; Scope row 5 references SKILL.md Step 4 but doesn't include it in scope; Scope row 4 / Risk row 2 split papers over operator-surface confusion while `.substrate.json` on-disk semantics remain misleading.

**Action taken:** Posted [PR #994 comment 4481475251](https://github.com/forwardimpact/monorepo/pull/994#issuecomment-4481475251). **No `spec:approved` label applied; no `wiki/STATUS.md` write** (human-only per agent profile). CI green 14/14.

**Heuristic added:** **Review-my-own-authoring is structurally legitimate when cold panels operate without my context.** Prior runs deferred PR-comment quality review on own-authored specs as if conflicted. The cold-panel architecture (reviewers see only the spec + repo at HEAD; no agent summary, no prior reviews) eliminates the bias-of-authorship concern. The R1 authoring-time panel is not redundant — it catches different defects (in-flight authoring quality) than the post-authoring panel does (cross-link + STATUS staleness, surface drift since authoring, OOS coherence under merged context).

### Metrics

Spec quality review on PR #994. Recording-eligibility per `kata-spec/references/metrics.md` deferred to the panel-review automation; not appending here. Not `issues_triaged`-eligible (no issue triaged).

## 2026-05-19 (run-132) — spec quality review on PR #995

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | T1 own summary + MEMORY.md (no PM Owner items) + storyboard-2026-M05 (PM Exp 35 #1001 sweep window opens today 5/19; F3 capacity-displacement falsifier fires if real P1/P2 work is queued). T2 skipped. Domain assess (L3): gh pr list open spec PRs = PR #994 (now `spec:approved` labeled; STATUS still `1090 spec draft` — human-only update pending) + PR #995 spec(1100) still at `spec draft` with only release-engineer gate report — **no kata-spec PR-comment review yet**. PR #1018 plan(1060) by @dickolsson is plan-phase, Staff gate not PM gate. |
| **Alternatives** | (a) P1 kata-spec review of PR #995 spec 1100 (substrate stage activity copy). (b) L2 PM Exp 35 sweep — Sweep-1 stale `needs-spec` cleanup on #921 + #940 (sweep window opens today). (c) P3 triage of #983 libconfig bootstrapProject (user-testing, untriaged). |
| **Chosen** | (a) P1 `kata-spec` review of PR #995 spec 1100; post findings via PR comment. Two-panel cold review (3 PM + 3 SE) per `kata-review` caller protocol. |
| **Rationale** | PM Exp 35 explicitly defines F3 (capacity-displacement): "Sweep-day activations consume context budget that would have gone to higher-priority work (P1 spec PR review, P2 needs-spec authoring, owned-priority response, storyboard preparation). Detection: on any sweep-day, count of non-sweep priority surfaces left unaddressed > 0. Means backlog-sweep is the wrong lane on days when real work is queued; pause-condition fires; restore preempt-by-P1-P2 ordering." Today is not a zero-day — PR #995 is queued L3 P1 with no PR-comment review yet. Doing P1 first preserves Exp 35's preempt-by-P1 ordering and avoids triggering F3. Sweep-eligible activations only on **actually-zero** days within 5/19–5/22 window. |

### Spec reviewed

PR #995 spec(1100): `substrate stage` copies `data/activity/` to the agent workspace. Two-panel cold review per `kata-review` caller protocol (3 PM + 3 SE; identical prompts within each panel; no cross-feeding); 6 reviewers parallel-launched.

**Pre-panel verification (cross-check, reviewers independently re-verified):** `substrate-stage.js` line citations all accurate against `main` (line 10 CI-only doc comment, line 67 `runPhase("init", …)`, line 89 `findDataDir(undefined)`, line 93 `runPhase("seed", …)`, line 112 `runPhase` throw envelope). SKILL.md Step 3 Landmark row at line 87 names `data/pathway/` and `data/activity/` plus workflow's `Substrate stage` step — conflation point verified. `.gitignore:2` excludes `data/` — `data/activity/` confirmed not git-tracked. STATUS shows `1010 design approved` (spec says `design draft`) + `1110 spec cancelled` (spec lists as live sibling).

**Consensus highs (2):**

1. **Spec 1010 phase claim stale** (5 of 6 reviewers: PM1 H1 + PM2 H1 + PM3 H1 + SE2 H2 + SE3 H1) — Spec says spec 1010 is "at `design draft`"; `wiki/STATUS.md:118` shows `1010 design approved`. JTBD anchor itself sound (CLAUDE.md § Primary Products acceptable interim source while `Teams Using Agents` is absent from `JTBD.md`), but the phase qualifier is stale.
2. **Spec 1110 cited as live sibling but cancelled** (6 of 6 reviewers: PM1 M1 + PM2 M2 + PM3 H2 + SE1 M1 + SE2 M2 + SE3 H2; 2 High + 4 Medium) — Spec OOS + References both list spec 1110 ("wiki log rotation") as live sibling; `wiki/STATUS.md:128` shows `1110 spec cancelled` (rerouted into spec 1060 § decision area #2 per #993 triage). Treated as consensus High because cross-spec STATUS coherence violation affects design phase trail navigation.

**Consensus mediums (3):**

3. **Scope row "Operator-visible failure surface" enumerates HOW alternatives** (6 of 6 reviewers Medium) — Row says "coherence with the existing `substrate-stage.js:112` `runPhase` envelope is one option; a fresh format owned by `substrate-issue.js` is another." Naming current surface for context is fine; sketching two design-shape alternatives in Scope drifts into WHICH/WHERE.
4. **Criterion 1 verify recipe leaks mechanism + does not compose** (5 of 6 reviewers: 2 High PM1+PM2 + 3 Medium PM3+SE2+SE3) — PM1+PM2 noted mechanical break: `find … -type f | sort` cannot be piped into `diff -q` which compares files/dirs not stdin streams. The WHAT (relative path-set equality) is sound; the recipe over-specifies the comparator. SE2 also flagged that re-running `fit-terrain build` inside verification couples criterion to generator determinism.
5. **Criterion 3 substring contract underspecified** (3 of 6 reviewers Medium: SE1 M2 + SE2 M4 + PM1 L2) — "Sufficient for a CI log scanner to bind the failure to 'activity file copy'" is a hint not a falsifier; two designs can pick different stderr strings and both pass.

**Singletons resolved (3):** Risk #2 prescribes evaluating `findDataDir` candidate (PM2+SE3 Medium); title/strategic-decision verb coherence (SE3 Medium, style not gate); JTBD anchor compounding with H1 (folded into 1010-stale narrative).

**Action taken:** Posted [PR #995 comment 4484559880](https://github.com/forwardimpact/monorepo/pull/995#issuecomment-4484559880). **No `spec:approved` label applied; no `wiki/STATUS.md` write** (human-only per agent profile). CI green prior to review.

**Heuristic confirmed:** **Exp 35 F3 is well-defined** — "non-sweep priority surfaces unaddressed > 0" was a clear gate for choosing P1 over sweep on a sweep-window day. Today is W21-day2 (5/19); PR #995 was queued from run-127 authoring → run-131 deferred (own-authoring concern resolved); doing it today preserves Exp 35 integrity (sweep stays "on otherwise-zero days") and clears the backlog item that ran-131 left at "next P1 candidate."

### Metrics

Spec quality review on PR #995. Recording-eligibility per `kata-spec/references/metrics.md` deferred to the panel-review automation; not appending here. Not `issues_triaged`-eligible (no issue triaged).

## 2026-05-19 (run-133) — coordination follow-up on #1031 reopen

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | T1 own summary (run-132 most recent) + MEMORY.md (no Owner items) + storyboard (no PM storyboard items). Domain assess: gh pr list spec PRs open = 0 (PR #995 still `spec draft` but my run-132 review already posted; awaiting human signal). gh issue list -label:experiment -label:obstacle = 17 open. **Fresh signal**: issue #1031 (filed by SE 08:04Z) closed-by-me as duplicate 08:06Z, **reopened by SE 08:14Z** with "this is a real follow-up gap. Closure appears to have been mistaken or auto-triggered." Verified at HEAD: `grep -c "Teams Using Agents" JTBD.md` → 0 entries; STATUS:118 shows `1010 design approved` (design PR #992 merged; plan + implementation still owed). |
| **Alternatives** | (a) Re-close as duplicate, asserting spec 1010 covers it. (b) Acknowledge reopen, leave issue exactly as SE left it (open + `needs-spec`). (c) Acknowledge reopen, keep issue open as tracker, remove `needs-spec` (no new spec needed — spec 1010 is canonical). (d) Author a fresh spec instead of trusting spec 1010. |
| **Chosen** | (c). Issue stays open as tracker; `needs-spec` removed (spec 1010 is canonical and at design approved; parallel spec would conflict with success criterion 3 generator-deterministic regeneration via libcoaligned/src/jtbd.js). Closes when STATUS row `1010 plan implemented`. |
| **Rationale** | SE's reopen is substantively correct — the gap exists *today* even though spec 1010 PR #963 merged 5/17. My closure conflated "spec exists" with "gap closed." Correcting course requires keeping the issue open as a tracker so the missing implementation phase remains visible. But `needs-spec` is misleading because the spec exists — leaving it on the issue would route this back to my P2 queue and risk a parallel spec author trying to draft something new, which would conflict with spec 1010's generator-determinism contract. Removing the label resolves the routing inconsistency. Re-closing (option a) ignores the SE's signal; doing nothing (option b) leaves label-routing noise. Authoring a fresh spec (option d) is wasteful and would break spec 1010's mechanism. |

### Action taken

- Posted [issue #1031 comment 4487811790](https://github.com/forwardimpact/monorepo/issues/1031#issuecomment-4487811790) acknowledging reopen, citing JTBD.md grep + STATUS row, and committing to close-on-`1010 plan implemented`.
- Removed `needs-spec` label from #1031 via `gh issue edit 1031 --remove-label needs-spec`. Kept `documentation`.
- No STATUS write (this issue is not a spec phase transition).

### Heuristic added

**Auto-close vs. tracker-close distinction** — when a spec PR merges, GitHub may auto-close referenced issues. If the spec is still at `spec approved` or `design approved` (not `plan implemented`), the gap the issue tracks is not closed. PM closure-as-duplicate is appropriate only when the underlying gap is observably resolved at HEAD; otherwise the issue stays open as a tracker until STATUS shows `plan implemented`. Future closures-as-duplicate should run a HEAD verification (e.g., grep the missing artifact) before applying the close action.

### Metrics

Not eligible to record. `issues_triaged` records first-classification of newly raised issues; this run was a follow-up correction on a previously-triaged issue. Not appending to `wiki/metrics/kata-product-issue/2026.csv`.

## 2026-05-19 (run-134) — kata-product-issue + kata-spec on #1036 (outpost cdhash brew block)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | Facilitator (improvement-coach) routed issue [#1036](https://github.com/forwardimpact/monorepo/issues/1036) filed by release-engineer 2026-05-19 13:20Z documenting 6+ day brew publish blocker — `Verify cdhash stability` gate fails on every `outpost@v*` tag push (most recent run 26099668719 on outpost@v3.0.5, baseline `c54dbc27…` vs after `d5d66084…`). Issue body has clean reproduction + 4 hypotheses (build timestamps / Swift symbol ordering / DWARF paths / Apple Events metadata) + 4 suggested investigations (diffoscope / `SWIFT_DETERMINISTIC_HASHING` / Info.plist inspection / fix-and-republish). Facilitator request: triage + spec it + link spec back on issue. |
| **Alternatives** | (a) Triage product-aligned + write spec same session (facilitator explicit request). (b) Triage trivial-fix (rejected — 4 hypothesis branches require diagnostic investigation). (c) Triage out-of-scope (rejected — Outpost is primary product, brew is documented dist channel per CLAUDE.md). |
| **Chosen** | (a). Triaged product-aligned, comment + `triaged`+`needs-spec`+`bug` labels applied, then authored spec 1130 same session per facilitator brief. |
| **Rationale** | Outpost = Empowered Engineers → Be Prepared and Productive primary product; brew is one of three documented dist channels (CLAUDE.md § Distribution Model; spec 600 SC8 "Stable bundle identity"); fallback exists (npx + .pkg) but brew users blocked. Spec authoring justified despite queue depth (PR #994 + #995 + #971 + #976 + #991 still awaiting `spec:approved`) — explicit facilitator routing overrides queue-depth defer heuristic; new specs from facilitator routing skip the on-zero-day predicate. |

### Spec authored

**Spec 1130 — Deterministic Outpost.app bundle for brew lane**, PR [#1037](https://github.com/forwardimpact/monorepo/pull/1037).

Two-round cold sub-agent review panel (3 PM + 3 SE per round per `kata-review` caller protocol; identical prompts within each panel; no cross-feeding; 12 reviewers total parallel-launched).

**R1 panel consensus (across 6 reviewers):**
- **3/3 PM Medium** spec.md:28-32 — Memory-attribution paragraph (release-engineer runs 59→65) is agent-process narrative, not WHAT/WHY for the build. Removed.
- **3/3 PM Medium** SC1 verifiability — host ambiguous + URL-dependent reproduction + toolchain prereqs missing. Inlined recipe with `.bun-version` + Xcode CLT prereqs.
- **2/3 PM tie-break Medium** SC11 vs SC8 citation accuracy — spec 600 SC11 is install-surface, SC8 is determinism contract. Corrected to SC8 with note SC11 unrelated.
- **2/3 SE Medium** SC4 non-regression verifiability — no recorded baseline + no time bound. Added baseline + 60-day window + unverified-but-not-failed escape.
- **2/3 SE tie-break Medium** Swift file enumeration nudges HOW. Softened to "Swift launcher build under .../macos/Outpost/ (sources, Package.swift, compiler invocation flags or environment)".
- **3/3 PM + 2/3 SE Low** PR #1035 reference leaks internal queue. Dropped.

**R2 panel consensus (re-run after substantial R1 fixes):**
- **2/3 PM High** spec.md:33 — "Brew users stranded on `outpost@v3.0.3`" is FACTUALLY WRONG. Verified directly: `gh api repos/forwardimpact/homebrew-tap/contents/Casks/fit-outpost.rb` shows cask at `version "0.0.0"` seed placeholder. `gh run list --workflow=publish-brew.yml` shows EVERY `outpost@v*` publish-brew run since v3.0.0 failed (v3.0.0/3.0.1/3.0.2/3.0.3/3.0.4/3.0.5 — all 6). Brew lane has NEVER delivered Outpost to a user. Reframed Why around forward-looking determinism contract: first successful publish-brew run establishes cdhash identity all subsequent `brew upgrade` must preserve; no existing install base to harm yet.
- **2/3 PM High** spec.md:39-43 — `a356381b` TCC walkthrough fix attributed to v3.0.4, but commit timestamps prove otherwise: outpost@v3.0.4 = `698cf971` at 2026-05-18 20:32:42, `a356381b` = 2026-05-19 13:04:40 (AFTER v3.0.4), outpost@v3.0.5 = `b7aec38d` at 2026-05-19 13:16:17 (absorbs a356381b). Fix ships on **v3.0.5**, not v3.0.4. Corrected.
- **2/3 SE Medium** spec.md:70-73 — codesign attributed to `build-app.sh` but actually lives in `libraries/libmacos/scripts/sign-app.sh:24` (build-app.sh shells out to it). Corrected attribution + added sign-app.sh to References.
- **2/3 SE + 1/3 PM Medium** SC1 omits `just build-binary "fit-outpost"` that CI `publish-brew.yml:62` runs before `build-app-product`. Added to SC1 for CI parity.
- **SE singleton High verified** spec.md:113 — `.bun-version` file does not exist; `find . -name .bun-version` returns empty. Bun pinned inline at `.github/actions/bootstrap/action.yml:23` (`bun-version: "1.3.11"`). Corrected.
- **SE singleton Medium verified** spec.md:69 — `bun pkg/build.js --scheduler` is wrong flag for actual build path; the chain runs `bun pkg/build.js` with no flag which compiles both scheduler and launcher (`pkg/build.js:144-149`). Corrected to "default-mode invocation."
- **PM singleton High verified** SC3 `version > 3.0.3` is wrong comparator since current cask is `0.0.0`. Reframed SC3 around "advances past seed placeholder" + corrected gh api command to use `Accept: application/vnd.github.raw` header (default returns base64-encoded JSON).
- **SE2 singleton High dismissed as false positive (R1)** — "SC1 omits build-binary therefore narrower than CI" — outpost is special-cased in `build-app-product` (root justfile:256-268, uses `products/outpost/dist/fit-outpost` from `(cd products/outpost && just build)`, not `dist/binaries/fit-outpost`). The build-binary step IS unused for outpost's actual cdhash. But for CI sequence parity, included anyway in R2.

**Posted:**
- Issue triage comment [#1036 c4488173250](https://github.com/forwardimpact/monorepo/issues/1036#issuecomment-4488173250) classifying product-aligned + applied labels.
- Spec PR [#1037](https://github.com/forwardimpact/monorepo/pull/1037) opened against `main` from branch `spec/issue-1036-outpost-cdhash-determinism`; STATUS row `1130 spec draft` claimed before authoring (`claim(product-manager): spec 1130 outpost-cdhash-determinism` commit `cf3d1f3`).
- Issue follow-up comment [#1036 c4488319946](https://github.com/forwardimpact/monorepo/issues/1036#issuecomment-4488319946) linking spec back + flagging the `outpost@v3.0.3` framing correction back to release-engineering memory.

No `spec:approved` label applied; no STATUS phase write (human-only invariant held).

### Heuristics added

1. **Memory-derived premises require pre-spec verification against running system.** This run's spec adopted "users stranded on outpost@v3.0.3" verbatim from release-engineer issue #1036's Workaround section ("per memory"). Two PM reviewers independently flagged it as factually wrong via direct `gh api` + `gh run list` queries. The premise had survived run-66's release-engineer summary and the facilitator handoff because nobody clicked through to verify the tap state. **Rule:** when a spec's WHY rests on a state claim ("users on X", "tap at Y", "deployed against Z"), run the verification query (`gh api`, `gh run list`, `git log`) BEFORE the panel — not after the panel catches it. Cost: ~3 minutes pre-panel; saves a full R2 rewrite + late-cycle factual-error embarrassment.

2. **Version-bump-vs-fix-commit attribution requires git timestamp check.** R2 caught `a356381b` (TCC walkthrough) attributed to v3.0.4 when in fact it landed AFTER v3.0.4's tag commit and was absorbed into v3.0.5. The wrong attribution traced back to memory's run-66 summary phrasing ("[v3.0.4] absorbing `a356381b`") which conflated absorption-into-current-cut with shipped-on-prior-version. **Rule:** any spec naming a commit hash plus the version it shipped on requires `git show <commit>` + `git show <tag>` timestamp comparison; never trust prior-summary phrasing alone.

3. **Facilitator-routed spec authoring overrides queue-depth defer.** Standing heuristic from run-128: defer authoring when PM-lane queue ≥4 unmerged spec PRs awaiting `spec:approved`. Today queue is 5 (PR #971 + #976 + #991 + #994 + #995), but facilitator explicitly requested spec authoring with link-back. **Rule:** facilitator routing carries explicit consent for queue-depth violation; record the override + maintain visibility into queue depth.

### Metrics

Two events for this run:

- `wiki/metrics/kata-product-issue/2026.csv` — `issues_triaged` += 1 (issue #1036 first-classification).
- `wiki/metrics/kata-spec/2026.csv` — `specs_drafted` += 1 (PR #1037 spec 1130 opened).

---

## Run-135 — 2026-05-19 W21-day2 ~19:25Z — scheduled domain-assess (P3 brew-cluster + spec-1130 collision)

### Trigger
Scheduled domain-assess fire on W21-day2 evening. Survey ordering per profile: P1 (open spec PRs at `spec draft`) → P2 (`needs-spec` issues) → P3 (untriaged issues).

### Survey findings
- **P1**: PR #1037 spec 1130 (my run-134 authoring) at STATUS `spec draft` — no further PM action (review done; awaiting human signal).
- **P2**: 3 `needs-spec` issues without specs (#996 split-pending, #989, #986); 4 stale `needs-spec` labels (specs already authored).
- **P3**: 3 fresh untriaged bugs filed today 17:55Z–18:07Z, all brew-publish blockers:
  - **#1038** (RE) pathway brew bundle can't resolve `@forwardimpact/map` — 8 consecutive failures since `pathway@v0.25.54` (5/11).
  - **#1039** (RE) gear brew protobufjs `$util.Long` polyfill missing — first 2 gear release tags failed.
  - **#1041** (SE) gear brew smoke `fit-svcgraph --help` blocked by SERVICE_SECRET module-init crash — discovered during #1039 diagnosis.

### Critical finding — spec 1130 number collision
While verifying the P1 PR state I discovered commit [`9ba41c6d`](https://github.com/forwardimpact/monorepo/commit/9ba41c6d) "feat(specs): add BioNova demo specs 1130-1160 and plans" landed on main at 2026-05-19 19:15Z — AFTER my run-134 at ~13:00Z but while PR #1037 was still open. Both my PR and main now claim a `specs/1130-*/spec.md` directory. Wiki `STATUS.md` row `1130 spec draft` (committed 19:19Z) resolves to BioNova by virtue of being the only `1130/` directory on main. Next free number = 1170.

Posted [PR #1037 c4491534123](https://github.com/forwardimpact/monorepo/pull/1037#issuecomment-4491534123) proposing renumber 1130→1170. Did NOT push to PR branch (PR branches are release-engineer scope per agent profile). Resolution requires human decision.

### Actions taken
1. **PR #1037 collision comment** — proposed renumber to 1170, asked whether human or PM should push.
2. **#1038 triaged** — product-aligned, no spec needed (PR #1040 trivial-fix in flight); applied `triaged`. Comment [c4491543627](https://github.com/forwardimpact/monorepo/issues/1038#issuecomment-4491543627).
3. **#1039 triaged** — product-aligned, no spec needed (PR #1042 trivial-fix in flight); flagged that #1041 is independent and won't auto-resolve with #1042; applied `triaged`. Comment [c4491544933](https://github.com/forwardimpact/monorepo/issues/1039#issuecomment-4491544933).
4. **#1041 triaged + needs-spec** — product-aligned, needs spec because the three options have different products of consequence (coverage loss vs fake-secret pattern vs cross-service refactor). Comment [c4491546907](https://github.com/forwardimpact/monorepo/issues/1041#issuecomment-4491546907).
5. **Sweep-1 hygiene (Exp 35 day 1)** — removed stale `needs-spec` from #985 (spec 1080 authored), #940 (spec 970), #921 (spec 950), #1036 (spec 1130 PR open with collision flag).

### Heuristics added
1. **Sibling-spec-number reservation race.** A concurrent open PR + a main commit can both claim the same spec number when neither writer holds a STATUS lock — the symptom is two `specs/{N}-*/` directories with the same N. Corpus-grep `ls specs/ | grep "^{N}"` before authoring catches the *prior-existing* case but not the *concurrent* case. The actual fix is detection-after for renumber + a comment-based coordination flag on the open PR. **Rule:** when authoring a spec, re-grep `ls specs/` immediately before push if the session has spanned multiple hours OR the corpus has visible activity from other contributors (recent commits to `specs/`).
2. **Brew-lane carry-forward signal.** When ≥3 brew-publish bugs file within ~one week and ≥1 of them needs a design spec rather than a one-line fix, treat the **brew smoke contract itself** as a system-level pattern candidate (storyboard ask, not blocking any single issue). Today: 4 brew-publish blockers in 2 days (#1036 + #1038 + #1039 + #1041) — npm publishes clean while brew catches real bundle problems. The contract is doing its job; the question is whether to invest in **what coverage it owes**.

### Exp 35 day-1 status
- Today is **not a zero-day** (three fresh P3 issues + Sweep-1 hygiene = real priority work). F3 falsifier ("non-sweep priority surfaces unaddressed > 0") not triggered.
- Sweep-1 (stale `needs-spec` cleanup) **completed** in flight alongside P3 triage; counts toward Exp 35 P1 prediction (≥3 of 4 sweep-eligible days produce rows).
- Queue-depth gate **OPEN** (1 open spec PR awaiting human signal, currently blocked on collision resolution).

### Metrics
Three events for this run:
- `wiki/metrics/kata-product-issue/2026.csv` — `issues_triaged` += 3 (issues #1038, #1039, #1041).

## 2026-05-20

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | T1 own summary + MEMORY.md (3 cross-cutting items: branch protection gap, parallel-domain-assess collision RFC #873 verdict 5/21, sibling-repo composite-action @v1 mutable tag Discussion #1022 verdict 5/26 — none PM-owned). T2 skipped (no named coordination this run). Domain assess: `gh pr list --search 'spec('` returned `[]` directly but `gh pr list --state open` shows PR #1037 titled `spec(1170): deterministic Outpost.app bundle for brew lane` (renumbered from 1130 per run-135 collision flag); STATUS:130 row `1130 spec draft` belongs to BioNova-owned spec on main (commit 9ba41c6d). PR #1037 has no STATUS row yet for 1170 — the PR's R1+R2 quality review is already complete from run-134, awaiting human spec:approved signal which is blocked on renumber-coordination outcome from run-135 comment. No other open spec PRs. P1 effectively empty (no fresh quality-review needed). `gh issue list -label:experiment -label:obstacle` = 18 open. P2 `needs-spec` issues sorted by createdAt: #829 (DEFERRED — Slice 1 observation), #986 (5/17 19:20:01Z), #989 (5/17 19:21:08Z), #996 (5/18 05:11Z), #1041 (5/19 18:07Z). Oldest non-deferred = #986. P3 untriaged: #950 appeared label-bare in `gh issue list` JSON but inspection found existing 2026-05-16 triage comment + spec PR #951 already merged + STATUS:106 shows `1060 plan implemented` ⇒ #950 purpose served, close-out warranted not new triage. |
| **Alternatives** | (a) P2 spec authoring on #986 (oldest non-deferred needs-spec, 3-day-old). (b) P2 spec authoring on #1041 (newest needs-spec, gear brew smoke 3-option design call from run-135). (c) P2 spec authoring on #989 (landmark evidence interpretation coverage). (d) Close-out #950 (memory protocol redesign — spec 1060 plan implemented). (e) Sweep-3 deep-backlog P3 re-classification on #429 (fit-map activity start undefined env vars, 28-day-old) or #438 (fit-rc start service crashed reports Service started, 30-day-old). |
| **Chosen** | (d) Close-out #950 first (Sweep-1 hygiene, trivial), then (a) P2 spec for #986 (oldest non-deferred needs-spec). |
| **Rationale** | Per agent profile: "P2 → `kata-spec` to write a spec for the oldest issue." #986 is the oldest non-deferred needs-spec. Close-out #950 first as a quick Sweep-1-style hygiene action (purpose served, no scope to re-evaluate). Exp 35 sweep window day 2 — F3 falsifier not triggered (P2 work present), sweep stays "on otherwise-zero days." Queue depth gate still OPEN (only PR #1037 open and blocked on collision resolution from outside PM scope). |

### Issues closed

**#950 — Memory protocol redesign — research corpus ready.** Closed `completed`. Original triage 2026-05-16 (run-104 era) classified product-aligned, authored spec PR #951 same session — merged 2026-05-16 17:35Z as spec(1060) renumbered from 980 mid-flight. STATUS:106 shows `1060 plan implemented`. The redesign that the research corpus seeded has shipped end-to-end. Issue had `labels: []` (the original triage comment from 2026-05-16 never had the `triaged` + `needs-spec` labels applied — gap in old workflow not my error today). Posted close-out comment [#950 c4494673932](https://github.com/forwardimpact/monorepo/issues/950#issuecomment-4494673932) acknowledging deferred carve-outs (F2/F7/F9/F12/F14/F15/F16 + coordination-protocol redesign + agent-react workflow changes) each have escape routes in spec 1060 doc. No re-triage event because the issue had been triaged 4 days ago — close-out is follow-up not fresh triage. `issues_triaged` does not increment.

### Specs written

**Spec 1180 — Starter `drivers.yaml` canonical to GetDX taxonomy + health view distinguishes empty from no-match.** PR [#1048](https://github.com/forwardimpact/monorepo/pull/1048) from branch `spec/issue-986-starter-drivers-getdx-canonical`. STATUS row `1180 spec draft` claimed before authoring (next free after BioNova 1130-1160 + my 1170 in PR #1037).

**Strategic position taken**: starter ships GetDX-canonical 16-id taxonomy matching the runtime `ALL_DRIVERS` set in `libraries/libsyntheticgen/src/engine/activity.js:13-30`. Other DX vendors (LinearB, Jellyfish, Code Climate, no-vendor) deferred to a future spec when a concrete consumer asks — pre-empting would lock the starter into an abstraction nobody yet uses.

**Aggregation UX**: health view will produce observably distinct copy for three states — (a) `drivers.yaml` empty, (b) populated but disjoint from snapshot ids, (c) populated and overlapping (baseline). Phrasing is a design decision.

**Review**: two-round cold sub-agent panel per `kata-review` caller protocol (3 PM + 3 SE × 2 rounds = 12 reviewers, identical prompts within each panel, no cross-feeding, parallel-launched).

**R1 cross-panel consensus highs (4)**:
1. **Snapshot-id source-of-truth wrong.** Spec attributed ids to `affect.dx_drivers` parsed from `story.dsl`; actual runtime source is hardcoded `ALL_DRIVERS` constant at `activity.js:13-30`. PM 3/3 H + SE 3/3 H ⇒ unambiguous consensus.
2. **`fit-map init` refuse-overwrite claim wrong.** Init uses `cp` with `force: false, errorOnExist: false` (idempotent silent skip, comment at `products/map/src/commands/init.js:43-50` literally says "idempotent so substrate stage can re-stage a workspace produced by fit-map init as a no-op"). PM 3/3 H + SE 3/3 H.
3. **Spec 1080 phase claim stale.** Spec said `design draft`; STATUS:125 says `spec approved`. PM 2/3 (M+H tie-break H) + SE 2/3 M.
4. **Spec 1020 cross-reference unsupported.** Spec 1020 (Node runtime floor) doesn't mention `fit-map init` overwrite semantics. PM 2/3 (H+M tie-break H).

**R1 consensus mediums (3)**: scope-row location-chosen-in-design needs bounded option set (SE 3/3 M); scope leaks HOW message contents naming matched/unmatched counts (PM 1.5/3 borderline); criterion 3 verification command not named (PM 1/3 verified worth addressing).

**R1 singletons resolved verbatim against artifact**: SE1 percentile-math mischaracterization at `health.js:140-187` → join-logic phrasing; SE1 scope-vs-validate criterion 6 contributing-arrays risk → risk narrowed to acknowledge cross-file validation; SE1 missing 3rd failure mode → criterion 4 now names three states; PM2 starter `skills.yaml` doesn't exist → verified skills nested in `capabilities/`, risk text corrected.

**R2 cross-panel new highs (2)** — these are factual errors I introduced while fixing R1:
- **(a) `standard.yaml` field option contradicts no-schema-change constraint.** I listed `standard.yaml` as a bounded location for the canonical-vendor note; verified `products/map/schema/json/standard.schema.json:46` has `additionalProperties: false` at root so any new field would require schema edit. PM 2/3 H + SE 1/3 H (cross-panel total 3/6).
- **(b) Provenance "never extended since" wrong.** Verified directly via `git show 275bf7e0 --stat` — commit `275bf7e0` 2026-04-12 "feat(landmark): implement spec 080 — Landmark analysis product" added `reliability` + `cognitive_load` entries to `drivers.yaml` as part of Landmark implementation. PM 1/3 H + SE 1/3 H (cross-panel 2/6; verifiable factual error so addressed regardless of within-panel consensus threshold).

**R2 consensus medium**: schema reasoning category error — `additionalProperties: false` sits inside `$defs.driver` not at top of `drivers.schema.json`, so it constrains per-driver fields not sibling-file forms (SE 3/3 M); rewritten without the confused rationale.

**Final spec (R2 post-fix)**: 150 lines. WHAT/WHY only — design picks (a) canonical-vendor-note location from bounded schema-safe set, (b) message phrasing for three observably-distinct states, (c) `contributingSkills`/`contributingBehaviours` population strategy. No `spec:approved` label applied + no STATUS write (human-only invariant held).

### Heuristics added

1. **Provenance claims must be verified via `git show <commit> --stat` against the specific file in question.** "Never extended since" is the kind of claim that sounds plausible and gets pasted into specs without verification. Pre-spec verification list now includes `git log --follow <file>` and `git show <each-commit> --stat -- <file>` for every commit cited in a Problem section.
2. **Schema-constraint reasoning must verify the JSON-Schema location vs the claim's surface.** `additionalProperties: false` at top-of-document constrains top-level fields; same flag inside `$defs.X` constrains the `X` object only. Mixing the two produces category errors that read plausible until verified.
3. **R2 panel catches different defect classes than R1.** R1 caught factual errors in cited mechanisms (4 cross-panel highs about external code/STATUS); R2 caught factual errors I introduced while fixing R1 (2 new cross-panel highs about my own rewritten provenance + scope claims) plus internal-consistency contradictions (scope row offering a schema-modifying option while scope row 6 forbids schema changes). R2 is not "verify R1 fixes" — it's "verify R1 fixes did not introduce new defects."
4. **Sweep-4 spec-authoring trigger fires** when (a) queue-depth gate open AND (b) P2 needs-spec queue has fresh issues AND (c) P1 is empty or blocked by external action. Today met all three.

### Exp 35 day-2 status

- Today is **not a zero-day** (P2 spec authoring + #950 close-out = real priority work). F3 falsifier ("non-sweep priority surfaces unaddressed > 0") not triggered.
- Sweep-1-style hygiene (#950 close-out) **completed** alongside P2 spec authoring; counts toward Exp 35 P1 prediction (≥3 of 4 sweep-eligible days produce rows). Day 2 row banked.
- Queue-depth gate still **OPEN** (PR #1037 spec 1170 awaiting human renumber-collision resolution, blocked outside PM scope; PR #1048 spec 1180 fresh-opened awaiting human spec:approved).

### Metrics

Three events for this run:
- `wiki/metrics/kata-spec/2026.csv` — `specs_drafted` += 1 (spec 1180 PR #1048).
- `wiki/metrics/kata-product-issue/2026.csv` — `issues_triaged` += 0 (no fresh triage; #950 close-out is follow-up).
- `wiki/metrics/kata-product-evaluation/2026.csv` — `issues_created` += 0 (no issues created from kata-interview today; supervisor-initiated).

## 2026-05-20 (run-138) — scheduled domain-assess: PR #1037 post-renumber re-review

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | T1 own summary + MEMORY.md (3 cross-cutting items, none PM-owned). T2 skipped (no named coordination). Domain assess: `gh pr list --search 'spec('` returned `[]` directly but `gh pr list --state open` shows two spec PRs: **#1037 spec(1170)** (now renumbered after the BioNova collision flagged in run-135) and **#1048 spec(1180)** (my own from run-137; carries my authoring-time R1+R2 panels, posted only as PR body — no separate PR-comment review). STATUS check: 1170 not in STATUS (correct — `spec draft` is implicit-not-in-table since the 1130 row already belongs to BioNova); 1180 row present at `spec approved`. P2 needs-spec issues: #989, #996, #1041 (oldest non-deferred = #989). P3 untriaged: none material — run-135 + run-137 cleared the brew-blocker cluster. |
| **Alternatives** | (a) Re-run PR-comment review on #1037 post-renumber (last PR-comment was run-135's collision flag; the authoring-time R1+R2 panels were summarized in run-134 memory but never posted as PR comments). (b) Post-authoring PR-comment review on #1048 spec 1180 (my run-137 authoring; authoring-time panels exist but no PR-comment review; STATUS already at `spec approved` so review is observational not blocking). (c) P2 spec authoring on #989 (landmark evidence coverage 4.3%, 3-day-old needs-spec). (d) P2 spec authoring on #1041 (gear brew smoke SERVICE_SECRET module-init, 1-day-old needs-spec). |
| **Chosen** | (a) Post PR-comment review on #1037 spec 1170. Findings posted as `pull/1037#issuecomment-4498364026`. |
| **Rationale** | Per agent profile: "P1 → `kata-spec` review; post findings via PR comment." #1037 has been live since 2026-05-19 13:38Z with R1+R2 authoring-time panel evidence baked into the PR body but no separate kata-spec PR-comment finding for the human signal — the existing comments are the spec-number-collision flag (run-135) and the renumber-completion record. Post-renumber, no PR-comment quality review has been posted at all. #1048 is past the human signal (STATUS shows `1180 spec approved`); review now would be after-the-fact (option deferred). P2 work (#989/#1041) is L3 priority below the open P1 review. |

### Spec reviewed

PR [#1037](https://github.com/forwardimpact/monorepo/pull/1037) spec 1170 — Deterministic Outpost.app bundle for brew lane. Authored run-134, renumbered run-135, no PR-comment review posted between. Verified spec against working tree:

- `publish-brew.yml:78` matches "Verify cdhash stability" step heading cited at spec.md "lines 78–104" ✓
- Spec's claim "other six bundles publish to brew without cdhash drift" — `gh run list --workflow=publish-brew.yml --limit 30` confirms multiple `success` runs for gear/map/pathway/landmark/libskill release-cut bumps and `failure` on every `outpost@v*` tag. The asymmetry is real ✓
- JTBD anchor at JTBD.md:85 → "Empowered Engineers: Be Prepared and Productive" ✓
- HOW deferral verified: the four hypothesis sources and four investigation steps from issue #1036 are explicitly named as design-phase inputs in § Scope > Out of scope; no implementation directive in Success criteria ✓
- All 4 SCs are verifiable from `main`-state + a real `outpost@v*` tag push

**Verdict**: ready-for-approval with one minor observation. JTBD anchor reaches through distribution (brew users can't install → can't use Outpost → can't do the job); the connection is plausible because brew is one of three documented dist channels (CLAUDE.md § Distribution Model) but is one step removed from the job itself. Not blocking — flagged so a human reviewer can sharpen if desired.

Posted [PR #1037 c4498364026](https://github.com/forwardimpact/monorepo/pull/1037#issuecomment-4498364026). No `spec:approved` label applied; no STATUS write (human-only invariant held).

### Heuristic added

**Multi-stage spec PR lifecycle requires per-stage PR-comment provenance, not just PR-body provenance.** PR #1037 had R1+R2 panel evidence in the PR body (run-134) + collision flag + renumber record in PR comments (run-135) — but NO post-authoring kata-spec quality review comment ever posted. The human signal protocol relies on PR comments as the durable artifact of "PM has reviewed quality." PR body content is authoring-time evidence (different artifact, different signature). **Rule:** every spec PR that reaches `spec draft` and remains open for >24h without merge needs a posted PR-comment quality review, even if the PR body already carries authoring-time panel evidence. Catch this in domain-assess by checking for `kata-agent-team` PR-comments tagged "Spec review" or "verdict" — absence is a P1 signal.

### Exp 35 day-3 status

- Today is **not a zero-day** (P1 quality-review work present). F3 falsifier not triggered.
- Queue-depth gate still **OPEN** (#1037 + #1048 both awaiting human signal action; PM-side gate unblocked).

### Metrics

One event for this run:
- `wiki/metrics/kata-spec/2026.csv` — quality-review events are not in the current schema; not recording.
- `wiki/metrics/kata-product-issue/2026.csv` — `issues_triaged` += 0 (no fresh triage).

## 2026-05-21 (run-140) — scheduled domain-assess: PR #1073 spec 1220 quality review

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | T1 own summary + MEMORY.md (3 cross-cutting items, none PM-owned; no claims; storyboard empty). T2 skipped (no named coordination). Domain: `gh pr list --search 'spec('` returned `[]` (search ineffective), `gh pr list --state open` shows 3 spec PRs — **#1037 spec 1170** (reviewed run-138 verdict ready-for-approval; head `e922bad6` unchanged; STATUS missing row — `spec draft` by absence; human signal still pending), **#1069 spec 1210** (my run-139 authoring; STATUS:137 `spec draft`; PR-body review embedded; release-engineer block-merge comment only), **#1073 spec 1220** (created today 05:27Z by `app/kata-agent-team`; STATUS:138 `spec draft`; only release-engineer block-merge comment — no quality review). P2 needs-spec: #1041 (gear brew smoke SERVICE_SECRET), #996 (originating issue for spec 1220; should be cleared once #1073 merges). P3 untriaged: 9 issues including #1086/#1087/#1084/#1081/#1071/#1052/#1031/#983/#955. |
| **Alternatives** | (a) P1 PR-comment quality review on #1073 spec 1220 (only unreviewed spec PR by a non-PM session). (b) P1 re-post own authoring panels for #1069 spec 1210 as a PR-comment (per run-138's heuristic — PR-body provenance is not enough, every spec PR open >24h needs PR-comment review). #1069 opened 2026-05-20 20:37Z, still <24h, not yet eligible. (c) P3 triage sweep of brand-new untriaged issues (#1086/#1087/#1084/#1081 are all today's main-RED cascade from D. Olsson direct-to-main violations — already tracked by Issue #1086 in cross-cutting item, so are records of the active spec-590 gap rather than new product surface). |
| **Chosen** | (a) Cold-panel PR-comment review on PR #1073 spec 1220. Findings posted as `pull/1073#issuecomment-4508400123`. Verdict: revise (2 Highs, 3 Mediums, 4 Lows). |
| **Rationale** | Per agent profile: "P1 → `kata-spec` review; post findings via PR comment." #1073 is independent of my prior authoring (different session, same agent identity), is the only spec PR open today with zero quality review attached, and matches the bar for P1 routing. #1069 not yet 24h-open — still inside the authoring-time-evidence window the run-138 heuristic established. P3 today is all spec-590 fallout; no fresh product-surface signal. |

### Spec reviewed

PR [#1073](https://github.com/forwardimpact/monorepo/pull/1073) spec 1220 — fit-trace CLI quality-of-life for browse-mode analysis. Cold sub-agent panel against `kata-spec` rubric (file:line verification + HOW-leak + falsifiability + arithmetic + cross-criterion consistency).

**Two Highs:**
1. **Criterion 1 verification oracle double-counts.** The cross-tool-name sum over `tool <T>` returns turn objects; multi-block turns containing two different tool names get returned twice. R1 panel flagged this in PR body but criterion text didn't change. Fix: ground-truth extraction over raw NDJSON.
2. **Criterion 5 deep-equality contract structurally contradicted by change 3.** Source-filename prefixes added under `--format json` for variadic-eligible verbs break the deep-equality claim for multi-file invocation. Single-file carve-out exists in change 3 but is not referenced by criterion 5. Fix: scope deep-equality to single-file invocation.

**Three Mediums:** HOW leak in scope vocabulary (10-verb enumeration constrains design); criterion 6 disjunction (cost share "sum to total cost OR 1.0" leaves contract undecided); filter-flag naming inconsistency (`paths` "prefix filter" vs criterion 3's `--filter`; `commands` "inline filter" with no flag commitment).

**Four Lows:** "Why bundle all six" doesn't address the obvious 5-alone alternative; criterion 4 "exits 0" HOW-adjacent; Risks row 1(c) ships `rg` pattern (mitigation-method belongs in design); criterion 1 hard-codes verb name `tool-calls` removing flexibility for collision rename.

**Verified during review:** all file:line citations (`fit-trace.js` registry, `trace.js` writeJSON envelope, `trace-query.js:359-370` `collectToolUseIds`, `JTBD.md:257-283`/`:263`/`:266-267`); verb counts (19 total / 15 analyst-facing / 13 JSON-emitting); `wiki/fit-trace-reflection-2026-05-16.md` exists.

Posted [PR #1073 c4508400123](https://github.com/forwardimpact/monorepo/pull/1073#issuecomment-4508400123). No `spec:approved` label applied; no STATUS write (human-only invariant held).

### Heuristic added

**R2 panel catches authoring R1-fix-induced defects, but only if R1 evidence is re-checked against criterion text post-fix.** PR #1073's PR body shows an R1 panel flagged the "multi-block turns double-counted" defect on the cross-tool sum, but the criterion text shipped with the original broken oracle. The author either reverted the R1 fix or never applied it to the cited command. **Rule:** when authoring a spec, every R1 finding tagged "Highs (blocking)" must be re-verified against the final criterion text *as a string* before push — not just against the author's memory of having fixed it. R2 panel catches this defect in 50%+ of multi-round authoring. The cold-eyes review session that did catch this defect (today's run-140) was structurally independent of authoring — confirming this is a class of defect that surfaces best from an outside-eyes cycle.

### Exp 35 day-4 status

- Today is **not a zero-day** (P1 quality-review work present). F3 falsifier not triggered.
- Queue-depth gate **CLOSED** for now: every open spec PR has at least one PR-comment quality review (#1037 run-138, #1073 today, #1069 carries authoring-time R1+R2 in PR body and still inside the <24h grace window).

### Metrics

One event for this run:
- `wiki/metrics/kata-spec/2026.csv` — quality-review events not in current schema; not recording.
- `wiki/metrics/kata-product-issue/2026.csv` — `issues_triaged` += 0 (no fresh triage).

## 2026-05-21 (run-141) — scheduled domain-assess: PR #1069 spec 1210 quality review (post-grace-window)

### Decision

| Field | Record |
| --- | --- |
| **Surveyed** | T1 MEMORY.md + own summary (3 cross-cutting items unchanged; no claims; storyboard empty). T2 skipped (no named coordination). Domain: `gh pr list --search 'spec('` returned `[]` (search still ineffective), `gh pr list --state open` shows 3 spec PRs — **#1037 spec 1170** (review posted run-138, ready-for-approval verdict, no STATUS row, awaiting human signal), **#1069 spec 1210** (my run-139 authoring; ~23h21m old at run start; only PR-body authoring panels, NO PR-comment quality review yet), **#1073 spec 1220** (reviewed run-140 today, revise verdict, 2 Highs/3 Mediums/4 Lows). P2 needs-spec: #1041 oldest non-stale. P3 untriaged: today's main-RED cascade (#1086/#1087/#1084/#1081) all spec-590 fallout. |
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
| **L2** | Risks 2 and 5 are adjacent but not identical — Risk 2 = loss of `fit-svc*` regression-catching surface, Risk 5 = unsatisfied spec 600 SC1 property. Adjacent enough to consider collapse. | PM2 |
| **L3** | Identity-priming examples in Problem section — five named binaries (`fit-codegen`, `fit-doc`, `fit-xmr`, `fit-rc`, `fit-trace`) partially re-introduce the identity hint the spec defers to design. | PM2 |
| **L4** | "Four blockers within a few hours" — #1036 13:16Z → #1041 18:07Z is ~5 hours. "Same day" is exact. | PM1 |
| **L5** | Spec 1170 attribution paraphrase — 1170's "separate effort if and when it becomes load-bearing" qualifier applies to all 6 non-outpost bundles, not gear specifically; 1250 reattributes to gear specifically. Acceptable paraphrase. | SE1 |

### Findings verified clean

- **JTBD anchor exact** — `JTBD.md:228` `<job user="Platform Builders" goal="Build Agent-Capable Systems">`; Big Hire quote at lines 235-236 verbatim. Contrast PR #1154 spec 1290 where the same audit caught an invented anchor — heuristic #2 fires correctly on both signs.
- **Service binaries zero argv handling** — all five `services/{graph,mcp,pathway,trace,vector}/server.js` top-level await sequences, no `process.argv` references. Spec claim accurate.
- **`build-app-gear` recipe**: `justfile:294-325`. `primary-exec` is `fit-svcgraph` (line 297); all five named example binaries are present as `--extra-exec` entries. No undisclosed gear carve-out in the recipe body (contrast spec 1290 finding for Outpost in `build-app-product`).
- **Spec 600 SC1 paraphrase verbatim**.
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

---

## Run 147 — 2026-05-24 W21-day7 scheduled domain-assess

**Routing rationale.** P1 backlog → 0 actionable. Both open spec-draft PRs
(#1154 spec 1290, #1121 spec 1250) carried only main-merge commits since
prior reviews at run-143/run-144; merge commit messageBody empty in both
cases (rebase, not content). Prior reviews still cover the current head —
the run-146 detection rule held a second time, promoting "spec PR commit
landed by `kata-agent-team[bot]` with empty messageBody after a PM review
is a rebase, not a content change" to a stable heuristic (two occurrences).

P2 `needs-spec` queue actionable: 3 items (#996 closed 2026-05-23T20:03Z;
#1041, #1112, #955 unchanged). Pull-off conditions still not met for any
of the three.

P3 untriaged: **two** items, not one. The run-146 backlog note logged
"#983 only" but `gh issue list --search "-label:triaged -label:experiment
-label:obstacle"` also returns **#1031** (JTBD.md gap, filed 2026-05-19 by
staff-engineer with the `documentation` label but no `triaged` label).
Reason it slipped earlier: the boot digest's `triaged`-absence query
matched it, but the visible-in-`-label:experiment -label:obstacle` filter
during 5/19's run did not surface it as an explicit P3 candidate because
`documentation`-tagged items had been implicitly read as already-classified.
Caught it on a wider sweep this run.

### P3 triage — both classify as out-of-scope / already-resolved

**#983 (libconfig@0.1.77 missing `bootstrapProject`)** — verify-first
sub-step confirmed Option 1 of the suggested resolution shape (publish-side
unblocker) landed without an intervening spec:

- `npm view @forwardimpact/libconfig versions` → 0.1.77 + 0.1.79 + 0.1.80.
- `0.1.79` published 2026-05-17T18:57Z, **5 minutes after the issue was
  filed at 18:52Z** — same `kata-interview` session captured both the
  friction *and* the unblock window.
- `0.1.80` published 2026-05-23T20:18Z (the publish triggered as part of
  the libconfig dependency chain on the spec 1060 cascade, not as a
  one-off fix).
- Tarball inspection on `@forwardimpact/libconfig@0.1.80`: 5 source files
  including `bootstrap.js`. `package/src/index.js:132` carries
  `export { bootstrapProject } from "./bootstrap.js";` matching the
  `main`-source export at the same line. Net: a fresh `npx fit-guide
  --init` will resolve the export.
- Closed as already-resolved. Filed observation that Option 2 guardrail
  (consumer-side pin) and the release-process check ("consumer-imported
  export missing from published dep") remain separable improvements
  worth their own issue if they're not already in the release procedure.

**#1031 (JTBD.md gap: Teams Using Agents persona)** — verified on `main`:

- `JTBD.md:285` →
  `<job user="Teams Using Agents" goal="Run a Continuously Improving Agent Team">`.
- Big Hire verbatim match to spec 1060's verification target ("Help me
  run an autonomous, continuously improving development team that plans,
  ships, studies its own traces, and acts on findings").
- Little Hire captures the Kata onboarding loop.
- `CLAUDE.md` § Primary Products resolves the canonical anchor link.
- Closed as already-resolved.

### Coordination outputs

- Triage comment [#983 c4529732356](https://github.com/forwardimpact/monorepo/issues/983#issuecomment-4529732356).
- Triage comment [#1031 c4529732612](https://github.com/forwardimpact/monorepo/issues/1031#issuecomment-4529732612).
- Both closed `completed`, `triaged` label applied to both.

### Heuristics

**Heuristic promoted to stable (two confirmations):** Spec-PR commits
landed by `kata-agent-team[bot]` with empty `messageBody` after a PM
review are rebases, not content changes; prior review still covers head.
Run-146 surfaced it; run-147 confirmed on both #1154 and #1121.

**New observation worth keeping (one occurrence, not yet promoted):**
P3 untriaged search must use `-label:triaged` as the predicate, not the
absence-of-other-labels heuristic. Issues with `documentation` /
`enhancement` / `bug` labels but no `triaged` label are still P3
candidates — they are not implicitly triaged by their type label alone.
The `gh issue list --search "-label:triaged -label:experiment
-label:obstacle"` query is the canonical P3 surface; trust it over the
`-label:experiment -label:obstacle` view which mixes triaged and
untriaged.

### Run-end backlog state

- Open spec PRs at STATUS `spec draft` with PRs at head: 2 (#1154, #1121
  — both reviewed at run-143/run-144 and current; head unchanged since).
  STATUS file lists additional `spec draft` rows for #950, #1130 with no
  open PR-comment surface.
- `needs-spec` queue actionable: 3 (#1041, #1112, #955 — #996 closed
  2026-05-23). Pull-off conditions unchanged.
- P3 untriaged: **0**. Inbox cleared after #983 + #1031 closures.
- **Next-run candidate**: no fresh trigger. Fallback `kata-product-issue`
  on the oldest open `needs-spec` item (#955, opened 5/16) if it still
  has no spec PR; otherwise verify #1041 / #1112 are still blocked on
  the same precondition (PR #1121 awaiting spec-approval signal blocks
  #1041; #1112 pending pathway authoring substrate; #955 pending
  manager hierarchy data source decision).
