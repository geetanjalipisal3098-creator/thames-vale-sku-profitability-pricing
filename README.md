# Thames & Vale Homeware Ltd — 48-SKU Landed Cost, Gross-to-Net Waterfall & Commercial Pricing Review

A UK commercial finance and international trade portfolio project analyzing 48 SKUs (104,960 annual units) imported under Incoterms 2020 (FOB, CIF, DDP, EXW) from Asia and Europe, quantifying Gross-to-Net (GtN) margin leakage, UK customs duty/volumetric sea freight drag, and repricing scenarios.

## Project Overview

This repository contains a macro-free, dynamic 48-SKU landed cost engine, channel margin waterfall, and commercial pricing scenario model for Thames & Vale Homeware Ltd, accompanied by a 1-page Commercial Director Pitch Memorandum and raw SKU dataset.

The model is designed to answer three commercial finance questions:
1. Why are contribution margins lagging despite 70%+ headline factory gross margins?
2. Which specific SKUs, Incoterms, and channels are driving hidden profit leakage across volumetric sea freight, UKGT customs duties, and B2B trade terms?
3. What pricing, promo-cap, freight consolidation, and SKU rationalisation plan maximizes contribution profit without sacrificing healthy volume?

## Key Financial Findings (48-SKU Portfolio)

| Scenario | SKUs | Net Revenue | Contribution Profit | Margin % | Freed Working Capital |
| :--- | :---: | ---: | ---: | ---: | ---: |
| Current Baseline | 48 | £2,316,715 | £1,241,190 | 53.58% | £0 |
| Scenario A: +7% Star RRP & 18% B2B Promo Cap | 48 | £2,376,652 | £1,314,075 | 55.29% | £0 |
| Scenario B: Delist Bottom 8 (30% Recapture) | 40 | £2,092,807 | £1,180,067 | 56.39% | £31,351 |
| Scenario C: Combined + -15% Bulky Freight | 40 | £2,145,752 | £1,248,886 | 58.20% | £31,351 |

- **Gross-to-Net & Cost-to-Serve Drag:** Across £2,795,030 Gross RRP Sales (ex-VAT), GtN deductions (£348,188 promo/trade discounts, £51,195 B2B rebates, £78,933 returns) erode top-line realisation by 17.1% to £2,316,715 Net Revenue. After £804,557 Landed COGS, £232,336 UK fulfilment, £27,985 DTC payment fees, and £10,647 B2B receivables financing (60-day terms at 8.5% cost of capital), portfolio Contribution Profit is £1,241,190 (53.58%).
- **Top Margin Leaks:** Volumetric sea freight (£85/m³) and B2B GtN drag (26.7% vs. 11.5% in DTC) compress unit contribution by up to 5,228 bps—most acutely on **TVH-119** (Faux Fur Lumbar Cushion Filled, B2B FOB China: 74.8% factory GM collapses to 22.5% contribution) and **TVH-121** (Woven Seagrass Belly Basket, DTC FOB Vietnam: 77.1% factory GM falls to 26.9% contribution due to £3.23/unit sea freight on a £16.50 RRP).
- **Recommended Action Plan:** Diagnostic analysis shows Scenario B's blanket 8-SKU delist sacrifices £61,123 in absolute contribution because SKUs ranked 3–8 from bottom (TVH-124 to TVH-112) still earn 32.8%–44.1% contribution. Executing **Scenario A** (+£72,884 profit uplift via +7% RRP on 20 Star Performers and an 18% B2B promo cap) alongside **-15% container consolidation** on bulky Asian FOB lines (≥ 0.020 m³) captures margin immediately while restricting delisting/re-engineering strictly to TVH-119 and TVH-121.

## Model Snapshots

### 1. Executive Commercial & Margin Summary
![Executive Commercial and Margin Summary](images/01_executive_summary.png)

### 2. Portfolio Diagnostics & Margin Leak Ranking
![Portfolio Diagnostics and Margin Leak Ranking](images/02_portfolio_diagnostics.png)

### 3. Pricing, Promo Cap & Range Scenarios
![Pricing, Promo Cap and Range Scenarios](images/03_pricing_range_scenarios.png)

## Modeling Standards and Workbook Architecture

The master workbook (`02_Final_Portfolio_Deliverables/Thames_Vale_SKU_Profitability_and_Pricing_Model_FINAL.xlsx`) is macro-free and uses dynamic conditional logic (`IF`, `IFS`, `SUMIFS`, `AVERAGEIFS`) with locked assumption references:
- **Tabs Included:**
  - `Executive_Summary`: Portfolio revenue, landed COGS, GtN waterfall, and scenario comparison.
  - `Landed_Cost_Engine`: Multi-currency FX conversion (USD/EUR to GBP), Incoterm-conditional freight, UKGT customs duty on CIF value, and UK port handling.
  - `Margin_Waterfall`: SKU-level Gross RRP to Net Revenue, fulfilment, payment/receivables financing, and Contribution Profit.
  - `Portfolio_Diagnostics`: Star Performers vs. Margin Traps ranking and channel/category margin breakdown.
  - `Pricing_&_Range_Scenarios`: Dynamic scenario modeling (Scenario A, B, and C) with working capital release.
  - `UK_Trade_&_Cost_Assumptions` and `48_SKU_Raw_Dataset`: Read-only input schedules.

## Repository Structure

```text
02_Final_Portfolio_Deliverables/
  Thames_Vale_Commercial_Director_Pitch_Memo.pdf
  Thames_Vale_SKU_Profitability_and_Pricing_Model_FINAL.xlsx
Raw Data/
  Thames_Vale_48_SKU_Commercial_Dataset.csv
images/
  01_executive_summary.png
  02_portfolio_diagnostics.png
  03_pricing_range_scenarios.png
00_Thames_Vale_Project_Capsule_02_README_and_Pipeline.docx
.gitignore
README.md
```

## Sources & Standards

- ICC Incoterms 2020 (FOB, CIF, DDP, EXW), UK Global Tariff (UKGT) customs duty structure, HMRC Postponed VAT Accounting (PVA), and FAST modeling standards.
