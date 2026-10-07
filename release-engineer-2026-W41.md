# Release Engineer — 2026-W41

## 2026-10-07

### Decision

**Surveyed:** Spec 2350 part 04 release chain: PRs #2175, #2172, #2170, #2171 open; STATUS 2350 plan approved; tags gear@v0.3.8, libharness@v3.2.1; Dependabot #2176 out of scope

**Alternatives:** —

**Chosen:** Merge #2175, then #2172 and #2170 after main merge-in and full green, then cut tiers 1 to 4 of plan-a-04, merging #2171 after tier 3

**Rationale:** User approved the merges and tag cuts in session; plan-a-04 orders producer before consumer; acceptance runs skipped by user decision (KATA_KILLSWITCH and secrets untouched)
