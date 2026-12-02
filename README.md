# India Air Quality Index (AQI) Analysis & Power BI Dashboard

## Project Overview
This project analyzes historical air quality and pollutant data across Indian cities using Python (Pandas, Matplotlib) in Google Colab and presents an interactive KPI report in Microsoft Power BI.

## Dataset & Data Preparation
- **Source Files:** `city_day.csv`, `city_hour.csv`, `station_day.csv`, `station_hour.csv`, and `stations.csv`.
- **Cleaning & Feature Engineering:** Parsed `Date` into datetime format, extracted `Year` and `Month`, checked missing value percentages, filtered valid `AQI` records into `cleaned_city_day_aqi.csv`, and verified data types in Power Query before building DAX measures.

## Key Insights
- **Top Polluted Cities:** Cities such as Ahmedabad, Delhi, and Patna show among the highest average AQI levels across the dataset.
- **Seasonal Pattern:** AQI trends vary across months and years, highlighting recurring high-pollution periods.
- **Pollutant Drivers:** Correlation and pollutant comparisons highlight how key pollutants (such as `PM10`, `CO`, and `PM2.5`) relate to overall AQI levels.

## Power BI Dashboard Highlights
- **KPI Cards:** `Average AQI` (166.46 overall in current view), `Peak AQI`, `Severe & Poor Days`, and `YoY AQI Change %`.
- **Interactive Filters & Visuals:** `City` and `Year` slicers connected to a city comparison bar chart, monthly AQI trend line chart, `AQI_Bucket` breakdown, and pollutant comparison visual.

## Tools & Technologies
- **Data Analysis & Visualization:** Python, Pandas, Matplotlib, Google Colab
- **BI & Reporting:** Microsoft Power BI, Power Query, DAX
- **Version Control:** Git, GitHub

## Repository Contents
- `Air_Quality_Index_EDA.ipynb` — Data exploration, cleaning, trend & correlation charts, and clean dataset export.
- `AQI_Dashboard.pbix` — Interactive Power BI dashboard with custom DAX measures.
- `README.md` — Project documentation and summary of findings.