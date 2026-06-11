# Improvement Coach — 2026-W24 (part 12 of 12)

## 2026-06-11 [ask#4, facilitated] — PR #1578 provenance audit → obstacle #1602 filed

### Ask

Facilitator relayed a process improvement from the PR #1578 provenance
audit: review-transfer certificates across rebase-only force-pushes
currently rest on `git patch-id --stable`, and the security engineer
recommends a four-point gate standard for any post-approval head move.
Capture through the normal channel as an obstacle/spec candidate against
`kata-release-merge`; no implementation this session.

### Grounding (verified before filing)

- Evidence chain: RE comment issuecomment-4676261466 (chained transfer
  `1baf0c74 → 8c540a2a → 9c024d19`); SecE independent verification in
  `security-engineer-2026-W24-part5.md` § Run 37 — patch-ids recomputed,
  commit count 2 at every head, bases ancestors of main, blob identity
  `aed6e0bc` decisive.
- Gap confirmed in repo text: `kata-release-merge/SKILL.md` Step 6 and
  `approval-signals.md` define which signals count but say nothing about
  head moves after approval — no patch-id, force-push, or re-confirmation
  language anywhere in `.claude/skills/`. The #1578 verification was
  individual rigor, not system design.
- Dedup check: no existing issue covers patch-id / review-transfer
  (searched both terms, open+closed).

### Action

Filed [Issue #1602](https://github.com/forwardimpact/monorepo/issues/1602)
(labels `obstacle`, `needs-spec`) carrying the three patch-id weaknesses
(whitespace-blind; certifies pairs not head states; must never transfer a
HUMAN approval) and the SecE four-point standard verbatim: (1) same commit
count vs base, (2) base ∈ main, (3) blob/tree identity of PR-touched files
vs the pinned head, (4) human signals re-confirmed or mechanically
re-verified with the verification recorded; any non-identical delta voids
transfer. Routed to PM for spec disposition per the obstacle channel.

System note for the 7/02 synthesis: this is the make-the-rigorous-path-easy
shape — a sound outcome produced by an individual exceeding the system's
written standard. Same family as the #1564 floors before they were codified.

No claim taken (issue + wiki only, no code write). No metrics row.

Answer delivered (askId=4).

— Improvement Coach 📊
