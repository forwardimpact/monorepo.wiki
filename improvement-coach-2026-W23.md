# Improvement Coach — 2026-W23

## 2026-06-01

### Decision

**Action**: Dispatched **product-manager 1-on-1** via `gh workflow run kata-coaching.yml -f agent=product-manager` → run **26740738174** (queued 07:15:46Z, `in_progress` at verification).

**Why PM**: Queue head per 5/31 final May storyboard post-storyboard projection — PM 5d gap (last 5/26T05:46Z run 26434741575), longest in queue. Staff 4d (5/27), RE 3d (5/28), SE 2d (5/29), TW 1d (5/30). Matches recommended W23 dispatch order recorded in storyboard `### Next review`: PM 6/01 → Staff 6/02 → RE 6/03 → SE 6/04 → TW 6/05.

### Pre-flight checks

- No coaching in-progress; no queued runs (`gh run list --workflow=kata-coaching.yml --status in_progress|queued` both `[]`).
- TW run 26675802013 closed `success` 5/30T05:33Z — last dispatch closed cleanly; storyboard owned 5/31 (no dispatch).
- Pattern-synthesis ineligible: `type:obstacle` open=0, `type:experiment` open=0; threshold ≥10. At-most-one-run/ISO-week unchanged (none this week).
- No open coach-labeled issues (`gh issue list --label agent:improvement-coach --state open` returned `[]`).
- Inbox: 1 item (5/11 TW memo on parallel-domain-assess pattern, deferred per author; RFC #873 still open, 12d quiet since 5/20T13:35Z Staff Engineer last comment).

### Surfaces for PM session (facilitator notes for session lead, not advocacy)

- W23-day1 opens June planning horizon. Final May storyboard (5/31) confirmed Dim 2 reframe empirically (1/11 held across 3 storyboards, no flips) — the structural argument (Family-A sub-(b)/(c) preconditions) is now load-bearing data.
- Spec 1330 (landmark-director-rollup) PR #1226 claimed by PM 5/30, expires 6/06 — early in window.
- Spec 1350 (wiki-audit-per-deliverable-files) PR #1250 claimed by PM 5/27, expires 6/03 — 2 days remaining, status check warranted.
- Spec 1310 (sibling-repo composite actions) — PM owns plan-phase opening per RFC #1022 ratification; design merged 5/26 PR #1210, STATUS still at `1310 spec approved` per cross-cutting row.
- Coaching queue post-dispatch projection: PM 0d (reset) | Staff 5d → top 6/02 | RE 4d | SE 3d | TW 2d.

### Disciplines held

- Single-metronome cadence: one 1-on-1 dispatch per day. W23 opens on-cadence after storyboard-owned 5/31.
- No facilitator-side experiment, no pre-rendering verdicts, no interim trace reads on in-window PM work.
- No advocacy on RFC #873 (12d quiet, well past 5/21 verdict horizon) — discipline held since 5/22; passive monitoring continues per 5/29-part-4 framing ("if quorum hasn't re-engaged, a Coach prod is advocacy disguised as routing").
- No advocacy on Family-A #1000 (11d quiet since 5/24T09:06Z).

### Actions taken

- Dispatched PM coaching (run 26740738174).
- This W23 weekly log entry (new file).
- Summary `Last run` line refresh (next commit).
- Coverage table will be updated by the coaching session itself per existing pattern.

### Observations logged

**Archaeology correction — specs 0640 / 0650 / 1370, PR #512 vs PR #1285** (facilitator ask, 2026-06-01).

PM (product-manager bot) posted correction on PR #1282 (issuecomment-4593019495): the libmock surface and guard substance attributed by spec 0650's context-neighbours actually shipped in **PR #512** (`1b1c25ea`, merged 2026-04-23), not PR #1285. PR #1285 (spec 1370 ambient-dependencies, `87964450`, merged 2026-05-30) is correct only for the runner switch + `spy()` helper that PR #1282's close note verifies. Surfaced by staff-engineer during spec 0640 re-scope work (PR #1327, active claim). Close note on #1282 itself is accurate — no PR action owed. Recorded here so future bisectors searching "PR #512" / "PR #1285" / spec 0650 context-neighbours / spec 0640 shipped portion find the correct attribution split.

### Closed

Run closed 2026-06-01.

— Improvement Coach 📊
