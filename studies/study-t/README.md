# U.S. 50-State Industrial & Technical Workforce Pressure Index

**Canonical Study Page:** https://nexquestsearch.com/resources/us-industrial-technical-workforce-outlook-50-state-index/  
**Publisher:** NexQuest Search (`NEXQUEST, LLC`)  
**License:** CC BY 4.0 (`https://creativecommons.org/licenses/by/4.0/`)  
**Published:** 2026-12-23  
**Data Vintage:** 2025 Verified Public-Record Synthesis across BLS OEWS/QCEW, EIA-923, USAspending.gov, and BEA SAGDP (Studies C, E, G, H, I, J, P, S)  
**Contact / Methodology Inquiries:** `research@nexquestsearch.com` or https://nexquestsearch.com/contact/

## Verified Key Findings (Direct from Packaged CSVs)

- **Equal-weighted 4-pillar synthesis (0-100 percentile scale):** Combines **8** verified public-record sub-indicators equally across **Construction**, **Engineering**, **Manufacturing**, and **Energy** (one-quarter weight per pillar, one-eighth per sub-indicator; zero imputation of suppressed or missing cells).
- **Top overall pressure states (40 eligible states, all 4 pillars observed, >=1,000 May 2025 BLS IEs):**
  1. **Iowa (`78.44`, 8/8 subs):** Construction `87.89`, Engineering `56.94`, Manufacturing `75.91`, Energy `93.00`.
  2. **Oklahoma (`77.34`, 8/8 subs):** Construction `72.56`, Engineering `86.92`, Manufacturing `61.87`, Energy `88.00`.
  3. **Texas (`67.87`, 8/8 subs):** Construction `47.44`, Engineering `95.00`, Manufacturing `57.02`, Energy `72.00`.
  4. **Indiana (`64.86`, 8/8 subs)** | 5. **Missouri (`61.58`, 8/8 subs)** | Eligible cohort median: **`49.82`**.
- **Engineering pressure pillar leaders:** **Texas (`95.00`)**, **Maryland (`89.83`)**, and **Oklahoma (`86.92`)** (combining FY2025 DoD+NASA aerospace awards per IE with inverted `11-9041` median / `17-2071` P90 pay-compression ratio).
- **Weighting sensitivity check:** Equal-pillar vs. flat equal-sub-indicator weighting yields a maximum rank shift of **`3`** ranks across all 40 eligible states.

## Packaged Files

| File | Type | Description |
|---|---|---|
| `data.csv` | CSV (51 rows, 22 columns) | All 50 states + DC: composite rank/score, sensitivity score, 4 pillar scores, 8 raw sub-indicators, observed count, flags |
| `macro_index_reconciliation.csv` | CSV (14 rows, 11 columns) | 4-pillar profile (#1 state vs cohort median), 8 sub-indicator metadata rows, composite summary, weighting sensitivity |
| `chart-composite-top10-states.png` | PNG (2400x1350) | Top 10 of 40 eligible states by Composite Workforce Pressure Index |
| `chart-pillar-leader-vs-median.png` | PNG (2400x1350) | Iowa (#1) vs. 40-state cohort median across all 4 sector pillars |
| `chart-engineering-pillar-top10.png` | PNG (2400x1350) | Top 10 eligible states on the Engineering Pressure Pillar |
| `us-industrial-technical-workforce-outlook-50-state-index_verification_brief.pdf` | PDF (5 pages) | Editorial Verification Brief with methodology, reconciliation, caveats, and SHA-256 checksums |
| `research_manifest.json` | JSON | Full `nexquest-research-manifest/v2` manifest, metric formulas, caveats, and checksum bindings |
| `reproducible_queries.json` | JSON | Source CSV SHA-256 hashes, sub-indicator specs, and sensitivity checks |
| `convergence_receipt.json` | JSON | Deterministic two-round audit receipt (`p0_count=0, p1_count=0, p2_count=0`) |
| `novelty_receipt.json` | JSON | Live prior-art check receipt (`verdict=NOVEL`, `prior_art_checked_count=16`) |

## Suggested Citation

> NexQuest Search (2026). *U.S. 50-State Industrial & Technical Workforce Pressure Index* [Dataset]. NEXQUEST, LLC. Licensed under CC BY 4.0. https://nexquestsearch.com/resources/us-industrial-technical-workforce-outlook-50-state-index/
