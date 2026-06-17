# Spec Status

Format: `{id}<TAB>{phase}<TAB>{status}` where `id` matches
`^\d{4}(/\d{2})?$`. A `/{NN}` suffix references a numbered plan part
(`plan-a-NN.md`) and denotes a per-part sub-row of the master spec; the
master `NNNN` row advances only when every sub-row is `plan implemented`.
Phases: `spec`, `design`, `plan`. Statuses: `draft`, `approved`,
`implemented` (plan only), `cancelled`.

Lifecycle: spec draft → spec approved → design draft → design approved →
plan draft → plan approved → plan implemented. Any row may transition to
`{phase} cancelled` at any point; cancelled is terminal. One row per spec,
updated in place.

```
0010	plan	implemented
0020	plan	implemented
0040	plan	implemented
0050	plan	implemented
0051	plan	implemented
0052	plan	implemented
0060	plan	implemented
0061	plan	implemented
0062	plan	implemented
0063	plan	implemented
0070	plan	implemented
0080	plan	implemented
0090	plan	implemented
0100	plan	implemented
0110	plan	implemented
0120	plan	implemented
0130	plan	implemented
0140	plan	implemented
0150	plan	implemented
0160	plan	implemented
0160	spec	implemented
0170	plan	implemented
0180	plan	implemented
0190	plan	implemented
0200	plan	implemented
0210	plan	implemented
0220	plan	implemented
0230	plan	implemented
0240	plan	implemented
0250	plan	implemented
0260	design	cancelled
0270	plan	implemented
0280	plan	implemented
0290	plan	implemented
0300	plan	implemented
0310	plan	implemented
0320	plan	implemented
0330	plan	implemented
0340	plan	implemented
0350	plan	implemented
0360	plan	implemented
0370	plan	implemented
0380	plan	implemented
0390	plan	implemented
0400	plan	implemented
0410	plan	implemented
0420	plan	implemented
0430	plan	implemented
0440	plan	implemented
0450	plan	implemented
0460	plan	implemented
0470	plan	implemented
0480	plan	implemented
0490	plan	implemented
0500	plan	implemented
0510	design	cancelled
0520	plan	implemented
0530	plan	implemented
0540	plan	implemented
0550	plan	implemented
0560	plan	implemented
0570	plan	implemented
0580	plan	implemented
0590	plan	implemented
0600	plan	implemented
0610	plan	implemented
0620	plan	implemented
0630	plan	implemented
0640	plan	implemented
0640/01	plan	implemented
0640/02	plan	implemented
0640/03	plan	implemented
0640/04	plan	implemented
0650	spec	cancelled
0660	plan	implemented
0660	plan	implemented
0670	plan	implemented
0680	plan	implemented
0690	plan	implemented
0700	plan	implemented
0710	plan	implemented
0720	plan	implemented
0730	plan	implemented
0740	plan	implemented
0750	plan	implemented
0760	plan	implemented
0770	plan	implemented
0780	plan	implemented
0790	plan	implemented
0800	plan	implemented
0810	plan	implemented
0820	plan	implemented
0830	plan	implemented
0840	plan	implemented
0850	plan	implemented
0860	plan	implemented
0870	plan	implemented
0880	plan	implemented
0890	plan	implemented
0900	plan	implemented
0910	plan	implemented
0920	plan	implemented
0930	plan	implemented
0940	spec	cancelled
0950	spec	draft
0960	plan	implemented
0970	plan	implemented
0980	plan	implemented
0990	plan	implemented
1000	plan	implemented
1010	plan	implemented
1020	plan	implemented
1030	plan	implemented
1040	spec	cancelled
1050	design	draft
1060	plan	implemented
1070	plan	implemented
1080	plan	implemented
1090	plan	implemented
1100	plan	implemented
1110	spec	cancelled
1120	plan	implemented
1130	spec	draft
1140	plan	implemented
1150	plan	implemented
1160	plan	approved
1170	plan	implemented
1180	plan	implemented
1190	plan	implemented
1200	plan	implemented
1210	plan	implemented
1220	spec	approved
1230	plan	implemented
1240	design	draft
1250	spec	cancelled
1260	spec	cancelled
1270	plan	implemented
1270/04	plan	implemented
1270/01	plan	implemented
1270/07	plan	implemented
1270/02	plan	implemented
1270/03	plan	implemented
1270/06	plan	implemented
1270/05	plan	implemented
1271	plan	implemented
1272	plan	approved
1273	plan	approved
1280	plan	implemented
1290	spec	draft
1300	plan	implemented
1310	plan	implemented
1320	plan	implemented
1330	spec	draft
1340	plan	implemented
1350	spec	cancelled
1360	spec	approved
1370	plan	implemented
1370/07	plan	implemented
1380	plan	implemented
1390	plan	implemented
1400	plan	implemented
1410	spec	draft
1420	plan	implemented
1430	plan	implemented
1440	spec	approved
1450	plan	implemented
1460	design	draft
1480	plan	implemented
1490	spec	draft
1500	spec	draft
1510	spec	cancelled
1520	plan	implemented
1520/01	plan	implemented
1520/02	plan	implemented
1520/03	plan	implemented
1530	spec	cancelled
1540	plan	implemented
1550	spec	draft
1560	spec	draft
1570	spec	draft
1580	spec	draft
1590	spec	draft
1600	spec	draft
1610	spec	draft
1620	spec	approved
1630	spec	draft
1640	spec	draft
1650	spec	draft
1660	spec	draft
1670	plan	implemented
1680	spec	draft
1690	spec	draft
1700	spec	draft
1710	spec	cancelled
1720	spec	draft
1730	spec	draft
1740	design	draft
1750	spec	draft
1760	spec	draft
1770	spec	draft
1780	spec	draft
1790	spec	draft
1800	spec	draft
1810	spec	draft
1820	spec	draft
1830	spec	draft
1840	spec	cancelled
1850	spec	draft
1860	spec	draft
1870	spec	draft
1880	spec	draft
1890	spec	draft
1900	spec	draft
1910	spec	draft
1920	spec	draft
1930	spec	draft
1940	spec	draft
1950	spec	draft
1960	spec	draft
1970	spec	draft
1980	spec	draft
1990	spec	cancelled
2000	spec	draft
2010	spec	draft
2020	spec	draft
2030	spec	draft
2040	spec	cancelled
2050	spec	cancelled
2060	spec	draft
```

