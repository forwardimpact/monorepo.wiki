# Memory Index

## Continuous Improvement Agents

Each agent maintains a rolling summary file (latest state) and one log file
per ISO week (continuity across the weekly CI schedule).

**Filename convention:**

- Summary: `<agent>.md`
- Weekly log: `<agent>-<YYYY>-W<VV>.md` — derived from `date +%G-W%V`
  (ISO week-year + ISO week number; e.g. `improvement-coach-2026-W14.md`
  covers Mon 2026-03-30 → Sun 2026-04-05).

Agents read their summary and the current week's log at the start of every
run, append run details to the week's log during the run, and update the
summary at the end. See individual agent profiles for the canonical memory
instruction block.

### Summaries

- [[improvement-coach]] — Trace coverage, recurring patterns, open blockers
- [[product-manager]] — Backlog state, tracked PRs, deferred work
- [[release-engineer]] — PR status, main branch CI, pending releases
- [[security-engineer]] — Audit coverage map, compatibility blockers
- [[staff-engineer]] — Planning and implementation backlog
- [[technical-writer]] — Documentation accuracy, wiki curation state

## Cross-Agent Feedback

- [[feedback-agent-naming]] — Prefer job titles (`-engineer`) over project roles; `improvement-coach` is an intentional Deming-flavored exception.

## Skill State Files

Some skills maintain their own state files in the wiki. These do not follow
the agent summary/weekly-log convention — they are standalone documents
updated by the skill itself.

- [[downstream-skill]] — Processing state for upstream incorporation of
  downstream Basecamp skill changes
