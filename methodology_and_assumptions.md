# BANKVISION — Methodology & Assumptions

## 1. Financial Accounting Convention

The model assumes:
- Income is stored as positive values.
- Expenses are stored as negative values.
- Expense measures convert negative accounting amounts into positive presentation values.
- Net interest income is interest income minus interest expense.

## 2. Snapshot Methodology

Loan and deposit tables contain monthly snapshots.

The DAX measures:
1. Identify the selected reporting date.
2. Find the latest available snapshot on or before that date.
3. Retrieve balances from that snapshot.
4. Preserve relevant business filters such as product, branch and segment, where supported by relationships.

Snapshot balances must not be added across multiple reporting dates.

## 3. Budget Methodology

Actual-versus-budget analysis uses the same signed accounting convention.

Budget analysis is limited by the available budget dimensions.

Product-level and customer-segment-level budget comparisons are not supported by the documented FactBudget structure.

## 4. Time Intelligence

The project uses:
- Year-to-date calculations.
- Previous-year comparisons.
- Month-over-month comparisons.
- Year-over-year growth.

The Date dimension must be correctly configured and marked as a date table in Power BI.

## 5. Credit Risk Methodology

The project uses:
- NPL classification flags.
- Default classification flags.
- Days past due.
- Exposure at Default.
- Probability of Default.
- Loss Given Default.

The validity of these indicators depends on the source data definitions.

## 6. ECL Limitation

The current Illustrative ECL measure reads ExpectedCreditLossTND from the loan snapshot.

The source DAX documentation describes the underlying ECL concept as illustrative EAD × PD12M × LGD.

This is not a complete IFRS 9 model. It does not independently implement all staging, discounting, forward-looking scenario and probability-weighting requirements.

## 7. Analytical Validation

Before relying on the dashboard:
- Reconcile financial totals.
- Validate snapshot dates.
- Test filter propagation.
- Verify branch and product relationships.
- Validate ratios and denominators.
- Compare results against independent calculations.

## 8. Data Privacy

Public demonstrations must use synthetic, anonymized or appropriately licensed data.

No real customer names, account numbers, confidential banking transactions or sensitive business information should be published.
