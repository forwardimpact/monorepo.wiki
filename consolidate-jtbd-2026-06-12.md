# JTBD Consolidation — Input for the Docs Migration (2026-06-12)

Handoff for the session that consolidates and rewrites `websites/fit/docs/`.
Work described here lives on branch `claude/monorepo-marketing-jtbd-x6kj7h`
(commits `def02bc`, `16db1b5`, `79c7cae`, `f239b6f`).

## Background

The marketing and docs had drifted to ~40 jobs-to-be-done: 11 product jobs in
JTBD.md plus ~29 task-shaped entries in libraries/README.md and
services/README.md. The job-to-product mapping was many-to-many (Pathway
claimed four jobs; two products claimed the same job in four cases), so no
product page could lead with a single trigger. We consolidated to 16 jobs and
repositioned the marketing site around them. The docs under
`websites/fit/docs/` still reflect the old structure in places — that is the
migration's scope.

Jobs are generated content. Sources are the `.jobs` arrays in
`products/*/package.json`, `services/*/package.json`, and
`libraries/lib*/package.json`. `bun run context:fix` regenerates JTBD.md and
both README jobs blocks. Never edit the generated blocks by hand.

## Communication Strategy

- **One job per product, one product per job.** Each product page leads with
  exactly one trigger. Supporting products may appear in body copy, never in
  the job mapping.
- **The suite is a pipeline, not six parallel metaphors.** Define (Map) →
  derive (Pathway) → ask (Guide) → measure (Landmark) → staff (Summit). The
  wilderness metaphors are flavor in illustrations, not the opening pitch.
- **Lead with the differentiator.** One standard: engineers grow by it, agents
  follow it. "Same standard, different outputs" is the suite hook.
- **Outpost and Gear are companions, not core suite.** Kata has its own site
  (kata.team); cross-link once, do not blend the stories.
- **Lead with the buyer's situation, not features or counts.** "39 libraries"
  signals sprawl; a trigger sentence signals understanding.

## JTBD Mapping (old → new)

Product jobs (JTBD.md), 11 → 8:

| Old | New | Owner |
| --- | --- | --- |
| Define the Engineering Standard (Map, Pathway) | same name | Map only |
| Staff Teams to Succeed (Pathway, Summit) | same name | Summit only |
| Understand Expectations + Equip Aligned Agent Teams | See What's Expected of Humans and Agents | Pathway |
| Find Growth Areas (Guide, Landmark) + Trust Agent Output (Guide, Pathway) | Get Judgment Grounded in the Standard | Guide |
| Measure Engineering Outcomes | unchanged | Landmark |
| Be Prepared and Productive | unchanged | Outpost |
| Run a Continuously Improving Agent Team | unchanged | Kata |
| Build Agent-Capable Systems + Evaluate and Improve Agents | Build Agent-Capable Systems | Gear |

Library/service jobs, 24 goals → 8 (umbrellas absorb task-shaped entries;
package-specific Little Hires survive as rows under each umbrella):

| Absorbed | New umbrella |
| --- | --- |
| Embed Text for Retrieval; Expose Activity Data to Agents | Ground Agents in Context |
| Bridge Conversation Platforms; Bridge GitHub Discussions; Share Threaded Conversation State; Resolve a tenant; Bridge Threaded Channels | Bridge Conversations to the Agent Team |
| Mint installation token; Resolve per-user token; OIDC exchange; OAuth server | Broker Scoped Credentials for Agents |
| svcmcp's Keep Service Contracts Typed entry | Enable Agents on Every Surface |
| Ground Service Contracts in One Source; Ship Service Endpoints Without Boilerplate | Keep Service Contracts Typed |
| Keep Services Running and Visible; Ship Predictable CLIs; Ship Predictable Services; Keep Instruction Layers Honest | Run a Predictable Platform |

Unchanged: Enable Agents on Every Surface (libs), Ground Agents in Context
(libs, graph, vector), Integrate with the Engineering Standard, Prove Agent
Changes, Operate a Predictable Agent Team (Engineers).

