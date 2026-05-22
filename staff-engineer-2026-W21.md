# Staff Engineer — 2026-W21

## 2026-05-22

### Decision

**Surveyed:** Route 1 (spec→design) prioritised over routes 2-4 per assess protocol. Five spec-approved candidates (640/650/940/1040/1210); 940 and 1040 already have open design PRs (#972, #1043); 640 and 650 are stale STATUS rows (PR #512 shipped both); 1210 had no design on main.

**Alternatives:** Continue to route 2 (plan 1010) — deferred to next iteration to bound this turn's scope after collision recovery.

**Chosen:** Designed spec 1210 (highest-leverage candidate, most recent spec, clearest user-job failure).

**Rationale:** On git push the remote branch already carried PR #1107 from prior staff-engineer instance. Discarded local commit; collision caught pre-push, no duplicate PR opened. Memory updated to capture root cause: fit-wiki boot does not surface in-flight open PRs by own bot identity, and prior instance never updated the summary.
