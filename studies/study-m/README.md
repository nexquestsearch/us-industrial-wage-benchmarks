# U.S. Automotive Parts & Plastics Output vs. Engineering & Molding Workforce

**Canonical Study Page:** https://nexquestsearch.com/resources/us-automotive-ev-plastics-manufacturing-workforce/  
**Publisher:** NexQuest Search (`NEXQUEST, LLC`)  
**License:** CC BY 4.0 (`https://creativecommons.org/licenses/by/4.0/`)  
**Published:** 2026-12-23  
**Data Vintage:** FRED `IPG3361T3S` (2021-Nov 2026, SA), BLS QCEW private `NAICS 3361`, `3363` & `3261` (2023 baseline & 2025), BLS OEWS (May 2023 baseline & May 2025, 5 SOCs), BLS CPI-U (`CUUR0000SA0`)  
**Contact / Methodology Inquiries:** `research@nexquestsearch.com` or https://nexquestsearch.com/contact/

## Verified Key Findings (Direct from Packaged CSVs)

- **Output and plant payrolls cooled together (2023 baseline to 2025):** FRED `IPG3361T3S` motor vehicle & parts industrial production moved **`-7.72%`** from the 2023 baseline peak (`105.31`) to `97.18` in 2025 (`2026` Jan-Nov partial avg `99.63`, latest `2026-11-01` = `100.66`). BLS QCEW private `NAICS 3363` (parts) reports **`521,135`** disclosed employees (**`-6.87%`**, `6,414` estabs; 3 `N`-suppressed states kept blank). Private `NAICS 3261` (plastics) reports `569,516` disclosed employees (**`-4.49%`**, `12,341` estabs; 8 `N`-suppressed). Assembly (`NAICS 3361`) reports `272,769` disclosed employees (`938` estabs; 20 `N`-suppressed).
- **Midwest concentration (2025):** Michigan holds **`21.39%`** (`111,465`) of disclosed `NAICS 3363` employment, ahead of Ohio (`62,025`), Indiana (`52,146`), Tennessee (`38,791`), and Kentucky (`32,261`) across **40** eligible states (`>=1,000` May 2025 BLS IEs `17-2112`, disclosed `3363`).
- **5-SOC workforce & pay (May 2023 baseline to May 2025, CPI-U `+5.70%`):**
  - Molding & Casting Ops (`51-4072`): emp **`-5.35%`** (`158,980` to `150,470`), real median wage **`+7.94%`** (`$44,350` med, `$61,600` p90).
  - Machine Tool Setters (`51-4081`): emp `-2.50%`, real median wage **`+7.30%`** (`$47,180` med, `$74,450` p90).
  - Industrial Engineers (`17-2112`): emp **`+9.87%`** (`$102,440` med, `$159,860` p90).
  - Mechanical Engineers (`17-2141`): emp **`+5.52%`** (`$104,110` med, `$164,340` p90).
  - Chemical Engineers (`17-2041`): emp **`-0.33%`** (`$125,040` med, `$182,880` p90).

## Packaged Files

| File | Type | Description |
|---|---|---|
| `data.csv` | CSV (51 rows, 32 columns) | State-level panel: QCEW 3361/3363/3261 estabs/emp, May 2023-2025 BLS OEWS 5 SOCs & `emp_prse_pct`, flags |
| `macro_auto_plastics_reconciliation.csv` | CSV (15 rows, 18 columns) | FRED IPG3361T3S (2021-2026), QCEW 3361/3363/3261 totals, 5-SOC BLS OEWS real wages, CPI-U |
| `chart-auto-parts-top10-states.png` | PNG (2400x1350) | Top 10 of 40 eligible states by 2025 private NAICS 3363 employment |
| `chart-auto-ipg-2021-2026.png` | PNG (2400x1350) | FRED IPG3361T3S motor vehicles & parts industrial production (2021-2026 partial) |
| `chart-auto-plastics-pay-spread.png` | PNG (2400x1350) | May 2025 median vs. p90 straight-time wages across 5 auto & plastics SOCs |
| `us-automotive-ev-plastics-manufacturing-workforce_verification_brief.pdf` | PDF (5 pages) | Editorial Verification Brief with methodology, reconciliation, caveats, and SHA-256 checksums |
| `research_manifest.json` | JSON | Full `nexquest-research-manifest/v2` manifest, metric formulas, caveats, and checksum bindings |
| `reproducible_queries.json` | JSON | Source URLs, snapshot hashes, suppression lists, and high-RSE disclosures |
| `convergence_receipt.json` | JSON | Deterministic two-round audit receipt (`p0_count=0, p1_count=0, p2_count=0`) |
| `novelty_receipt.json` | JSON | Live prior-art check receipt (`verdict=NOVEL`, `prior_art_checked_count=24`) |

## Suggested Citation

> NexQuest Search (2026). *U.S. Automotive Parts & Plastics Output vs. Engineering & Molding Workforce* [Dataset]. NEXQUEST, LLC. Licensed under CC BY 4.0. https://nexquestsearch.com/resources/us-automotive-ev-plastics-manufacturing-workforce/
