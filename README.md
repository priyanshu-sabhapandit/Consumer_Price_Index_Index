# Consumer_Price_Index_Index
Exploratory data analysis of India's Consumer Price Index (CPI) examining category contributions, Y-o-Y inflation trends (2017–2023), food inflation spikes, COVID-19 lockdown impacts, and crude oil price correlations.

## Project Objective

Act as a data analyst to derive actionable insights from the CPI dataset across five core areas: category contributions, long-term inflation trends, food price volatility, pandemic-era disruptions, and global crude oil sensitivity.

## Key Analytical Questions

1. **Contribution of Broader Categories**
   - Calculate the share of each broader category (e.g., Food, Clothing, etc) in the total CPI basket using the latest available month's data.
   - *Constraint:* Equal weights are assumed across all categories.
   - *Output:* Identify the category with the highest index value-based contribution (summing to 100%).

2. **Year-over-Year (Y-o-Y) Inflation Trend (2017 Onwards)**
   - Analyse the annual Y-o-Y increase in General CPI (Rural + Urban) starting from 2017.
   - *Output:* Line chart of Y-o-Y growth rate, identification of the peak inflation year, and research-backed reasons for the spike.

3. **Food Inflation Analysis (12 Months Ending May 2023)**
   - Focus on the 12-month window leading up to May 2023 (context: the run-up to the November 2023 high inflation).
   - **MoM Trend:** Track month-on-month (MoM) changes in the broader food bucket and highlight the months with the highest and lowest food inflation.
   - **Absolute Change & Contributor:** Measure absolute inflation changes over the 12 months and pinpoint the single biggest individual contributor *within* the food category.

4. **Impact of the COVID-19 Pandemic**
   - Evaluate how the first national lockdown (March 2020) affected CPI inflation percentages.
   - *Focus:* Healthcare, food, and essential services categories.
   - *Output:* Before-and-after comparison of inflation trends around March 2020.

5. **Influence of Global Oil Price Fluctuations (2021–2023)**
   - Examine Month-on-Month (MoM) trends comparing imported crude oil prices against inflation across all CPI categories.
   - *Output:* Visual trend comparison and correlation analysis (e.g., `=CORREL` in Excel) to identify the category most sensitive to crude oil price fluctuations.

## Methodology & Tools

- **Data Analysis:** Excel (Pivot Tables, `=CORREL`, AVERAGEIFS, MoM & Y-o-Y formulas) 
- **Visualisation:** Charts & dashboards illustrating inflation trends, category shares, and oil price correlations.
  <img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/14f665f3-3768-4634-ab50-85c44c87ba39" />
