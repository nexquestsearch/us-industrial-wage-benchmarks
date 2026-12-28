# U.S. Metro Construction Activity vs. PM, Superintendent & Estimator Supply

**Canonical Study Page:** https://nexquestsearch.com/resources/us-metro-construction-activity-vs-pm-superintendent-supply/
**Publisher:** NexQuest Search (`NEXQUEST, LLC`)
**License:** CC BY 4.0 (`https://creativecommons.org/licenses/by/4.0/`)
**Published:** 2026-12-23
**Data Vintage:** 2023-2025 BLS QCEW (`NAICS 2362`, `237`, `2382`), May 2025 BLS OEWS Metro & May 2023-2025 National (`11-9021`, `47-1011`, `13-1051`, `17-2051`), Census BPS Residential/Multifamily (`2023-2025` annual + Nov 2026 YTD), Census C30 (`Oct-26p`), FRED `TLPBLCONS`, FHWA NHCCI, BLS CPI-U (`CUUR0000SA0`)
**Contact / Methodology Inquiries:** `research@nexquestsearch.com` or https://nexquestsearch.com/contact/

## Verified Key Findings (Direct from Packaged CSVs)

- **Top-100 U.S. mainland MSAs (`393` OMB July 2023 baseline MSAs = `100` included + `6` PR MSAs + `287` smaller U.S. MSAs):** Disclosed private-sector 2025 QCEW employment across `NAICS 2362` (`623,693`), `NAICS 237` (`685,239`), and `NAICS 2382` (`1,836,026`) totals **`3,144,958`** workers and **`$306.67B`** in annual wages.
- **Staffing ratios across `97` eligible MSAs (`3` suppressed SOC `11-9021` counts retained and flagged):**
  - Workers per Construction Manager (`11-9021`): **`11.81`** average (highest: Buffalo, NY `29.17`; Rochester, NY `28.04`; Tulsa, OK `27.58`).
  - Workers per First-Line Supervisor (`47-1011`): **`5.95`** average (`5.90` across all 100 MSAs); unweighted mean real P75 pay **`$95,669`** (constant May 2023 USD; CM mean real P75 **`$137,365`**).
  - Cost Estimators (`13-1051`) per Construction Manager: **`0.598`** average (lowest: Austin, TX `0.329`; Birmingham, AL `0.329`; Chicago, IL-IN `0.333`).
- **National May 2023 to May 2025 divergence (CPI-U `+5.70%`):**
  - Construction Managers (`11-9021`): emp **`+15.54%`** (`329,190` to `380,360`), median **`$114,990`**, real wage **`+3.71%`**.
  - Civil Engineers (`17-2051`): emp **`+12.16%`**, real wage **`-0.51%`**.
  - First-Line Supervisors (`47-1011`): emp **`+4.48%`**, real wage **`-1.50%`**.
  - Cost Estimators (`13-1051`): emp **`+1.47%`** (`220,970` to `224,220`), real wage **`-0.33%`**.
- **Census BPS residential/multifamily context (strictly non-commercial):** Top-100 MSAs recorded **`992,360`** privately owned residential/multifamily permitted units in 2025 (`371,663` in 5+ unit structures). Census C30 (`Oct-26p` SAAR) puts total construction at **`$2215.70B`**, with nonresidential construction at **`$1338.05B` (`60.39%`)**. FRED `TLPBLCONS` public construction spending rose from **`$454.36B`** (2023 baseline avg) to **`$537.56B`** (2025 avg) and **`$542.92B`** (2026 Jan-Oct avg; latest Oct 2026 = **`$550.26B`**).

## Packaged Files

| File | Type | Description |
|---|---|---|
| `data.csv` | CSV (100 rows) | Top-100 U.S. MSAs: QCEW `2362`/`237`/`2382` emp/estabs/wages & disclosure coverage, May 2025 OEWS counts/PRSE/wages/real P75, staffing ratios, BPS residential/multifamily permits, OMB flags, and eligibility status |
| `macro_construction_deflators.csv` | CSV | National OEWS 2023-2025 across 4 SOCs, CPI-U, highway-only FHWA NHCCI, FRED `TLPBLCONS`, Census C30, and OMB 2018-2023 reconciliation |
| `chart-metro-nonres-per-cm.png` | PNG | Top 10 eligible MSAs by nonresidential/civil/building-equipment workers per CM |
| `chart-metro-super-span-vs-pay.png` | PNG | Supervisor span vs. constant May 2023 USD P75 pay across Top 20 largest eligible MSAs |
| `chart-estimator-scarcity-top-metros.png` | PNG | 10 eligible MSAs with fewest Cost Estimators per CM |
| `us-metro-construction-activity-vs-pm-superintendent-supply_verification_brief.pdf` | PDF | 5-page Verification Brief with footnotes, methodology limits, and checksums |
| `research_manifest.json` | JSON | Machine-readable manifest (`nexquest-research-manifest/v2`) with formulas and SHA-256 bindings |
| `reproducible_queries.json` | JSON | Source URLs, retrieval UTC timestamps, raw archive SHA-256 hashes, and OMB reconciliation |
| `convergence_receipt.json` | JSON | Deterministic two-round audit receipt (`p0_count=0, p1_count=0, p2_count=0`) |
| `novelty_receipt.json` | JSON | Live prior-art check receipt (`NOVEL`, `checked=30`, `max_overlap=0.1176`) |

## Verify Integrity

```bash
sha256sum -c SHA256SUMS.txt
```

## Methodology & Scope Caveats

- Census BPS reports new privately owned **residential and multifamily housing units ONLY**, never commercial-only permits.
- Three Top-100 MSAs (`33100` Miami, `41620` Salt Lake City, `14860` Bridgeport) carry BLS-suppressed (`**`) SOC `11-9021` employment and are retained without imputation.
- `oesm23ma.zip` returned HTTP 403 from `www.bls.gov` to direct automated HTTP requests; 2023-2025 OEWS comparisons use official national releases.
- QCEW county suppression (`disclosure_code='N'`) is disclosed per CBSA via `qcew_estabs_coverage_pct` (99 of 100 MSAs range from 80.6% to 100.0%; Bridgeport, CT is 76.8%).
- FHWA NHCCI is a highway-only index and is not applied to building wages.

## Suggested Citation

> NexQuest Search (2026). *U.S. Metro Construction Activity vs. PM, Superintendent & Estimator Supply* [Dataset]. NEXQUEST, LLC. Licensed under CC BY 4.0. https://nexquestsearch.com/resources/us-metro-construction-activity-vs-pm-superintendent-supply/
