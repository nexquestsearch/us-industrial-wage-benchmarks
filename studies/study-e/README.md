# U.S. Energy Output, Refining Capacity, and Process Engineering Workforce

**Canonical Study Page:** https://nexquestsearch.com/resources/energy-industrial-process-engineering-workforce-bottlenecks/  
**Publisher:** NexQuest Search (`NEXQUEST, LLC`)  
**License:** CC BY 4.0 (`https://creativecommons.org/licenses/by/4.0/`)  
**Published:** 2026-12-23  
**Data Vintage:** EIA-923 (2023-2025), EIA Refinery Capacity Report (2026, Process `8D0`/`8O0`), EIA SEDS (2024 `TEPRB`/`TEICB`), BLS QCEW private `NAICS 211`, `324`, `325`, `2211` (2023 & 2025), BLS OEWS (May 2023 & May 2025, 5 SOCs), BLS CPI-U (`CUUR0000SA0`)  
**Contact / Methodology Inquiries:** `research@nexquestsearch.com` or https://nexquestsearch.com/contact/

## Verified Key Findings (Direct from Packaged CSVs)

- **Power generation growth vs. engineering base:** EIA-923 U.S. net electricity generation (51/51 jurisdictions) rose **`+5.78%`** from the 2023 baseline to **`4,425,028,526` MWh** in 2025. Private `NAICS 2211` employment (51/51 disclosed) rose **`+4.66%`** to **`421,553`** workers. Across 39 eligible states (`>=1,000` May 2025 BLS Electrical Engineers, `EMP_PRSE <= 30%`), generation averages **`21,068.2` MWh/EE** (`22,262.1` all-51).
- **Gulf Coast refining concentration (2026):** 130 operable U.S. refineries across 40 states hold **`18,160,493` B/CD** of atmospheric crude distillation capacity (`8D0`). Texas (`33.78%`) and Louisiana (`16.55%`) combine for **`50.33%`** of U.S. capacity.
- **Process & energy engineering supply (May 2023 to May 2025, CPI-U `+5.70%`):**
  - Chemical Engineers (`17-2041`): emp **`-0.33%`** (`21,140` to `21,070`), real median wage **`+5.53%`** (`$125,040` median, `$182,880` p90).
  - Petroleum Engineers (`17-2171`, national-only headline): emp **`-11.43%`** (`20,390` to `18,060`), real median wage **`+1.03%`** (`$144,910` median, `$253,200` p90).
  - Electrical Engineers (`17-2071`): emp `+7.18%`, real median wage `+6.71%`.
  - Industrial Engineers (`17-2112`): emp `+9.87%` | Mechanical Engineers (`17-2141`): emp `+5.52%`.
- **Chemical manufacturing (`NAICS 325`):** **`892,429`** employees across 25,804 establishments (51/51 disclosed).

## Packaged Files

| File | Type | Description |
|---|---|---|
| `data.csv` | CSV (51 rows, 43 columns) | State-level panel: EIA-923 MWh, 2026 refinery B/CD & plant counts, 2024 SEDS BBtu, QCEW 211/324/325/2211, May 2023-2025 BLS OEWS 5 SOCs, MWh/EE ratios, flags |
| `macro_energy_reconciliation.csv` | CSV (13 rows, 19 columns) | EIA national totals, 5-SOC BLS OEWS real wages, CPI-U, and QCEW 4-sector reconciliation |
| `chart-refining-capacity-top10.png` | PNG (2400x1350) | Top 10 states by 2026 operable crude distillation capacity (B/CD) |
| `chart-energy-gen-per-ee.png` | PNG (2400x1350) | Top 10 of 39 eligible states by 2025 net generation MWh per Electrical Engineer |
| `chart-process-eng-pay-spread.png` | PNG (2400x1350) | May 2025 median vs. p90 wages across 5 energy & process engineering SOCs |
| `energy-industrial-process-engineering-workforce-bottlenecks_verification_brief.pdf` | PDF (5 pages) | Editorial Verification Brief with methodology, reconciliation, footnotes, and SHA-256 checksums |
| `research_manifest.json` | JSON | Full `nexquest-research-manifest/v2` manifest, metric formulas, caveats, and checksum bindings |
| `reproducible_queries.json` | JSON | Source URLs, pagination checks, archive SHA-256 hashes, and suppression lists |
| `convergence_receipt.json` | JSON | Signed deterministic two-round audit receipt (`p0_count=0, p1_count=0, p2_count=0`) |
| `novelty_receipt.json` | JSON | Live prior-art check receipt (`verdict=NOVEL`, `prior_art_checked_count=29`) |

## Suggested Citation

> NexQuest Search (2026). *U.S. Energy Output, Refining Capacity, and Process Engineering Workforce* [Dataset]. NEXQUEST, LLC. Licensed under CC BY 4.0. https://nexquestsearch.com/resources/energy-industrial-process-engineering-workforce-bottlenecks/