## Writing Style

Canonical home: root CLAUDE.md § Writing Style. All prose is simple and
straight to the point. One idea per sentence. Specific tells to avoid, all
found and removed during this work:

- Double em-dash parentheticals ("see exactly what's expected — of me, and of
  my agents — from one standard")
- Antithesis pairs ("direction without naming individuals; proof without
  ticket counts")
- Rhetorical questions as openers ("Running agents day to day?")
- Stacked noun chains and filler intensifiers ("evidence-based team
  composition analysis", "actually", "exactly")
- Colon-led lists inside running prose

Prefer plain verbs, a single trigger sentence, and the competing alternative
named in the copy ("instead of borrowed frameworks").

## Notes for the Migration

- **Already aligned:** hub headings in `docs/products/index.md`,
  `docs/libraries/index.md`, `docs/services/index.md`; Guide Map in
  `websites/README.md`; root README job tables; homepage; CLAUDE.md blurbs.
- **Not migrated — the main work:** guide directories still match the old
  jobs. Merged jobs list two Big Hire trees each: `career-paths/` +
  `agent-teams/` (Pathway's job) and `growth-areas/` + `trust-output/`
  (Guide's job).
- **URL stability constraint:** guide slugs are published as fully qualified
  URLs in shipped CLI `documentation` arrays and skill packs (see
  products/CLAUDE.md § Linking rule). Moving or renaming directories breaks
  links in already-published npm versions. Prefer keeping slugs and updating
  the convention in websites/CLAUDE.md to allow multiple Big Hire trees per
  job, or add redirects before moving anything.
- **Guide titles echo old job names** ("Find Growth Areas and Build
  Evidence", "Verify Agent Work Against the Standard"). Retitling is fine —
  titles are not URLs — but `fit-guide` and `fit-landmark` CLI
  `documentation` arrays and golden test files repeat these titles, so update
  them together (`bun test products/`).
- **Pre-existing orphans:** `docs/products/index.md` has job headings that
  exist in no JTBD source ("Provision Landmark Access", "Read Engineering
  Data"). The Guide Map is also missing existing guides (bridge-conversations,
  bridge-discussions, embed-text, bridge-channels). Both predate this work.
- **Job ownership vs tool usage:** Pathway's job is engineer-owned, but
  leaders still run `fit-pathway` to publish the standard, and
  `getting-started/leaders/pathway/` is correct to keep. Do not delete
  getting-started pages based on job ownership alone.
- **Deliberately untouched:** old job names inside `specs/` and `wiki/`
  history.
- **Verification:** `bun run context` (jobs and instruction budgets — root
  CLAUDE.md caps at 896 words), `bun run format`, `bun run invariants`,
  `bunx fit-doc build --src=websites/fit` (validates card partials).

## Migration Completed (2026-06-12)

Done on branch `claude/jtbd-consolidation-docs-ggu0a1` (merge of the
marketing branch + commit `0c21fee`). Retitled the Guide job's two Big Hire
trees ("Get Career Guidance / Get Output Review Grounded in the Standard"),
updated fit-guide/fit-landmark CLI documentation arrays, golden tests, and
skill Documentation lists together, codified multiple Big Hire trees per
merged job in websites/CLAUDE.md, filled all Guide Map gaps, folded the two
orphan hub headings into Measure Engineering Outcomes and Get Judgment
Grounded in the Standard, and aligned kata-interview example personas.
Verified: `bun run check`, `bun run test` (4484 pass), `fit-doc build`.
Slugs untouched; specs/ and wiki/ history untouched.

Shipped: PR #1727 squash-merged to main as `0ba95da` (2026-06-12). All CI
checks green except the `wiki` audit job, which failed on pre-existing
budget findings in shared agent memory (security-engineer summary,
technical-writer weekly log, M06 storyboard) — unrelated to the change and
ignored with human approval. Branch deleted.
