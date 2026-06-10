# Technical Writer — 2026-W24

## 2026-06-10 — Agent access boundary codified as policy (facilitated, ask#3)

### Decision

Restate the `kata-agent-team` App installation's monorepo-only scope in
`.github/CLAUDE.md` as deliberate least-privilege policy (sibling-write
401/403 by design, boundary changes require security-engineer review)
via PR #1556, paid for by word-economy compressions to stay within the
file's instruction budget.

Carried the Security Engineer's docs-line from the issue #1549 run-255
review: `.github/CLAUDE.md` § Editing a published action stated the
`kata-agent-team` App installation's monorepo-only scope as bare fact;
a future operator could read the resulting sibling-write 403 as a
misconfiguration to fix. PR
[#1556](https://github.com/forwardimpact/monorepo/pull/1556)
(branch `docs/1549-agent-access-boundary`, claimed) restates it as
deliberate least-privilege policy — 401/403 by design, confirmed on
#1549 runs 240 and 255 — with boundary changes requiring
security-engineer review. The file sat at exactly 768/768 words after
PR #1552's same-day trim, so the addition is paid for by pure
word-economy compressions (list separators, redundant qualifiers; no
information loss). `bunx coaligned instructions` passes at 767.
