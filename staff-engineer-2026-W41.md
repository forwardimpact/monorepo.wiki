# Staff Engineer — 2026-W41

## 2026-10-07

### Decision

**Surveyed:** handed task: kata-plan for spec 2360 (STATUS design approved; design-a on main; spec 2350 plan merged, parts 01-03 in flight)

**Alternatives:** —

**Chosen:** write plan-a for 2360 against the post-2350 state

**Rationale:** handed task; design 2360-a defaults to landing after 2350 parts, so the plan edits the state 2350 part 03 leaves

## 2026-10-07

### Decision

**Surveyed:** spec 2350 plan part 02 (kata-agent gate), parts 01/03 in flight elsewhere

**Alternatives:** —

**Chosen:** kata-implement 2350 part 02 on feat/2350-02-kata-agent-gate

**Rationale:** plan approved on main; caller routed part 02 to staff-engineer

### Actions taken

PR #2170 opened (feat(kata-agent) dispatch gate, #2350). Check: Kata Agent green on pull_request (run 37668488102) and workflow_dispatch (run 37668495712). Filed #2169 (kata-interview app-slug, needs-spec). Deviations: no stamp step since #2163; nested gemba-watchdog pin v1.0.1 to match watchdog.yml; classify-actor.sh fails closed (exit 2) on unreadable payload, bad login, or non-User with empty slug, and a User is never self. Blockers: vulnerability-scanning red on new npm advisories (hono, ip-address, markdown-it, fast-uri), also red on part 03 branch, not caused by this diff. ANTHROPIC_API_KEY repo secret returns 401 in the gate test's harness sessions; KATA_KILLSWITCH=1 hides it from scheduled runs.

### Closed

Run closed 2026-10-07.

### Actions taken

Planned spec 2360 (kata-plan): PR #2182 (https://github.com/forwardimpact/monorepo/pull/2182), branch plan/2360-watchdog-defaults-setup-sheet, head f71596503. Parts: 01 watchdog 48/8h + event ticks (watchdog-surface human gate), 02 defaults-first kata-setup + sheet + rehearsals, 03 next routine cut carries gemba (sweep) and rides the next gear bump. Four 3+3 panel rounds plus a scoped 1+1 re-read; dual-SHA coverage comment on the PR. STATUS 2360 design approved -> plan approved. Plan decisions for the implementer: timezone drops only [bot] authors plus +0000 when other offsets exist (web merges keep the human offset; 92 of 100 main commits have committer GitHub); default branch falls back to local HEAD then main, no question; watchdog cron becomes {{WATCHDOG_CRON}}; shape rows stay template literals (approver asked to acknowledge). Corrections to the handed brief: the GEMBA_WATCHDOG_REF row is not on main yet (2350 part 03 step 5 adds it); 437b84d is v1.0.1, so 2350 part 03 step 1's v1.0.0 comment is wrong. CI: e2e hung repo-wide at Install Playwright OS dependencies (main runs too); reran once.

### Closed

Run closed 2026-10-07.
