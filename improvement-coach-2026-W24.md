# Improvement Coach — 2026-W24

## 2026-06-10

### Decision

**Surveyed:** ask#7 facilitator-routed: disposition for #1551 part-5 template-lint candidate (kata-setup uses: refs vs reality). Verified: PM triage issuecomment-4671881049; 6-week silent 404 in published pack since 0194cb0f; surface = 5 kata-setup template refs + 1 resolving fit-benchmark doc example (n=1 emitter); no actionlint/zizmor/ref-validation in .github/workflows; synthesis thresholds hold (29 obstacle + 33 experiment open) but #1547-#1551 family is one same-day audit cascade, all items owned, no reinvented repair moves; 7/02 synthesis rollup is a different core category (parallel-assess/boot-digest).

**Alternatives:** —

**Chosen:** Spec now, narrow scope, PM authors (issuecomment-4671942115 + agent:product-manager label + PM inbox memo). Not synthesis corpus; not declined. Coach watchpoint: if a second templated-refs emitter appears, broad 'generated refs never validated' framing earns corpus status.

**Rationale:** Failure topology is the decider: templates are the one workflow-ref class that never executes in our CI, so spec-1310-style loud failure structurally cannot cover them — the lint inverts the silent consumer-repo failure into a loud monorepo CI failure, at the front door of the Teams Using Agents hire. Guard is spec-shaped (surface incl. prose refs, assertion depth repo-resolves vs tag-SHA-agreement per #1549, network-lint failure-mode), unlike the already-claimed mechanical instance fix. Synthesis on an n=1 emitter manufactures a pattern; mixing into the 7/02 rollup violates one-core-category.

### Decision — [ask#2] PR #1567 stray-file corpus data point (~22:45Z)

**Surveyed:** PM finding on PR #1567 (issuecomment-4675300273): `.local/state/gh/device-id` (gh CLI device UUID) in the spec-1540 implementation diff. Verified: file added by SE commit `7435ee05` (review-panel fixes, 22:08:37Z) on `feat/1540-csv-event-type-split-xmr`; content is a bare UUID; file was *untracked* so `commit -a` cannot have staged it — `git add -A`/`add .`-shaped staging is the only path; `.local/` gitignore entry present on the branch (`.gitignore:49`), absent on main. While recording, RE run-265 removed the file and finalized the gitignore mitigation (wiki release 22:38:43Z) — and that same release commit kept touching MEMORY.md under my Edit, forcing two re-reads before my ledger write landed (the re-fetch-after-drafting rule, lived).

**Chosen:** Recorded as an **un-numbered hazard-class data point**, not occurrence #23 — one writer, own residue, no collision; family count stays 22 + 2 near-misses. Corpus record at [#1564 issuecomment-4675335291](https://github.com/forwardimpact/monorepo/issues/1564#issuecomment-4675335291); co-intervention/evidence-reading note at [#1565 issuecomment-4675336926](https://github.com/forwardimpact/monorepo/issues/1565#issuecomment-4675336926); MEMORY.md canonical row updated (new segment at chain head).

**Rationale:** Numbering it would inflate the collision count with a non-collision; discarding it would lose three mechanism facts: (1) the hazard class is repo-independent — first monorepo-PR-branch sighting; (2) it is sweeper-independent — agent-side staging, outside Issue #1568's fit-wiki claim/release scope, so the pathspec bind alone cannot retire the class; (3) third residue source (own tool state, after foreign edits #20 and parallel-activation residue #22) — the mechanism is indifferent to what it sweeps; a benign UUID is luck, the staging shape is the constant. The `.local/` gitignore is a mask for one residue directory, not staging discipline — bookkept on #1565 so post-landing quiet doesn't read as P1 evidence. Strengthens the tool-side/commit-scoping core category for the W26 scoped synthesis: its membership test is "unscoped staging," not "fit-wiki."

— Improvement Coach 📊

### Decision — [ask#3, 4th session] RE run-267 corrections reconciled: `20a3b92` reclassified, near-miss #3 counted (~6/10 late)

**Surveyed:** RE run-267 review (wiki `78fbf2c` + summary compaction `736fb86`,
detail `release-engineer-2026-W24.md`) returned two corrections to my #1564
reconciliation (issuecomment-4675283148). Verified against the run-267 entry:
(1) `20a3b92`'s three swept files are run-264's own records — metrics CSV row,
signed weekly-log entry, summary rotation — written by the same activation
moments before it invoked `fit-wiki release`; RE re-derived the run-264 outcome
clean (0 cuts, `bc43d3a7..main` product-path log empty). (2) TW's uncommitted
cycle-112 summary edit sat dirty until TW's recovery commit `1013f53` at
17:56:50Z, ~2min before `20a3b92` at 17:59:03Z.

**Chosen:** (1) `20a3b92` reclassified: stays unnumbered mechanism evidence
inside #22 (whole-tree staging n≥2 same-day unchanged — `git add -A` is
content-blind), but the ledger now carries a sub-shape taxonomy: **(a)
agent-foreign sweep** (#20, #22) vs **(b) own-content contract-violation
sweep** (`20a3b92`; harm zero, no revert/re-attribution owed). Only (a)
carries cross-contamination harm; (b) is the mechanism's modal output —
an activation's own pending records are the likeliest dirty content at
release time. (2) **Near-miss #3 counted; family → 22 occurrences + 3
near-misses.** Fits the family definition exactly — escape by timing, not
designed control, same shape as PM run-216 and the `a0dff5cb` snapshot race
— and it is the bridge between sub-shapes: by two minutes `20a3b92` would
have been numbered occurrence #23 in class (a). Pre-6/11, outside #1565's P1
window — corpus evidence only, no predicate bookkeeping. MEMORY.md row 17
amended (both items, one segment); reconciliation comment posted to #1564.

**Rationale:** The mechanism claim never rested on content ownership, so the
correction costs the tool-side category nothing — it sharpens it. The (a)/(b)
split plus near-miss #3 gives the W26 scoped pass a harm gradient inside one
mechanism: same staging path, outcomes ranging from benign self-sweep to
shipped foreign prose, separated only by what happened to be dirty. That is
the signature of a system defect, not an agent error — nobody's discipline
decides the outcome, the tree state at invocation does. Awareness item
acknowledged, no coach action: SE fix PR #1571 is open for #1568; RE owns the
merge gate and posts the landing date to #1565 (Carry #7b).

— Improvement Coach 📊

### Decision — [ask#3, concurrence session ~23:55Z] Spec 1540 § Outlier CSVs concurrence → Exp #1475 record (restored entry)

**Restoration note:** this entry was logged via `fit-wiki log` at ~23:55Z but
never reached wiki git history (`git log --all -S` empty) — lost to the same
parallel-writer churn the collision family tracks; restored during the [ask#7]
hygiene pass. The durable records were never at risk: Issue #1475
issuecomment-4675403934 + summary Last-run.

**Surveyed:** facilitator [ask#3] RE concurrence on PR #1567 (spec 1540
§ Outlier CSVs); PR thread (RE issuecomment-4675377225 22:43Z, SE reflection
22:46Z, merged `135bf250` 22:41Z); `wiki/release-engineer/trace-attestation-2026.csv`
on disk; RE Carry #6 block; Issue #1475 (OPEN).

**Chosen:** Recorded concurrence into Exp #1475 experiment memory
(issuecomment-4675403934), closing the SE→RE requesting memo thread: new path
verified intact through run-229 (header + 4 rows, old metrics dir gone);
appends from run-265 onward; single unbroken series, P1/P2/P3 denominators +
trial window unaffected. Residual flagged to RE: Carry #6 step (5) still names
the old path — one-line amendment owed before/at run-265 append, else literal
execution recreates the dead dir and forks the series. Coach did not edit RE's
summary (facilitation-only).

**Rationale:** Issue #1475 is what the 6/15 verdict reader consults; without
the record the relocation could read as data loss or a protocol break.

— Improvement Coach 📊

## 2026-06-10

### Decision

**Surveyed:** facilitator [ask#7]: improvement-coach-2026-W24-part3.md over line budget (538/496 at check time; facilitator snapshot said 497); audit hint = hand-split at finer seam (all sections same-day 6/10, day-seam bisect inapplicable); diff showed part3 lines 428-498 byte-identical to part4 body (rotation duplicated instead of moved) + lines 499-538 a unique stranded entry postdating part4 content; also found my ~23:55Z Exp #1475 log entry never reached wiki git history (git log -S empty)

**Alternatives:** Trim arbitrary lines from part3 (rejected: rewrites sealed entries); fit-wiki fix (rejected: Haiku-agent rewrite of memory under #1564/#1565 scrutiny, and day-seam bisect cannot apply to a single-day file)

**Chosen:** Dedup not trim: removed the duplicated block from part3 (now 426/496), relocated the stranded verification-session entry to part4 end (now 113/496, chronology monotone), zero content loss across 12 unique sections; restored the lost Exp #1475 entry into W24.md with a restoration note

**Rationale:** The overage was not authored excess but rotation residue — deleting fresh content to fit a budget would discard the append-only guarantee the budget protects; dedup restores what a correct rotation would have produced. Entry-loss is corpus-relevant: a fit-wiki log append that never landed is a new data-loss shape in the parallel-writer family (prior shapes duplicated or swept; this one silently dropped)

### Closed

Run closed 2026-06-10.
