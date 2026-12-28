META TITLE: Oilfield Services & Upstream Workforce | NexQuest
META DESCRIPTION: 2025 BLS QCEW NAICS 211, 213111, and 213112 joined with EIA crude output, May 2023-2025 OEWS upstream wages, and FRED WTI and Henry Hub prices.
H1: U.S. Oilfield Services & Upstream Petroleum Workforce vs. Production
DEK: Between the 2023 baseline and 2025, U.S. crude oil field production rose +5.32% to 4,986,606 thousand barrels. Over the May 2023-May 2025 window, Petroleum Engineers (SOC 17-2171) contracted -11.43%. Over the same May 2023-May 2025 window, Rotary Drill Operators (SOC 47-5012) expanded +3.45%. Meanwhile, WTI spot crude averaged -15.71% lower in 2025 before rebounding in 2026.

## Executive Findings

Commercial disclosure: NexQuest is a commercial direct-hire recruiting firm serving Construction, Engineering, Manufacturing, and Energy employers. This research report is compiled strictly from public government and national research-lab records under a CC BY 4.0 open-data license with full state-level CSV exports and reproducible query logs.

Upstream oil and gas operators have lifted domestic output through longer laterals, multi-well pad efficiency, and basin consolidation rather than linear engineering hiring. NexQuest joined [EIA annual crude production](https://www.eia.gov/dnav/pet/pet_crd_crpdn_adc_mbbl_a.htm) with [BLS QCEW](https://www.bls.gov/cew/) 2023-2025 baseline private-sector state records for NAICS 211 (Oil and Gas Extraction), NAICS 213111 (Drilling Oil and Gas Wells), and NAICS 213112 (Support Activities for Oil and Gas Operations), [May 2023-May 2025 BLS OEWS](https://www.bls.gov/oes/) all-industry wages across five upstream SOCs, [BLS CPI-U](https://www.bls.gov/cpi/) (`CUUR0000SA0`), and Federal Reserve spot series [WTI (`DCOILWTICO`)](https://fred.stlouisfed.org/series/DCOILWTICO) and [Henry Hub (`DHHNGSP`)](https://fred.stlouisfed.org/series/DHHNGSP).

- **Production vs. commodity prices (2023-2025 baseline):** U.S. crude oil field production (incl. Federal Offshore) rose +5.32% from 4,734,700 thousand barrels (2023 baseline) to 4,986,606 thousand barrels (2025). Top onshore states are Texas (2,102,613), New Mexico (804,950), and North Dakota (427,561). WTI spot crude averaged -15.71% lower from $77.58 (2023 baseline) to $65.39 (2025), then rebounded to $86.98 in 2026 (latest `2026-12-22`: `$86.64`). Henry Hub natural gas averaged +38.78% higher from $2.53 (2023 baseline) to $3.52 (2025; 2026 avg `$3.38`).
- **Subsurface contraction vs. rig-floor additions (May 2023-May 2025):** Petroleum Engineers (SOC 17-2171) contracted -11.43% (20,390 to 18,060). Service Unit Operators (SOC 47-5013) contracted -6.52% (46,150 to 43,140). Geoscientists (SOC 19-2042) contracted -4.67% (24,620 to 23,470). Roustabouts (SOC 47-5071) expanded +2.60% (43,830 to 44,970). Rotary Drill Operators (SOC 47-5012) expanded +3.45% (12,180 to 12,600).
- **Real median base pay split (May 2023-May 2025).** BLS CPI-U inflation averaged `+5.70%` over the window. Geoscientists led real median pay growth at +4.15% ($92,580 to $101,920 nominal). Rotary Drill Operators gained +3.98% real ($61,770 to $67,890 nominal). Petroleum Engineers gained +1.03% real ($135,690 to $144,910 nominal; p90 `$253,200`). Roustabouts posted -4.13% real ($46,340 to $46,960 nominal).
- **2025 BLS QCEW upstream employer footprint:** Disclosed Oilfield Support employment (NAICS 213112) totals 213,043 across 13,638 establishments (36 disclosed states). Disclosed Oil & Gas Extraction (NAICS 211) totals 116,052 employees across 6,113 establishments. Disclosed Drilling (NAICS 213111) totals 37,464 employees across 2,015 establishments.

## Why Subsurface Pay Held Firm During Basin Consolidation

Even with fewer Petroleum Engineers and Geoscientists nationwide, straight-time medians outpaced inflation in both roles. Mergers across the Permian, Delaware, and Bakken basins retire duplicate overhead while concentrating scarce reservoir, completions, and geoscience expertise inside larger operators that command higher base bands and long-term incentives.

## Methodology, Suppression, and Commercial Disclosure

Commercial disclosure: NexQuest is a commercial direct-hire recruiting firm serving Construction, Engineering, Manufacturing, and Energy employers. This research report is compiled strictly from public government and national research-lab records under a CC BY 4.0 open-data license with full state-level CSV exports and reproducible query logs.

- **All-industry OEWS scope:** BLS OEWS SOC 17-2171, 19-2042, 47-5013, 47-5012, and 47-5071 report all-industry employment and straight-time base pay across every employer sector. Rig day-rate bonuses, per diem, and overtime are excluded.
- **EIA Federal Offshore scope:** U.S. total crude oil field production includes Federal Offshore Gulf and Pacific output. State rows in `data.csv` reflect onshore production only.
- **Texas concentration disclosure:** Texas accounts for 51.04% of disclosed 2025 NAICS 213112 oilfield support employment. Texas also accounts for 49.21% of 2025 EIA onshore state crude oil production, so U.S. onshore trends heavily reflect Permian activity.
- **QCEW suppression handling:** In 2025, 12 states are suppressed `'N'` in NAICS 211, 15 in NAICS 213111, and 11 in NAICS 213112. All suppressed and absent cells stay blank in `data.csv` (never `0`).
- **CPI-U missing month & observational scope:** Raw BLS CPI-U `2025 M10` is `'-'`; real deflation pairs May 2023 (`304.127`) with May 2025 (`321.465`). Ratios report statistical association rather than causal proof of rig-scheduling delays or basin decline rates.

## Hiring Context for E&P Operators & Oilfield Services Employers

Upstream E&P operators, drilling contractors, and completions service providers can benchmark basin-level crude output against contracting subsurface supply before opening senior reservoir, drilling, or completions searches. Employers can [share a hiring brief -> /contact/] or engage specialized [petroleum engineering recruiters -> /petroleum-engineering-recruiters/], [energy recruiters -> /energy-recruiters/], [chemical engineering recruiters -> /chemical-engineering-recruiters/], or [process engineer recruiters -> /process-engineer-recruiters/] for permanent direct-hire searches.

## FAQ

**Did U.S. crude oil production rise while Petroleum Engineer headcount declined?**
Yes. EIA U.S. crude oil field production rose +5.32% from the 2023 baseline to 4,986,606 thousand barrels in 2025. Over the May 2023-May 2025 window, national Petroleum Engineer employment fell -11.43%.

**Why do state crude oil rows in data.csv sum below the U.S. total?**
EIA's U.S. total includes Federal Offshore Gulf and Pacific production alongside onshore state volumes. State rows in `data.csv` reflect onshore production only.

**Do BLS OEWS oilfield wages include rig per diem or overtime?**
No. BLS OEWS reports straight-time base pay only and excludes overtime, shift differentials, rotation per diem, and rig completion bonuses.

WORD COUNT: 825
NOTES: Generated deterministically from research_manifest.json (nexquest-research-manifest/v2) pinned at 2026-12-24T00:54:24Z.
