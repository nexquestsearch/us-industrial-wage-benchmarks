# Manufacturing CapEx vs. Controls, Automation, and Engineering Workforce

**Canonical Study Page:** https://nexquestsearch.com/resources/manufacturing-capex-vs-controls-automation-workforce/  
**Publisher:** NexQuest Search (`NEXQUEST, LLC`)  
**License:** CC BY 4.0 (`https://creativecommons.org/licenses/by/4.0/`)  
**Published:** 2026-12-23  
**Data Vintage:** Census C30 / FRED (`TLMFGCONS`, `PRMFGCONS`, `TLPBLCONS` through Oct 2026), BEA Regional GDP (`SAGDP2`/`SAGDP9` NAICS 31-33, 2021-2025), BLS QCEW (`NAICS 31-33`, 2023-2025), BLS OEWS (May 2023 & May 2025, 7 SOCs), BLS CPI-U (`CUUR0000SA0`) & PPI (`WPUFD432`, `PCUOMFGOMFG`)  
**Contact / Methodology Inquiries:** `research@nexquestsearch.com` or https://nexquestsearch.com/contact/

## Verified Key Findings (Direct from Packaged CSVs)

- **U.S. factory construction spending cycle (`TLMFGCONS`, SAAR):** Surged from `$81.9B` in 2021 to a peak annual average of **`$244.1B`** in 2024 (monthly peak: `$250.23B` in September 2024), eased **`-11.8%`** to **`$215.4B`** in 2025, and eased **`-19.0%`** to **`$174.5B`** in Jan-Oct 2026 YTD (October 2026: `$168.64B`). From 2021 to 2025, spending remained up **`+162.8%`** nominal and **`+105.8%`** constant-2021 dollars (`WPUFD432`).
- **Mechatronics and controls technicians (`SOC 17-3024`, May 2023 to May 2025):** Added 160 jobs nationally (`15,360` to `15,520`, **`+1.04%`**) while posting **`+13.55%`** nominal and **`+7.43%`** real CPI-U median wage growth to **`$73,900`** (`$109,890` p90).
- **Broader engineering & plant leadership headcount growth (May 2023 to May 2025):** Industrial Production Managers (`11-3051`) `+10.48%`, Industrial Engineers (`17-2112`) `+9.87%`, Electrical Engineers (`17-2071`) `+7.18%` (`+6.71%` real median wage), Industrial Machinery Mechanics (`49-9041`) `+6.54%`, Mechanical Engineers (`17-2141`) `+5.52%`, and Industrial Engineering Techs (`17-3026`) `+3.49%`.
- **BEA 2025 real manufacturing GDP & 40-state cohort:** U.S. official real manufacturing GDP (`SAGDP9`, chained 2017 dollars) reached `$2.42T` (`+4.34%` vs. 2021; nominal `SAGDP2`: `$2.93T`). Across 40 eligible states (`>=1,000` May 2025 BLS IEs, `EMP_PRSE <= 30%`), output averages **`$6.6M`** per IE (`$6.6M` across all 51 jurisdictions), led by Louisiana (`$29.2M` per IE, reflecting petrochemical/refining mix).
- **BLS QCEW 2025 establishments:** **`399,937`** private `NAICS 31-33` establishments across 50 states and DC (`2.01` establishments per May 2025 all-industry Electrical Engineer `17-2071`).

## Packaged Files

| File | Type | Description |
|---|---|---|
| `data.csv` | CSV (51 rows, 52 columns) | State-level panel for 50 U.S. states and DC: QCEW establishments/emp, BEA nominal/real GDP, May 2023-2025 BLS OEWS counts/wages/PRSE across 7 SOCs, output-per-IE ratios, eligibility and panel flags |
| `macro_c30_reconciliation.csv` | CSV (22 rows, 22 columns) | Census C30 / FRED annual averages (2021-2026 YTD), peak/latest monthly rows, BEA national reconciliation, 7-SOC national BLS OEWS real wages, CPI-U, and QCEW annual totals |
| `chart-mfg-gdp-per-ie.png` | PNG (2400x1350) | Top 10 eligible states by 2025 real manufacturing GDP per Industrial Engineer |
| `chart-c30-capex-vs-eng-growth.png` | PNG (2400x1350) | Census C30 manufacturing construction spending (nominal vs. constant-2021 PPI-deflated USD) |
| `chart-controls-pay-spread.png` | PNG (2400x1350) | May 2025 BLS OEWS national median vs. 90th percentile wages across 7 manufacturing & controls SOCs |
| `manufacturing-capex-vs-controls-automation-workforce_verification_brief.pdf` | PDF (5 pages) | Editorial Verification Brief with methodology, reconciliation, footnotes, and SHA-256 checksums |
| `research_manifest.json` | JSON | Full `nexquest-research-manifest/v2` manifest, metric formulas, caveats, and checksum bindings |
| `reproducible_queries.json` | JSON | Source URLs, curl commands, archive SHA-256 hashes, deflator bases, and suppression lists |
| `convergence_receipt.json` | JSON | Signed deterministic two-round audit receipt (`p0_count=0, p1_count=0, p2_count=0`) |
| `novelty_receipt.json` | JSON | Live prior-art check receipt (`verdict=NOVEL`, `prior_art_checked_count=27`) |

## Methodology & Scope Caveats

- BLS OEWS has no standalone Controls Engineer SOC code; `17-2071` and `17-3024` serve as the closest published proxies. All 7 SOCs measure all-industry employment and straight-time gross annual wages.
- Six jurisdictions (`AK, DC, HI, LA, MD, WY`) suppress 2025 QCEW private `NAICS 31-33` employment/pay (`disclosure_code='N'`) and remain blank in `data.csv` rather than imputed as zero.
- Chained 2017 dollar BEA `SAGDP9` estimates are not strictly additive across states (`$2,416.63B` 51-state sum vs. `$2,415.26B` official U.S. row; `$1,366.1M`, `0.0566%` diff).
- May 2023 and May 2025 BLS OEWS state releases share 2 of 6 rolling semi-annual panels; `17-3024` is unpublished in 11 states in May 2025 and swings over one-third in 23 states.
- Multi-year announced NIST CHIPS incentives are excluded from annual C30 realized construction totals.

## Suggested Citation

> NexQuest Search (2026). *U.S. Manufacturing CapEx vs. Controls, Automation, and Engineering Workforce* [Dataset]. NEXQUEST, LLC. Licensed under CC BY 4.0. https://nexquestsearch.com/resources/manufacturing-capex-vs-controls-automation-workforce/
