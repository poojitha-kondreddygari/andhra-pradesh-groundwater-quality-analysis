# Andhra Pradesh Groundwater Quality Analysis

## Project Overview

An interactive Power BI dashboard developed to analyze groundwater quality, geographical variations, historical trends and measurement completeness across Andhra Pradesh using government monitoring data.

## Objectives

- Analyze district-wise groundwater hardness.
- Examine historical pH trends.
- Identify variations in groundwater monitoring coverage.
- Evaluate the availability of chemical parameter measurements.
- Present environmental data through interactive visualizations.

## Dataset

- **Source:** Central Ground Water Board (CGWB), National Water Data Portal, Government of India.
- **Dataset:** Groundwater Quality – Manual Chemical Parameters.
- **Geographical coverage:** Andhra Pradesh, as represented in the source dataset.
- **Records:** Approximately 11,000.
- **Portal:** https://nwdp.nwic.gov.in/

## Tools and Technologies

- Microsoft Power BI Desktop
- Power Query
- Data Analysis Expressions (DAX)
- Data Visualization
- Exploratory Data Analysis

## Methodology

1. Imported groundwater monitoring data into Power BI.
2. Selected relevant columns and standardized data types.
3. Examined missing values using data profiling.
4. Developed DAX measures for key performance indicators.
5. Created district-wise comparisons and historical trend visualizations.
6. Implemented interactive district and sample date filters.
7. Evaluated measurement completeness across selected chemical parameters.

## Key Findings

| Indicator | Dashboard Result |
|---|---:|
| Total Records | Approximately 11,000 |
| Distinct District Labels | 14 |
| Average pH | 7.94 |
| Average Hardness | 408.66 |
| Hardness Data Coverage | 86.47% |
| Missing Hardness Measurements | Approximately 13.53% |

- Kurnool recorded the highest average hardness in the dashboard's district-wise comparison, followed by Guntur and Krishna.
- Groundwater pH averages varied across sampling years.
- Iron measurements were substantially less available than pH and hardness measurements.
- Sampling records were unevenly distributed across districts.

## Dashboard Features

- Five KPI cards
- District-wise hardness comparison
- Year-wise pH trend analysis
- District-wise monitoring record distribution
- Parameter-wise measurement availability
- Interactive district and sample date slicers

## Limitations

- Missing measurements may affect the representativeness of calculated averages.
- Monitoring frequency differs across districts and years.
- District labels reflect the source dataset rather than necessarily representing current administrative boundaries.
- Average values alone cannot establish drinking water safety.
- This project uses secondary monitoring data and is not an experimental water treatment study.

## Recommendations

- Improve chemical parameter measurement coverage.
- Investigate districts with comparatively higher average hardness.
- Strengthen monitoring in locations with limited records.
- Conduct sample-level compliance analysis using verified water quality standards.

## Dashboard Preview

![Groundwater Quality Dashboard](Dashboard_Preview.png)

## Author

**Poojitha Kondreddygari**

B.Tech Civil Engineering | M.Tech Nanotechnology | Aspiring Data Analyst

GitHub: https://github.com/poojitha-kondreddygari

## Conclusion

This project demonstrates the application of data analytics and business intelligence techniques to environmental monitoring, connecting engineering knowledge with practical data analysis and visualization skills.
