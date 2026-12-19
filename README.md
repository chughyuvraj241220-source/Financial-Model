# Alkem Laboratories: Financial Model and Valuation

A complete Excel financial model of **Alkem Laboratories Ltd** (NSE: ALKEM), the Indian pharmaceutical company. It builds a 3-statement forecast from five years of reported financials and values the company three ways: a **Discounted Cash Flow (DCF)**, **comparable companies (trading comps)**, and a **football-field summary** that sets these against the 52-week trading range and analyst consensus.

> All figures are in **₹ million** unless stated otherwise. Fiscal years end on 31 March.

---

## Valuation at a glance

| Item | Value |
|---|---|
| Valuation date | 1 Feb 2024 |
| Market price used | ₹5,060.3 / share |
| DCF intrinsic value (exit-multiple method) | **₹5,015 / share** (about 0.9% below market) |
| DCF range (sensitivity) | ₹4,342 to ₹6,015 / share |
| Comps range (EV/EBITDA to P/E) | ₹5,458 to ₹6,351 / share |
| WACC | 9.98% |
| Terminal growth rate | 6.0% |
| Exit EV/EBITDA multiple | 30.4x (peer median) |

The DCF puts Alkem close to fair value at the valuation date. Trading comps put it slightly above, because Indian pharma peers traded at high multiples.

---

## Workbook structure

| Sheet | What it does |
|---|---|
| **Temp** | Formatting template: heading levels, column widths and the layout convention used across every sheet. |
| **Historical** | Reported consolidated income statement, balance sheet and cash flow statement, FY2019 to FY2023. |
| **Model** | The core model: ratios and assumptions, the forecast 3 statements (FY2024 to FY2028), supporting schedules, the DCF, and sensitivity tables. |
| **Scenarios** | Base, Bull and Bear revenue-growth cases. A dropdown on the Model sheet switches between them. |
| **Comps** | Trading comparables against 10 Indian pharma peers (EV/Sales, EV/EBITDA, P/E), plus the implied share price for Alkem. |
| **Comp Data** | Raw market and financial data for Alkem and its peers (price, shares, debt, cash, sales, EBITDA, net income, tax rate). |
| **Market Returns** | Daily Nifty 50 TRI closing prices, used to work out the annualised equity market return with `RRI`. |
| **beta** | Monthly returns of Alkem against the BSE Sensex over 5 years (Feb 2019 to Feb 2024), used for the regression beta. |
| **WACC** | Peer beta unlevering and relevering, target capital structure, cost of debt, cost of equity (CAPM) and the final WACC. |
| **Summary** | Football-field chart comparing the Comps, DCF, 52-week high/low and consensus ranges. |
| **Data Sources** | Audit log of where external data came from, when it was retrieved and what was changed after retrieval. |

---

## Methodology

### 1. Historical analysis
Five years of reported financials (FY2019 to FY2023) are restated into a standard layout: Revenue → COGS → Gross Profit → EBITDA → EBIT → EBT → Net Income. Each line in the Model sheet links straight back to the **Historical** sheet, so any source figure can be traced.

### 2. Forecast drivers
Historical ratios are calculated and then projected forward. Most use the 5-year average:

| Driver | Basis |
|---|---|
| Revenue growth | Chosen scenario (Base / Bull / Bear), tapering 15% a year |
| COGS, salaries, other SG&A | % of revenue |
| D&A | % of opening PP&E |
| Interest expense | % of opening debt |
| Tax rate | % of EBT |
| Dividend payout | % of net income |
| Receivable, inventory and payable days | Working-capital days |
| Capital asset turnover | Revenue / PP&E, improving 0.5x a year |

### 3. Three-statement model
- **Income statement**, **balance sheet** and **cash flow statement** are fully linked over FY2024 to FY2028.
- **Supporting schedules:** working capital, PP&E and depreciation roll-forward, and the debt and interest schedule.
- Cash is the balancing item, carried from the cash flow statement to the balance sheet.

### 4. Scenarios
| Case | Starting growth (FY2024) | Basis |
|---|---|---|
| Base | about 12.2% | Average of historical growth |
| Bull | about 20.0% | Highest historical growth |
| Bear | about 6.2% | Lowest historical growth |

