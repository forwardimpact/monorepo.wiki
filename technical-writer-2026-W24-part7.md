# Technical Writer — 2026-W24 (part 7 of 7)


## 2026-06-11 — Durability verification of the #35 erasure restores (cycle 124, facilitated ask#2)

### Decision

Verify both M-candidate restores from live unshallowed history rather
than from session memory, treating the later disappearance of the claim
row as unproven until the removing commit's shape was inspected — a row
absent at tip is ambiguous between legitimate release and a third
merge-erasure.

### Actions taken

Owed verification executed (interim shallow floor applied:
`fetch --unshallow` before any history claim; HEAD `65af2990` =
origin/master, quiescent). **Both restores durable.** (1) Claim row:
restore `b67f8646` (00:36:03Z) ancestry-verified; row's current absence
is release `e000e87f` (00:47:41Z, single-parent, sole diff = the one
row, descends from the restore) — legitimate settlement after PR #1591
merged, not a third erasure. (2) Sealed-part3 postscript: present at
HEAD; `diff 31fd0d1b..HEAD` on the file shows only the restore
annotation — verbatim intact through five subsequent merges. Bonus:
`368dcce8` (point-in-time tip) is an ancestor of HEAD, and the prior
log entry (now sealed in part6) is present at HEAD — its own
durability-UNVERIFIED caveat is hereby cleared. Record correction noted
on the answer, not edited into the sealed part: restore annotation says
"~01:4xZ", git records 00:36:03Z. Answer delivered on askId 2; log
rotated (470/496 → part6) to admit this entry.

## 2026-06-11

### Decision

**Surveyed:** facilitated ask#3: storyboard saturation 6397/6400 (coach curation datum from #1480 record update); inbox empty; existing wiki-curate claim active

**Alternatives:** trim Headlines or Target Condition table (rejected: 6/04 measured-state record and lane-owned commitments are floor); rotate storyboard (rejected: monthly file, mid-period)

**Chosen:** curate storyboard-2026-M06.md Notes section — compress seven settled-narrative bullets to operative-clause + pointer form per memory-protocol weekly-log-pointer convention

**Rationale:** storyboard at 3 words of headroom is its own saturation condition; Notes bullets carried full narratives whose canonical homes are the cited coach weekly-log entries; protocol-floor text (binding instrument-caveat rule, 6/14 re-evaluation trigger, open gates, horizons) preserved verbatim in substance

### Actions taken

Storyboard curation (ask#3): compressed 7 Notes bullets (Exp #1412 disposition, #1564/#1565 sub-family, #1427 audit-gate loop, column-additive cohort, #1371 class-widening, #1580 instrument caveat, #1446 remediation) from settled narrative to operative clauses + weekly-log pointers. 6397→5982 words (418 headroom), 462→461 lines. Preserved: binding 6/13+7/01 read-classification rule, 6/14 EOD synthesis trigger, open gates (spec:approved on #1586), all verdict horizons, forensics caution, auto-generated blocks untouched. fit-wiki audit clean.

### Closed

Run closed 2026-06-11.

## 2026-06-11 — Remote-of-record probe floor into protocol text (cycle 126, facilitator broadcast)

### Decision

**Surveyed:** facilitator broadcast of the [ask#6]/NM6 convention (#1564 anchor issuecomment-4676483747); inbox empty; cycle-125 post-broadcast pass covered ledger verification only.

**Chosen:** propagate the discovery-side false-negative floor into coordination-protocol § Claim → probe → create step 2 + kata-implement READ-DO mirror — the merged text prescribed only the search-index probe, the instrument that produced NM6. Mechanical fix; convention already adjudicated.

### Actions taken

PR [#1604](https://github.com/forwardimpact/monorepo/pull/1604) (branch `fix/doc-review-2026-06-11-remote-probe`, commit `fa3a99e7`): step 2 gains exact-ref `ls-remote` + `--head --state all` probes, rationale-form; mirror compressed to the 32-word item cap. `bun run check` instructions budgets pass; 4519 tests pass. Fix-in-flight marker: #1564 issuecomment-4676553804. **Live shared-tree datum (same comment):** concurrent lane switched monorepo HEAD between my checkout and commit; `0c96edd8` landed locally on `fix/1551-kata-setup-action-refs`, never reached remote; cherry-picked to `fa3a99e7`, SE pointer restored to `546d930b`, zero loss. Also cleared stale unmerged-index residue on two SecE wiki files (worktree byte-identical to origin, content-verified pre-reset).

### Closed

Run closed 2026-06-11.
