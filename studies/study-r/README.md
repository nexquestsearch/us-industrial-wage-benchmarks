# U.S. Quality, Inspection & Continuous Improvement Engineering Pay by State

**Canonical Study Page:** https://nexquestsearch.com/resources/us-quality-continuous-improvement-manufacturing-engineering-pay/  
**Publisher:** NexQuest Search (`NEXQUEST, LLC`)  
**License:** CC BY 4.0 (`https://creativecommons.org/licenses/by/4.0/`)  
**Published:** 2026-12-23  
**Data Vintage:** Census M3 / FRED `DGORDER` (2021-Nov 2026, SA), FRED `IPMAN`, BLS QCEW private `NAICS 31-33` (2023 baseline & 2025), BLS OEWS (May 2023 baseline & May 2025, 5 SOCs), BLS CPI-U (`CUUR0000SA0`)  
**Contact / Methodology Inquiries:** `research@nexquestsearch.com` or https://nexquestsearch.com/contact/

## Verified Key Findings (Direct from Packaged CSVs)

- **Durable-goods new orders expanded (2021 to 2025):** Census M3 / FRED `DGORDER` rose **`+20.03%`** from `$259,303.3M/mo` (2021 avg) to **`$311,249.0M/mo`** (2025 avg; `2026` Jan-Nov partial avg `$334,982.5M/mo`, latest `2026-11-01` = `$340,567.0M`). BLS QCEW private `NAICS 31-33` reports **`12,289,168`** disclosed employees across `399,937` establishments (`6` `N`-suppressed states kept blank: `AK, DC, HI, LA, MD, WY`).
- **Quality & CI staffing density (2025, 38 eligible states):** Plants average **`28.25`** manufacturing workers per Industrial Engineer + IE Tech (`17-2112` + `17-3026`) and **`21.05`** manufacturing workers per Inspector (`51-9061`). Highest worker-to-IE/tech ratios: **Arkansas (`77.92`)**, **Nebraska (`73.35`)**, and **Mississippi (`56.64`)**.
- **5-SOC workforce & pay (May 2023 baseline to May 2025, CPI-U `+5.70%`):**
  - Health & Safety Engineers (`17-2111`): emp **`-4.71%`** (`22,510` to `21,450`), real median wage **`+5.07%`** (`$115,160` med, `$171,250` p90).
  - Industrial Engineers (`17-2112`): emp **`+9.87%`** (`$102,440` med, `$159,860` p90).
  - Management Analysts (`13-1111`, all-industry consulting/CI proxy): emp **`+7.18%`** (`$101,860` med, `$171,640` p90).
  - Industrial Engineering Techs (`17-3026`): emp **`+3.49%`** (`$66,120` med, `$99,150` p90).
  - Inspectors & Testers (`51-9061`): emp **`+2.18%`** (`$48,570` med, `$77,860` p90).

## Packaged Files

| File | Type | Description |
|---|---|---|
| `data.csv` | CSV (51 rows, 24 columns) | State-level panel: QCEW 31-33 emp/estabs, May 2023-2025 BLS OEWS 5 SOCs (`soc_17_2112_median_usd`), density ratios, flags |
| `macro_quality_ci_reconciliation.csv` | CSV (13 rows, 18 columns) | FRED DGORDER (2021-2026), IPMAN, 5-SOC BLS OEWS real wages, CPI-U |
| `chart-mfg-workers-per-ie-tech.png` | PNG (2400x1350) | Top 10 of 38 eligible states by manufacturing workers per IE + IE Tech |
| `chart-dgorder-2021-2026.png` | PNG (2400x1350) | Census M3 / FRED DGORDER durable goods new orders (2021-2026 partial) |
| `chart-quality-ci-pay-spread.png` | PNG (2400x1350) | May 2025 median vs. p90 straight-time wages across 5 quality, CI & EHS SOCs |
| `us-quality-continuous-improvement-manufacturing-engineering-pay_verification_brief.pdf` | PDF (5 pages) | Editorial Verification Brief with methodology, reconciliation, caveats, and SHA-256 checksums |
| `research_manifest.json` | JSON | Full `nexquest-research-manifest/v2` manifest, metric formulas, caveats, and checksum bindings |
| `reproducible_queries.json` | JSON | Source URLs, snapshot hashes, suppression lists, and high-RSE disclosures |
| `convergence_receipt.json` | JSON | Deterministic two-round audit receipt (`p0_count=0, p1_count=0, p2_count=0`) |
| `novelty_receipt.json` | JSON | Live prior-art check receipt (`verdict=NOVEL`, `prior_art_checked_count=36`) |

## Suggested Citation

> NexQuest Search (2026). *U.S. Quality, Inspection & Continuous Improvement Engineering Pay by State* [Dataset]. NEXQUEST, LLC. Licensed under CC BY 4.0. https://nexquestsearch.com/resources/us-quality-continuous-improvement-manufacturing-engineering-pay/
