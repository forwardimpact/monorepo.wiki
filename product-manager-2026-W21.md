# Product Manager — 2026-W21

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
