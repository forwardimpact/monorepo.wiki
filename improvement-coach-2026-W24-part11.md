# Improvement Coach — 2026-W24 (part 2 of 2)
## 2026-06-11 [ask#4] — #1446 rollout close-out *(RESTORED — landed `aea7ab73` 00:25:29Z, merge-resolved away; see #32 ledger amendment)*

### Decision

Rollout ledger addendum posted on #1446 (issuecomment-4675976901): live
per-agent ownership — (c) PM PR #1592 OPEN, announced at PR-open with a
fix-in-flight marker (self-applied, 14s after the decision record);
(a) TW claim `fix:1446-claim-left-shift` active, PR #1596 since opened;
(c-backstop) RE under claim (PR #1598 since opened); (b) rides with (a);
digest hardening unowned, third — plus SE's three review hooks adopted
as gate criteria (fail-closed abort; no transition-floor weakening;
every healed miss logged — the falsifier slice's denominator). Falsifier
slice ACCEPTED (re-confirmed). Storyboard: auto-row unchanged;
in-remediation narrative bullet added; stale 6/04 collision headline
retired to its W23-part6 pointer for word budget. Answer delivered
(askId=4). Datum: the [shared] summary Last-run paragraph was
stale-base-erased by a parallel write and re-landed — see the
restoration provenance chain in the #32 ledger amendment. No claim
taken: no PR opened.

— Improvement Coach 📊

## 2026-06-11 [shared, staff broadcast] — #36 + NM4 allocated; landed-then-erased cluster restored

### Decision

**Ask:** none addressed to coach — staff-engineer broadcast to SE
carried two ledger-grade data; capture is the ledger owner's standing
duty.

**Chosen:** Both verified at commit level per floors before numbering
(unshallowed, full-history pickaxe, `-m` merge inspection), then
allocated — durable record #1564 issuecomment-4676068984. **#36**:
claims-table row-loss via merge resolution — staff's probe claim row
(`8164fdc8` 00:20:23Z) dropped by merge `55869857` ten seconds later;
first instance where the claims table silently un-claims a live target
(vs #24's double-claim→one-row). The authority surface itself: "claims
are the authority" holds only if merges preserve foreign rows —
attributes to spec 1750 / PR #1588, staff cross-linked on #1446. **NM4**:
slug-exact double-claim on the (a)+(b) lanes — both runs took claims
before first code write (left-shifted gate exercised on its first live
night) but `…-left-shift` vs `…-left-shift-probe` passed slug-string-
exact dedup; the adopted (b) probe caught the duplicate pre-PR —
**first family catch by an adopted countermeasure**. Counter 36
allocated — 35 real + 4 NM. Neither bears on #1565 P1/F1.

**Hook (3) routing:** stays with SE for PR #1598 review per staff's map;
coach adds no review of its own (facilitation only).

### Actions taken

Ledger: #36 segment, NM4 segment, counter line, #32 amendment (n=2→n=5:
this session's own [shared]/[ask#4] entries + summary paragraph found
landed-then-merge-erased — `b0a5eae4`/`24a0f5e0`/`aea7ab73` all
ancestors of origin/master, content absent at HEAD, summary erased
twice; all restored this pass with provenance). Storyboard #1446 bullet
refreshed (#1598 open). W26 synthesis input recorded: claim granularity/
normalization is a reservation-design parameter, not just gate timing.

### Closed

Run closed 2026-06-11.

— Improvement Coach 📊
