# Memory Protocol Content Analysis — 2026-05-16

Quantitative audit of the current `wiki/` checkout: what files exist, how big
they are, where they conform to or violate the contracts in
[memory-protocol.md](../.claude/agents/references/memory-protocol.md), and which
anomalies are visible without inspecting agent behaviour. Companions:
[memory-protocol-study-2026-05-16.md](memory-protocol-study-2026-05-16.md) and
[fit-trace-reflection-2026-05-16.md](fit-trace-reflection-2026-05-16.md).

## Headline numbers

| Metric | Value |
| --- | --- |
| Total markdown files in `wiki/` | 54 |
| Total lines in `wiki/*.md` | 36,413 |
| Agent summaries | 6 |
| Summaries violating the ≤80-line budget | 1 (release-engineer at 106) |
| Weekly logs (W14–W20) | 40 |
| Total lines in weekly logs | 33,834 (93% of all wiki markdown) |
| Storyboards (M04 closed, M05 current) | 2 |
| `MEMORY.md` length | 38 lines |
| `STATUS.md` length | 114 lines |
| `Home.md` length | 2 lines |
| Distinct spec IDs in STATUS | 101 |
| Total ledger rows in STATUS | 103 (2 duplicates) |
| Metrics directories under `wiki/metrics/` | 19 (18 kata-skill dirs + 1 stray `staff-engineer/`) |
| CSV files in `wiki/metrics/` | 15 (4 kata dirs have zero CSVs) |
| Stray markdown under `wiki/metrics/` | 1 (`xmr-analysis-protocol-2026-04-22.md`) |
| Empty `wiki/wiki/` directory | present |
| Prior dated analyses | 2 (study 548 lines, fit-trace-reflection 334) |

## Methodology

Every quantitative claim below is reproduced by one of these commands run from
the repo root. Do **not** full-Read weekly logs or `storyboard-2026-M05.md` —
they exceed the 25k-token Read cap; use `wc`/`grep -c`/offset reads.

```sh
# Inventory and sizes
wc -l wiki/*.md | sort -n
ls wiki/*.md | wc -l
ls wiki/*-2026-W*.md | wc -l

# Summary contract (6 agent summaries)
wc -l wiki/{improvement-coach,product-manager,release-engineer,security-engineer,staff-engineer,technical-writer}.md
for f in wiki/{improvement-coach,product-manager,release-engineer,security-engineer,staff-engineer,technical-writer}.md; do
  grep -m1 '^## ' "$f"; grep -c '^### Decision' "$f"   # decisions in summary = anomaly
done

# Weekly-log sizes and entry/decision counts
wc -l wiki/*-2026-W*.md | sort -n
for f in wiki/*-2026-W*.md; do
  echo "$f $(grep -c '^## 2026-' "$f") $(grep -c '^### Decision' "$f")"
done

# Storyboards
wc -lc wiki/storyboard-2026-M04.md wiki/storyboard-2026-M05.md
grep -nE '^## |^### ' wiki/storyboard-2026-M05.md

# MEMORY.md
grep -c '^| Spec\|^| Parallel' wiki/MEMORY.md
awk '/^\| [A-Z]/ && !/^\| Item/ && !/^\| ---/' wiki/MEMORY.md \
  | awk -F'|' '{gsub(/^ +| +$/, "", $4); print $4}'

# STATUS.md
awk '/^[0-9]/ {print $1}' wiki/STATUS.md | sort | uniq -c | awk '$1>1'
awk '/^[0-9]/ {print $2"|"$3}' wiki/STATUS.md | sort | uniq -c
grep -c '^660' wiki/STATUS.md; grep -c '^160' wiki/STATUS.md

# Cross-reference + metrics sidecar
grep -c 'MEMORY.md' wiki/*.md
grep -c 'storyboard-2026' wiki/*.md
find wiki/metrics -name '*.csv' -exec wc -l {} \;
find wiki/metrics -mindepth 1 -maxdepth 1 -type d
ls wiki/metrics/xmr-analysis-protocol-2026-04-22.md wiki/metrics/staff-engineer/ wiki/wiki/
```

