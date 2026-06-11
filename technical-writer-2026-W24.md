# Technical Writer — 2026-W24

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
