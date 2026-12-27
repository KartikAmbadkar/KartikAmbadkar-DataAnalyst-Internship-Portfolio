# Kartik Ambadkar: Data Analyst Internship Portfolio

ApexPlanet Data Analytics Internship: one sales dataset taken from raw data to tested recommendations.

[Tableau dashboard](https://public.tableau.com/app/profile/kartik.a6697/viz/ApexPlanetDatasetDashboard/Dashboard1) · [Final presentation](ApexPlanet_Final_Presentation.pptx) · [Task 3 video demo](https://www.linkedin.com/feed/update/urn:li:activity:7534635672830160896/) · [Portfolio website](https://kartikambadkar.github.io/KartikAmbadkar-DataAnalyst-Internship-Portfolio/) 

![Sales and customer dashboard](assets/Dashboard1.png)

## Projects
| Task | Focus | What I did |
|---|---|---|
| [Task 1](https://github.com/KartikAmbadkar/Apex-planet-task1) | Data Immersion & Wrangling | Cleaned 1,000 orders, repaired 8 duplicate order IDs and built a 27-column analysis-ready table. |
| [Task 2](https://github.com/KartikAmbadkar/Apex-planet-task2) | EDA & Business Intelligence | Explored the data with 10 charts and SQL queries, and proposed KPIs in a dashboard mockup. |
| [Task 3](https://github.com/KartikAmbadkar/Apex-planet-task3) | Deep-Dive Analysis & Dashboard | Segmented 947 customers by recency, frequency and spend, and built an interactive Tableau dashboard. |
| [Task 4](https://github.com/KartikAmbadkar/Apex-planet-task4) | Storytelling & Statistical Validation | Tested the main findings statistically and turned them into an 11-slide stakeholder deck. |

## Key findings
- ₹13.94 Cr revenue from 1,000 orders and 947 customers, broadly flat across 2025.
- Only 5.5% of customers ordered more than once; they bring 11.6% of revenue.
- 104 high-spending customers (₹3.2 Cr) last ordered about 270 days ago on average.
- August–September order value was 15% lower (p = 0.026), but not significant after correcting for 8 tests (p = 0.21).

## Recommendations
1. Win back the high spenders who have gone quiet, using a holdout group to measure the effect.
2. Offer recent high spenders a reason to place a second order.
3. Test a promotion in August–September 2027.

## Technical skills
- Python (pandas, SciPy, scikit-learn)
- SQL (SQLite)
- Tableau Public
- Data cleaning and feature engineering
- Exploratory data analysis
- RFM customer segmentation
- Hypothesis testing
- Data storytelling

## Key learnings
- Check the data before trusting it. Repeated order IDs had to be fixed first.
- Choose methods the data can support. Cohort and funnel analysis did not fit this dataset.
- Say how sure you are. A p-value below 0.05 can fail after correcting for multiple tests.
- End an analysis with an action and a way to measure it.

## A note on the data
The dataset appears to be synthetic and covers one year, so treat the findings as a demonstration of method.