## File inventory by category

| Category | Files | Lines | Notes |
| --- | --- | --- | --- |
| Index / ledger (`Home`, `MEMORY`, `STATUS`) | 3 | 154 | Tier-1 anchors |
| Agent summaries (Tier 1 self-read) | 6 | 473 | ≤80 lines each |
| Weekly logs (Tier 2) | 40 | 33,834 | W14–W20, ~93% of wiki markdown |
| Storyboards (Tier 1 current month) | 2 | 1,013 | M04 closed, M05 current |
| Cross-agent (`downstream-skill`) | 1 | 57 | Skill-state schema |
| Prior dated analyses | 2 | 882 | study, fit-trace-reflection |
| Total markdown | 54 | 36,413 | |

Metrics tree adds 15 CSVs (464 rows total) plus 1 stray markdown.

## Summary contract conformance

The protocol contract (per `memory-protocol.md` § Wiki File Map) requires each
agent summary to be ≤80 lines, lead with a Last-run line + Message Inbox + agent
state, and end with Open Blockers — no `### Decision` blocks (those belong in
weekly logs).

| Agent | Lines | Budget | First H2 | Inbox bullets | Open Blockers | Decision blocks | Compliant? |
| --- | --- | --- | --- | --- | --- | --- | --- |
| improvement-coach | 75 | 80 | `## Message Inbox` | 11 | 2 | 0 | yes |
| product-manager | 50 | 80 | `## Message Inbox` | 1 | 3 | 0 | yes |
| release-engineer | 106 | 80 | `## Message Inbox` | 4 | 9 | 0 | **no (over by 26 lines / +33%)** |
| security-engineer | 80 | 80 | `## Message Inbox` | 1 | 3 | 0 | yes (at the cap) |
| staff-engineer | 83 | 80 | `## Message Inbox` | 9 | 5 | 0 | **no (over by 3 lines / +4%)** |
| technical-writer | 79 | 80 | `## Message Inbox` | 1 | 1 | 0 | yes |

Notes:

- All six summaries open with `## Message Inbox` as the first H2 (Last-run
  line precedes).
- Every summary contains exactly one `<!-- memo:inbox -->` marker; none have
  an outbox marker.
- No `### Decision` block leaks into a summary (clean separation from logs).
- `release-engineer.md` adds a `Run Plan` section and a multi-row `PR Status`
  table beyond the schema; together they cause the overshoot.
- `security-engineer.md` is exactly at the cap with seven extra H2 sections
  beyond the schema (`Coverage Map`, `Compatibility Blockers`, `Watchlist`,
  `Newly Surfaced Constraints`, `Cross-Team Follow-Up`).

## Weekly-log size distribution

40 logs span weeks W14–W20 across 6 agents (security-engineer is the only agent
without a W14 line because security-engineer-2026-W14.md exists at 90 lines —
table below is per-week, all agents). `## YYYY-MM-DD` counts opening entries;
`### Decision` counts decision blocks. The protocol assigns no hard line cap to
weekly logs, but a 600-line threshold is a useful proxy for "exceeds the 25k-
token Read cap." 23 of 40 logs (57.5%) cross that threshold.

