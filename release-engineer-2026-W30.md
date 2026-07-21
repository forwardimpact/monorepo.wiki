# Release Engineer — 2026-W30

## 2026-07-20

### Spec 2250 Part 4 release-and-repin chain executed

Executed plan-a-04 in full on 2026-07-20 (range_from f8e1f0e4e bumps commit, range_to 7f5de36bc stage-2 repin). Unplanned prerequisite: the Parts 1-3 merge broke publish-actions on all four moved legs (prefix move = fresh split lineage); re-seeded harness/benchmark/bootstrap/wiki sibling mains per the spec-2140 runbook by reconstructing the projection commits with git commit-tree (SHAs byte-identical to CI splitsh output), then a dispatched publish-actions ran green. Cuts (all live): libharness@v3.0.0, libxmr@v3.0.0, libwiki@v0.3.0, gemba@v0.1.0 (+5 stamped gemba-* launchers), gear@v0.2.0 (103-asset release, stamped fit-install.sh, tap 'Update fit-gear to 0.2.0'). Transients: @forwardimpact/gemba took ~10min registry propagation, which also failed six linux-arm64 build legs mid-window; rerun --failed succeeded. gear release job waited on the macos-signing environment gate; human (D. Olsson) approved. Sibling tags: harness v1.0.4 (f1943c61), wiki v1.0.2 (ad004295), benchmark v1.0.6 (9cf5ddb6) then v1.0.7 (24c4d1fd post nested-pin fix), bootstrap v1.0.17 (71bd7553). PRs merged: #1976 (bumps), #1977 (FIT_GEAR_RELEASE gear@v0.2.0), #1981 (repin+clis flip+publish-skills 'fit gemba'), #1982 (eval-kata/eval-coaligned reusable-workflow repin v1.0.7). Verified: full CI green on the repinned chain; fit-skills pack lists gemba + 5 gemba-* skills; final rename-gate remainder is only benchmarks/fit-wiki (permanent keep). OPEN HANDOFF: Step 4.4 npm deprecations of fit-{harness,trace,benchmark,wiki,xmr} launchers pending human npm auth (commands provided in-session); follow-up issues #1978 (Kata repoint) and #1979 (distribution/docs placement) filed.

## 2026-07-21

### Spec 2250 Part 4 Step 4.4 closed

The five superseded launchers (fit-harness, fit-trace, fit-benchmark, fit-wiki, fit-xmr) are deprecated on npm with 'renamed to gemba-<cli>' notices, run by D. Olsson interactively on 2026-07-21 (deprecate needs a browser OTP per operation) and verified live via npm view <pkg> deprecated. Nothing unpublished. This closes the W30 open handoff; plan-a-04 is executed in full and spec 2250 is terminal.
