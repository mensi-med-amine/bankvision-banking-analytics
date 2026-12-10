# BANKVISION — Banking Analytics

### Financial Performance, Liquidity & Credit Risk Intelligence

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Analytics-blue)
![Domain](https://img.shields.io/badge/Domain-Banking-17365D)

## 1. Project Overview

BANKVISION is a Banking Business Intelligence project developed with Power BI to analyze financial performance, deposits, liquidity, credit portfolios and credit risk.

It transforms banking data into actionable insights through interactive dashboards and 80 DAX measures.

## 2. Business Objectives

- Monitor financial performance and profitability.
- Analyze income, expenses and budget variances.
- Track deposits and liquidity indicators.
- Monitor loan portfolios and outstanding exposure.
- Identify credit risk and non-performing loans.
- Compare branch and product performance.

## 3. Technologies

| Technology | Purpose |
|---|---|
| Power BI | Interactive dashboards |
| DAX | Business calculations and KPIs |
| Power Query | Data preparation |
| Data Modeling | Dimensional modeling |
| SQL | Future extension |
| Python | Future extension |
| GitHub | Version control |

**Implementation:** The current solution includes Power BI dashboards and 80 implemented DAX measures. SQL and Python are planned extensions.

## 4. Data Architecture

The project follows a dimensional modeling approach.

**Fact Tables**
- `FactGeneralLedger` — Financial transactions.
- `FactBudget` — Budget amounts.
- `FactDepositSnapshot` — Deposit balances.
- `FactLoanSnapshot` — Loan balances and risk indicators.

**Dimension Tables**
- `DimDate`
- `DimAccount`
- `DimBranch`
- `DimSegment`
- `DimProduct`

Architecture: Data Sources → Power Query → Data Model → DAX Measures → Power BI Dashboards.

## 5. Dashboard Pages

| Page | Description |
|---|---|
| 01 — Executive Overview | Overall banking performance |
| 02 — Financial Performance | Income, expenses and profitability |
| 03 — Budget & Financial Control | Actual vs. budget analysis |
| 04 — Liquidity & Deposits | Deposits and liquidity monitoring |
| 05 — Credit Portfolio Analytics | Loan exposure and portfolio composition |
| 06 — Credit Risk Intelligence | NPL, default rates, EAD, PD and LGD |
| 07 — Executive Insights | Profitability and business performance |

## 6. DAX Measures

The project includes **80 DAX measures** covering:

- Financial performance.
- Time intelligence.
- Budget analysis.
- Liquidity and deposits.
- Credit portfolio.
- Credit risk.
- Branch and product analysis.
- Reporting support.

Files:
- `dax/BANKVISION_All_DAX_Measures.dax`
- `documentation/dax_measures_documentation.md`

## 7. Key Business KPIs

| KPI | Description |
|---|---|
| Net Profit | Overall profitability |
| Net Interest Income | Interest income minus expenses |
| Cost-to-Income Ratio | Operating efficiency |
| Deposit Growth YoY | Annual deposit growth |
| Loans-to-Deposits Ratio | Lending relative to deposits |
| Loan Exposure | Outstanding loan balances |
| NPL Ratio | Non-performing loan exposure |
| Default Rate | Share of defaulted loans |
| EAD | Exposure at Default |
| PD | Probability of Default |
| LGD | Loss Given Default |
| ECL | Expected Credit Loss |

## 8. Methodology & Assumptions

- Financial amounts follow a signed accounting convention.
- Expenses are stored as negative values.
- Monthly loan and deposit balances use snapshot logic.
- Snapshot balances are not summed across months.
- Budget analysis respects available model dimensions.
- ECL calculations are illustrative, not a complete IFRS 9 model.

## 9. Repository Structure

```text
bankvision-banking-analytics/
│
├── README.md
├── dashboard/
│   └── BANKVISION.pbix
├── dax/
│   └── BANKVISION_All_DAX_Measures.dax
├── data/
│   └── README.md
├── documentation/
│   ├── business_requirements.md
│   ├── data_dictionary.md
│   ├── data_model.md
│   ├── dax_measures_documentation.md
│   └── methodology_and_assumptions.md
├── screenshots/
├── sql/
├── python/
└── LICENSE
```

## 10. Business Value

BANKVISION demonstrates practical skills in:

- Banking Business Intelligence.
- Financial and profitability analysis.
- Power BI dashboard development.
- Advanced DAX calculations.
- Dimensional data modeling.
- Liquidity and credit risk monitoring.

## 11. Future Enhancements

- SQL data integration.
- Python analytics and forecasting.
- Advanced credit risk modeling.
- Automated reporting.
- Row-Level Security.
- IFRS 9-compliant ECL modeling.

## 12. Disclaimer

BANKVISION is an independent educational portfolio project. It does not represent an actual banking system or official financial risk assessment.

All public demonstration data should be synthetic, anonymized or appropriately licensed.

---

**BANKVISION — Turning Banking Data into Financial Intelligence.**