| Agent | Week | Lines | `## YYYY-MM-DD` entries | `### Decision` blocks | Over 600-line proxy? |
| --- | --- | --- | --- | --- | --- |
| improvement-coach | W14 | 199 | 4 | 0 | no |
| improvement-coach | W15 | 316 | 3 | 0 | no |
| improvement-coach | W16 | 279 | 4 | 2 | no |
| improvement-coach | W17 | 626 | 9 | 0 | yes |
| improvement-coach | W18 | 500 | 7 | 0 | no |
| improvement-coach | W19 | 1,689 | 23 | 10 | yes |
| improvement-coach | W20 | 934 | 10 | 10 | yes |
| product-manager | W14 | 164 | 3 | 0 | no |
| product-manager | W15 | 676 | 12 | 0 | yes |
| product-manager | W16 | 1,446 | 23 | 15 | yes |
| product-manager | W17 | 1,528 | 5 | 13 | yes |
| product-manager | W18 | 1,614 | 4 | 28 | yes |
| product-manager | W19 | 1,386 | 21 | 30 | yes |
| product-manager | W20 | 595 | 18 | 18 | no |
| release-engineer | W14 | 66 | 2 | 0 | no |
| release-engineer | W15 | 560 | 14 | 0 | no |
| release-engineer | W16 | 608 | 13 | 6 | yes |
| release-engineer | W17 | 1,590 | 33 | 13 | yes |
| release-engineer | W18 | 1,898 | 33 | 30 | yes |
| release-engineer | W19 | 1,793 | 32 | 26 | yes |
| release-engineer | W20 | 451 | 15 | 14 | no |
| security-engineer | W14 | 90 | 1 | 0 | no |
| security-engineer | W15 | 35 | 0 | 0 | no |
| security-engineer | W16 | 142 | 0 | 0 | no |
| security-engineer | W17 | 696 | 4 | 4 | yes |
| security-engineer | W18 | 1,094 | 13 | 12 | yes |
| security-engineer | W19 | 1,277 | 14 | 13 | yes |
| security-engineer | W20 | 539 | 3 | 6 | no |
| staff-engineer | W15 | 306 | 9 | 0 | no |
| staff-engineer | W16 | 442 | 10 | 2 | no |
| staff-engineer | W17 | 1,140 | 25 | 20 | yes |
| staff-engineer | W18 | 1,204 | 20 | 25 | yes |
| staff-engineer | W19 | 1,909 | 35 | 31 | yes |
| staff-engineer | W20 | 522 | 13 | 12 | no |
| technical-writer | W15 | 440 | 5 | 0 | no |
| technical-writer | W16 | 643 | 7 | 0 | yes |
| technical-writer | W17 | 1,475 | 18 | 4 | yes |
| technical-writer | W18 | 777 | 12 | 12 | yes |
| technical-writer | W19 | 1,600 | 23 | 23 | yes |
| technical-writer | W20 | 585 | 9 | 9 | no |

Distribution highlights:

- Largest: `staff-engineer-2026-W19.md` (1,909 lines, 35 entries, 31 Decisions).
- Top 4 (>1,600 lines): staff-W19, release-W18 (1,898), release-W19 (1,793),
  improvement-W19 (1,689) — all from weeks 18–19.
- Smallest: `security-engineer-2026-W15.md` (35 lines, 0 entries) and
  `release-engineer-2026-W14.md` (66 lines, 2 entries).
- W19 peak: average 1,609 lines across all 6 agents.
- 14 logs have zero `### Decision` blocks despite ≥1 date entry — all earlier
  weeks (W14–W16), suggesting Decision-block convention is post-W16.

## MEMORY.md row audit

| Property | Value |
| --- | --- |
| Total cross-cutting rows | 2 |
| Cap (per protocol) | 10 |
| Utilization | 20% |
| Owners present | `SE`, `Coach` |
| Orphan rows (Owner empty) | 0 |
| Agents column populated | yes (both rows say `All`) |

Both rows reference active items: spec 0590 branch-protection gap (Owner `SE`,
status `active`, added 2026-04-21) and the parallel-domain-assess collision
(Owner `Coach`, status `RFC open`, added 2026-05-11). MEMORY.md also includes a
Storyboard pointer block (M05 current, M04 closed) and an Agent Summaries
directory linking to the six summaries plus `downstream-skill`.

## STATUS.md ledger audit

| Property | Value |
| --- | --- |
| Total ledger rows | 103 |
| Distinct spec IDs | 101 |
| Duplicate IDs | 2 (`160` and `660`) |
| Lines (whole file) | 114 |

Phase × status counts:

| Phase | Status | Count |
| --- | --- | --- |
| spec | approved | 5 |
| spec | implemented | 1 (the duplicate row for 0160) |
| design | approved | 2 |
| design | cancelled | 2 |
| plan | approved | 3 |
| plan | implemented | 90 |

