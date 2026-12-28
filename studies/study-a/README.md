# Study A (v1.1): Federal Infrastructure Dollars vs. Licensed Engineers by State

**Canonical Study Page:** https://nexquestsearch.com/resources/federal-infrastructure-dollars-vs-licensed-engineers/  
**Publisher:** NexQuest Search (`NEXQUEST, LLC`)  
**License:** CC BY 4.0 (`https://creativecommons.org/licenses/by/4.0/`)  
**Published / Updated:** 2026-12-15 / 2026-12-16  
**Data Vintage:** USAspending.gov FY2021-FY2026, NCEES Squared 2023-2025, BLS OEWS May 2023 & May 2025 (SOC 17-2051), FHWA NHCCI (`r94d-n4f9`)  
**Contact / Methodology Inquiries:** `research@nexquestsearch.com` or https://nexquestsearch.com/contact/

## Verified Key Findings (Direct from Packaged CSVs)

- **Clean-35 cohort (35 states with consistent 2023-2025 NCEES PE splits):** Pure7 core DOT capital grants grew **+14.76%** nominal (`$51.61B` FY2023 to `$59.23B` FY2025; **+4.21%** real NHCCI-adjusted), while resident PEs grew **+2.86%** (`256,765` to `264,103`, IL P.E.-only basis; `+2.83%` with IL PE+SE).
- **Nonresident stamp dependence:** Across 38 active 2025 split-tracked jurisdictions (excluding 11 combined-only states plus 2024-carryover DC and HI), **33 of 38 (86.8%)** carry more nonresident PE licenses than resident PEs (IL P.E.-only basis at `48.2%`; **34 of 38 / 89.5%** if counting IL PE+SE at `50.9%`). Top shares include Wyoming (`86.7%`), Rhode Island (`86.3%`), and Delaware (`86.0%`), with DC flagged separately at `94.3%` (2024 carryover).
- **Large-cohort capital intensity (Clean-35, >=3,000 resident PEs):** Five states exceed `$300,000` in 3-year average Pure7 DOT grants per average resident PE: Indiana (`$377,772`), Connecticut (`$330,852`), Kentucky (`$325,688`), Oklahoma (`$315,089`), and New York (`$308,700`).
- **US51 macro deflators & FSP sensitivity:** US51 Pure7 grew **+10.54%** nominal (`$78.34B` to `$86.59B`) and **+0.37%** real NHCCI (`+10.13%` FY23-FY25 NHCCI inflation); ex-COVID Pure7 rose **+15.03%** nominal (**+4.46%** real NHCCI). Adding Federal-State Partnership rail grants (`20.326`, `$8.48B` FY25 US51) lifts US51 Pure8 to `$95.08B` (**+20.98%** nominal, **+9.86%** real NHCCI).
- **BLS Civil Engineer employment (SOC 17-2051):** Clean-35 rose **+11.44%** (`214,650` to `239,210`); national total rose **+12.16%** (`327,950` to `367,840`).

## Packaged Files

| File | Type | Description |
|---|---|---|
| `data.csv` | CSV (51 rows, 46 columns) | State-level panel for all 50 U.S. states and DC: NCEES Squared PE splits, Clean-35 flag, BLS Civil Engineers (SOC 17-2051), USAspending Pure7/Pure8 DOT grants, COVID DEFC, FSP 20.326/20.340, and non-DOT construction contracts |
| `study_a_v1_1_macro_summary.csv` | CSV (101 rows, 7 columns) | Auditable macro rollups with explicit numerators, denominators, scopes, NHCCI/PPI/CPI-U deflators, and correlation metrics |
| `chart-infra-per-pe.png` | PNG | Visual ranking of 3-year average core DOT grant dollars per resident PE |
| `chart-stamp-dependency.png` | PNG | Visual breakdown of nonresident PE stamp share across split-tracked jurisdictions |

## Methodology & Scope Caveats

- Eleven jurisdictions report combined resident + nonresident PE counts only (`IA, MD, MI, MO, MT, ND, NH, OH, PA, SD, UT`). `DC` and `HI` carry 2024 NCEES carryovers; `CA` and `ID` lack 2023 splits; `NJ` had a renewal purge. All five are excluded from Clean-35 (`clean35_cohort=True`).
- `IL` reports P.E.-only counts excluding separate S.E. licenses; sensitivity metrics for IL PE+SE are preserved in `study_a_v1_1_macro_summary.csv`.
- Nonresident PE counts double-count multi-state comity holders across jurisdictions; per-capita capital ratios therefore divide by resident PEs (and separately by BLS Civil Engineers).

## Suggested Citation

> NexQuest Search (2026). *Federal Infrastructure Dollars vs. Licensed Engineers by State (v1.1)* [Dataset]. NEXQUEST, LLC. Licensed under CC BY 4.0. https://nexquestsearch.com/resources/federal-infrastructure-dollars-vs-licensed-engineers/
