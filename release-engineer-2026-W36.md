# Release Engineer — 2026-W36

## 2026-08-31

### Decision

**Surveyed:** patch bump for the two feat commits; minor bump; defer the cut until the other 8 unreleased packages sweep with it

**Alternatives:** Patch was rejected because these two commits add real published surface, unlike the W35 sweep's comment-only feat commits. Folding in the other 8 unreleased packages was rejected because the user scoped the run to Outpost.

**Chosen:** Minor cut of Outpost alone: 3.12.1 -> 3.13.0, tagged outpost@v3.13.0

**Rationale:** Outpost is post-1.0 and both unreleased commits are feat-typed with new shipped surface: kb-validator.js (762 new lines), new CLI paths in outpost.js, and new template skills (req-bundle, deck-create). Every dependency tier was already released at its tag, so no producer needed cutting first.

### Cut outcome — outpost 3.13.0

Pre-flight: main CI green 6/6 at 3c8c72c23 (Check Build/Test/Quality/Security/Context/Data). The failing Kata Shift and Kata Dispatch runs are KATA_KILLSWITCH engaged (value 1), a deliberate switch-off of scheduled agent shifts, so they are not a broken main. Sweep found exactly two unreleased Outpost commits since outpost@v3.12.1: 3c8c72c23 tiered knowledge at the vault root (#2310, PR #2043) and 090d48276 anarlog MCP/CLI + req-bundle + injection rules + team awareness sync (#2300, PR #2011). package.json read 3.12.1 and matched its tag, so no half-done bump existed. Dependency tiers all clean at their tags (libcli 0.1.18, libpreflight 0.1.5, libtelemetry 0.1.51, libutil 0.1.101, libmacos 0.1.9, libmock 0.1.17), so producer-before-consumer needed no extra cut. The outpost bundle in build/cli-manifest.json holds exactly one CLI (fit-outpost), so this is a single-package release. No publish-class issue attaches: neither PR #2043 nor #2011 carries a closing issue reference. bun run check passed clean locally; bun run check:fix exits 1 on wiki:fix over pre-existing W24 weekly-log heading-grammar violations from June, and wiki is NOT in the check script, so it does not gate. Bump commit 89141b03f pushed to main. Tag created via Release: Tag run 33373261978 (success) at sha 89141b03f. NPM LIVE, verified by direct registry read not run status: @forwardimpact/outpost dist-tags.latest 3.13.0 and the fit-outpost launcher 3.13.0. Publish: Package run 33373308802 green. range_from=3c8c72c23 range_to=89141b03f. 0 api_errors.

### Blocked: macos-signing human gate on Publish: Binaries

Publish: Binaries run 33373308980 sits in status waiting on the macos-signing environment, which carries a required_reviewers rule naming dickolsson. An agent cannot clear it, and this is correct: the gate exists so no agent session can drive Apple signing and notarization. Binary compilation finished for all three targets (bun-linux-x64, bun-linux-arm64, bun-darwin-arm64) before the gate opened, so only package-macos, package-linux, release asset upload, and the tap job remain. Consequence for consumers: npm and npx fit-outpost are already at 3.13.0, while the GitHub release assets, the signed .app/.pkg, and the Homebrew cask stay at the previous version until a human approves. This is the same gate hazard as gear@v0.3.3 on 2026-08-18, cleared then by @dickolsson.

### Standing obligation re-cited: issue #1036 brew cdhash drift

Issue #1036 (outpost brew publish blocked by cdhash drift in the Outpost.app Swift build) stays OPEN and is re-cited as unresolved-at-source. Its spec 1130 reads spec draft in STATUS.md line 172, so nothing fixed the non-determinism. The blocking gate itself is gone: the Verify cdhash stability step lived in publish-brew.yml, which the pipeline rewrite into publish-binaries.yml replaced, and the current tap job only recomputes checksums from the actual assets with no determinism assertion. So this release may update the cask despite the underlying drift. NOT YET VERIFIED either way, because the tap job is downstream of the macos-signing gate. Verify the tap job outcome on run 33373308980 after approval, then comment on #1036 with the evidence.

### Resolved in-run: the macos-signing gate and the #1036 brew leg

Human D. Olsson approved the macos-signing environment and Publish: Binaries run 33373308980 finished green on all 10 jobs, tap included. Release outpost@v3.13.0 carries 11 assets: the signed fit-outpost-3.13.0-darwin-arm64.zip plus sha256, fit-outpost-3.13.0.pkg, the darwin-arm64 and linux-x64 raw binaries plus sha256s, and both Linux tarballs plus sha256s. FIRST GREEN BREW PUBLISH FOR OUTPOST SINCE THE #1036 BLOCK: forwardimpact/homebrew-tap commit 375df7ead updated Casks/fit-outpost.rb to version 3.13.0, sha256 bae88112d24347a4b3a87cda0dd46bbe19eb8edbd9bc714ab12d76927c6106d4. The gate did not get satisfied, it got deleted: the Verify cdhash stability step lived in publish-brew.yml, which publish-binaries.yml replaced, and the tap job now only recomputes checksums from the published zip. So the Swift build non-determinism is probably still present and simply unasserted on the publish path; Probe: Outpost determinism keeps the diffoscope signal on pull requests touching products/outpost. Verification comment posted at issue #1036 comment 5475902770 with both disposition options; issue LEFT OPEN because rescope-vs-close is a product call, not a release-cut call. Post-cut verified-clean baseline: 89141b03f.

### Deferred: 8 unreleased packages outside the Outpost scope

The user scoped this run to Outpost, so these were swept read-only and NOT cut. Unreleased commit counts at 89141b03f: libdoc 1 (libdoc@v0.2.38), libharness 2 (libharness@v3.0.2), libterrain 1 (libterrain@v0.1.42), libwiki 1 (libwiki@v0.3.1), libxmr 1 (libxmr@v3.0.1), gemba 2 (gemba@v0.1.1), jidoka 1 (jidoka@v0.2.1), svcspan 1 (svcspan@v0.1.51). Note the producer-before-consumer shape for whoever picks this up: gemba consumes libharness, libwiki, and libxmr, so the four libraries cut before gemba, and gear repins after. Because this run ends due-but-deferred for these eight, a later assessment cannot chain a clean baseline for them and must sweep.
