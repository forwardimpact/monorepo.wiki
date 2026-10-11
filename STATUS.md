# Spec Status

## Format

`{id}<TAB>{phase}<TAB>{status}` where `id` matches
`^\d{4}(/\d{2})?$`. A `/{NN}` suffix references a numbered plan part
(`plan-a-NN.md`) and denotes a per-part sub-row of the master spec; the
master `NNNN` row advances only when every sub-row is `plan implemented`.
Phases: `spec`, `design`, `plan`. Statuses: `draft`, `approved`,
`implemented` (plan only), `cancelled`.

Lifecycle: spec draft → spec approved → design draft → design approved →
plan draft → plan approved → plan implemented. Any row may transition to
`{phase} cancelled` at any point; cancelled is terminal. One row per spec,
updated in place.

**Experiment rows.** A spec-less experiment that ships code carries a separate
four-cell row `exp:{issue}<TAB>{state}<TAB>{pin}<TAB>{plan-ref}` where `id`
matches `exp:\d+` (the experiment issue number — never collides with a
four-digit spec id, for any issue width). States: `registered` (no approval
yet, pin `-`), `approved` (human signal observed, pin is the 40-hex head SHA at
signal time), `cancelled` (FAIL/VOID or retired; pin retained if once approved,
else `-`). `plan-ref` is the `#NNN` of the issue holding the execution plan.
The pin is retained across `approved → cancelled`. See
[approval-signals.md](https://github.com/forwardimpact/monorepo/blob/main/.claude/agents/references/approval-signals.md)
§ Experiment rows for the writers and head-pin rule.

## Merge-gate notes

Per-PR sequencing and gate state live in the **master plan**
([issue #1758](https://github.com/forwardimpact/monorepo/issues/1758), mirrored
at wiki page
[`backlog-master-plan-2026-06-16`](https://github.com/forwardimpact/monorepo/wiki/backlog-master-plan-2026-06-16)).
It carries the full per-PR lifecycle map, ready heads, and read order. Review
provenance — panel dispositions, security verdicts, pinned-head evidence —
lives in each PR's comment thread. The fenced rows below remain the only
machine-read surface; the master plan is kept current in place as PRs land.

Two standing rules `kata-release-merge` enforces, independent of any one PR:

- Every `spec`/`design` row is **human-gated**. An agent review is never a
  `spec:approved` signal (approval-signals.md § Trust rule), and an agent may
  not supply the approval signal on a PR authored by its own bot account.
- Human approval targets the **ready head** the master plan pins for each PR;
  any later head move re-opens review (spec 1790 fail-closed transfer).

## Rows

```
0010	plan	implemented
0020	plan	implemented
0030	plan	implemented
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
1160	plan	implemented
1170	plan	implemented
1180	plan	implemented
1190	plan	implemented
1200	plan	implemented
1210	plan	implemented
1220	plan	implemented
1230	plan	implemented
1240	spec	cancelled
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
1273	plan	implemented
1280	plan	implemented
1290	plan	implemented
1300	plan	implemented
1310	plan	implemented
1320	plan	implemented
1330	plan	implemented
1340	plan	implemented
1350	spec	cancelled
1360	plan	implemented
1370	plan	implemented
1370/07	plan	implemented
1380	plan	implemented
1390	plan	implemented
1400	plan	implemented
1410	plan	implemented
1420	plan	implemented
1430	plan	implemented
1440	plan	implemented
1450	plan	implemented
1460	plan	implemented
1480	plan	implemented
1490	plan	implemented
1500	plan	implemented
1510	spec	cancelled
1520	plan	implemented
1520/01	plan	implemented
1520/02	plan	implemented
1520/03	plan	implemented
1530	spec	cancelled
1540	plan	implemented
1550	plan	implemented
1560	plan	implemented
1570	spec	cancelled
1580	plan	implemented
1590	plan	implemented
1600	plan	implemented
1610	plan	implemented
1620	plan	implemented
1630	plan	implemented
1640	plan	implemented
1650	plan	implemented
1660	design	draft
1670	plan	implemented
1680	plan	implemented
1690	plan	implemented
1700	plan	implemented
1710	spec	cancelled
1720	plan	implemented
1730	plan	implemented
1740	plan	implemented
1750	plan	implemented
1760	plan	implemented
1770	plan	implemented
1780	plan	implemented
1790	plan	implemented
1800	plan	implemented
1810	plan	implemented
1820	plan	implemented
1830	plan	implemented
1840	spec	cancelled
1850	plan	implemented
1860	plan	implemented
1870	spec	draft
1880	plan	implemented
1890	plan	implemented
1900	plan	implemented
1910	plan	implemented
1920	plan	implemented
1930	plan	implemented
1940	plan	implemented
1950	spec	draft
1960	plan	implemented
1970	plan	implemented
1980	plan	implemented
1990	spec	cancelled
2000	plan	implemented
2010	plan	implemented
2020	plan	implemented
2030	plan	implemented
2040	spec	cancelled
2050	spec	cancelled
2060	spec	cancelled
2070	plan	implemented
2080	design	approved
2090	plan	implemented
2100	plan	implemented
2110	plan	implemented
2120	plan	implemented
2130	plan	implemented
2140	plan	implemented
2150	plan	implemented
2160	plan	implemented
2170	plan	implemented
2180	plan	implemented
2190	plan	implemented
2200	plan	implemented
2210	plan	implemented
2220	plan	implemented
2230	plan	implemented
2240	plan	implemented
2250	plan	implemented
2260	plan	implemented
2270	plan	implemented
2280	plan	implemented
2290	plan	implemented
2300	plan	implemented
2310	plan	implemented
2320	plan	implemented
2330	plan	approved
2340	plan	approved
2340/01	plan	implemented
2340/02	plan	implemented
2340/03	plan	implemented
2340/04	plan	implemented
2350	plan	implemented
2360	plan	implemented
2370	plan	approved
2380	design	draft

exp:1351	approved	65befa559ddff10452ddd2688033f657b39c50ad	#1351
2390	plan	approved
2400	plan	approved
2400/01	plan	implemented
2410	design	draft
2420	design	draft
```
