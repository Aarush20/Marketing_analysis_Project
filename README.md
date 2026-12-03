# Shop Easy: Marketing Analytics Case Study

**Business question:** Where do visitors drop off, which products and content perform, and what do customers complain about?

An end-to-end marketing analytics case study for a fictional online retailer, "Shop Easy". The data lives in SQL Server, customer reviews are scored for sentiment in Python, and the results are presented in a Power BI report.

## Key findings
- **Conversion:** overall conversion was **9.6%**, ranging from 5.6% to 15.5% by product. Most visitors were lost between click and purchase.
- **Engagement:** monthly views fell from about 1.25M to 0.73M over the period.
- **Customer feedback:** of **1,363 reviews**, about **31% were negative or mixed**, mainly about products breaking early and not matching their description.

## What's in this repo
| File | What it is |
|---|---|
| `PortfolioProject_MarketingAnalytics.bak` | SQL Server database backup (customers, products, customer journey, engagement, reviews, geography) |
| `customer_review_sentiment_analysis.ipynb` | Python notebook that reads the reviews from SQL Server and scores them with NLTK VADER |
| `case_study.pbix` | Power BI report |

## Approach
1. **Data preparation (SQL Server):** cleaned 5 tables (customer journey, reviews, customers, engagement, products). Removed duplicates with `ROW_NUMBER()`, filled missing values, split combined views/clicks fields, and joined customers to geography.
2. **Sentiment analysis (Python):** scored each review with NLTK VADER, then combined the score with the star rating to label reviews as Positive, Mixed Positive, Mixed Negative, Negative or Neutral, and grouped scores into buckets.
3. **Reporting (Power BI):** a 4-page report covering conversion, the funnel, content engagement and customer sentiment, filterable by product, year and month.

## How to run
1. Restore `PortfolioProject_MarketingAnalytics.bak` in SQL Server (SSMS → Restore Database).
2. In the notebook, update the server name in the connection string, then run all cells. It writes `customer_reviews_with_sentiments.csv`.
3. Open `case_study.pbix` in Power BI Desktop and point the data source at your restored database.

## Tools
SQL Server, Python (pandas, pyodbc, NLTK), Power BI, Excel
