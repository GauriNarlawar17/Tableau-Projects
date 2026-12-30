# Tableau-Projects
Data Analysis  
# Asian Dramas Data Analytics

A first data analytics portfolio project exploring popular Asian dramas across countries like South Korea, China, Thailand, Japan, and the Philippines—covering trends, popularity, audience gender counts, and review sentiment[cite: 4, 5, 6, 7].

## What's Inside
- **Data Cleaning (`demo.ipynb`):** Parsed `reviewer_gender_info` using Python and regex into `Female_Count`, `Male_Count`, `Unknown_Count`, `Gender_Status`, and `Total_Gender_Records`, then exported `Drama_Analysis_Cleaned.xlsx` (4,999 rows, 41 columns)[cite: 4].
- **Tableau Dashboards:**
  - *Asian Dramas Analytics Dashboard* (overview KPIs, country map, content rating, show types, genre flow)[cite: 5]
  - *Audience Engagement and Popularity* (top shows by viewers and ratings, genre counts, country totals)[cite: 6]
  - *Sentiment Analysis & Reviews* (1.87M review sentences, positive/negative split, gender breakdown)[cite: 7]
- **Report:** An 8-section analytics report covering problem statement, dataset overview, preprocessing, dashboards, calculated fields, insights, assumptions/recommendations, and conclusion[cite: 1, 2, 3].

## Tools Used
- Python (`pandas`, `re`, `numpy`), Jupyter Notebook
- Microsoft Excel
- Tableau

## Notes
- KPI totals in Tableau (e.g., 4,982 dramas) can differ slightly from raw Excel counts (4,999 rows) due to filtering or missing values[cite: 4, 5].
- Empty/sparse columns (`Column1`–`Column3`, some dates/ratings) are noted as data quality limitations.
