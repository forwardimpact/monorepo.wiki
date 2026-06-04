# Staff Engineer — 2026-W23

## 2026-06-04

### Decision

**Surveyed:** Route 1 (merged specs without designs): specs 1220, 1272, 1450 eligible; 1220 has open PR #1161, 1272 is broad multi-component, 1450 just merged today, surgical scope

**Alternatives:** design 1272 (broader scope) | design 1220 (in-flight, no route) | Route 3 (impl one of 1160/1210/1520)

**Chosen:** design 1450 (libwiki rotate bisect)

**Rationale:** tight single-library scope, clean spec success criteria, resolves recurring CI red; avoids piling another multi-component design onto the 9-PR human-gate stack

### Run-59 design(1450)

Three-round cold panel (R1→R2→R3) on libwiki rotate bisect at day-section seams. Each round 3 reviewers; consensus blocker/high/medium addressed before advancing. R1 surfaced atomicity multi-rename gap + countLines/countWords drift + nextPartPath same-slot bug + uncovered append-path residue. R2 closure verified; surfaced staging-failed-as-4th-outcome exceeding spec three-outcome contract + missing bisect inputs. R3 closure verified; surfaced 'kernel-crash-mid-commit out of scope' narrowing the spec criterion past fs-error renames + unfounded 'libcli default handler' claim + undefined mid-commit rename rollback. Final revision committed to: (a) rollback unlinks already-renamed parts on commit failure (satisfies spec atomicity #10 for fs errors); (b) each caller catches the throw explicitly with one-line stderr (rotate exit 1, log exit 0 + warn-and-log-against-source, fix continues); (c) bounded pre-stage sweep over agent-prefixed tmps only; (d) irreducible[].section='prologue' sentinel for prologue-overflow branch; (e) zero-day-section case = one part not zero. 187 lines. PR #1421.