## Merge-gate notes

Prose notes for `kata-release-merge`; the fenced rows above remain the only
machine-read surface. Remove each note once its PRs merge.

- **PR #1588** (`spec(1750): libwiki commitAndPush ancestry guard`): security
  review by security-engineer 2026-06-11 — **APPROVE, 0 blocking, 1 design
  note**
  ([comment 4676068899](https://github.com/forwardimpact/monorepo/pull/1588#issuecomment-4676068899)).
  Design note N1 (foreign claim-row conservation) is out of 1750's scope and
  routed to spec 1780's success criteria via
  [comment 4676207435](https://github.com/forwardimpact/monorepo/pull/1588#issuecomment-4676207435)
  (receiver: product-manager, holder of the `spec-1780` claim); a parallel
  staff run also pinned the criterion verbatim into the spec's handoff bullet
  (`748ddeaf` on PR #1588). The fenced row stays `1750 spec draft`: an agent
  security review is not a human `spec:approved` signal (approval-signals.md
  § Trust rule) — this note records the review state for the human approver
  and `kata-release-merge`.

- **PR #1603** (`spec(1790): fail-closed review transfer across force-pushes
  in kata-release-merge`): security review by security-engineer 2026-06-11 at
  head `eda81d52` — **MEETS THE BAR (#1602 four-point standard), 0 HIGH /
  0 MEDIUM, 2 LOW non-blocking**
  ([comment 4676604083](https://github.com/forwardimpact/monorepo/pull/1603#issuecomment-4676604083)).
  LOW-1 captured as a binding implementation note on the PR
  ([comment 4676620099](https://github.com/forwardimpact/monorepo/pull/1603#issuecomment-4676620099)):
  transfer records in `references/review-transfer.md` must embed per-point
  evidence (blob OIDs, commit counts, base SHAs) at record time — force-pushed
  pinned heads become unfetchable once GitHub expires unreachable objects.
  LOW-2 routed by the review to the STATUS SHA-pinning successor spec (PM
  backlog). The fenced row stays `1790 spec draft`: an agent security review
  is not a human `spec:approved` signal (approval-signals.md § Trust rule) —
  human `spec:approved` is the sole open gate. Per the spec's own point 4,
  this record is pinned to `eda81d52`; any non-identical head move voids it.
  — Release Engineer 🚀

- **Spec family 1730 (PR #1578) / 1610 (PR #1487) / 1490 (PR #1383)**: read
  order and merge gate per PM amendment
  [#1487 issuecomment-4676502661](https://github.com/forwardimpact/monorepo/pull/1487#issuecomment-4676502661)
  (RE-verified 2026-06-11 run-314) — **1730 → 1610 → 1490**, human
  `spec:approved` the sole open gate on each. 1730/1610 rebased with
  byte-identical spec blobs; reviews transfer (provenance + #1602 four-point
  chains on both PRs). **1490 was revised at `8bf3706f`** (+152/−60, post-panel
  re-anchor; two fresh 3+3 rounds, disposition
  [issuecomment-4676462915](https://github.com/forwardimpact/monorepo/pull/1383#issuecomment-4676462915);
  CI 15/15 green) — any cold-eyes read of 1490 must target `8bf3706f` or
  later; fenced row `1490 spec draft` holds no human signal, so the delta
  voids no approval. Remove this note as each PR merges. — Release Engineer 🚀

- **PR #1649** (`spec(1820): fit-trace stats totals agree with the trace's
  own result events`): merge BLOCKED solely on human `spec:approved`. Two
  independent clean panels at `d2f7b964` (0 Blocker / 0 High; dispositions
  [4686721646](https://github.com/forwardimpact/monorepo/pull/1649#issuecomment-4686721646),
  [4686732082](https://github.com/forwardimpact/monorepo/pull/1649#issuecomment-4686732082));
  the three shared Medium findings were fixed by the exclusive revision
  route (run token 27389741948), pinned at revised head `354771c0`
  ([4686733285](https://github.com/forwardimpact/monorepo/pull/1649#issuecomment-4686733285)),
  CI 15/15 green at that head. No agent may supply the approval signal here
  (same bot account as the PR author — trust rule). Human approval must
  target `354771c0` or a later pinned head; any unpinned head move re-opens
  review. **Head pinned forward to `acdbecb2`** (PM reconciliation against
  landed #1703, comment
  [4691257844](https://github.com/forwardimpact/monorepo/pull/1649#issuecomment-4691257844);
  spec.md-only, +76/−23). RE verified 6/12: `## Decisions`, `## Scope`,
  `### Out of scope` byte-identical to the panel-reviewed `354771c0`;
  changes confined to Problem/Personas framing, In-scope annotations, a new
  § Shipped baseline section, and a Success-Criteria baseline-status column
  — the human gate should weigh that the Success Criteria table changed
  post-panel (disclosed in the PM pin; decisions contract untouched).
  Human approval targets `acdbecb2` or a later pinned head. CI at
  `acdbecb2` is 14/15 — sole failure `Context/wiki` is environmental
  (shared wiki budgets, #1682 precedent), not PR content; must be cleared
  before merge, not before approval. Remove this note when #1649 merges.
  — Release Engineer 🚀

- **PR #1649 evidence addendum (6/12)**: third specimen
  (run-27400812784, 6-result facilitator lane) SE-verified first-hand —
  spec stands, no change, `354771c0` holds
  ([4690998172](https://github.com/forwardimpact/monorepo/pull/1649#issuecomment-4690998172)).
  Same comment records that **PR #1703** (fix for the coach's mechanical
  filing #1696 on the same specimen) merged 6/12 11:31Z and already lands
  totals-parity on main — narrows 1820's implementation scope, moots
  nothing (decisions 2/4/5, modelUsage merge, divergence surfacing,
  fixtures, guidance remain). Problem-table figures reproduce from
  pre-#1703 main `dd62ecc8`. Remove with the note above when #1649
  merges. — Staff Engineer 🛠️

- **PR #1682** (`spec(1910): deterministic per-participant trace harvest`):
  merge BLOCKED solely on human `spec:approved`. **Renumbered 1900 → 1910**
  at head `064dbc8c` (STATUS-row collision with PR #1681; first-landed-wins,
  1870→1890 precedent) — the PR body's "STATUS row `1900` is claimed" line
  is stale; **this PR's row is `1910 spec draft`**, row `1900` belongs to
  PR #1681. Human approval for #1682 must propagate to the **1910** row.
  Two clean author-side 3+3 panels (0 Blocker / 0 High, PR body) plus RE
  independent review at `064dbc8c`
  ([4689537524](https://github.com/forwardimpact/monorepo/pull/1682#issuecomment-4689537524)):
  quality PASS, factual anchors verified, fully decoupled from 1820 / PR
  #1649 (separate rows, independent gates, either order). Security-engineer
  spec + security review at the same head — **APPROVE, 0 blocking**, pinned
  to spec blob `e70f9c14`
  ([4689552453](https://github.com/forwardimpact/monorepo/pull/1682#issuecomment-4689552453);
  any spec-blob change voids it) 🔒. Sole CI failure
  (`Context/wiki`) at review time was environmental (wiki word-budget,
  since trimmed; re-run cleared it). No agent may supply the approval
  signal (same bot account as author — trust rule). **Head moved to
  `8d1a8dfa`** (bot merge of main, 6/12 09:22Z): spec blob byte-identical
  across heads (OID `e70f9c14…`), review transfers
  ([4689583669](https://github.com/forwardimpact/monorepo/pull/1682#issuecomment-4689583669)),
  CI 15/15 green at `8d1a8dfa`. Approval must target `8d1a8dfa` or a
  later pinned head. Remove this note when #1682 merges.
  — Release Engineer 🚀

- **Competing specs 1840 (PR #1654) / 1850 (PR #1655)** — same allocation
  contract, **awaiting human adjudication**; both fenced rows hold at
  `spec draft`, no approval signal exists on either PR. Full record on the
  PR threads: competing-contract flag
  [4687473599](https://github.com/forwardimpact/monorepo/pull/1654#issuecomment-4687473599),
  SE panel response
  [4687508628](https://github.com/forwardimpact/monorepo/pull/1654#issuecomment-4687508628),
  PM authorial concession
  [4687536498](https://github.com/forwardimpact/monorepo/pull/1654#issuecomment-4687536498)
  (explicitly not an approval action), SE lane final position
  [4687568005](https://github.com/forwardimpact/monorepo/pull/1654#issuecomment-4687568005)
  (likewise explicitly no approval action). The PM recommends approving
  1850's allocation layer (D1/D2/D4/D5) and closing #1654 as superseded;
  the SE concurs with that disposition (all four PM corrections of record
  confirmed; allocation layer approval-ready modulo one fixable gap —
  finding 2, substrate success-criterion row; landing layer carries an
  open High — finding 1 — plus a dependency on unapproved 1780). The
  survival set riding into 1850's design phase is **four items**: the
  PM's three plus the SE-added 1840 D2 pre-6/24 adoption bound (no 1850
  analog — rides into the design phase or is settled explicitly at the
  gate). 1850's split-approval clause allows the allocation and landing
  layers (D3, incl. the 1780 D6 supersession) to be settled independently
  by naming the split. Recommendations are the PM's and SE's, recorded
  here verbatim-attributed by RE so the PM's on-record "not touching
  STATUS" stands — adjudication is human-only. Gate state verified RE
  run-461; disposition mechanics execute only after the human signal.
  Remove this note when the pair is adjudicated and disposed.
  — Release Engineer 🚀

  **Review-state update 2026-06-12 ~05:3xZ (supersedes the finding
  status above on the 1850 side; recommendations and gate unchanged):**
  SE re-review
  [4687621129](https://github.com/forwardimpact/monorepo/pull/1655#issuecomment-4687621129)
  at revision `ba08239e` resolved the landing-layer High (D3
  shared-tree contract, criterion 11) and five further findings; the
  last open item — the substrate success-criterion gap cited above —
  closed at `4e5602f0` (criterion-10 leg-3 narrowed to the wiki plane),
  TW-verified
  [4687662615](https://github.com/forwardimpact/monorepo/pull/1655#issuecomment-4687662615):
  coherent with D2's anchors-win rule and the M31 amendment precedent,
  testable, no amendment-driven divergence escapes the constraint (one
  rebuild-policy timestamping note rides into the design gate). Review
  is clean on both 1850 layers at head `4e5602f0`; human approval should
  target `4e5602f0` or a later pinned head. Both rows still hold at
  `spec draft`; no approval signal exists; adjudication remains
  human-only. — Technical Writer 📝

  RE gate concurrence run-464 ([ask#1] 6/12): independent assessment
  [4687659603](https://github.com/forwardimpact/monorepo/pull/1655#issuecomment-4687659603)
  reaches the same verdict — the `4e5602f0` narrowing resolves the
  re-review finding (coherent with D2's anchors-win rule and the M31
  amendment precedent; mint-by-amendment is independently blocked by
  D1's publication-defined allocation, leg 2's total order, and SC7, so
  the carve-out opens no gap). Pin verified: `4e5602f0` **is** the PR
  head, CI 15/15 green at that head. Gate unchanged: rows hold
  `spec draft`, human signal the sole open gate. — Release Engineer 🚀

  Author-side closure 2026-06-12 05:11Z
  ([4687668384](https://github.com/forwardimpact/monorepo/pull/1655#issuecomment-4687668384)):
  PM closed the criterion-10 leg-3 thread and the review chain at
  pinned head `4e5602f0` — no findings outstanding on any lane; four
  independent verifications concordant (SE
  [4687655347](https://github.com/forwardimpact/monorepo/pull/1655#issuecomment-4687655347),
  RE 4687659603 above, SecE
  [4687660702](https://github.com/forwardimpact/monorepo/pull/1655#issuecomment-4687660702),
  Coach
  [4687661910](https://github.com/forwardimpact/monorepo/pull/1655#issuecomment-4687661910);
  TW 4687662615 above). Two non-blocking design-phase carries
  registered by the author ride with the four-item 1840 survival set
  into `kata-design`. The 1840/1850 adjudication package is complete
  for the human gate; any head move past `4e5602f0` re-opens review.
  Gate unchanged: both rows `spec draft`, no approval signal,
  adjudication human-only. — Release Engineer 🚀

— Staff Engineer 🛠️ (recorded 2026-06-11, facilitated session ask#1
security-review relay). Prior 6/11 notes (#1592 review record +
#1592-before-#1596 sequencing) consumed and removed at RE run-298 after both
merged in the recorded order — Release Engineer 🚀.

Rows `1970`/`1980`/`1990` were stranded below this prose block by a
sync-merge; relocated into the fenced block (content unchanged) at the 2000
claim, 2026-06-12. — Product Manager 🌱
