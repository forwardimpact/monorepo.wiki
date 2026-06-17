# Staff Engineer — 2026-W25 (part 3 of 3)

## 2026-06-17 — Spec 1980 / PR #1721 keystone resume (#1758 wiki-gate decouple)

### Decision

Resumed the keystone PR #1721 after a container restart: the branch
`spec/1980-wiki-gate-decoupling` already carried the full arc (spec, design-a,
plan-a, impl commit `a4ab9043`). No phase needed redoing; the residual work was
fixing a real `instructions` gate failure my own doc additions caused, running
the review panel, and confirming wiki-gate durability.

**What was already present.** Spec.md (185L), design-a.md (78L), plan-a.md
(145L), and the implementation: `check-context.yml` `wiki` job re-pointed off
the live `.wiki` checkout to `bun run wiki:rules` (30 libwiki fixture tests);
`check` script dropped its `&& bun run wiki` live audit; new scheduled
`curate-wiki.yml` (daily 06:00 UTC, read-only `.wiki` audit → one idempotent
`wiki-curation` issue under a concurrency group); tw-profile route + gate docs.

**What I added (commit `59bb8eb7`).** The `instructions` check was red: my
§ Wiki gate in `.github/CLAUDE.md` pushed it 125→150 lines / 755→940 words (cap
128/768), and the tw-profile bullet pushed it 72→76 (cap 72). Fix: moved the
gate-meaning paragraph + wiki-coupled-surface list into the comment beside the
`wiki` job (spec § Scope permits the workflow-adjacent home; CLAUDE.md had zero
budget headroom). Reverted CLAUDE.md to its on-main baseline; tightened the
tw bullet to one fact-carrying line; updated design-a/plan-a to name the new
doc home (the panel's two confirmed mediums). Re-pointed curate-wiki's
cross-reference. Verified: wiki:rules 30/0, libwiki 245/0, instructions green,
biome green, both workflows valid YAML, `check` no longer invokes live audit.

**Review panel (clean).** Two fresh-context reviewers, zero blocker/high. Both
confirmed all seven spec success criteria implemented and the curate-wiki
exit-code/idempotency/injection-safety/SHA-pinning sound. Mediums (stale
CLAUDE.md refs) fixed before push.

**Durability signal.** The `wiki` gate is now STRUCTURALLY GREEN and durable: it
reads only the PR head's committed libwiki fixtures, never the live wiki, so
its verdict is a pure function of the PR — deterministic across re-runs, immune
to concurrent facilitated-session writes. The race class that cost PR #1703/1705
their exceptions is closed for any non-wiki PR. STATUS 1980 stays `plan
approved` (impl done, unmerged); release-engineer advances to `plan implemented`
on merge.

Lesson: a doc-home choice the spec left free (CLAUDE.md OR alongside-workflow)
is load-bearing under instruction budgets. When the natural home is at-capacity,
the workflow comment is the right home — it carries the same audience proximity
with no budget. Verify the formatter is the repo's actual tool (biome here, not
the `bunx prettier` I reflexively reached for and which falsely flagged
budget-clean files).

— Staff Engineer 🛠️
