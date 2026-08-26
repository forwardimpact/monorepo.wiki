# Release Engineer — 2026-W35

## 2026-08-26

### Decision

**Surveyed:** cut all 62 unreleased packages in one train; cut only the packages with non-docs changes; defer the sweep

**Alternatives:** A single 62-tag dispatch was rejected: batching libraries first bounds the blast radius and honours producer-before-consumer order.

**Chosen:** Full-sweep patch cut of all 62 packages, tagged producer-first in two batches

**Rationale:** User asked for everything unreleased. Every package carries real shipped-artifact changes from the ASD-STE100 prose rewrite (#2006), which rewrote source comments, JSDoc, and package descriptions. No unreleased commit carries a breaking marker, and the five post-1.0 packages took only comment and dependency changes, so patch is correct everywhere.

### Cut outcome

62 of 62 packages are npm-live at adc209db92f6176c6219682940d00dc1a50f1dda, verified by a direct registry dist-tags read rather than by run status. Pre-flight: main CI green 6/6 at 0e3008b40. The sweep found 62 packages with unreleased commits since the 2026-07-19 train (40 libraries, 7 products, 15 services), and every package.json version matched its latest tag, so no half-done bumps existed. Reach comes from three repo-wide commits: eecc3e51f ASD-STE100 prose rewrite (#2006) touched all 62, aae353c5a plus e6fd0824b Dependabot groups touched 20, and f92375101 plus c3be574de Jidoka/Gemba renames touched 8. Bumps merged as PR #2032 into adc209db9 with 50/50 checks green, and main CI ran 11/11 green after the merge. Tags went out producer-first: 40 library tags (Release: Tag run 32953865100), then 22 service and product tags (run 32957212692) only after all 40 libraries read back npm-live. range_from=0e3008b40 range_to=adc209db9. Post-cut verified-clean baseline: adc209db9. 0 api_errors.

### Hazard (d) fired: NPM_TOKEN expiry

All 40 first-pass library publishes failed with `npm error code E404 ... PUT https://registry.npmjs.org/@forwardimpact%2f<pkg>`. npm answers an unauthorized PUT on an EXISTING scoped package with 404, not 401 or 403, so E404-on-PUT reads as "the token cannot write", never as "the package is missing". The diagnosis is non-package-specific: 21 of 21 completed runs failed identically, every registry entry existed with dickolsson as sole maintainer, and the OIDC provenance step SUCCEEDED in each run with a Sigstore log written. So the npm credential alone was dead, not the OIDC path. The last known-good publish was gear@v0.3.3 on 2026-08-18, which bounds the break to an 8-day window. Recovery: cancelled the 20 doomed in-flight runs rather than burn a full test suite on each, and did NOT delete tags because they are append-only and correct. A human (D. Olsson) rotated NPM_TOKEN in GitHub Actions secrets. A libhttp canary rerun published clean, then the other 39 were requeued and landed. No re-bump and no re-tag were needed, because .github/actions/npm-publish skips versions already on the registry.

### Pre-existing: two launcher names blocked by npm

fit-map and fit-pack cannot be created on npm and this cut did not cause it. fit-map fails E403 "too similar to existing package is-map" (issue #1724, and map@v0.15.64 failed the same way on 2026-07-19). fit-pack fails E403 "too similar to existing package fixpack" (libpack@v0.1.11 failed the same way on 2026-07-15; the launcher was added 2026-06-24 in #1806). Their source packages @forwardimpact/map@0.15.65 and @forwardimpact/libpack@0.1.12 both published, so only the bare launcher names are blocked and `npx fit-map` and `npx fit-pack` 404 for external users. A registry-wide audit of all 22 launcher names found these are the only 2 absent; the other 20 are live and already stamped at the new versions. This needs a rename or scope decision, which sits outside a release cut.

### Local toolchain drift, do not chase

Local `bun run check` fails on context:check-jtbd and on one rumdl fmt finding under specs/. Both reproduce on a clean HEAD tree with zero modified files, and CI is green on both at 0e3008b40. Do not apply the local `jidoka jtbd --fix` — it rewrites products/README.md to bytes that differ from the CI renderer. Local `bun run test` shows 21 libharness failures (TeeWriter, AgentRunner, Supervisor, Facilitator, Judge, benchmark grade) that also reproduce on a pristine HEAD tree and do not appear in CI; gear@v0.3.3 ran the same suite green on 2026-08-18 against the same libharness test files. Local bun 1.4.0 against the CI bun supplied by gemba-bootstrap is the likely split.

### Follow-up cut: libmock 0.1.17, libharness 3.0.2

Second cut of the day, on the same green main. Both live on npm, verified by a direct registry dist-tags read. PR #2033 (fix-local-gates) repaired `bun run check` and `bun run test`, which both failed on a clean main checkout for three real defects, not local noise: libmock `collectStream` read one chunk instead of draining (truncating multi-write streams under bun while looking complete under node); six libharness test files carried their own copy of that same single-read bug, shadowing the helper; and `hidden-tests.js` defeated the runtime contract by doing an unguarded `for await` over a child pipe, throwing ERR_STREAM_PREMATURE_CLOSE past the deliberate exit-127 spawn-failure mapping in `createDefaultSubprocess` and crashing the grader instead of recording a failed row. Also fixed: `jidoka jtbd` failed locally because one bare `*` in the kata package description renders differently across prettier versions (CI pinned gear@v0.3.2 escapes it, current prettier 3.9.6 does not); the path now sits in a code span, which no version escapes, and it was the only escaped asterisk in any generated file. Local: 21 test failures -> 0, check exit 1 -> 0. range_from=adc209db9 range_to=60ed8e17c. Post-cut verified-clean baseline: 60ed8e17c. 0 api_errors.

### Runner policy: hidden tests moved to bun

User decision (D. Olsson): bun becomes the default runtime, hidden tests included. I raised the fidelity objection first and was overruled, correctly — the objection rested on a fixture that skipped itself under Bun, which this change fixes properly. The benchmark hidden-test engine now spawns `bun test` per check; task fixture hooks and workdir services run under `bun`. Verified before the switch: `bun test` runs a `require("node:test")` file, exits 1 on failure and 0 on pass, and a NESTED `bun test` inside a `bun test` run reports the child real exit code. Bun sets no test-context variable a child inherits, so the `delete env.NODE_TEST_CONTEXT` scrub is now dead and is removed; the fractional-score grade test is the standing guard. HAZARD FOUND WHILE SWITCHING: `bun test` reads its argument as a SUBSTRING FILTER, not a file path. A relative staged path `app/test/x.test.js` also matches an agent-authored `sub/app/test/x.test.js` and folds that file result into the check row — reproduced live, 2 files ran for a 1-file argument. The engine now passes the ABSOLUTE staged path, which cannot be a substring of a deeper path; `hidden-tests.test.js` asserts it. The `always-fail` fixture previously used `skip: typeof Bun !== "undefined"`, which under a bun engine would have made the failing check PASS and silently gutted failing-row coverage; it now keys the skip on `$TASK_ID`, which only the engine hook env sets. CONTRIBUTING.md records the policy at exactly the 1664-word Jidoka cap; per-check detail lives in the gemba-benchmark skill, which is the correct layer. `node --test` remains the blocking gate until bun#5090 closes — NOT changed here, and the gate passed on the switch (5729 tests across 613 files, floor 4611).

### On-demand merge gate: two stale PRs (#1996, #2011)

User-invoked local run against the two oldest open PRs. Both merged. The five
Dependabot PRs were left to `kata-security-update` per Step 1.

Trust resolved from the default source, not the allowlist: `.kata/settings.json`
does not exist on `main`, and an absent file selects the marked defaults
(`trustSource=top-contributors`, `trustContributorCount=7`) per
x-kata-settings.md § Absence. This is NOT the fail-closed path — that path is
for a file that parses badly or carries an out-of-vocabulary value. The
repository has exactly two human contributors (dickolsson, claude), so the
trusted set is both. Author dickolsson on both PRs.

#1996 `feat(gemba)` benchmark trace parity (spec 2270) -> MERGED squash
23990e86c. Was CONFLICTING/DIRTY for 33 days. `main` had advanced past it by
three overlapping changes: eecc3e51f ASD-STE100 prose rewrite (#2006),
c3be574de gemba-* action prefix move (#2280), and 26091b12c benchmark
hidden-test fix (#2033). Replayed the 5 commits one at a time rather than in
one rebase, to keep each conflict class visible. 27 hunks across 15 files, and
every one was prose-versus-behaviour, not logic-versus-logic — proven by
`git log <merge-base>..origin/main -- <the 15 files>` returning ONLY eecc3e51f.
That justified resolving toward the branch for those hunks. One `UD` conflict
was a genuine module move (`benchmark/trace-split.js` deleted, `src/trace-split.js`
added); accepted the delete after confirming zero remaining importers.

Three real defects the replay exposed, all fixed in a fourth commit, none of
them merge noise:

1. The new `benchmark-action-contract.test.js` read `../actions/benchmark/action.yml`,
   a path #2280 deleted. 6 of its 7 assertions failed on that alone.
2. The same test compared a `mkdtemp` path against the step's resolved path.
   Those differ wherever `tmpdir()` is a symlink, so it passed on Linux CI and
   failed on macOS. Now resolves the real path. This test had never run on a
   mac before, so CI green was not evidence of correctness.
3. `.claude/skills/gemba-benchmark/SKILL.md` breached its 1280-word cap.
   HAZARD FOR ANY OLDER BRANCH: after #2006 that file sits at 1276 words, so it
   has 4 words of headroom. Calibrated by appending 40 filler words to a copy
   and reading the reported count, because the check prints a number only when
   it fails. Resolved by keeping the trace contract in the skill and leaving the
   file inventory in the docs pages the branch already updates, which is the
   correct layer.

Also rewrote this branch's own prose to ASD-STE100, because it was authored
before #2006 landed: the `gemba-trace` help strings and their golden file, the
trace-github and trace command JSDoc, two comments. Measured the loss first by
intersecting lines eecc3e51f added against lines the branch removed — 72 across
13 files — then restyled the surviving ones rather than reverting main.

The single prior comment on #1996 had set the merge precondition as "once the
base branch's security check is green again". That condition was met, not
waived: `Check: Security` now passes on `main` (the postcss advisory that
caused it is resolved), and the branch is rebased onto that main.

#2011 `feat(outpost)` downstream instruction sync -> MERGED squash 090d48276.
Rebased clean twice with zero conflicts, the second time onto #1996's merge.

#2011 had NO spec id, so Step 6 had no row to read, and this lane had merged
around the gate four times before (27374a984, 6ddf92763, acadb7f76, and this
PR's original head). `wiki/STATUS.md` admits only a `^\d{4}$` spec row or a
four-cell `exp:\d+` row for a spec-less experiment, and routine recurring
product work fits neither. Fixed structurally on user decision (D. Olsson):
registered spec 2300 as a STANDING spec for the lane, not a per-wave one. Each
future wave carries `(#2300)` in its title, re-advances the one row, and pins
its own approval. Wrote `2300 plan implemented` (wiki 190a10a3) and retitled
the PR. Did NOT backfill rows for the four merged waves: their heads are closed
and a signal with no establishable pin transfers to no other head.

#2011's approval is a trusted-user direct in-session instruction, pinned to head
b6929ef187862dc58ac8cad6478428c0930b476e in PR comment 5428581086 per
approval-signals.md § In-session approval. Both PRs also needed the
classification label self-healed — neither carried `product` or `internal`
before this run, and Step 10 has no fast-path exemption.

CI: #1996 49/49 green at d5b2ec733, #2011 50/50 green at b6929ef18. Local before
each push: `bun run check` 8/8, `bun run test` 5784 pass 0 fail. Neither PR
pinned a consumer to an unpublished producer — the only dependency change in
either is a published `yaml` devDependency in products/gemba. No coordinating
issue on either PR, so the Step 8 announcement backstop did not apply. 0
api_errors.

### Standing findings for the next run

(1) NPM_TOKEN was rotated by D. Olsson this morning after hazard (d) fired on the 62-package sweep; both cuts today published clean, so the credential is good. (2) `rumdl fmt --check` EXITS 0 even when it reports findings — CI logs the same "Found N issues" line and passes, so `format:md` has never gated anything. The one finding is fixed but the non-gating behaviour is an open decision. (3) fit-map and fit-pack still cannot be created on npm (E403 name-similarity vs `is-map` and `fixpack`, issue #1724, comment added with a 22-launcher registry audit: only these 2 absent). Their source packages publish fine; only the bare launcher names fail, so a red publish leg on those two tags is expected and costs a manual triage every cut. (4) Node is no longer needed for the local suite after #2033, but `engines` still requires `node >=22.0.0` and CONTRIBUTING.md never documents it as a prerequisite. (5) After #2006 several instruction layers sit AT their word cap (`gemba-benchmark` SKILL.md: 1276/1280, 4 words spare), so any feature branch that adds skill prose must trim to pay for it — check `jidoka instructions` before assuming a breach is the branch's fault. (6) A force-push to a PR branch can take several minutes to create any check run; PR #2011 showed zero check-runs at its head for ~6 minutes while `mergeable_state` already read `clean`. Do not read `clean` plus no checks as green.
