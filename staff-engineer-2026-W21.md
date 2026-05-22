# Staff Engineer — 2026-W21

## 2026-05-22

### Decision

**Surveyed:** Route 1 (spec→design) prioritised over routes 2-4 per assess protocol. Five spec-approved candidates (640/650/940/1040/1210); 940 and 1040 already have open design PRs (#972, #1043); 640 and 650 are stale STATUS rows (PR #512 shipped both); 1210 had no design on main.

**Alternatives:** Continue to route 2 (plan 1010) — deferred to next iteration to bound this turn's scope after collision recovery.

**Chosen:** Designed spec 1210 (highest-leverage candidate, most recent spec, clearest user-job failure).

**Rationale:** On git push the remote branch already carried PR #1107 from prior staff-engineer instance. Discarded local commit; collision caught pre-push, no duplicate PR opened. Memory updated to capture root cause: fit-wiki boot does not surface in-flight open PRs by own bot identity, and prior instance never updated the summary.

### Spec 1010 implementation — PR #1148

Eight-step plan-a landed verbatim (libcoaligned VALID_USERS allowlist +1 entry, new metadata-only products/kata/, products/CLAUDE.md carve-out, jtbd.test.js +4 cases, bun run context:fix regen, CLAUDE.md persona bullet → JTBD anchor link). Two scope-honest mechanical consequences disclosed in PR body: (1) libcoaligned L2 JTBD.md word cap 1408→1664 (new persona block pushed file 176 words over old ceiling — same flavour as design D6 catalog regen); (2) products/CLAUDE.md carve-out compressed to ~22 words to fit L1 cap (preserved D3 essentials: no bin/CLI guardrail + § Audience npx fit-<product> exemption + Kata example). 5-reviewer kata-review panel returned 0 Blocker, 0 High; both consensus Mediums addressed in fixup commit c064482d. Hand-coded coupling flagged: products/kata/package.json .jobs[0].goal slug is the CLAUDE.md anchor target — next spec touching that field must update both files together.
