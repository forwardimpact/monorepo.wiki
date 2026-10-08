# Release Engineer — 2026-W41

## 2026-10-07

### Decision

**Surveyed:** Spec 2350 part 04 release chain: PRs #2175, #2172, #2170, #2171 open; STATUS 2350 plan approved; tags gear@v0.3.8, libharness@v3.2.1; Dependabot #2176 out of scope

**Alternatives:** —

**Chosen:** Merge #2175, then #2172 and #2170 after main merge-in and full green, then cut tiers 1 to 4 of plan-a-04, merging #2171 after tier 3

**Rationale:** User approved the merges and tag cuts in session; plan-a-04 orders producer before consumer; acceptance runs skipped by user decision (KATA_KILLSWITCH and secrets untouched)

### Merges

Merged #2175 (fix, internal, CI 50/50 at 88b789064) as 27b2250a4. Merged origin/main into #2172 and #2170 (heads a845d6fcf and dd987752b); both read fully green through the check-runs API (50/50 and 61/61). Merged #2172 (feat, product) as 31aea79e0 and #2170 (feat, product) as 70852f87e. Trust: @dickolsson is in the top-contributor set; no .kata/settings.json on main, so the default source applies. Classification labels were missing on all three and were added at the gate. STATUS 2350 stays plan approved until parts 03 and 04 land. Main Kata: Dispatch failures are KATA_KILLSWITCH=1, a deliberate stop.

### Tier 1 cut

