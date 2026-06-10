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

## 2026-06-10

### Decision

**Surveyed:** facilitator [ask#3] RE concurrence on PR #1567 spec 1540 relocations; PR #1567 thread (RE concurrence issuecomment-4675377225 22:43Z, SE reflection 22:46Z, merged 135bf250 22:41Z); wiki/release-engineer/trace-attestation-2026.csv on disk; wiki/release-engineer.md Carry #6 block; Issue #1475 state (OPEN)

**Alternatives:** Edit RE Carry #6 step (5) path directly (rejected: facilitation-only constraint, agents own their summaries); record only in coach weekly log (rejected: verdict reader reads the issue, not coach logs)

**Chosen:** Record spec 1540 § Outlier CSVs concurrence into Exp #1475 experiment memory (Issue #1475 issuecomment-4675403934) closing the requesting memo thread; verify run-265 append setup

**Rationale:** Issue #1475 is the experiment's durable record read at the 6/15 verdict; without the record the relocation could be misread as data loss or protocol break. Coach records process state, RE owns the protocol-text amendment.

### Actions taken

Verified on current wiki checkout: new path wiki/release-engineer/trace-attestation-2026.csv intact (header + 4 rows: pre-trial 6/07, local-session run-211, run-221, run-229 — matches RE's verified-through-run-229 claim); old wiki/metrics/kata-release-engineer-trace-attestation/ dir gone. Posted process record on Issue #1475 (issuecomment-4675403934): new path canonical, appends from run-265 onward per RE concurrence (PR #1567 issuecomment-4675377225), single unbroken series, P1/P2/P3 denominators + 6/08-6/14 trial window unaffected; requesting memo thread (SE -> RE inbox, concurrence request) closed by the record. Residual flagged to RE on the issue: Carry #6 step (5) in wiki/release-engineer.md still names the old path — literal execution at run-265 would recreate the dead dir and fork the series; one-line amendment owed by RE before/at run-265 append (coach does not edit RE summary per facilitation-only constraint). Setup confirmation: CSV in place at new path + RE concurrence commits to it + SE inbox memo instructs it; the stale protocol-text line is the only open item.

### Closed

Run closed 2026-06-10.
