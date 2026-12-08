# E-Commerce Customer Segmentation Analysis

An Excel project that finds which customers generate the most profit and which high-value customers are at risk of leaving.

**Tools:** Microsoft Excel (Excel Tables, Pivot Tables, Pivot Charts, Slicers, formulas)
**Author:** Moataz Elsayed

![Dashboard](dashboard.png)

## Business problem

An e-commerce company wants to know which customers generate the most profit, which high-value customers are at risk of leaving, and where to focus its marketing budget.

## Key questions

1. Which customer groups generate the highest profit?
2. Does the existing segmentation (Consumer / Premium / Enterprise / Small Business) explain profitability?
3. Which high-value customers are at high risk of churn?

## Dataset

- 50,000 rows (one row per customer) and 52 columns
- Key fields: `customer_segment`, `loyalty_tier`, `churn_risk_category`, `total_spent_usd`, `customer_lifetime_value_usd`, `customer_profitability_usd`
- The values look synthetic (very similar averages across segments, about $50K spend per customer), so the findings are a methodology demonstration.

## Data cleaning

| Check | Result | Action |
|---|---|---|
| Constant column (`dataset_year`) | Single value (2026) | Removed |
| Duplicate `customer_id` | 0 | None |
| Blank cells | 0 | None |
| Outliers (age, spend, satisfaction) | 0 | None |
| Inconsistent text values | 0 | None |
| Profit = CLV - CAC (all rows) | Max difference 5.8E-11 | None (floating-point rounding) |

## Method

1. Validated data quality, including a row-level check that Profit = CLV - CAC.
2. Converted the data to an Excel Table.
3. Built Pivot Tables by customer segment, loyalty tier, and churn risk.
4. Confirmed the churn risk score rises steadily from Very Low to Very High.
5. Cross-analyzed loyalty tier by churn risk (customer share, count, and profit).
6. Built an interactive dashboard with Pivot Charts and Slicers.

## Key findings

1. **Customer segment does not explain profit.** Average profit per customer differs by only about 3.0% between the highest and lowest segment, and each segment's share of profit matches its share of customers (Consumer: 45.01% of customers, 45.15% of profit).
2. **Loyalty tier is strongly associated with profit.** Diamond customers are 40.6% of customers but 76.5% of profit, averaging $108,597 each. Diamond and Platinum together are 61.7% of customers and 91.9% of profit.
3. **Churn risk is limited in size.** High and Very High risk customers are 5.4% of customers and 4.9% of profit.
4. **Churn risk is spread evenly across the top four tiers** (4.8% to 5.0%), so Diamond is not riskier than other tiers. But 986 Diamond customers are at High or Very High risk, holding $106.2M in profit (3.7% of the total).

## Recommendations

1. Stop targeting by customer segment.
2. Target by loyalty tier, with Diamond and Platinum as the priority.
3. Run a retention campaign for the 986 Diamond customers at High or Very High churn risk.
4. Keep spend low on the None and Bronze tiers (0.02% and 0.48% of profit).

## Limitations

- Loyalty tier is associated with profit, but this analysis does not show it causes higher profit. Tier is likely a result of spending.
- Churn risk is a modeled score, not observed churn.
- Averages are per customer, not weighted by order count.
- KPI cards reflect all customers; Slicers filter the charts only.

## Files

| File | Description |
|---|---|
| `customer_segmentation_analysis.xlsx` | Full workbook: README, Clean_Data, Analysis, Dashboard, Insights |
| `dashboard.png` | Screenshot of the dashboard |

## How to use

Download the workbook and open it in Excel. Use the Slicers on the `Dashboard` sheet to filter the charts by loyalty tier and customer segment. All Pivot Tables are on the `Analysis` sheet.
