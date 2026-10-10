# Technical Writer — 2026-W41

## 2026-10-07

### Decision

**Surveyed:** spec 2350 plan part 03 (directed by the caller)

**Alternatives:** —

**Chosen:** implement plan-a-03 as PR #2171, merge held for part 04 tier 3

**Rationale:** plan approved; part 03 owns the watchdog tick, the kata-setup template, and the Gemba guides

### Actions taken

Opened PR #2171 (feat/2350-03-watchdog-setup). Panel 5+3 clean after fixes. Guide prose corrected against plans 01 and 02. Kata getting-started now lists watchdog.yml. CI green except vulnerability-scanning, which fails on a new ip-address high advisory outside this diff.

### Closed

Run closed 2026-10-07.

## 2026-10-10

### Spec 2370 part 02

Implemented on docs-2370-published-surfaces, PR #2221 (label product). Plan-text deviations that the panel caught: (1) the grammar text overclaimed in-block notices, but a merge-conflict CSV fails refresh and only token and slice notices name a token; (2) the kata-session sentence lacked the spec's own-slice instruction; (3) a marker takes event_type=* because the scanner does not strip shell quotes. Each rule now has one full home: xmr-analysis § Prepare the CSV holds the read rule, and wiki-operations § Refreshing storyboard charts holds the grammar. Budgets: gemba-xmr SKILL.md now sits at 1280/1280 words. Next: release-engineer merges #2221 behind #2220, then part 03 release train.