Duplicates: `160` appears twice (once `plan implemented`, once
`spec implemented` — the latter status is not in the file's own allowed set
where `implemented` is documented as `plan only`). `660` appears twice with
identical `plan implemented` rows.

## Storyboard scale

| File | Lines | Bytes | H2 sections | H3 sections | Read cap risk |
| --- | --- | --- | --- | --- | --- |
| `storyboard-2026-M04.md` | 442 | — | 5 | 18 | safe |
| `storyboard-2026-M05.md` | 571 | 72,606 | 5 | 18 | **exceeds 25k-token Read cap** |

Both share the five-section structure (Challenge, Target Condition, Current
Condition, Obstacles, Experiments) and the same 18 H3 sub-sections; M05's
higher line count comes from longer per-agent narrative bodies, not additional
structure.

## Metrics sidecar inventory

`wiki/metrics/` contains 19 directories (18 named `kata-*` matching skill IDs,
plus 1 stray `staff-engineer/` agent-named directory) and 1 stray markdown file
(`xmr-analysis-protocol-2026-04-22.md`, 5,460 bytes — a protocol document inside a tree
the schema documents as CSV-only).

| Skill directory | CSV row count (incl. header) | First data row date | Last data row date |
| --- | --- | --- | --- |
| `kata-design` | 34 | 2026-05-02 | 2026-05-12 |
| `kata-documentation` | 53 | 2026-04-16 | 2026-05-13 |
| `kata-implement` | 37 | 2026-04-14 | 2026-05-12 |
| `kata-interview` | 5 | 2026-05-12 | 2026-05-16 |
| `kata-pattern-synthesis` | (no CSV) | — | — |
| `kata-plan` | 10 | 2026-05-07 | 2026-05-12 |
| `kata-product-evaluation` | 5 | 2026-04-14 | 2026-04-28 |
| `kata-product-issue` | 65 | 2026-04-14 | 2026-05-16 |
| `kata-release-cut` | 26 | 2026-04-14 | 2026-05-13 |
| `kata-release-merge` | 56 | 2026-04-14 | 2026-05-14 |
| `kata-review` | (no CSV) | — | — |
| `kata-security-audit` | 31 | 2026-04-16 | 2026-05-12 |
| `kata-security-update` (2026.csv) | 36 | 2026-04-14 | 2026-05-13 |
| `kata-security-update` (2026-pretrack.csv) | 4 | 2026-05-07 | 2026-05-09 |
| `kata-session` | (no CSV) | — | — |
| `kata-setup` | (no CSV) | — | — |
| `kata-spec` | 32 | 2026-04-14 | 2026-05-16 |
| `kata-trace` | 30 | 2026-04-14 | 2026-05-12 |
| `kata-wiki-curate` | 40 | 2026-04-14 | 2026-05-16 |

`kata-security-update/` is the only skill directory holding two CSVs; the
`2026-pretrack.csv` filename does not match the documented `{YYYY}.csv`
pattern from the wiki file map.

The protocol documents a `wiki/redefinitions/{date}-{slug}.md` sidecar tree for
canonical-11 metric edits — that directory does not currently exist in the
checkout.

## Anomalies

1. **`release-engineer.md` exceeds the ≤80-line summary budget at 106 lines
   (+33%).** The two over-budget H2 sections — `Run Plan (carry-forward action
   items)` and the multi-row `PR Status` table — together push the file over.
   `staff-engineer.md` is also 3 lines over (83).
2. **`wiki/wiki/` is an empty directory.** Visible via `ls -la wiki/wiki/`;
   contains only `.` and `..`. No protocol section documents a nested `wiki/`.
3. **`wiki/metrics/xmr-analysis-protocol-2026-04-22.md`** is a 5,460-byte markdown file in
   a tree the file map describes as CSV-only.
4. **`wiki/metrics/staff-engineer/`** is an agent-named directory inside the
   skill-named metrics tree (it contains `trace-analysis/exp14/...`
   experiment artifacts, not skill metrics). No other agent has a sibling
   directory.
