# Indian Personal Loan Default Risk Analysis

An analysis of 25,000 personal loan applications using **Python, SQL Server and Power BI**, to find who is likely to default and whether interest rates reflect that risk.

**6.14%** of loans (1,535) defaulted.

## Key findings

- **CIBIL score matters most:** Poor borrowers default at 23.77%, Fair at 4.26% and Good at 0.77%.
- **Pricing misses the risk:** Poor and Fair borrowers both pay about 22.5% interest.
- **Late payments raise risk:** 1.48% default with none, 31.76% with five.
- **High credit use raises risk:** 1.99% below 30% utilization, 20.88% at 80% or more.
- **Collateral helps:** secured loans default at 3.59%, unsecured at 6.85%.

## Recommendations

- Charge Poor-CIBIL borrowers more, or tighten approval.
- Review applicants with 60%+ utilization or three or more late payments.
- Encourage collateral.

## Project workflow

1. **Python:** cleaned the data, filled missing values and added five features.
2. **SQL Server:** answered ten business questions.
3. **Power BI:** built a one-page interactive dashboard.

## How to run

1. Run the Python notebook.
2. Load the cleaned data into the `LoanDefaulter` database as `dbo.cleaned_india_personal_loan_data`.
3. Run the SQL queries, then open the Power BI file.

## Limitations

The results show association, not cause. The data has no dates or loss amounts.
