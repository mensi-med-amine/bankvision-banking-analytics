# BANKVISION — Data Dictionary

## FactGeneralLedger

| Column | Business meaning |
|---|---|
| SignedAmountTND | Accounting amount using signed convention |
| AccountKey | Financial account reference |
| DateKey | Accounting date reference |
| BranchKey | Branch reference, if present in the model |

**Purpose:** Financial income, expense and profitability analysis.

## FactBudget

| Column | Business meaning |
|---|---|
| BudgetAmountTND | Budgeted financial amount |
| AccountKey | Financial account reference |
| DateKey | Budget period reference |

**Purpose:** Financial planning and budget comparison.

**Limitation:** The DAX source documents that this table has no ProductKey or SegmentKey.

## FactDepositSnapshot

| Column | Business meaning |
|---|---|
| DateKey | Deposit snapshot date |
| DepositBalanceTND | Total deposit balance |
| MonthlyInterestExpenseTND | Monthly deposit interest expense |

**Purpose:** Deposit and funding analysis.

## FactLoanSnapshot

| Column | Business meaning |
|---|---|
| DateKey | Loan snapshot date |
| LoanID | Unique loan identifier |
| OutstandingBalanceTND | Outstanding loan balance |
| NPLFlag | Non-performing loan indicator |
| DefaultFlag | Default indicator |
| DaysPastDue | Number of days past due |
| ExpectedCreditLossTND | Illustrative expected credit loss |
| EADTND | Exposure at Default |
| PD12M | 12-month Probability of Default |
| LGD | Loss Given Default |

**Purpose:** Credit portfolio and risk analytics.

## Dimension Tables

### DimDate
Date attributes used for time intelligence.

### DimAccount
Financial account classifications, including account types, account names and statement lines.

### DimBranch
Bank branch attributes.

### DimSegment
Customer segment attributes.

### DimProduct
Banking product attributes.

## Data Quality Considerations

- Verify uniqueness of dimension keys.
- Check fact-table foreign keys.
- Validate missing values.
- Check snapshot completeness.
- Validate accounting signs.
- Confirm the meaning and units of risk indicators.

Only columns confirmed in the actual model should be included in a final production data dictionary.
