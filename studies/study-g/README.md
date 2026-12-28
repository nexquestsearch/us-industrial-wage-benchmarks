# U.S. Aerospace & Defense Federal Awards vs. Engineering Workforce

**Canonical Study Page:** https://nexquestsearch.com/resources/aerospace-defense-federal-awards-vs-engineering-workforce/  
**Publisher:** NexQuest Search (`NEXQUEST, LLC`)  
**License:** CC BY 4.0 (`https://creativecommons.org/licenses/by/4.0/`)  
**Published:** 2026-12-23  
**Data Vintage:** USAspending.gov DoD & NASA prime contracts (`NAICS 3364` + `541715`, FY2021-FY2026), BLS QCEW private `NAICS 3364` (2023 & 2025), BLS OEWS (May 2023 & May 2025, 5 SOCs), BLS CPI-U (`CUUR0000SA0`)  
**Contact / Methodology Inquiries:** `research@nexquestsearch.com` or https://nexquestsearch.com/contact/

## Verified Key Findings (Direct from Packaged CSVs)

- **Multi-year contract obligation growth (US51 nominal):** USAspending.gov DoD and NASA prime contract awards (`award_type_codes`: A, B, C, D; `NAICS 3364` + `541715`) grew **`+59.74%`** from `$105.14B` in FY2021 to **`$167.95B`** in FY2025, and **`+68.22%`** to **`$176.87B`** in FY2026. FY2025 all-geography split: DoD `$158.54B`, NASA `$9.44B` (territory and blank rows isolated into `secondary_usd`).
- **State concentration (FY2025):** Texas drew **`27.88%`** (`$46.82B`) of US51 obligations, followed by California (`$16.61B`), Arizona (`$12.42B`), Connecticut (`$11.84B`), and Florida (`$11.67B`). Across **40** eligible states (`>=1,000` May 2025 BLS Industrial Engineers, `EMP_PRSE <= 30%`), FY2025 awards average **`$461,547`** per resident IE.
- **Aerospace plant count (BLS QCEW private `NAICS 3364`):** **`4,749`** establishments in 2025 (up from `4,263` in the 2023 baseline); 8 states carrying `disclosure_code='N'` employment remain blank in `data.csv`.
- **5-SOC workforce & pay (May 2023 to May 2025, CPI-U `+5.70%`):**
  - Machinists (`51-4041`): emp **`-1.26%`** (`290,720` to `287,050`), real median wage **`+9.33%`** (`$58,750` median, `$80,010` p90).
  - Aerospace Engineers (`17-2011`): emp **`+1.58%`** (`66,660` to `67,710`), real median wage **`-2.32%`** (`$134,960` median, `$205,890` p90).
  - Industrial Engineers (`17-2112`): emp **`+9.87%`** (`332,870` to `365,740`).
  - Mechanical Engineers (`17-2141`): emp **`+5.52%`** (`281,290` to `296,810`).
  - Inspectors & Testers (`51-9061`): emp **`+2.18%`** (`584,630` to `597,370`).

## Packaged Files

| File | Type | Description |
|---|---|---|
| `data.csv` | CSV (51 rows, 30 columns) | State-level panel: FY2025-FY2026 awards, QCEW 3364 estabs/emp, May 2023-2025 BLS OEWS 5 SOCs, eligibility & rolling-panel flags |
| `macro_aero_reconciliation.csv` | CSV (13 rows, 19 columns) | FY2021-FY2026 US51 awards, non-US51 isolation, DoD/NASA split, 5-SOC BLS OEWS real wages, CPI-U |
| `chart-aero-top10-states.png` | PNG (2400x1350) | Top 10 eligible states by FY2025 DoD & NASA prime contract awards |
| `chart-aero-awards-fy21-26.png` | PNG (2400x1350) | Multi-year FY2021-FY2026 DoD & NASA prime contract obligations (US51 nominal) |
| `chart-aero-pay-spread.png` | PNG (2400x1350) | May 2025 median vs. p90 straight-time wages across 5 aerospace & defense SOCs |
| `aerospace-defense-federal-awards-vs-engineering-workforce_verification_brief.pdf` | PDF (5 pages) | Editorial Verification Brief with methodology, reconciliation, caveats, and SHA-256 checksums |
| `research_manifest.json` | JSON | Full `nexquest-research-manifest/v2` manifest, metric formulas, caveats, and checksum bindings |
| `reproducible_queries.json` | JSON | Source URLs, snapshot hashes, suppression lists, and high-RSE disclosures |
| `convergence_receipt.json` | JSON | Deterministic two-round audit receipt (`p0_count=0, p1_count=0, p2_count=0`) |
| `novelty_receipt.json` | JSON | Live prior-art check receipt (`verdict=NOVEL`, `prior_art_checked_count=24`) |

## Suggested Citation

> NexQuest Search (2026). *U.S. Aerospace & Defense Federal Awards vs. Engineering Workforce* [Dataset]. NEXQUEST, LLC. Licensed under CC BY 4.0. https://nexquestsearch.com/resources/aerospace-defense-federal-awards-vs-engineering-workforce/
