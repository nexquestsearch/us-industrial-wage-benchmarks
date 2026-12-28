# NexQuest Open Workforce & Infrastructure Data

Open-access, reproducible public-record datasets published by **NexQuest Search** (`NEXQUEST, LLC`) under **CC BY 4.0**. Every file here is a byte-verified mirror of the canonical downloadable tables, charts, verification brief, and machine-readable receipts served on `nexquestsearch.com`.

## Included Studies

### 1. [Study A (v1.1): Federal Infrastructure Dollars vs. Licensed Engineers by State](study-a/)
- **Canonical study & interactive documentation:** https://nexquestsearch.com/resources/federal-infrastructure-dollars-vs-licensed-engineers/
- **Sources:** USAspending.gov (`FY2021-FY2026`), NCEES Squared (`2023-2025`), BLS OEWS (`May 2023 & May 2025`, SOC `17-2051`), FHWA NHCCI (`r94d-n4f9`)
- **Headline verified figures:** Clean-35 Pure7 DOT grants `+14.76%` nominal (`+4.21%` real NHCCI) vs. resident PE growth `+2.86%`; `33 of 38` (`86.8%`) active split-tracked jurisdictions hold more nonresident PE stamps than resident PEs (IL P.E.-only basis); 5 large Clean-35 states exceed `$300,000` in 3-year average Pure7 grants per resident PE (`IN`, `CT`, `KY`, `OK`, `NY`).

### 2. [Study B (v1.0): U.S. Grid Interconnection Queue vs. Electrical Workforce by State](study-b/)
- **Canonical study & interactive documentation:** https://nexquestsearch.com/resources/us-grid-queue-megawatts-vs-electrical-workforce/
- **Sources:** LBNL Queued Up 2026 Edition (through Dec 31, 2025), BLS OEWS (`May 2023 & May 2025`, SOC `17-2071`, `49-9051`, `47-2111`), BLS CPI-U (`CUUR0000SA0`)
- **Headline verified figures:** `415,714.4 MW` (`23.94%` of `1,736,128.4 MW` state-mapped `mw_1`) in late-stage IA Executed or Construction; `2.09 MW/EE` US51 average (`15.64` NV, `6.93` OK, `5.99` TX); real median wage shifts `+6.71%` Electrical Engineers, `+5.57%` Power-Line Installers, `-2.94%` Electricians; Sheet 27 post-IA outcomes `43.0%` operational vs. `41.0%` withdrawn.

### 3. [Study C (v1.0): U.S. Manufacturing CapEx vs. Controls, Automation, and Engineering Workforce](study-c/)
- **Canonical study & interactive documentation:** https://nexquestsearch.com/resources/manufacturing-capex-vs-controls-automation-workforce/
- **Sources:** Census C30 / FRED `TLMFGCONS` (2021-Oct 2026), BEA Regional GDP (`SAGDP2`/`SAGDP9`, `NAICS 31-33`), BLS QCEW (2023-2025 private `NAICS 31-33`), BLS OEWS (May 2023 & May 2025, 7 SOCs), BLS CPI-U / PPI (`WPUFD432`)
- **Headline verified figures:** C30 spending peaked at `$244.1B` in 2024 (`$215.4B` in 2025, `$174.5B` 2026 Jan-Oct YTD); `+162.8%` nominal / `+105.8%` real (`WPUFD432`) from 2021-2025; BEA 2025 real Mfg GDP `$2415.3B` (`+4.34%` vs. 2021); `399,937` private manufacturing establishments; `40`-state eligible cohort `$6.6M` real Mfg GDP/IE; `17-3024` emp `+1.04%` with `+7.43%` real wage growth.

### 4. [Study D (v1.0): U.S. Metro Construction Activity vs. PM, Superintendent & Estimator Supply](study-d/)
- **Canonical study & interactive documentation:** https://nexquestsearch.com/resources/us-metro-construction-activity-vs-pm-superintendent-supply/
- **Sources:** BLS QCEW (2023-2025 private `NAICS 2362`, `237`, `2382`), BLS OEWS (May 2025 Metro + May 2023/2025 National), Census BPS (residential/multifamily only), Census C30, FHWA NHCCI, FRED `TLPBLCONS`, BLS CPI-U
- **Headline verified figures:** Top-100 MSAs hold `3,144,958` private QCEW workers (`$306.67B` wages); `97` eligible MSAs average `11.81` workers/CM, `5.95` workers/Supervisor, and `0.598` Cost Estimators/CM; May 2023-2025 national CMs `+15.54%` vs. Cost Estimators `+1.47%`; Census BPS 2025 residential/multifamily permits `992,360` units (`371,663` in 5+ unit structures).

