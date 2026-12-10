# BANKVISION — Business Requirements

## 1. Business Problem

Banking institutions manage large volumes of financial, customer, deposit and credit information.

Without a unified analytical environment, financial managers may face difficulties monitoring profitability, comparing actual results against budget, tracking deposit growth and identifying credit risk.

BANKVISION addresses this challenge through a centralized Power BI reporting solution.

## 2. Business Stakeholders

| Stakeholder | Main analytical needs |
|---|---|
| Executive Management | Overall financial performance |
| Finance Department | Profitability and budget control |
| Treasury Department | Deposits and funding analysis |
| Credit Department | Loan portfolio monitoring |
| Risk Management | NPL, default and delinquency indicators |
| Branch Managers | Branch-level business performance |

## 3. Functional Requirements

### FR01 — Financial Performance
The solution must calculate and display:
- Interest income and expenses.
- Net interest income.
- Non-interest income.
- Operating expenses.
- Impairment charges.
- Pre-tax profit and net profit.
- Cost-to-income ratio.

### FR02 — Budget Monitoring
The solution must:
- Compare actual and budgeted financial results.
- Calculate absolute budget variances.
- Calculate percentage variances.
- Monitor net profit against budget.

### FR03 — Deposit Analytics
The solution must:
- Display deposit balances.
- Monitor monthly and yearly deposit growth.
- Calculate deposit funding costs.
- Calculate the loans-to-deposits ratio.
- Analyze deposit composition by customer segment.

### FR04 — Credit Portfolio
The solution must:
- Display outstanding loan exposure.
- Monitor loan portfolio growth.
- Calculate average loan balances.
- Analyze exposure by product and customer segment.

### FR05 — Credit Risk
The solution must:
- Monitor non-performing loan exposure.
- Calculate NPL ratios.
- Track defaulted loans.
- Monitor overdue exposures.
- Display EAD, PD, LGD and illustrative ECL indicators.

### FR06 — Executive Reporting
The solution must provide consolidated financial indicators and historical comparisons for management.

## 4. Non-Functional Requirements

- Consistent financial definitions.
- Reliable calculations.
- Interactive filters.
- Clear and consistent visual design.
- Appropriate data privacy.
- Documented business assumptions.
- Maintainable DAX calculations.

## 5. Expected Business Benefits

- Improved financial visibility.
- Faster performance monitoring.
- Better budget control.
- Improved deposit and credit portfolio analysis.
- More structured risk monitoring.
- Better management reporting.

## 6. Project Scope Limitations

BANKVISION is a portfolio demonstration. Its results depend on the quality, completeness and definitions of the underlying data.

It does not replace core banking systems, regulatory reporting systems or validated credit risk models.
