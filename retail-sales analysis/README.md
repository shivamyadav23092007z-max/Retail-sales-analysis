# Retail Sales Profit Analysis

A beginner data analysis project in Python (pandas, NumPy, matplotlib, seaborn) on a synthetic dataset of retail sales in Indian cities.

## Business problem
A retail chain manager wants to understand **what drives the profit earned on each sale**, so the store can plan discounts, staff effort and product focus better. This project cleans 255 raw sales records, studies the patterns in profit and flags the sales that need attention.

## Questions
1. What does the profit look like overall?
2. Do `Quantity` and `Time_In_Store_Min` affect profit?
3. Does profit differ by `City`, `Product_Category`, `Customer_Type` and `Payment_Mode`?
4. Which sales need attention? (**At Risk** = profit below ₹500)

## Project structure
```
retail-sales-profit-analysis/
├── data/
│   ├── raw/retail_data.csv              (original file, not edited)
│   └── processed/retail_data_clean.csv  (saved by the notebook)
├── notebooks/retail_sales_analysis.ipynb
├── images/                              (5 charts saved by the notebook)
├── requirements.txt
└── README.md
```
Run it with `pip install -r requirements.txt` and then open the notebook in Jupyter and choose **Run All**.

## Data dictionary
| Column | Type | Meaning | Valid values / range |
|---|---|---|---|
| Sale_ID | text | Unique sale ID | S1001 to S1250 |
| Sale_Date | date | Date of sale | YYYY-MM-DD, last two years |
| City | category | City of the store | Delhi, Mumbai, Bengaluru, Pune, Jaipur |
| Product_Category | category | Type of product sold | Groceries, Clothing, Electronics, Home_Decor |
| Customer_Type | category | Kind of customer | Regular, New, Member |
| Payment_Mode | category | How the customer paid | UPI, Card, Cash, Wallet |
| Unit_Price | number (₹) | Price of one item | about 60 to 27,400 |
| Quantity | number | Items bought | 1 to 8 |
| Discount_Percent | number | Discount given | 0 to 100 (valid range 0–30 in clean data) |
| Time_In_Store_Min | number | Minutes the customer spent in store | about 5 to 59 |
| Customer_Age | number | Age in years | 18 to 62 |
| Profit_INR | number (₹) | **Outcome:** profit on the sale | about 40 to 1,916 |

## Data cleaning summary
| Problem found | How I fixed it | Why |
|---|---|---|
| 5 exact duplicate rows | Removed (255 → 250 rows) | Duplicates would double count sales |
| `City` written as `jaipur`, `MUMBAI`, `' Pune'`, `'Mumbai  '` | `strip()` and `title()` | One spelling per city so groupby is correct |
| 2 impossible `Discount_Percent` values (-15 and 135) | Set to missing, filled with median of the product category | A discount must be 0 to 100 |
| Missing `Unit_Price` (5) and `Discount_Percent` | Median of same `Product_Category` | Prices differ a lot between categories |
| Missing `Time_In_Store_Min` (4), `Customer_Age` (5) | Overall median | Safe against extreme values |
| Missing `Payment_Mode` (6) | Mode (most common) | It is a category |
| Dates stored as text | Converted to datetime | Needed for month grouping |

## New columns created
`Revenue_INR`, `Profit_Margin_Pct`, `Profit_Status` (At Risk / Healthy / Star), `Age_Group` (binned age), `Sale_Month`.  
(Note: the dataset is computer-generated, so some profit margins are above 100% of revenue, which would not happen in a real store. I kept the margin column only for practice.)

## Key findings (from my data, 250 unique sales)
- Average profit per sale is **₹829** (median ₹806); half of the sales fall between ₹591 and ₹1,037.
- **Quantity** (correlation 0.51) and **Time_In_Store_Min** (0.48) are the main drivers. Average profit goes from ₹536 for 1 item to ₹1,086 for 5 items.
- **Discount_Percent** (0.02) and **Customer_Age** (-0.10) have almost no relation with profit.
- **Electronics** earns the most per sale (₹1,001); **Home Decor** (₹727) and **Groceries** (₹748) earn the least.
- Pune, Mumbai and Delhi are above average; Bengaluru is lowest (₹744). Payment mode barely matters.
- **41 sales (16.4%) are At Risk.** 44% of single-item sales are At Risk, compared with 3.4% of 5-item sales.

## Charts
![Profit distribution](images/01_profit_distribution.png)
![Numeric columns vs profit](images/02_numeric_vs_profit.png)
![Profit by category](images/03_profit_by_category.png)
![Monthly profit](images/04_monthly_profit.png)
![At Risk sales](images/05_at_risk_sales.png)

## Recommendations
1. Encourage bigger baskets (bundles, add-on suggestions), especially in Groceries and Home Decor.
2. Keep customers in the store longer (layout, demos, helpful staff).
3. Review blanket discounts: higher discounts did not change profit in this data.
4. Promote Electronics and Clothing, and fix pricing or bundling for Groceries and Home Decor.
5. Review Bengaluru and Mumbai, which have the highest share of At Risk sales.
6. Track At Risk sales monthly and add data-entry checks to stop impossible values and duplicates.
