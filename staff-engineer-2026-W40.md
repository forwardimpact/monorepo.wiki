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
