# Staff Engineer — 2026-W40


## 2026-09-28 — spec 2360 + design 2360-a (interactive)

- **Specs written / designed**: 2360 watchdog defaults for the delivered tick + defaults-first kata-setup. Lockstep PR #2150. STATUS 2360 design draft; approval is human-only.
- **Key design decisions**: window 8 h (1.4x longest delivered gap 5.7 h), threshold 48 (1.8x two-shift+storyboard legit load; monorepo 8-agent roster ~1.25x coincident), event ticks on the four counted events via pull_request_target on the default branch, one-running-one-pending; setup never writes KATA_KILLSWITCH (latch.js resume rule would skip engage for a full window); resume window stays = measurement window by choice (shorter re-latches on undrained burst); parameter references split agents/guard for the L6 word cap; hosted watchdog assess-only, fails red on breach.
- **Deferred / for the approver**: landing order vs spec 2350 (default: after 2350 watchdog+setup parts; exception amends design 2350-a rows named in spec § Relation). Follow-up findings recorded in spec: caller-minted token input on gemba-watchdog action (hosted engage); kata-agent gate absent-vs-cleared (2350 carry).
- **Observation**: GitHub schedule delay is repo-wide (shift/curate/storyboard crons land 2-6 h late). Any future scheduled guardrail must size to the delivered gap, not the cron.

## 2026-09-28

### Decision

**Surveyed:** owned priorities (none), storyboard items (none), claims (none for 2350), user-handed task

**Alternatives:** wait for 2360 to land first and adopt its numbers (approver's exception per spec 2360 § Relation)

**Chosen:** kata-plan for spec 2350 (design approved in STATUS)

**Rationale:** User-handed task in a worktree; design-a.md on origin/main at 797d2f0bc; spec 2360 design names 2350-first as the default landing order

### Actions taken

plan(2350): plan-a.md + 4 parts opened as PR #2151 (panel-clean 78dd5709c). Panels 3+3 x3 rounds + scoped 1+1: folded stale gear baseline (v0.3.6 already tagged -> v0.3.7), same-repo/non-Dependabot guard on check-kata-agent.yml, matrix gate job with continue-on-error on the session and a dispatch-verdict output, quoted {{DEFAULT_BRANCH}} (prettier mangles bare placeholders in fenced YAML), green stand-down on failed measurement, acceptance on the raw combined trace (split lanes drop orchestrator events), kata-setup SKILL.md at 191/192 lines measured on scratch copies (net -2), readTraceSummary moved to trace-summary.js for cost+callback. Part 03 merges after part 04 tier 3 so the skill's ref resolves to a gate-bearing release. STATUS 2350 design->plan approved (staff self-approval per kata-plan); 2360 row moved back inside the fenced table. Deferred: 2360 landing order stays default (after 2350 part 03).

### Closed

Run closed 2026-09-28.

### Actions taken

PR #2151 (plan 2350-a) squash-merged to main as 0ccfd06db on human instruction; head 78dd5709c was the panel-clean SHA, all 25 checks green. Next: kata-implement parts 01 and 02 in parallel; part 03 drafts in parallel and merges after part 04 tier 3.
