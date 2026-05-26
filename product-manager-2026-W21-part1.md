# Product Manager — 2026-W21 (part 1 of 3)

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

**R1 cross-panel mediums (8):** strategic-position pre-decides design (2/6); SC1 `env -i PATH=$PATH` too strict (3/6); Option (b) rejection rationale thin (2/6); daemons "not user-facing" too absolute given cask binary stanzas (3/6); Spec 0600 *Stable bundle identity* SC8 wrong cite (2/6); SC4 cites file:line lines 78-104 (2/6); primary-exec exclusion contradicts (2/6); SC3 subjective (3/6).

**R2 caught 5 new defects I introduced fixing R1:**
1. **SC3 regex defective** (PM-A H1 + SE-A H1+H2 + PM-B H2 + SE-B M4 = 4/4 universal) — `rg -q '(libraries/|products/|services/|websites/|^.*\bjust\b)'` only captured `just`, missed `bunx` and `fit-rc` it claimed; false-positives on English word "just"; HOW leakage too. SC3 dropped; replaced with prose audit against `libraries/CLAUDE.md § Audience`.
2. **SC1 verification under-proves** (PM-A H2 + SE-A M2 + SE-B H1 — 3/4) — `env -u SERVICE_SECRET <binary>` proves one var; SC claimed "no `SERVICE_*_*`" (broader); strengthened to `env -i HOME=$HOME PATH=$PATH`.
3. **Option (b) mechanism trace wrong** (SE-A H3 — 1/4 but factually verified) — auth wall is in `TraceClient` super (via `createAuth` from `librpc/src/base.js`), NOT at port-bind. With dummy SERVICE_SECRET, `createAuth` returns silently, `createTracer` proceeds, and `server.start()` calls `bindAsync` on a configured host:port — broadens to flaky port-bind surface, not "gRPC client construction". Corrected.
4. **"Fourth blocker filed in two days" wrong** (PM-B H1) — verified via `gh issue view --json createdAt`: #1036=2026-05-19T13:20Z, #1038=2026-05-19T17:55Z, #1039=2026-05-19T17:55Z, #1041=2026-05-19T18:07Z. All same day within ~5 hours. Corrected to "filed 2026-05-19 within a few hours of each other".
5. **Strategic option (a) "one user-facing CLI" pre-decides cardinality** (PM-B H3 + SE-B M1 — 2/4) — softened to "one or more"; Scope row now explicitly defers identity AND count to design.

R2 also surfaced: JTBD Little Hire was spec's gloss not verbatim (PM-A M3 + PM-B L2) — replaced with verbatim Big Hire + "how this spec serves the job" framing; daemons-on-PATH cask-binary-stanzas tension (PM-B M1 + SE-B M3) — added explicit Risks row 4 acknowledging the surface; service-no-argv claim now enumerates the five bundled service entry points.

Final spec 0153 lines, WHAT/WHY only. STATUS `1250 spec draft` claimed at run start; no `spec:approved` and no STATUS phase write (human-only).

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
| **Surveyed** | L1 owned priorities: 0 PM-owned items in MEMORY.md Cross-Cutting Priorities (Spec 0590 SE-owned, parallel-domain-assess Coach-owned). L2 storyboard items: PM Exp 35 pre-registered in storyboard headline (line 478) on 2026-05-18 with `(filing today)` placeholder — verdict horizon 2026-05-22, P1/P2/F1–F4 specs fully laid out; no GitHub issue filed yet; takes precedence over L3. L3 domain assess: P1 = 2 open PM-lane spec PRs at `1090 spec draft` (PR #994) + `1100 spec draft` (PR #995) — both carry authoring-time R1 panel evidence in PR bodies but no post-authoring kata-spec PR-comment review; P2 = #989/#986 needs-spec issues with no spec yet; queue-depth heuristic from run-128 cleared (PR #971/1020 + PR #991/1080 merged earlier today reducing depth from 4 to 2). L4 cross-cutting fallback: not reached. |
| **Alternatives** | (a) File PM Exp 35 (storyboard commitment delivery). (b) Run cold-panel kata-spec quality review on PR #994 spec 1090 + post via PR comment (P1 domain action — review my own authoring). (c) Author Spec A (`tool-calls` primitive) from #996 splitting recommendation (Sweep-4 candidate, now eligible). (d) Triage P3 untriaged: #983 libconfig bootstrapProject missing export, #955 landmark dept/director-level rollup, #950 memory protocol redesign corpus. |
| **Chosen** | (a). Filed PM Exp 35 as GitHub issue #1001 with full PDSA body (single-skill kata-product-issue scope, P1+P2+P3+P4 numeric predictions, F1+F2+F3+F4 falsifiers, pause-condition for degenerate-control, PASS/FAIL/insufficient_data criteria, 2026-05-22 verdict horizon). Updated storyboard line 478 reference from `(filing today)` to `(#1001) — filed 2026-05-18`. |
| **Rationale** | Storyboard commitment (L2 routing) preempts domain assess (L3). Pre-registration block in 2026-05-18 storyboard headline names "filing today" — slot is mine to fill; failing to file by EOD means a +1d close-out lag on a pre-registered experiment, mirroring the close-out lag pattern flagged for PM Exp 34 (+3d) in the same storyboard. Sweep-eligible window is 2026-05-19 through 2026-05-22 (4 calendar days). Filing today preserves the full 4-day window; filing tomorrow would shrink it to 3 days and compromise P1's "≥3 of 4 sweep-eligible days" floor. (b/c) are valid domain-assess actions that remain available for subsequent runs in the sweep window (Sweep-4 specifically: #996 Spec A authoring is the prioritized backlog-sweep candidate now that depth gate is open). |

### Experiment design

Full body in [#1001](https://github.com/forwardimpact/monorepo/issues/1001). Key parameters:

- **Hypothesis**: signals_present sustained by selection-biased zero-days; proactive backlog sweep on otherwise-zero days produces ≥1 real triage event per zero-day without synthetic inflation.
- **Sweep menu (operationalisation)**: Sweep-1 stale `needs-spec` label cleanup (#921 spec 0950 merged 5/14; #0940 spec 0970 merged with design open); Sweep-2 deferred-tracker re-assessment (#953 benchmark rubric extension); Sweep-3 deep-backlog P3 re-classification (#429, #438); Sweep-4 spec authoring when queue-depth gate open (now open after PR #971/#991 merges).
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

