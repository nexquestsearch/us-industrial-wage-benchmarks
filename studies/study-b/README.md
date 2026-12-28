# Study B (v1.0): U.S. Grid Interconnection Queue vs. Electrical Workforce by State

**Canonical Study Page:** https://nexquestsearch.com/resources/us-grid-queue-megawatts-vs-electrical-workforce/  
**Publisher:** NexQuest Search (`NEXQUEST, LLC`)  
**License:** CC BY 4.0 (`https://creativecommons.org/licenses/by/4.0/`)  
**Published:** 2026-12-17  
**Data Vintage:** LBNL Queued Up 2026 Edition (through Dec 31, 2025), BLS OEWS May 2023 & May 2025 (`17-2071`, `49-9051`, `47-2111`), BLS CPI-U (`CUUR0000SA0`)  
**Contact / Methodology Inquiries:** `research@nexquestsearch.com` or https://nexquestsearch.com/contact/

## Verified Key Findings (Direct from Packaged CSVs)

- **State-mapped U.S. active queue (`US51`):** `8,460` active projects totaling `1,736,128.4 MW` primary-resource POI capacity (`mw_1`; `1,855,864.0 MW` multi-resource expanded). Of that, `2,329` projects totaling **`415,714.4 MW` (`23.94%`)** sit in late-stage IA Executed or Construction status. Full workbook reconciles `38,201` rows (`8,513` active, `668` suspended, `29,010` resolved, `10` unknown).
- **Late-stage megawatts per Electrical Engineer (`SOC 17-2071`):** Averages **`2.09 MW/EE`** across US51 (`415,714.4 MW / 198,770` state-summed EEs) and **`2.06 MW/EE`** across the 38-state major workforce cohort (`>=1,000` EE and `EMP_PRSE <= 30%`). Highest eligible ratios: **Nevada (`15.64 MW/EE`)**, **Oklahoma (`6.93 MW/EE`)**, **Texas (`5.99 MW/EE`)**, **Kentucky (`4.84 MW/EE`)**, and **Nebraska (`4.81 MW/EE`)**.
- **Real wage divergence (May 2023 to May 2025, CPI-U `+5.70%`):**
  - Electrical Engineers (`17-2071`): **`+6.71%` real** (`+12.79%` nominal), `$120,630` median, `$152,950` p75, `$184,300` p90; employment `+7.18%` (`185,430` to `198,750`).
  - Power-Line Installers & Repairers (`49-9051`): **`+5.57%` real** (`+11.59%` nominal), `$95,320` median; employment `+9.07%` (`120,170` to `131,070`).
  - Electricians (`47-2111`): **`-2.94%` real** (`+2.60%` nominal), `$63,190` median; employment `+6.26%` (`712,580` to `757,220`).
- **Post-IA historical attrition (LBNL Sheet 27, IAs signed 2000-2022 as of end of 2025):** **`43.0%`** of capacity (`309 GW`, `2,149` projects) reached operation, **`41.0%`** (`296 GW`, `1,453` projects) withdrew, `15.0%` (`105 GW`) stayed active, and `1.0%` (`6 GW`) suspended.

## Packaged Files

| File | Type | Description |
|---|---|---|
| `data.csv` | CSV (51 rows, 43 columns) | State-level panel for 50 U.S. states and DC: LBNL active/late-stage/suspended MW by fuel, queue age, May 2023-2025 BLS OEWS counts/wages/PRSE for SOC `17-2071`, `49-9051`, `47-2111`, MW-per-worker ratios, and flags |
| `regional_summary.csv` | CSV (9 rows, 21 columns) | ISO/RTO and non-ISO regional totals including multi-resource uplift disclosure and historical resolved-only completion rates |
| `workforce_macro_2023_2025.csv` | CSV (15 rows, 20 columns) | National BLS SOC nominal and CPI-U real wage changes, LBNL workbook row reconciliation, and official Sheet 27 post-IA outcomes |
| `chart-ia-mw-per-ee.png` | PNG | Late-stage IA Executed + Construction MW per Electrical Engineer by eligible state |
| `chart-poi-vs-ia-maturity.png` | PNG | Active primary queue MW vs. late-stage IA+Const maturity comparison |
| `chart-regional-completion.png` | PNG | Regional historical completion vs. withdrawal snapshot |
| `us-grid-queue-megawatts-vs-electrical-workforce_verification_brief.pdf` | PDF | 5-page Verification Brief with footnotes, methodology limits, and checksums |
| `research_manifest.json` | JSON | Full machine-readable study manifest, metric formulas, caveats, and SHA-256 bindings |
| `reproducible_queries.json` | JSON | Source URLs, retrieval timestamps, archive SHA-256 hashes, CPI-U deflator, and workbook reconciliation |
| `convergence_receipt.json` | JSON | Deterministic two-round audit receipt (`p0_count=0, p1_count=0, p2_count=0`) |
| `novelty_receipt.json` | JSON | Prior-art overlap check receipt (`max_overlap_score=0.0952`) |

## Methodology & Scope Caveats

- BLS OEWS `17-2071` and `47-2111` measure all-industry employment (utilities, semiconductors, manufacturing, construction); `49-9051` concentrates in electric power infrastructure. `GA` and `RI` May 2025 `17-2071` wages are suppressed (`*`); `VT` May 2023 `17-2071` is unpublished.
- Only `CAISO` (`52.6%`) and non-ISO `West` (`47.4%`) populate `mw_2`/`mw_3` hybrid columns in the public LBNL workbook; `0.0%` uplift elsewhere reflects blank columns, not zero hybrid projects.
- `NYISO` tags `0` active projects as IA Executed or Construction in `IA_phase_clean`; excluding NY raises the 47-state covered late-stage baseline from `2.11` to `2.21 MW/EE`.
- `AK` and `HI` sit outside LBNL's contiguous U.S. sample; `4` Mexico `CAISO` projects and `49` unassigned active rows are isolated from `US51`.
- May 2023 to May 2025 BLS OEWS comparisons share 2 of 6 rolling semi-annual panels, and a 7-month offset separates May 2025 BLS data from Dec 31, 2025 LBNL queues.

## Suggested Citation

> NexQuest Search (2026). *U.S. Grid Interconnection Queue vs. Electrical Workforce by State (v1.0)* [Dataset]. NEXQUEST, LLC. Licensed under CC BY 4.0. https://nexquestsearch.com/resources/us-grid-queue-megawatts-vs-electrical-workforce/
