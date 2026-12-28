# Biotech, Pharma, Food & Medical-Device cGMP Plant & Quality Engineering Scarcity

**Canonical Study Page:** https://nexquestsearch.com/resources/biotech-food-cgmp-plant-quality-engineering-scarcity/
**Publisher:** NexQuest Search (`NEXQUEST, LLC`)
**License:** CC BY 4.0 (`https://creativecommons.org/licenses/by/4.0/`)
**Published:** 2026-12-23
**Data Vintage:** 2023-2025 BLS QCEW (`NAICS 3254`, `311`, `3391`), May 2023-May 2025 BLS OEWS (`17-2031`, `17-2112`, `19-4031`, `11-3051`, `19-1021`), BLS CPI-U (`CUUR0000SA0`), live openFDA Device Registration-Listing & 2023-2026 Enforcement APIs
**Contact / Methodology Inquiries:** `research@nexquestsearch.com` or https://nexquestsearch.com/contact/

## Verified Key Findings (Direct from Packaged CSVs)

- **US51 regulated-manufacturing footprint (2025 BLS QCEW private):** **`65,015`** establishments (`NAICS 3254`: **`7,786`**, `NAICS 311`: **`42,761`**, `NAICS 3391`: **`14,468`**) and **`2,449,928`** disclosed employees (`3254`: **`349,888`** across 47 disclosed states, `AK`/`HI`/`ND`/`SD` suppressed `'N'`; `311`: **`1,775,010`**; `3391`: **`325,030`**).
- **`40`-state eligible cohort (complete QCEW + >=1,000 May 2025 IEs, EMP_PRSE <=30.0):** Averages **`6.61`** workers and **`0.174`** establishments per Industrial Engineer (`17-2112`). Leaders: **Nebraska (`41.52`)**, **Arkansas (`31.42`)**, **Iowa (`18.13`)**.
- **National May 2023-May 2025 real-wage divergence (CPI-U `+5.70%`):**
  - Biochemists & Biophysicists (`19-1021`): emp **`+1.96%`**, real median wage **`+12.17%`**.
  - Bioengineers & Biomedical Engineers (`17-2031`): emp **`+21.53%`**, real median wage **`+2.72%`**.
  - Industrial Production Managers (`11-3051`): real median wage **`+1.96%`**.
  - Chemical Technicians (`19-4031`): real median wage **`+0.67%`**.
  - Industrial Engineers (`17-2112`): real median wage **`-2.48%`**.
- **Live openFDA context (distinct from QCEW establishments):** US51 device registration-listing records total **`155,482`** (distinct from `14,468` QCEW `NAICS 3391` establishments). US51 2023-2026 recall/enforcement report records total **`19,528`** (Drug **`3,178`**, Food **`6,295`**, Device **`10,055`**; firm reporting-state records, NOT plant defect rates).

## Packaged Files

| File | Type | Description |
|---|---|---|
| `data.csv` | CSV (51 rows) | State-level panel for 51 U.S. jurisdictions: QCEW `3254`/`311`/`3391` estabs/emp/wages & suppression flags, 5 OEWS SOCs, staffing ratios, openFDA listings & enforcement counts, eligibility flags |
| `macro_cgmp_2023_2025.csv` | CSV | National OEWS May 2023-May 2025 across 5 SOCs, CPI-U deflator, QCEW total, and openFDA reconciliation |
| `chart-cgmp-emp-per-ie.png` | PNG | Top 10 eligible states by regulated-manufacturing workers per Industrial Engineer |
| `chart-cgmp-sector-mix.png` | PNG | Top 10 states comparing Food Mfg (`311`) vs Pharma + Med-Device (`3254+3391`) employment |
| `chart-biochem-vs-ie-wage-shift.png` | PNG | May 2023-May 2025 real median wage shift across 5 core SOCs |
| `biotech-food-cgmp-plant-quality-engineering-scarcity_verification_brief.pdf` | PDF | 5-page Verification Brief with footnotes, methodology limits, and checksums |
| `research_manifest.json` | JSON | Machine-readable manifest (`nexquest-research-manifest/v2`) with formulas and SHA-256 bindings |
| `reproducible_queries.json` | JSON | Source URLs, retrieval UTC timestamps, raw archive SHA-256 hashes |
| `convergence_receipt.json` | JSON | Deterministic two-round audit receipt (`p0_count=0, p1_count=0, p2_count=0`) |
| `novelty_receipt.json` | JSON | Live prior-art check receipt (`NOVEL`, `checked=36`, `max_overlap=0.1364`) |

## Verify Integrity

```bash
sha256sum -c SHA256SUMS.txt
```

## Methodology & Scope Caveats

- Four states (`AK`, `HI`, `ND`, `SD`) carry BLS QCEW `disclosure_code='N'` suppression in 2025 `NAICS 3254`; cells remain blank (never `0`).
- Wisconsin omits `SOC 11-3051` in the May 2025 BLS OEWS state release. `17-2031` and `19-1021` are unpublished/suppressed in smaller states.
- openFDA device registration-listing records are distinct from QCEW establishments; recall/enforcement report counts reflect firm reporting-state notices rather than plant defect rates.

## Suggested Citation

> NexQuest Search (2026). *Biotech, Pharma, Food & Medical-Device cGMP Plant & Quality Engineering Scarcity* [Dataset]. NEXQUEST, LLC. Licensed under CC BY 4.0. https://nexquestsearch.com/resources/biotech-food-cgmp-plant-quality-engineering-scarcity/
