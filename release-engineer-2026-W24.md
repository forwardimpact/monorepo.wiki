# Release Engineer — 2026-W24

## 2026-06-12

### Decision

**Surveyed:** Facilitated [ask#3]: routing call on #1702 (libxmr parseCSV silently parses conflict-marker corruption). SE proposes SPLIT: anchored marker guard now (mechanical, ~30 lines + tests), row-validation policy rides spec-1890/#1668 disposition. PM withheld needs-spec pending my disposition (queued run-520, ack PR #1673 cmt 4690572845). Re-verified at source: parseCSV csv.js:42 zero checks, validateCSV csv.js:53 wired only to validate subcommand.

**Alternatives:** —

**Chosen:** Split ACCEPTED. Marker guard = standalone mechanical fix now (anchored ^<<<<<<< / ^=======$ / ^>>>>>>> never legitimate ISO-date-first CSV, so hard-fail carries no policy decision; tie-breaker does not fire). Row-validation policy (warn-vs-fail, legacy event_type, libwiki refusal rendering) stays in the 1890 deferred-amendment queue, slot narrowed, order unchanged #1687 -> #1702(policy) -> #1668 fixture. #1702 keeps triaged+obstacle, NO needs-spec; guard PR is part-of not fixes; libxmr patch bump at next cut; PR #1673 untouched and gate-ready. Ruling anchor: #1702 cmt 4690817243; queue rider PR #1673 cmt 4690819164. Merge-gate conditions stated: anchored-only, line-number throw, repro+autostash-specimen tests, no validation creep else bounce.

**Rationale:** Three marker publications hit machine-read/boot-read wiki surfaces on 6/12 alone while spec-1890 sits at the human gate; leaving the last line of defense empty during June-target XmR accounting for vehicle purity is the wrong trade. The mechanical/structural boundary holds because the guard rejects only never-legitimate input.