Growth tapers by 15% each year after the first. Change the case in cell `Model!E5`.

### 5. Discount rate (WACC)
- **Beta:** levered betas for 10 peers are unlevered, and the median is relevered at Alkem's capital structure (relevered beta about 0.39). A 5-year monthly regression against the Sensex sits on the `beta` sheet.
- **Cost of equity (CAPM):** risk-free rate 7.1% + beta × equity risk premium (about 8.0%, from the Nifty 50 TRI return of about 15.1%) = **about 10.2%**.
- **Cost of debt:** about 4.5% pre-tax, about 3.8% post-tax.
- **Capital structure:** peer median, about 2.9% debt and 97.1% equity.
- **WACC = 9.98%**

### 6. DCF
- Unlevered free cash flow = NOPAT + D&A − Capex − ΔNWC.
- Cash flows are discounted with `XNPV` from the 1 Feb 2024 transaction date, using actual dates.
- Terminal value is worked out both ways: **exit multiple** (30.4x EV/EBITDA) and **perpetual growth** (6%).
- Enterprise value + cash and investments − debt − non-controlling interest = equity value, which is divided by shares outstanding to give value per share.

### 7. Sensitivity analysis
Two-way data tables of intrinsic value per share:
- **Discount rate (8% to 11%) × exit multiple (15x to 35x)**
- **Discount rate (8% to 11%) × perpetual growth rate (4% to 7.5%)**

### 8. Trading comparables
Peer set: Dr. Reddy's, Zydus Lifesciences, Torrent Pharma, Mankind Pharma, Lupin, Aurobindo Pharma, Abbott India, GSK Pharma, Ipca Labs and Gland Pharma. Median EV/Revenue (5.9x), EV/EBITDA (30.4x) and P/E (48.5x) are applied to Alkem to get implied share prices.

---

## How to use

1. Clone the repository, or download `Alkem_Labs_Financial_Model.xlsx`.
2. Open it in **Microsoft Excel 2016 or later**. The model uses `XNPV`, `RRI`, `YEARFRAC`, data tables and dynamic array formulas. LibreOffice and Google Sheets may not calculate every cell the same way.
3. If Excel is set to manual calculation, switch it on: **Formulas → Calculation Options → Automatic**. This makes the data tables refresh.
4. Pick a scenario in `Model!E5` (Base Case / Bull Case / Bear Case).
5. To test other assumptions, edit the DCF inputs in `Model!E126:F133` (tax rate, exit multiple, growth rate, discount rate) or the forecast drivers in rows 6 to 18 of the Model sheet.

### Colour and layout convention
The **Temp** sheet sets a consistent layout: column D holds line items, E holds constants, F holds units, and calculations start in column H. Historical years are in columns H to L, and forecast years start in column M.

---

## Data sources

- **Financial statements:** Alkem Laboratories annual reports (consolidated), FY2019 to FY2023.
- **Peer market and financial data:** gathered in the `Comp Data` sheet as at the valuation date.
- **Index data:** Nifty 50 TRI daily closes (`Market Returns`) and BSE Sensex monthly closes (`beta`).
- **Alkem share prices:** 5-year monthly closing prices (`Alkem 5 year.csv`).

See the **Data Sources** sheet for the full audit trail, including retrieval dates and every change made after retrieval.

---

## Suggested repository layout

```
.
├── Alkem_Labs_Financial_Model.xlsx   # The model
├── README.md                         # This file
├── data/                             # Optional: raw inputs (e.g. Alkem 5 year.csv)
└── images/                           # Optional: screenshots of the football field and DCF
```

---

## Skills demonstrated

- Three-statement financial modelling with linked schedules
- DCF valuation using both exit-multiple and perpetual-growth terminal values
- WACC build: beta unlevering and relevering, CAPM, and capital structure
- Relative valuation with trading comparables
- Scenario and sensitivity analysis
- Football-field valuation summary
- Data sourcing and an audit trail

---

## Disclaimer

This model was built for **educational and portfolio purposes only**. It is not investment advice or a recommendation to buy or sell any security. The figures rest on public information and on assumptions that may not hold. Do your own research before making any investment decision.

---

## License

Released under the [MIT License](LICENSE). Feel free to fork, adapt and learn from it.
