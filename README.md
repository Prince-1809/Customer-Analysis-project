# Customer Shopping Behavior Analysis

End-to-end analysis of retail customer shopping behavior — from raw data cleaning in Python, through structured business-question queries in SQL, to an interactive Power BI dashboard and stakeholder-ready recommendations.

## Business Problem

A leading retail company wants to better understand its customers' shopping behavior in order to improve sales, customer satisfaction, and long-term loyalty. Management has noticed shifts in purchasing patterns across demographics, product categories, and sales channels (online vs. offline), and wants to know which factors — discounts, reviews, seasons, payment preferences — drive consumer decisions and repeat purchases.

**Overarching business question:**
> How can the company leverage consumer shopping data to identify trends, improve customer engagement, and optimize marketing and product strategies?

## Project Workflow

| Stage | Tool | Description |
|---|---|---|
| 1. Data Preparation & Modeling | Python (pandas) | Clean, transform, and engineer features from the raw dataset |
| 2. Data Analysis | SQL (PostgreSQL) | Structure the data and run queries on customer segments, loyalty, and purchase drivers |
| 3. Visualization & Insights | Power BI | Interactive dashboard highlighting key patterns and trends |
| 4. Report & Presentation | Markdown / PPTX | Summarize findings and recommendations for stakeholders |
| 5. Repository | GitHub | Central home for all scripts, queries, and dashboard files |

## Dataset

- **Rows:** 3,900 purchase transactions
- **Columns:** 18
- **Key features:**
  - *Customer demographics:* Age, Gender, Location, Subscription Status
  - *Purchase details:* Item Purchased, Category, Purchase Amount, Season, Size, Color
  - *Shopping behavior:* Discount Applied, Promo Code Used, Previous Purchases, Frequency of Purchases, Review Rating, Shipping Type, Payment Method
- **Missing data:** 37 null values in `Review Rating`

## Repository Structure

```
customer-shopping-behavior-analysis/
├── data/
│   └── raw/                     # Original dataset (or link/instructions to source)
├── python/
│   └── data_cleaning.py         # Cleaning, feature engineering, DB load
├── sql/
│   └── business_queries.sql     # All business-question queries
├── powerbi/
│   └── customer_behavior_dashboard.pbix
├── report/
│   └── Customer_Shopping_Behavior_Analysis.pdf
├── presentation/
│   └── Customer_Shopping_Behavior_Analysis.pptx
└── README.md
```

## 1. Data Preparation (Python)

- **Data loading:** Imported the dataset with `pandas`.
- **Initial exploration:** `df.info()` and `.describe()` for structure and summary statistics.
- **Missing data handling:** Imputed missing `Review Rating` values using the median rating per product category.
- **Column standardization:** Renamed columns to `snake_case`.
- **Feature engineering:**
  - `age_group` — created by binning customer ages
  - `purchase_frequency_days` — derived from purchase data
- **Data consistency check:** Verified redundancy between `discount_applied` and `promo_code_used`; dropped `promo_code_used`.
- **Database integration:** Loaded the cleaned DataFrame into PostgreSQL for SQL analysis.

## 2. Data Analysis (SQL)

Structured queries answered 10 key business questions, including:

1. **Revenue by Gender** — Male customers generated ~$157,890 vs. ~$75,191 for female customers.
2. **High-Spending Discount Users** — Identified 839 customers who used a discount but still spent above the average purchase amount.
3. **Top 5 Products by Rating** — Gloves, Sandals, Boots, Hat, Skirt (ratings 3.78–3.86).
4. **Shipping Type Comparison** — Express shipping customers spend slightly more on average ($60.48) than Standard ($58.46).
5. **Subscribers vs. Non-Subscribers** — Non-subscribers (2,847 customers) generate far more total revenue ($170,436) than subscribers (1,053 customers, $62,645), though average spend is similar (~$59–60).
6. **Discount-Dependent Products** — Hat, Sneakers, Coat, Sweater, and Pants have the highest discount-usage rates (47–50%).
7. **Customer Segmentation** — 3,116 Loyal, 701 Returning, and 83 New customers.
8. **Top 3 Products per Category** — e.g., Jewelry/Sunglasses/Belt (Accessories), Blouse/Pants/Shirt (Clothing), Sandals/Shoes/Sneakers (Footwear), Jacket/Coat (Outerwear).
9. **Repeat Buyers & Subscriptions** — Non-subscribers account for the majority of repeat buyers (2,518 vs. 958), suggesting subscription status doesn't strongly predict repeat purchasing.
10. **Revenue by Age Group** — Young Adults lead ($62,143), followed by Middle-aged ($59,197), Adult ($55,978), and Senior ($55,763).

Full query set: [`sql/business_queries.sql`](sql/business_queries.sql)

## 3. Dashboard (Power BI)

An interactive dashboard was built to explore the data by subscription status, gender, category, and shipping type, featuring:

- **KPI cards:** 3.9K customers, $59.76 average purchase amount, 3.75 average review rating
- **Subscription split:** 27% subscribed vs. 73% not subscribed
- **Revenue & sales by category**
- **Revenue & sales by age group**
- Slicers for Subscription Status, Gender, Category, and Shipping Type

File: [`powerbi/customer_behavior_dashboard.pbix`](powerbi/customer_behavior_dashboard.pbix)

## 4. Business Recommendations

- **Boost Subscriptions** — Promote exclusive benefits to grow the subscriber base.
- **Customer Loyalty Programs** — Reward repeat buyers to help move Returning customers into the Loyal segment.
- **Review Discount Policy** — Balance discount-driven sales boosts against margin erosion, especially for high discount-dependency products.
- **Product Positioning** — Feature top-rated and best-selling products more prominently in marketing campaigns.
- **Targeted Marketing** — Concentrate efforts on high-revenue age groups (Young Adults, Middle-aged) and Express-shipping users.

## Tech Stack

- **Python** — pandas (data cleaning, feature engineering)
- **PostgreSQL** — SQL (business analysis)
- **Power BI** — Dashboard & visualization
- **GitHub** — Version control and project hosting

## How to Reproduce

1. Clone the repo:
   ```bash
   git clone https://github.com/<your-username>/customer-shopping-behavior-analysis.git
   cd customer-shopping-behavior-analysis
   ```
2. Install Python dependencies:
   ```bash
   pip install pandas psycopg2-binary
   ```
3. Run the cleaning script:
   ```bash
   python python/data_cleaning.py
   ```
4. Load the cleaned data into PostgreSQL and run the queries in `sql/business_queries.sql`.
5. Open `powerbi/customer_behavior_dashboard.pbix` in Power BI Desktop to explore the dashboard.

## Deliverables

- [x] Cleaned & feature-engineered dataset (Python)
- [x] SQL business analysis queries
- [x] Power BI interactive dashboard
- [x] Project report ([report](report/Customer_Shopping_Behavior_Analysis.pdf))
- [x] Stakeholder presentation ([slides](presentation/Customer_Shopping_Behavior_Analysis.pptx))
- [x] GitHub repository with all code and dashboard files

## Author

*Prince Kumar Ray / 9508710188 / .*

## License

*Add a license (e.g., MIT) if you want this repo to be reusable by others.*
