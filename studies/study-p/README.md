# U.S. Utility-Scale Solar & Wind Generation vs. Renewable Workforce

**Canonical Study Page:** https://nexquestsearch.com/resources/us-renewable-solar-wind-workforce-vs-clean-generation/  
**Publisher:** NexQuest Search (`NEXQUEST, LLC`)  
**License:** CC BY 4.0 (`https://creativecommons.org/licenses/by/4.0/`)  
**Published:** 2026-12-23  
**Data Vintage:** EIA-923 annual operational data (`WND`, `SUN`, `HYC`, `ALL`; 2023 baseline & 2025, 51/51 states), BLS QCEW private `NAICS 221114` & `221115` (2023 baseline & 2025), BLS OEWS (May 2023 baseline & May 2025, 5 SOCs), BLS CPI-U (`CUUR0000SA0`)  
**Contact / Methodology Inquiries:** `research@nexquestsearch.com` or https://nexquestsearch.com/contact/

## Verified Key Findings (Direct from Packaged CSVs)

- **Solar outpaced wind nearly ninefold (2023 baseline to 2025, EIA-923 US51):** Utility-scale solar (`SUN`) surged **`+81.42%`** (`165.5M` to `300.3M` MWh), while wind (`WND`) rose **`+9.60%`** (`421.1M` to `461.6M` MWh). Combined wind and solar reached **`17.22%`** of total US51 net electricity generation in 2025 (`51/51` complete `sector 99` operational data).
- **State generation leaders (2025):** Texas produced **`25.75%`** of all US51 wind and solar output (`196,194,090` MWh; `32.65%` of state grid), followed by California (`34.12%`), Iowa (`60.21%`), Oklahoma (`42.26%`), Illinois (`16.57%`), Kansas (`47.84%`), and New Mexico (`52.37%`) across **39** eligible states (`>=1,000` May 2025 BLS Electrical Engineers `17-2071`, `EMP_PRSE <= 30`).
- **5-SOC workforce & pay (May 2023 baseline to May 2025, CPI-U `+5.70%`):**
  - Solar PV Installers (`47-2231`, national-only headline): emp **`+27.91%`** (`24,510` to `31,350`), real median wage **`+3.02%`** (`$53,140` med, `$79,970` p90).
  - Wind Turbine Techs (`49-9081`, national-only headline): emp **`+1.84%`** (`9,800` to `9,980`), real median wage **`-1.79%`** (`$64,120` med, `$92,460` p90).
  - Construction Managers (`11-9021`): emp **`+15.54%`** (`$114,990` med, `$189,440` p90).
  - Electrical Engineers (`17-2071`): emp **`+7.18%`** (`$120,630` med, `$184,300` p90).
  - Mechanical Engineers (`17-2141`): emp **`+5.52%`** (`$104,110` med, `$164,340` p90).
- **Utility-scale power-plant employers (BLS QCEW private, 2025):** `NAICS 221114` (solar) reports **`16,640`** disclosed employees (`2,681` estabs; 9 `N`-suppressed states kept blank). `NAICS 221115` (wind) reports **`13,296`** disclosed employees (`822` estabs; 15 `N`-suppressed states kept blank; Texas alone holds `7,481`).

## Packaged Files

| File | Type | Description |
|---|---|---|
| `data.csv` | CSV (51 rows, 32 columns) | State-level panel: EIA-923 WND/SUN/HYC/ALL MWh & grid share %, QCEW 221114/221115, May 2023-2025 BLS OEWS 5 SOCs & `emp_prse_pct`, flags |
| `macro_renewables_reconciliation.csv` | CSV (13 rows, 19 columns) | EIA-923 US51 fuel mix, QCEW 221114/221115 totals, 5-SOC BLS OEWS real wages, CPI-U |
| `chart-wind-solar-top10-states.png` | PNG (2400x1350) | Top 10 of 39 eligible states by 2025 wind + utility-scale solar net generation (MWh & % state grid) |
| `chart-clean-gen-fuel-growth.png` | PNG (2400x1350) | U.S. utility-scale solar, wind & hydro generation (2023 baseline vs. 2025, MWh) |
| `chart-renewables-pay-spread.png` | PNG (2400x1350) | May 2025 median vs. p90 straight-time wages across 5 clean-energy SOCs |
| `us-renewable-solar-wind-workforce-vs-clean-generation_verification_brief.pdf` | PDF (5 pages) | Editorial Verification Brief with methodology, reconciliation, caveats, and SHA-256 checksums |
| `research_manifest.json` | JSON | Full `nexquest-research-manifest/v2` manifest, metric formulas, caveats, and checksum bindings |
| `reproducible_queries.json` | JSON | Source URLs, snapshot hashes, suppression lists, and high-RSE disclosures |
| `convergence_receipt.json` | JSON | Deterministic two-round audit receipt (`p0_count=0, p1_count=0, p2_count=0`) |
| `novelty_receipt.json` | JSON | Live prior-art check receipt (`verdict=NOVEL`, `prior_art_checked_count=12`) |

## Suggested Citation

> NexQuest Search (2026). *U.S. Utility-Scale Solar & Wind Generation vs. Renewable Workforce* [Dataset]. NEXQUEST, LLC. Licensed under CC BY 4.0. https://nexquestsearch.com/resources/us-renewable-solar-wind-workforce-vs-clean-generation/
