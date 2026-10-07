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