### 5. [Study E (v1.0): Energy & Industrial Process Engineering Workforce Bottlenecks](study-e/)
- **Canonical study & interactive documentation:** https://nexquestsearch.com/resources/energy-industrial-process-engineering-workforce-bottlenecks/
- **Sources:** EIA-923 (2023-2025 net generation), EIA Refinery Capacity Report 2026 (`process=8D0`), BLS QCEW (2025 private `NAICS 211`, `324`, `325`, `2211`), BLS OEWS (May 2023 & May 2025), BLS CPI-U
- **Headline verified figures:** 2025 U.S. net electricity generation `4,425,028,526` MWh (`+5.78%` vs. 2023); operable refining capacity `18,160,493` B/CD (TX `33.78%` + LA `16.55%` = `50.33%`); 39-state eligible EE cohort `21,068.2` MWh/EE; `17-2041` emp `-0.33%`, real wage `+5.53%`; `17-2171` emp `-11.43%`, real wage `+1.03%`.

### 6. [Study F (v1.0): Biotech, Pharma & Food cGMP Plant Quality Engineering Scarcity](study-f/)
- **Canonical study & interactive documentation:** https://nexquestsearch.com/resources/biotech-food-cgmp-plant-quality-engineering-scarcity/
- **Sources:** BLS QCEW (2025 private `NAICS 3254`, `311`, `3391`), BLS OEWS (May 2023 & May 2025, 5 SOCs), openFDA device registration-listing & recall/enforcement APIs, BLS CPI-U
- **Headline verified figures:** `65,015` regulated-mfg establishments and `2,449,928` disclosed workers (`47/51` disclosed in `3254`); 40-state eligible cohort `6.61` workers/IE (`0.174` estabs/IE); `19-1021` real median wage `+12.17%`, `17-2031` emp `+21.53%`, `17-2112` real median wage `-2.48%`; openFDA `155,482` device registration-listing records and `19,528` 2023-2026 recall/enforcement report records (distinct from QCEW establishments).

## Repository Layout

```text
github-nexquestsearch-data/
  CITATION.cff
  LICENSE
  PUBLISH.md
  README.md
  SHA256SUMS.txt
  datapackage.json
  study-a/
    README.md
    SHA256SUMS.txt
    chart-infra-per-pe.png
    chart-stamp-dependency.png
    data.csv
    study_a_v1_1_macro_summary.csv
  study-b/
    README.md
    SHA256SUMS.txt
    chart-ia-mw-per-ee.png
    chart-poi-vs-ia-maturity.png
    chart-regional-completion.png
    convergence_receipt.json
    data.csv
    novelty_receipt.json
    regional_summary.csv
    reproducible_queries.json
    research_manifest.json
    us-grid-queue-megawatts-vs-electrical-workforce_verification_brief.pdf
    workforce_macro_2023_2025.csv
  study-c/
    README.md
    SHA256SUMS.txt
    chart-c30-capex-vs-eng-growth.png
    chart-controls-pay-spread.png
    chart-mfg-gdp-per-ie.png
    convergence_receipt.json
    data.csv
    macro_c30_reconciliation.csv
    manufacturing-capex-vs-controls-automation-workforce_verification_brief.pdf
    novelty_receipt.json
    reproducible_queries.json
    research_manifest.json
  study-d/
    README.md
    SHA256SUMS.txt
    chart-estimator-scarcity-top-metros.png
    chart-metro-nonres-per-cm.png
    chart-metro-super-span-vs-pay.png
    convergence_receipt.json
    data.csv
    macro_construction_deflators.csv
    novelty_receipt.json
    reproducible_queries.json
    research_manifest.json
    us-metro-construction-activity-vs-pm-superintendent-supply_verification_brief.pdf
  study-e/
    README.md
    SHA256SUMS.txt
    chart-energy-gen-per-ee.png
    chart-process-eng-pay-spread.png
    chart-refining-capacity-top10.png
    convergence_receipt.json
    data.csv
    energy-industrial-process-engineering-workforce-bottlenecks_verification_brief.pdf
    macro_energy_reconciliation.csv
    novelty_receipt.json
    reproducible_queries.json
    research_manifest.json
  study-f/
    README.md
    SHA256SUMS.txt
    biotech-food-cgmp-plant-quality-engineering-scarcity_verification_brief.pdf
    chart-biochem-vs-ie-wage-shift.png
    chart-cgmp-emp-per-ie.png
    chart-cgmp-sector-mix.png
    convergence_receipt.json
    data.csv
    macro_cgmp_2023_2025.csv
    novelty_receipt.json
    reproducible_queries.json
    research_manifest.json
```