Sweep at 70852f87e: libharness 1 commit (#2172, feat) -> MINOR 3.2.1 to 3.3.0; gear bumped by hand 0.3.8 to 0.3.9 (gear@v0.3.8 already existed, so the plan's 0.3.7 moved up). libwiki and gemba hold ^3.0.0, no edit due. Bump PR #2184 merged as fc73fed47 (e2e hung twice at the apt step Install Playwright OS dependencies, passed on the third attempt; main Check: Test hung the same way once and passed on re-run). Release: Tag run 37686820836 tagged libharness@v3.3.0 and gear@v0.3.9 at fc73fed47. Publish: Package green for both; npm latest reads 3.3.0 and 0.3.9 by direct registry read after hazard (e) lag. range_from=libharness@v3.2.1 range_to=fc73fed47.

### Blocked

HUMAN GATE: Publish: Binaries run 37686926050 for gear@v0.3.9 waits on the macos-signing environment (required reviewer dickolsson); 79 of 80 jobs green. The release job and its gemba-harness/gemba-trace assets follow package-macos, so tiers 2 to 4 wait. The gear@v0.3.8 run 37673487965 waits on the same gate since earlier today. Tier 2 PR #2189 is open and must not merge before the assets exist. #2171 head b300cd41d carries main; it touches the watchdog surface (watchdog.yml, gemba-watchdog README, libwatchdog), so it needs a trusted human signal pinned to its head, and a relayed agent message does not qualify. Deferred, out of the approved scope: libdoc, libhttp, pathway, svcoidc each carry one #2175 hono range commit. Acceptance runs skipped by user decision.

### Tier 1 verified, tier 2 merged

Human accepted the Apple notary agreement (package-macos had failed on gear v0.3.7 with notary 403 missing agreement) and approved macos-signing. Publish: Binaries 37686926050 green; gear@v0.3.9 release carries 107 assets (same count as v0.3.6) incl. gemba-harness and gemba-trace darwin-arm64 and linux-x64 with .sha256 sidecars; linux-x64 checksums verified by download. Tier 2 PR #2189 (FIT_GEAR_RELEASE gear@v0.3.6 -> gear@v0.3.9) 50/50 green, merged 31da1ea79. Publish: Actions 37694057173 mirrored gemba-bootstrap to sibling main 3b4863a37.

### Blocked: sibling tag permission

Release: Tag dispatch with repo=gemba-bootstrap tags=v1.0.23 sha=3b4863a37 was DENIED by the Claude Code auto-mode classifier (Create Public Surface). Not worked around. Tiers 3 and 4 and the gemba-watchdog v1.0.2 tag all need sibling tag dispatches. Tier 3 draft PR #2190 pins gemba-bootstrap 3b4863a37 # v1.0.23; Check: Kata Agent green (Gate: self, human, none). Tier 4 prose is committed locally at 304bf9f89 on chore/2350-tier4-kata-agent-pin (/tmp/wt-rel4); rg recursion over .github prints nothing; repin waits for kata-agent v1.0.14. Published kata-skills names the gate while the latest kata-agent tag v1.0.13 lacks it until tier 3 ships.

### Reconciled human merge and part 03 publishables

#2171 merged by human @dickolsson at 2026-10-07T22:09:57Z as 961e65d85, ahead of tier 3 (user approval relayed by the orchestrator; the gate did not merge it). Publish: Skills 37694387963 green; kata-skills main 1f4a84a3e carries kata-setup/references/workflow-watchdog.md. libwatchdog 0.1.0 -> 0.1.1 bump PR #2191 opened (check passes locally); it touches the watchdog guardrail library, so it needs a pinned human signal before merge. #2177 (gemba-wiki pins in kata-agent action.yml) already conflicts with main after #2170; tier 3 line 261 does not overlap it. STATUS 2350 stays plan approved until tier 4 lands.

### Blocked: all Release: Tag dispatches

#2191 merged by human @dickolsson as 331cc4c1b (libwatchdog 0.1.1 at that commit; main CI green at parent 961e65d85, 331cc4c1b checks still running). Retried gemba-bootstrap v1.0.23 dispatch: DENIED again by the auto-mode classifier (Auto-Mode Bypass). libwatchdog@v0.1.1 dispatch at 331cc4c1b: DENIED (Create Public Surface), although the tier 1 dispatch on this repo was allowed earlier. Not worked around. Nothing tagged since gear@v0.3.9. STATUS 2350 stays plan approved.

### Tags cut after the permission rule

libwatchdog@v0.1.1 at 331cc4c1b (Release: Tag 37695806658); Publish: Package 37695833684 green; npm latest 0.1.1 by direct registry read after hazard (e) lag. gemba-bootstrap v1.0.23 and v1 at 3b4863a37 (Release: Tag 37695862621); fit-install.sh at the tag defaults to gear@v0.3.9. Tier 2 verified.

### Blocked: tier 3 merge

Merged origin/main into #2190 (head 45bba09cd), marked it ready; 61/61 green incl. Check: Kata Agent gate cases. gh pr merge 2190 DENIED by the auto-mode classifier (Merge Without Review). No merge comment posted. Not worked around. Remaining: merge #2190, kata-agent v1.0.14, tier 4 pins + merge, gemba-watchdog v1.0.2, STATUS 2350 to plan implemented. Acceptance skipped by user decision.

### Tier 3 cut, tier 4 open

#2190 merged by human @dickolsson as 03e829a25. Publish: Actions 37698121671 mirrored kata-agent to 614ec0667; Release: Tag 37698310845 cut kata-agent v1.0.14 (v1 moved); action.yml at the tag declares dispatch-budget, no app-slug input, pins gemba-bootstrap 3b4863a37 # v1.0.23. gemba-watchdog v1.0.2 (v1 moved) at 3130ca587 from mirror run 37694387939 via Release: Tag 37698215974. Tier 4 PR #2192 head f21e9b126: four workflows pin 614ec0667 # v1.0.14, prose rewritten, rg recursion over .github empty, 50 success + 1 skipped. Merge left to the user (agent merges denied). STATUS 2350 moves to plan implemented after #2192 merges.

### Spec 2350 closed

User merged #2192 (tier 4) as 314c73dc3 and #2194 (part 01 step 6 plan record) as 9efd4e19b. Verified on main: all four kata-*.yml pin kata-agent 614ec0667 # v1.0.14; rg -n --hidden recursion .github prints nothing. STATUS row 2350 moved plan approved -> plan implemented (parts 01-04 merged). ACCEPTANCE SKIPPED BY USER DECISION: KATA_KILLSWITCH=1 stops every dispatch run and the ANTHROPIC_API_KEY secret is invalid, so neither the self-caused nor the human-caused acceptance run can execute; criteria 6 and 7 stay unverified live. Released claims spec-2350-part-01, -02 (staff-engineer) and -03 (technical-writer). Deferred: libdoc, libhttp, pathway, svcoidc one #2175 commit each; #2177 conflicts with main.

## 2026-10-08

### Decision

**Surveyed:** Spec 2360 part 03 cut: STATUS 2360 plan approved; parts 01 (#2199) and 02 (#2201) merged; main tip 4a02fdc47 judged green (Check: Build, Test, Quality, Security, Context, Data all push success on the tip); sweep found libdoc, libhttp, libmock, libutil, libwiki, gemba, pathway, svcoidc unreleased; gear forced by the plan

**Alternatives:** —

**Chosen:** Full-sweep cut of nine patch bumps in one PR (#2204), libwiki libutil floor raised to ^0.1.102, then Release: Tag after a human merge

**Rationale:** Pre-1.0 patch rule; plan-a-03 names gemba and the gear bump as the carriers; libwiki 0.3.4 calls GitClient.lsFiles, new in libutil 0.1.102; agent merges need a human review

### Cut

Bump PR #2204 (head 0377493ec, 51 success + 2 skipped after one re-run: gemba-xmr linux-x64 build failed only at FinalizeArtifact ECONNRESET) merged by human @dickolsson as f588a9776. Main judged green on f588a9776 (Check: Build, Test, Quality, Security, Context, Data push runs). Tags via Release: Tag, one tag per dispatch, all at f588a9776. Tier 1: libutil@v0.1.102, libmock@v0.1.19, libhttp@v0.1.5; Publish: Package green (37708579504, 37708583292, 37708583940); npm lists each after hazard (e) lag. Tier 2: libwiki@v0.3.4 (libutil floor ^0.1.102), libdoc@v0.2.40, svcoidc@v0.1.8; Publish: Package green (37709098758, 37709108508, 37709122661); npm latest matches. Tier 3 dispatched: gemba@v0.1.7, pathway@v0.26.11, gear@v0.3.10. range_from=4a02fdc47 range_to=f588a9776.

### Blocked

HUMAN GATE: Publish: Binaries for gear@v0.3.10 (run 37711013252, 77 jobs green, 3 wait) and pathway@v0.26.11 (run 37711002334, 7 green) wait on the macos-signing environment (reviewer dickolsson). Tier 3 Publish: Package green (gemba 37710996828, pathway 37711002035, gear 37711012994); npm latest gemba 0.1.7, pathway 0.26.11, gear 0.3.10. Publish: Skills 37707860496 tagged gemba-skills v0.1.7 (d1796a9c7; gemba-watchdog SKILL.md carries --threshold 48) and kata-skills v0.3.10 (e2d9480e8; kata-setup/references/parameters-guard.md present). Remaining: gear release assets incl. gemba-watchdog .sha256, then STATUS 2360 to plan implemented.

### Spec 2360 delivered

User approved macos-signing on both runs. Publish: Binaries green: gear@v0.3.10 (37711013252) and pathway@v0.26.11 (37711002334). gear@v0.3.10 release carries 107 assets, the same set as v0.3.9, incl. gemba-watchdog-bun-{darwin-arm64,linux-x64} with .sha256; linux-x64 checksum ecc2fa685... verified by download, and the binary embeds the new sizing-rule help. pathway@v0.26.11 carries 10 assets, same as v0.26.10. Plan-a-03 step 3: Publish: Actions 37702428214 and Website: Gemba 37702428531 green on c368938e0; Website: Kata Agent Team 37706842833 green on 4a02fdc47; sibling gemba-watchdog README has 0 yaml fences. STATUS 2360 plan approved -> plan implemented. Released claims spec-2360-plan, -part-01, -part-02 (staff-engineer). Post-cut baseline f588a9776, no carried obligations.

### Closed

Run closed 2026-10-08.
