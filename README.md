# COVID-19 Cases
## Description
> This Power BI project presents a comprehensive COVID-19 Cases that provides global insights into confirmed, recovered, and death cases across multiple years. The dashboard enables interactive exploration of trends by year, status, and location using dynamic filters and visualizations.
## Project Overview
> The dashboard analyzes worldwide COVID-19 data to:
1.	Track total confirmed, recovered, and death cases
2.	Compare yearly trends (2020–2023)
3.	Analyze case distribution by country
4.	Visualize geographic spread using latitude and longitude
5.	Provide interactive filtering by year and case status
6.	Recovered cases are on a high margin compare to the confirmed cases
> The goal is to transform raw COVID-19 data into meaningful visual insights for monitoring trends and supporting data-driven decisions.

## Tool Used
Power BI Desktop (Power BI Tool, visual charts).

## Data Cleaning Actions
To ensure accurate reporting and visualization:
## Removed duplicate country records
Used Power Query to remove duplicate rows.
## Handled missing values

•	Replaced blank case values with 0

•	Removed rows with incomplete location data (Latitude/Longitude)

## Data Type Formatting

•	Converted year column to Whole Number

•	Ensured numerical fields (Confirmed, Death, Recovered) were set to numeric data type

## Dashboard Components
## KPI Card
## Total Cases (Sum of Cases)
Displays overall aggregated cases across selected filters.

## Locations (Latitude & Longitude Map)

•	Visual: Map

•	Displays geographic distribution of cases

•	Legend: Country

•	Size: Total Cases

## Total Cases by Year (Line Chart)

•	Axis: Year (2020–2023)

•	Values: Confirmed, Death, Recovered

•	Shows trend progression over time

## Total Cases by Location (Bar Chart)

•	Axis: Country

•	Value: Sum of Cases

•	Highlights countries with highest and lowest cases

## Sum of Cases by Status (Donut Chart)

•	Legend: Status (Confirmed, Death, Recovered)

•	Value: Sum of Cases

•	Displays proportion of each case category

## Slicers

•	Status Filter (Confirmed, Death, Recovered)

•	Year Filter (2020, 2021, 2022, 2023)

•	Location Filter

## Key Measures (DAX)

Total Cases = 
SUM('Covid Data'[Cases])
Total Confirmed = 
CALCULATE(SUM('Covid Data'[Cases]), 
          'Covid Data'[Status] = "Confirmed")

Total Death = 
CALCULATE(SUM('Covid Data'[Cases]), 
          'Covid Data'[Status] = "Death")

Total Recovered = 
CALCULATE(SUM('Covid Data'[Cases]), 
          'Covid Data'[Status] = "Recovered")

## Key Insights
1.	Confirmed cases represent the largest proportion of total cases.
2.	Peak global cases occurred in 2022.
3.	Some countries show significantly higher case counts compared to others.
4.	Death cases represent the smallest percentage relative to confirmed cases.
5.	There is a noticeable fluctuation in trends between 2020 and 2023.

## Conclusion
> The COVID-19 Cases Dashboard effectively visualizes global pandemic trends using interactive and dynamic Power BI visuals.
It enables stakeholders to:

•	Monitor yearly trends

•	Compare country-level case distributions

•	Analyze case status proportions

•	Make data-informed observations