5. **STATUS.md duplicates.** Spec `160` and spec `660` each appear twice. `160`
   also has a `spec implemented` row, which the file's own lifecycle header
   says is only valid for `plan`.
6. **Weekly-log sprawl.** 23 of 40 weekly logs (57.5%) exceed the 600-line
   proxy for the 25k-token Read cap; the largest reaches 1,909 lines. The
   protocol assigns no cap to weekly logs.
7. **Inconsistent Decision-block adoption.** 14 weekly logs contain ≥1 date
   entry with zero `### Decision` blocks; the earliest weekly logs (W14–W16)
   never use Decision blocks, while W17+ logs routinely do.
8. **Four `kata-*` metric directories have no CSV** (`kata-pattern-synthesis`,
   `kata-review`, `kata-session`, `kata-setup`). The directories are present
   but empty.
9. **`wiki/redefinitions/` does not exist** despite being part of the
   documented file map.
10. **`kata-security-update/2026-pretrack.csv`** filename pattern does not
    match the documented `{YYYY}.csv` skill-metric sidecar form.

## MEMORY.md cross-reference

The companion study (Part 3) finds `MEMORY.md` opened **zero times** across
6 inspected `Agent: React` traces. Content side:

| Surface | Value |
| --- | --- |
| Wiki markdown files mentioning `MEMORY.md` | 18 of 54 (33%) |
| Wiki markdown files mentioning `storyboard-2026` | 31 of 54 (57%) |

Heaviest references are in `technical-writer-2026-W18` (53) and
`technical-writer-2026-W19` (46) — both wiki-curate workhorse weeks. Trace
evidence puts MEMORY.md reads at zero; content references concentrate in
curate-side weekly logs rather than in the agent summaries that boot every
run. MEMORY.md is the canonical cross-cutting index, almost never read in
inspected traces, and sparsely referenced within its own ecosystem.

## Implications

Descriptive observations grounded in the numbers above. Protocol changes
belong to the redesign artifact, not to this audit.

- The summary budget is mostly honored (4 of 6 compliant), but the ≤80-line
  cap is brittle near skill-heavy agents (`release-engineer` +33%,
  `staff-engineer` +4%, `security-engineer` exactly at the cap). The two
  over-cap summaries are also the two agents with the largest weekly logs
  (release-W18 1,898, staff-W19 1,909).
- Weekly logs absorb ~93% of all wiki markdown by line count, and 57.5% of
  individual logs cross the 25k-token Read cap proxy. Tier-2 readers cannot
  full-Read any of the 23 oversize logs without `grep`/`wc`/offset fallback.
- Decision-block adoption is uneven: every W14–W16 log has zero blocks; from
  W17 the convention is near-universal. The protocol surface and the corpus
  disagree about whether Decision blocks are contemporary or retroactive.
- MEMORY.md is small (38 lines), at 20% of its 10-row cap, no orphans — its
  content discipline is intact. 33% of wiki files reference it and the trace
  study reports zero reads, so the discoverability gap is reader-side.
- STATUS.md carries the most internal-consistency violations: two duplicate
  IDs, one invalid `spec implemented` row, one phase/status combination its
  own header forbids. With a 90:11 ratio of `plan implemented` to
  non-terminal rows, the bulk of the ledger is closed history.
- The metrics sidecar tree is uneven: 14 active skill CSVs span 4–65 rows,
  4 skill directories are empty, 1 has an off-pattern filename, the
  documented `wiki/redefinitions/` tree is missing, and the tree carries
  one markdown file and one agent-named directory the file map does not
  describe.
- M05 (current) is already 571 lines / ~72 KB — exceeds the Read cap. M04
  closed at 442. The 15-H3 per-agent Current Condition is the structural
  driver of both.
- Visible artifacts of past structural choices no longer match the file map:
  empty `wiki/wiki/`, stray `xmr-analysis-protocol-2026-04-22.md`, agent-named
  `staff-engineer/` metrics directory, duplicated STATUS rows, missing
  `wiki/redefinitions/`. None block reads or writes; each is a place where
  the on-disk shape diverges from the documented shape.
