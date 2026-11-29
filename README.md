# Customer-Churn-Rate-analysis-with-Python
End-to-end customer churn analysis built with Python, Pandas, and SQLite. Cleaned and merged customer, subscription, and support tables, engineered churn risk tiers and tenure metrics, and uncovered key attrition drivers (28.57% overall churn, 60% in Basic plans, 83.33% in referral sign-ups) with Matplotlib visualizations and pivot summaries.


Customer Churn & Retention Analysis (SQLite, Python, Matplotlib & Pandas)

Project Overview
An end-to-end data analytics project built to identify why subscription customers cancel, measure the financial impact of churn, and segment users by risk level. Using Python and SQLite, three relational tables (db_customer, db_subscription, and db_support) were extracted, cleaned, merged, and analyzed to generate actionable business recommendations.

Data Cleaning & Preparation -

1 Database Integration: Queried sqlite_master using sqlite3 and dynamically loaded all three tables into Pandas DataFrames.
2 Customer Table Hygiene: Renamed columns for clarity, dropped empty/sparse fields (interests and pincode), standardized inconsistent gender labels (Men/Women mapped to Male/Female), converted dob strings to datetime, and imputed missing country values by mapping customer state records.
3 Subscription & Support Cleaning: Converted subscription, renewal, and cancellation date strings into datetime formats and removed redundant support columns (col_1, comment).
4 Deduplication Before Merging: Prevented row duplication during left joins by counting total support tickets per user (complaint_count) and retaining only the most recent support interaction (drop_duplicates(keep='last')), preserving a clean 21-customer master dataset.

Feature Engineering -

1 Churn Flag (churn_falg): Created a binary indicator (1 for cancelled, 0 for active) based on cancellation_date.
2 Customer Tenure (tenure_days): Calculated active lifespan in days from subscription_start_date to either cancellation_date or the current date.
3 Churn Risk Tiers (churn_risk): Used np.select to categorize users into low (< 50), med (50–69), and high (≥ 70) risk segments based on churn_score.

Key Insights & Business Findings -

1 Overall Retention & Revenue Impact: Out of 21 customers, the churn rate is 28.57% (retention rate 71.43%), with an average tenure of 1,593 days (~4.4 years). Average Revenue Per User (ARPU) is Rs. 18.85 thousand, and churned users represent Rs. 73.94 thousand in lost monthly revenue.
2 Plan Tier Vulnerability: Basic plan users have the highest churn rate at 60.00%, compared to 22.22% for Standard and 14.29% for Premium subscribers.
3 Acquisition Channel Gap: Referral sign-ups show an 83.33% churn rate versus 16.67% for Paid users and 0.00% for Organic users.
4 Geographic & Temporal Trends: Churn is heavily concentrated in Karnataka (100%), Meghalaya (66.67%), and Telangana (50%), with cancellations peaking in October 2024.
5 Support Escalations: 19.05% of customers had escalated complaints (averaging 0.43 complaints per user), and low CSAT scores (10–30) directly preceded cancellations citing high pricing, lack of content, and switching to competitors.

Tools & Technologies -

Languages & Libraries: Python, SQL (SQLite3), Pandas, NumPy, Matplotlib, 
Deliverables: Cleaned master dataset (churn_data.csv), pivot table summaries, trend/segment bar charts, and an executive insights report
