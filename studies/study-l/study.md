META TITLE: Nuclear & Mining Engineering Workforce | NexQuest
META DESCRIPTION: 2025 BLS QCEW NAICS 212 and 221113 joined with EIA nuclear generation, May 2023-2025 OEWS engineering wages, and FRED IPMINE across 51 jurisdictions.
H1: U.S. Nuclear Power & Critical-Minerals Mining Engineering Workforce
DEK: Between May 2023 and May 2025, national Nuclear Engineer employment (SOC 17-2161) jumped +20.22%. Over the same May 2023-May 2025 baseline window, Nuclear Power Reactor Operators (SOC 51-8011) fell -10.59%. Mining and Geological Engineers (SOC 17-2151) fell -13.64%. Meanwhile, U.S. nuclear net generation rose +1.35% over the 2023-2025 baseline. Over the same window, FRED `IPMINE` averaged +0.76% higher.

## Executive Findings

Commercial disclosure: NexQuest is a commercial direct-hire recruiting firm serving Construction, Engineering, Manufacturing, and Energy employers. This research report is compiled strictly from public government and national research-lab records under a CC BY 4.0 open-data license with full state-level CSV exports and reproducible query logs.

Grid baseload reliability, small modular reactor (SMR) programs, and domestic critical-minerals supply chains depend on compact, highly specialized workforces that federal agencies disclose unevenly. NexQuest joined [BLS QCEW](https://www.bls.gov/cew/) 2023-2025 baseline private-sector state records for NAICS 212 (Mining except Oil and Gas) and NAICS 221113 (Nuclear Electric Power Generation) with [EIA operational generation data](https://www.eia.gov/electricity/data.php), [May 2023-May 2025 BLS OEWS](https://www.bls.gov/oes/) employment and wages across five core SOCs, [BLS CPI-U](https://www.bls.gov/cpi/) (`CUUR0000SA0`), and Federal Reserve [FRED IPMINE](https://fred.stlouisfed.org/series/IPMINE).

- **Nuclear generation and establishment growth (2023-2025 baseline):** U.S. nuclear net generation across 28 states grew +1.35% from 774,873.2 thousand MWh (2023 baseline) to 785,304.4 thousand MWh (2025). Top states include Illinois (97,670.3), Pennsylvania (75,049.2), and South Carolina (56,670.5). Private NAICS 221113 establishments expanded +9.66% from 176 to 193.
- **Mining production vs. headcount (2023-2025 baseline):** Federal Reserve `IPMINE` rose +0.76% from 104.70 (2023 baseline avg) to 105.50 (2025 avg) and reached 109.15 in 2026-11-01. Disclosed NAICS 212 private employment moved -0.21% across 44 disclosed states (total 185,613 workers across 7,352 establishments). Largest disclosed mining states are Arizona (14,701), Texas (13,860), and West Virginia (13,823).
- **Divergence between nuclear design roles and operations/mining (May 2023-May 2025):** Nuclear Engineers (SOC 17-2161) jumped +20.22% (12,710 to 15,280). Nuclear Technicians (SOC 19-4051) jumped +19.81% (5,400 to 6,470). Mechanical Engineers (SOC 17-2141) grew +5.52% (281,290 to 296,810). Nuclear Power Reactor Operators (SOC 51-8011) fell -10.59% (5,760 to 5,150). Mining and Geological Engineers (SOC 17-2151) fell -13.64% (7,040 to 6,080).
- **Real median wage changes (May 2023-May 2025).** BLS CPI-U inflation averaged `+5.70%` over the window. Nuclear Technicians posted +2.51% real median change ($101,740 to $110,240 nominal). Nuclear Engineers posted +1.02% real ($125,460 to $133,970 nominal). Mining and Geological Engineers posted -0.15% real ($100,640 to $106,220 nominal). Nuclear Power Reactor Operators posted -3.40% real ($120,350 to $122,890 nominal).

## Why Federal Suppression Is Unusually Steep in Nuclear and Mining

Unlike broad manufacturing sectors, commercial nuclear fleets are concentrated inside a small number of regulated utilities. As a result, 25 of 28 nuclear-power jurisdictions carry `disclosure_code='N'` in 2025 BLS QCEW NAICS 221113, leaving only MD, PA, SC with disclosed employment (`6,745` combined employees). State-level OEWS records are similarly sparse: Reactor Operators appear in only 5 of 51 jurisdictions, Nuclear Technicians in 13, Nuclear Engineers in 19, and Mining & Geological Engineers in 26. Treating suppressed federal cells as zero would wildly distort staffing ratios; this report leaves every suppressed cell blank in `data.csv` and flags sampling error explicitly.

## Methodology, Suppression, and Commercial Disclosure

Commercial disclosure: NexQuest is a commercial direct-hire recruiting firm serving Construction, Engineering, Manufacturing, and Energy employers. This research report is compiled strictly from public government and national research-lab records under a CC BY 4.0 open-data license with full state-level CSV exports and reproducible query logs.

- **QCEW NAICS 212 suppression:** District of Columbia has no row in 2025 NAICS 212. Six states (DE, HI, LA, ME, RI, VT) carry `disclosure_code='N'` and remain blank in `data.csv`.
- **OEWS `EMP_PRSE` > 30.0 flags:** Ohio (`32.6`), Tennessee (`33.9`), and Texas (`45.2`) exceed `30.0` for Nuclear Engineers (17-2161). Massachusetts (`47.8`) exceeds `30.0` for Nuclear Technicians (19-4051). Nine states exceed `30.0` for Mining & Geological Engineers (17-2151).
- **CPI-U missing month:** Observation `2025 M10` is `'-'` in the raw BLS `CUUR0000SA0` JSON response. Real-wage deflation pairs May 2023 (`304.127`) with May 2025 (`321.465`).
- **Observational scope:** Cross-record totals report statistical association across public federal datasets rather than causal proof of licensing delays or mine-development bottlenecks.

## Hiring Context for Nuclear, Power Generation & Mining Employers

Regulated nuclear utilities, SMR developers, EPC firms, and hard-rock mining operators compete in thin, geographically concentrated candidate pools where base wages alone rarely win scarce licensed personnel. Employers can [share a hiring brief -> /contact/] or engage specialized [energy recruiters -> /energy-recruiters/], [chemical engineering recruiters -> /chemical-engineering-recruiters/], [electrical engineering recruiters -> /electrical-engineering-recruiters/], or [process engineer recruiters -> /process-engineer-recruiters/] for permanent direct-hire searches.

## FAQ

**Why are 25 of 28 nuclear-power states suppressed in 2025 BLS QCEW NAICS 221113?**
BLS applies `disclosure_code='N'` whenever too few employers operate in a state cell to protect confidentiality. In 2025 NAICS 221113, only MD, PA, SC disclose employment and wages. Suppressed cells stay blank in `data.csv` (never replaced with `0`).

**Did U.S. nuclear generation expand alongside Nuclear Engineer hiring?**
Yes. Across 28 nuclear-generating states, EIA net generation rose +1.35% from 774,873.2 thousand MWh (2023 baseline) to 785,304.4 thousand MWh (2025). Over the May 2023-May 2025 window, national Nuclear Engineer employment rose +20.22%.

**What does FRED IPMINE measure relative to NAICS 212 mining employment?**
FRED `IPMINE` is a seasonally adjusted Federal Reserve index covering overall U.S. mining output (oil, gas, coal, metals, and nonmetallic minerals). It averaged 104.70 in the 2023 baseline, 105.50 in 2025, and 109.15 in 2026-11-01.

WORD COUNT: 832
NOTES: Generated deterministically from research_manifest.json (nexquest-research-manifest/v2) pinned at 2026-12-24T00:41:46Z.