## Verify Integrity

```bash
sha256sum -c SHA256SUMS.txt
(cd study-a && sha256sum -c SHA256SUMS.txt)
(cd study-b && sha256sum -c SHA256SUMS.txt)
(cd study-c && sha256sum -c SHA256SUMS.txt)
(cd study-d && sha256sum -c SHA256SUMS.txt)
(cd study-e && sha256sum -c SHA256SUMS.txt)
(cd study-f && sha256sum -c SHA256SUMS.txt)
```

## License & Citation

All datasets, charts, and documentation in this repository are licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)** (`LICENSE`, `https://creativecommons.org/licenses/by/4.0/`). See `CITATION.cff` for structured citation metadata.

- Data inquiries & methodology questions: `research@nexquestsearch.com`
- Employer hiring inquiries: https://nexquestsearch.com/contact/

## Additional Studies (G-J)

- **Study G (`study-g/`):** [U.S. Aerospace & Defense Federal Awards vs. Engineering Workforce](https://nexquestsearch.com/resources/aerospace-defense-federal-awards-vs-engineering-workforce/)
- **Study H (`study-h/`):** [U.S. Architecture Workforce vs. Commercial & Nonresidential Building Activity](https://nexquestsearch.com/resources/us-architecture-licensing-vs-commercial-building-activity/)
- **Study I (`study-i/`):** [U.S. Water Infrastructure Funding vs. Environmental & Civil Engineers](https://nexquestsearch.com/resources/us-water-infrastructure-funding-vs-environmental-civil-engineers/)
- **Study J (`study-j/`):** [U.S. Welding, CNC Machining & Skilled Industrial Trades Pay vs. Manufacturing Demand](https://nexquestsearch.com/resources/us-welding-cnc-machining-skilled-trades-pay-vs-industrial-demand/)
- **Study K (`study-k/`):** [U.S. Semiconductor Fab CapEx vs. Cleanroom Engineering Workforce](https://nexquestsearch.com/resources/us-semiconductor-fab-capex-vs-cleanroom-engineering-workforce/)
- **Study L (`study-l/`):** [U.S. Nuclear & Critical Minerals Mining Engineering Workforce](https://nexquestsearch.com/resources/us-nuclear-mining-critical-minerals-engineering-workforce/)
- **Study M (`study-m/`):** [U.S. Automotive, EV & Plastics Manufacturing Workforce](https://nexquestsearch.com/resources/us-automotive-ev-plastics-manufacturing-workforce/)
- **Study N (`study-n/`):** [U.S. Data Center, HVAC & MEP Power-and-Cooling Workforce](https://nexquestsearch.com/resources/us-data-center-hvac-mep-power-cooling-workforce/)
- **Study O (`study-o/`):** [U.S. Supply Chain, Logistics & Plant Operations Executive Workforce](https://nexquestsearch.com/resources/us-supply-chain-logistics-plant-ops-executive-workforce/)
- **Study P (`study-p/`):** [U.S. Renewable Solar & Wind Workforce vs. Clean Electricity Generation](https://nexquestsearch.com/resources/us-renewable-solar-wind-workforce-vs-clean-generation/)
- **Study Q (`study-q/`):** [U.S. Oilfield Services & Upstream Petroleum Workforce vs. Crude Production](https://nexquestsearch.com/resources/us-oilfield-services-upstream-petroleum-workforce-vs-production/)
- **Study R (`study-r/`):** [U.S. Quality, Continuous Improvement & Manufacturing Engineering Pay](https://nexquestsearch.com/resources/us-quality-continuous-improvement-manufacturing-engineering-pay/)
- **Study S (`study-s/`):** [U.S. Executive Search & Technical Leadership Pay Compression](https://nexquestsearch.com/resources/us-executive-search-technical-leadership-pay-compression/)
- **Study T (`study-t/`):** [U.S. Industrial & Technical Workforce Outlook: 50-State Index](https://nexquestsearch.com/resources/us-industrial-technical-workforce-outlook-50-state-index/)
