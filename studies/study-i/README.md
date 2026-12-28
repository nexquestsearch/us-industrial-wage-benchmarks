# U.S. Water Infrastructure Funding vs. Environmental & Civil Engineering Workforce

**Canonical Study Page:** https://nexquestsearch.com/resources/us-water-infrastructure-funding-vs-environmental-civil-engineers/  
**Publisher:** NexQuest Search (`NEXQUEST, LLC`)  
**License:** CC BY 4.0 (`https://creativecommons.org/licenses/by/4.0/`)  
**Published:** 2026-12-23  
**Data Vintage:** USAspending.gov EPA SRF & WaterSMART grants (`CFDA 66.458`, `66.468`, `15.507`, FY2021-FY2026; FY2026 partial), BLS QCEW `NAICS 2213` (local gov & private) + `237110` (2023 & 2025), BLS OEWS (May 2023 & May 2025, 5 SOCs), BLS CPI-U (`CUUR0000SA0`), FHWA NHCCI proxy (2021-2025)  
**Contact / Methodology Inquiries:** `research@nexquestsearch.com` or https://nexquestsearch.com/contact/

## Verified Key Findings (Direct from Packaged CSVs)

- **Federal water grant growth (US51 nominal, FY2021 to FY2025):** EPA Clean Water SRF, Drinking Water SRF, and Reclamation WaterSMART grant obligations rose **`+275.52%`** from `$2.82B` in FY2021 to **`$10.60B`** in FY2025 (`FY2026`: `$4.02B` partial/in-progress snapshot excluded from headline growth). Heavy-civil cost sensitivity proxy (FHWA NHCCI, not a water-only deflator): **`+56.63%`** (2021 to 2025). Territory rows (`PR`, `VI`, `GU`) are isolated in `secondary_usd`.
- **State concentration (FY2025):** North Carolina drew **`9.05%`** (`$958.8M`) of US51 obligations, followed by New York (`$913.8M`) and California (`$835.4M`). Across **48** eligible states (`>=1,000` May 2025 BLS Civil Engineers `17-2051`, `EMP_PRSE <= 30%`), FY2025 grants average **`$28,264`** per resident Civil Engineer.
- **Municipal utility ownership (`NAICS 2213`) & construction (`NAICS 237110`):** Local government (`own_code=3`) dominates `NAICS 2213` with **`161,506`** disclosed employees in 2025 (9 suppressed states kept blank) versus `48,164` private (`own_code=5`, 17 suppressed). Private `NAICS 237110` reports **`219,638`** disclosed employees in 2025 (5 suppressed states kept blank).
- **5-SOC workforce & pay (May 2023 baseline to May 2025, CPI-U `+5.70%`):**
  - Environmental Engineers (`17-2081`): emp **`-3.86%`** (`39,880` to `38,340`), real median wage **`+1.24%`** (`$107,110` med, `$162,220` p90).
  - Environmental Eng Techs (`17-3025`): emp **`-11.54%`** (`13,780` to `12,190`), `$59,920` med, `$96,660` p90.
  - Civil Engineers (`17-2051`): emp **`+12.16%`** (`327,950` to `367,840`), `$100,840` med, `$163,220` p90.
  - Water & Wastewater Operators (`51-8031`): emp **`+6.45%`** (`120,710` to `128,490`), real median wage **`+3.45%`** (`$60,020` med, `$91,060` p90).
  - Civil Engineering Techs (`17-3022`): emp **`+7.80%`** (`63,560` to `68,520`), `$64,950` med, `$98,980` p90.

## Packaged Files

| File | Type | Description |
|---|---|---|
| `data.csv` | CSV (51 rows, 36 columns) | State-level panel: FY2021/2025/2026 water grants, QCEW 2213 local/private & 237110, May 2023-2025 BLS OEWS 5 SOCs & `emp_prse_pct`, flags |
| `macro_water_reconciliation.csv` | CSV (16 rows, 19 columns) | FY2021-FY2026 US51 grants, territory isolation, 5-SOC BLS OEWS real wages, CPI-U, FHWA NHCCI proxy, QCEW 3-row summary |
| `chart-water-top10-states.png` | PNG (2400x1350) | Top 10 of 48 eligible states by FY2025 federal water grant obligations |
| `chart-water-grants-fy21-26.png` | PNG (2400x1350) | Multi-year FY2021-FY2026 federal water grant obligations (FY2026 marked partial) |
| `chart-water-pay-spread.png` | PNG (2400x1350) | May 2025 median vs. p90 straight-time wages across 5 water infrastructure SOCs |
| `us-water-infrastructure-funding-vs-environmental-civil-engineers_verification_brief.pdf` | PDF (5 pages) | Editorial Verification Brief with methodology, reconciliation, caveats, and SHA-256 checksums |
| `research_manifest.json` | JSON | Full `nexquest-research-manifest/v2` manifest, metric formulas, caveats, and checksum bindings |
| `reproducible_queries.json` | JSON | Source URLs, snapshot hashes, suppression lists, and high-RSE disclosures |
| `convergence_receipt.json` | JSON | Deterministic two-round audit receipt (`p0_count=0, p1_count=0, p2_count=0`) |
| `novelty_receipt.json` | JSON | Live prior-art check receipt (`verdict=NOVEL`, `prior_art_checked_count=21`) |

## Suggested Citation

> NexQuest Search (2026). *U.S. Water Infrastructure Funding vs. Environmental & Civil Engineering Workforce* [Dataset]. NEXQUEST, LLC. Licensed under CC BY 4.0. https://nexquestsearch.com/resources/us-water-infrastructure-funding-vs-environmental-civil-engineers/
