## Project Overview

  This project analyzes county-level hospital labor trends to address a real business problem in the U.S. healthcare sector.
  
---

## Business Problem

  Californian counties are facing rising hospital labor costs, healthcare workforce shortages, and changing labor market conditions.
  
---

## Business Question

  Based on county-level labor trends, which geographic markets show signs of a breaking point in the hospital sector (rising costs alongside a shrinking workforce) that may indicate future facility closures   or service reductions?
  
---

## Conclusion 

From year 2020 to 2025, Alameda County faced decrease of 8% in employment levels, and 29.9% increase in average weekly wage growth, showing signs of breaking point in the hospital sector...
(rising costs + shrinking workforce).

[Insight Report](/.[API]%20Hospital%20Wages%20%26%20Employment%20Trend%20Analysis%20[2020-2025]/Insight_Report/Insights%20Report.pdf) concludes the analysis of the project.

---

## Data

  The analysis uses six years (2020–2025) of hospital wage and employment data across ten California counties, together with the National Average Weekly Wage and the U.S. Employment Cost Index (ECI) obtained   from the Bureau of Labor Statistics (BLS) and Quarterly Census of Employment and Wages (QCEW).
  
---

## Analysis

- Number of Operating Hospitals By County
  ![Image](Images/1_operating_hospitals.png)

- Share of Employment by Ownership Type

![Image](Images/2_county%20ownership%20share.png)

- Overall Employment Rate

![Image](Images/3_overall%20emp%20rate.png)

- Average Weekly Wages by Ownership Type

![Image](Images/4_avg%20weekly%20by%20ownership.png)

- Total Monthly Hospital Wages

![Image](Images/5_monthly%20hospital%20wages%20(total).png)

- Year-On-Year Wage Growth

![Image](Images/6_%20yoy_wage_growth.png)

- Median Weekly Wage by Ownership Type

![Image](Images/7_Trend%20of%20median%20weekly%20wages%20by%20ownership.png)

- National Average VS Counties (Median Weekly Wages)

![Image](Images/8_%20county_median_avg_weekly_vs_national_avg.png)

- Employment Changes Since 2020

![Image](Images/9_emp%20chaanges.png)

- National ECI Growth Rate VS County Wage Growth

![Image](Images/10_wage%20growth%20in%20contrast%20with%20nation%20avg.png)


## Dashboard (TABLEAU)

![ashboard](Images/Dashboard%20Image.png)


---

## Key Findings

- **Alameda County appears to be at the greatest operational risk**. Between 2020 and 2025, employment declined while average weekly wages increased by approximately 30%, indicating simultaneous workforce shortages and rising labor costs.
- Orange County recorded the highest wage growth (approximately 66%) and consistently exceeded the national Employment Cost Index, suggesting **substantial labor cost pressure**.
- **Los Angeles** maintained the largest hospital workforce throughout the study period and experienced only a slight decline in employment, indicating **comparatively greater resilience**.
- Fresno County recorded the **lowest wage growth** and the **least wage pressure** relative to the national benchmark.
- Private hospitals represented the largest share of hospital ownership, while Federal hospitals offered the highest median weekly wages.

---

## Tools

- Python
- Pandas
- Matplotlib
- Seaborn
- Excel
- Tableau
  
---

## Data Sources

- Bureau of Labor Statistics (BLS)
- Quarterly Census of Employment and Wages (QCEW)
