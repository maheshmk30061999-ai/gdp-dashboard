# Global GDP Dashboard

## Overview
A Streamlit template-based data visualization project for exploring historical gross domestic product (GDP) across countries using World Bank data.

## Historical data preview

![GDP of six selected countries based on bundled historical data](gdp_comparison.png)

Source check: bundled data contains 266 country/aggregate codes and the indicator GDP (current US$), with years 1960–2022. Values are nominal, not inflation-adjusted; missing observations are not filled. The chart is a historical comparison, not current GDP estimates.

## Features
- Select countries using country codes.
- Filter data between 1960 and 2022.
- Compare GDP trends through an interactive line chart.
- Display end-year GDP in billions and the ratio to starting-year GDP.

## Technology Stack
Python, pandas and Streamlit.

## Data and Workflow
The application reads `data/gdp_data.csv`, reshapes year columns into a long-format table with pandas melt, converts year values to integers, and filters records by country and year.

Source: [World Bank Open Data](https://data.worldbank.org/).

## Run Locally
```bash
git clone https://github.com/maheshmk30061999-ai/gdp-dashboard.git
cd gdp-dashboard
pip install -r requirements.txt
streamlit run streamlit_app.py
```

## Limitations
The bundled dataset ends in 2022 and contains missing values. The GDP ratio is not an annual growth rate. Confirm the source indicator and units before drawing economic conclusions.

## Future Improvements
Refresh the dataset, improve missing-value handling, and add country names and GDP per capita comparisons.

## Attribution
Based on the [Streamlit GDP dashboard template](https://gdp-dashboard-template.streamlit.app/).
