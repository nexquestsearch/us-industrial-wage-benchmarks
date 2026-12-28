# U.S. Semiconductor Production vs. Cleanroom & Electronics Engineering Workforce

**Canonical Study Page:** https://nexquestsearch.com/resources/us-semiconductor-fab-capex-vs-cleanroom-engineering-workforce/  
**Publisher:** NexQuest Search (`NEXQUEST, LLC`)  
**License:** CC BY 4.0 (`https://creativecommons.org/licenses/by/4.0/`)  
**Published:** 2026-12-23  
**Data Vintage:** FRED `IPG3344S` (2021-Nov 2026, SA), Census C30 / FRED `TLMFGCONS` context, BLS QCEW private `NAICS 3344` & `334413` (2023 baseline & 2025), BLS OEWS (May 2023 baseline & May 2025, 6 SOCs), BLS CPI-U (`CUUR0000SA0`)  
**Contact / Methodology Inquiries:** `research@nexquestsearch.com` or https://nexquestsearch.com/contact/

## Verified Key Findings (Direct from Packaged CSVs)

- **Output surged while total NAICS 3344 headcount eased:** FRED `IPG3344S` semiconductor & electronic component industrial production climbed **`+28.11%`** from 2021 (`92.29`) to 2025 (`118.23`), with the 2026 Jan-Nov partial average at `128.68`. Over 2023 to 2025, BLS QCEW private `NAICS 3344` reports **`382,590`** disclosed employees (**`-3.09%`**, `7,120` establishments; 5 `N`-suppressed states kept blank). Narrow `NAICS 334413` reports `190,941` disclosed employees across `2,532` establishments (19 `N`-suppressed). Census C30 `TLMFGCONS` (all-sector manufacturing construction context) grew **`+162.81%`** (2021 to 2025).
- **State concentration (2025):** California holds **`22.26%`** (`85,161`) of disclosed `NAICS 3344` employment, ahead of Texas (`50,335`), Oregon (`28,338`), Arizona (`23,135`), and Florida (`17,482`) across **38** eligible states (`>=1,000` May 2025 BLS Electrical Engineers `17-2071`, disclosed `3344`).
- **6-SOC workforce & pay (May 2023 baseline to May 2025, CPI-U `+5.70%`):**
  - Semiconductor Processing Techs (`51-9141`, national-only headline): emp **`+18.94%`** (`26,450` to `31,460`), real median wage **`+6.12%`** (`$51,430` med, `$82,540` p90).
  - Materials Engineers (`17-2131`): emp **`-7.55%`** (`24,630` to `22,770`), `$112,860` med, `$175,720` p90.
  - Electrical/Electronic Techs (`17-3023`): emp **`-2.35%`** (`97,420` to `95,130`), `$78,190` med, `$115,700` p90.
  - Chemical Engineers (`17-2041`): emp **`-0.33%`** (`21,140` to `21,070`), `$125,040` med, `$182,880` p90.
  - Electronics Engineers (`17-2072`): emp **`+0.51%`** (`96,410` to `96,900`), **`$130,220`** med, `$206,960` p90.
  - Electrical Engineers (`17-2071`): emp **`+7.18%`** (`185,430` to `198,750`), `$120,630` med, `$184,300` p90.

## Packaged Files

| File | Type | Description |
|---|---|---|
| `data.csv` | CSV (51 rows, 30 columns) | State-level panel: QCEW 3344 & 334413 estabs/emp, May 2023-2025 BLS OEWS 6 SOCs & `emp_prse_pct`, flags |
| `macro_semi_reconciliation.csv` | CSV (17 rows, 18 columns) | FRED IPG3344S (2021-2026), IPG334S & TLMFGCONS context, QCEW 3344/334413, 6-SOC BLS OEWS real wages, CPI-U |
| `chart-semi-top10-states.png` | PNG (2400x1350) | Top 10 of 38 eligible states by 2025 private NAICS 3344 employment |
| `chart-semi-output-vs-mfg-capex.png` | PNG (2400x1350) | FRED IPG3344S semiconductor industrial production index (2021-2026 partial) |
| `chart-semi-pay-spread.png` | PNG (2400x1350) | May 2025 median vs. p90 straight-time wages across 6 fab & cleanroom SOCs |
| `us-semiconductor-fab-capex-vs-cleanroom-engineering-workforce_verification_brief.pdf` | PDF (5 pages) | Editorial Verification Brief with methodology, reconciliation, caveats, and SHA-256 checksums |
| `research_manifest.json` | JSON | Full `nexquest-research-manifest/v2` manifest, metric formulas, caveats, and checksum bindings |
| `reproducible_queries.json` | JSON | Source URLs, snapshot hashes, suppression lists, and high-RSE disclosures |
| `convergence_receipt.json` | JSON | Deterministic two-round audit receipt (`p0_count=0, p1_count=0, p2_count=0`) |
| `novelty_receipt.json` | JSON | Live prior-art check receipt (`verdict=NOVEL`, `prior_art_checked_count=27`) |

## Suggested Citation

> NexQuest Search (2026). *U.S. Semiconductor Production vs. Cleanroom & Electronics Engineering Workforce* [Dataset]. NEXQUEST, LLC. Licensed under CC BY 4.0. https://nexquestsearch.com/resources/us-semiconductor-fab-capex-vs-cleanroom-engineering-workforce/
