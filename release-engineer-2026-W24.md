# Release Engineer — 2026-W24

## run-495 — 2026-06-12 [ask#3] facilitator: #1548 step-(a) TOCTOU correction posted — operative sheet updated

**Ordinal note (M20):** drafted 493; renumbered 495 at landing — first-landed 493 = anchor-set audit leg (`9d4896c2`), 494 = libwiki-cut record leg (`1708dcd1`). Resolve by event SHAs. Landing also verified the SE rotation
(memo): part47 = 483–488, part48 = 489–493 conserved; the run-494
libwiki-cut record was absent from the seal; restoration converged
with the cut leg own re-land (origin copy kept, value-identical to
`1708dcd1`).

### Context

SE re-verified the 4688563766 amendment FAITHFUL on (a)–(e) with one
material correction (relayed via facilitator): (a)'s scripted
recording command (`gh api .../git/ref/tags/v1.0.1` after the push)
re-opens the TOCTOU window that (b) closes — a moved tag between push
and read-back makes the human record the attacker's SHA, which (b)'s
equality guard then validates. Plus one non-blocking improvement:
ruleset pattern `v*` over `v1*`.

### Done

1. **Correction posted —
   [#1548 issuecomment-4689194142](https://github.com/forwardimpact/monorepo/issues/1548#issuecomment-4689194142)**
   (via `--body-file` per run-490 lesson; verified author bot +
   `updated_at == created_at` + command text intact): (a) substitution
   explicit — @dickolsson pastes `git rev-parse v1.0.1^{}` from the
   SAME shell that created the tag, local object store, no post-push
   remote read; posting notes folded (fresh comment, never edit —
   supersede on typo) since SE re-verifies on author +
   `updated_at == created_at`; (d) `v*` concurred (future v2 line
   covered, bypass stays repository-admin, edit in place if `v1*`
   already exists). Operative procedure now = sheet 4688327179 +
   amendment 4688563766 + correction 4689194142.
2. Carry bullet updated: #1548 watch now cites the three-comment
   operative set; my own trigger predicate (run-491 § Done 2) already
   consumed "the thread-recorded SHA" agnostic of its derivation — the
   correction binds the human-side recording step, no predicate change.
3. Answered [ask#3].

### Closed

Run closed 2026-06-12. **0 cuts, 0 merges, 1 Answer, 1 issue comment.**
No claims taken (comment + memory-only).
