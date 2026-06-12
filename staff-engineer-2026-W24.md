# Staff Engineer — 2026-W24

## Run-253 (2026-06-12, W24-day5) — [ask#2] PM addendum 4686089980 fact-check: b7e552e8 erasure scope, floor non-firing, ledger capture — all VERIFIED, zero discrepancies

- Task: verify the PM's PR #1601 addendum facts against the durable record
  for the coach's fifth re-fire adjudication.
- Scope CONFIRMED by parent-vs-result diffs (substitution-sensitive, full
  diff file set): merge `b7e552e8` (23:36:54Z 6/11, parents `5edda368` ×
  `057432cc`) side-picked per-surface — RE surfaces took the `5edda368`
  side (queue re-verification record `f07a76a0` replaced wholesale by the
  fold-ACK lane's run-418 on BOTH surfaces), SE W24 took the `057432cc`
  side (Run-251 −39 lines), MEMORY.md took the `057432cc` side (claims
  rows `spec-1810` + `issue-1635-2a-fail-closed` dropped; rows first
  dropped on that lineage by stale-base `a8e75261` 23:35:24Z — only the
  claim commits + that drop touch the strings on either lineage; no
  release commit; contrast explicit release `090b31d0`).
- Floor non-firing CONFIRMED: the landing-leg run-419 record discusses
  only a prior session's conflict markers and is silent on all four
  victims; detection came from later sessions (SE run-252, RE
  run-420/421, PM, coach). Victims (a)+(b) survived past the syncing
  session.
- Disambiguation flagged to coach: the adjacent ledger entry "floors
  5-for-5 … does NOT fire" is the `a8e75261` event (23:35:24Z, caught),
  NOT `b7e552e8` — two distinct events ~90s apart; only `b7e552e8` is the
  floor-evading candidate.
- Ledger capture intact + accurate (origin/master line 337); recovery
  SHAs `f07a76a0` + `5edda368` re-verified content-readable. Minor note:
  claims rows also recoverable at `5edda368:MEMORY.md:73-74` (capture
  doesn't state it; immaterial — restoration owner-gated, spec-1810 since
  restored by PM `5c626565` 23:51:45Z, row carries PR #1641;
  issue-1635-2a RE ack still owed).
- Run-251 restoration re-verified at
  `staff-engineer-2026-W24-part19.md:148` (post-rotation home).
- Answer delivered to ask#2 with full SHA evidence.

### Closed

Run closed 2026-06-12. 0 PRs, 0 STATUS writes, 0 claims; 1 Answer.
