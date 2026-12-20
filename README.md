# Nigeria Weather Data Analysis | Excel Project

<p align="center">
  <img src="images/dashboard_preview.png" alt="Nigeria Weather Data Analysis Dashboard Preview" width="900">
</p>

<p align="center">
  <b>▶ <a href="Chetan_Adhikari_Excel_Capstone_Showcase.mp4">Watch the 1-minute dashboard walkthrough</a></b>
</p>

## Project Introduction

Weather conditions can affect everyday activities, especially in areas where people work outdoors. Temperature is important, but factors like humidity, rainfall, wind speed and UV levels also play a role.

In this project, I analysed weather data from five major cities in Nigeria to understand weather patterns, compare conditions across cities and identify possible weather-related risks.

The project includes 500 weather observations collected between January 2025 and May 2026. I used Microsoft Excel to clean the data, perform analysis and create an interactive dashboard.

## Project Objectives

The main objectives of this project were:

- To understand temperature, humidity, rainfall and wind patterns across five Nigerian cities.
- To compare weather conditions between different cities.
- To identify monthly and seasonal changes in weather.
- To analyse UV levels and understand potential exposure risks.
- To explore relationships between different weather variables.
- To present the findings through charts, PivotTables and an interactive dashboard.

## Tools & Techniques

**Tool Used:** Microsoft Excel

**Techniques:**
- Data cleaning and preparation
- PivotTables and PivotCharts
- Descriptive statistics (Mean, Median, Mode, Variance and Standard Deviation)
- Correlation analysis
- Data visualization
- Interactive dashboard creation using slicers

## Dataset Overview

The dataset comes from Kaggle and contains 500 weather observations from five Nigerian cities:

1. Abuja
2. Enugu
3. Kano
4. Lagos
5. Port Harcourt

It covers a 17-month period, from January 2025 to May 2026.

The dataset includes weather-related information such as:

- Temperature
- Humidity
- Wind Speed
- Rainfall
- Atmospheric Pressure
- Weather Conditions
- UV Index

I also created two extra columns from the data: a comfort category (based on temperature and humidity) and a UV risk level (Low, Moderate, High, Very High, Extreme).

## Data Cleaning

Before starting the analysis, I checked the data and found:

- No duplicate rows, so all 500 rows were kept.
- No missing values.
- Only five city names, all spelled consistently.
- No impossible values. Temperature ranged from 18°C to 38°C, humidity from 40% to 98%, and rainfall from 0 to 120 mm.

## Key Findings

After analysing the dataset, I identified the following findings:

### 1. Temperature and Humidity

The average temperature across the dataset was 28.13°C, while average humidity was 70.60%. Out of 500 observations, 197 were classified as Hot & Humid, while only 67 fell into the Comfortable category.

### 2. Temperature Comparison Across Cities

The average temperatures across the five cities were relatively close. Port Harcourt recorded the highest average temperature at 28.53°C, while Enugu had the lowest at 27.56°C.

### 3. Rainfall and Weather Extremes

Kano recorded the highest average rainfall at 64.08 mm. Abuja had the highest single rainfall observation of 120 mm.

Port Harcourt also recorded the highest temperature of 38°C and the highest wind speed of 34.9 km/h.

### 4. Monthly Weather Patterns

Temperatures were relatively high during February 2025 and March 2026, while August 2025 recorded the lowest average temperature at 26.60°C. Rainfall reached an average of 74.88 mm in May 2026, the highest monthly average in the dataset.

### 5. UV Index Analysis

The analysis showed 140 observations in the Very High UV category and 49 in the Extreme category. Together, that is 189 out of 500 observations. This highlights the importance of considering UV exposure when studying outdoor weather conditions.

### 6. Correlation Between Weather Variables

All the correlations I calculated were very weak. Wind speed showed almost no correlation with rainfall (0.037) or humidity (-0.068). This means that changes in these variables did not show a meaningful linear relationship with wind speed in this dataset.

## Things to Keep in Mind

- Each date in the dataset has only one observation, from one city. So each city has roughly 100 days of data, not a full daily record, and the numbers for 93 to 113 observations per city are not exactly equal.
- The data ends in mid-May 2026, so 2026 only covers part of the year.
- I have not compared the data with official weather records, so the results show my analysis approach rather than final conclusions about Nigeria's climate.

## Dashboard

The Excel dashboard brings the key findings together in one place. It allows users to explore weather conditions, compare cities and understand patterns through interactive charts and slicers.

To use it, open the Excel file in desktop Excel, go to the **Dashboard Chetan** sheet and click the City or Year slicers. Slicers don't work in GitHub's file preview, so you can watch the walkthrough video above for a quick look.

## Project Files

| File | Description |
|---|---|
| `data/nigeria_weather_analysis.xlsx` | Cleaned dataset, PivotTables, statistical analysis and interactive dashboard |
| `report/project_report.docx` | Detailed project report covering the analysis and findings |
| `presentation/project_presentation.pptx` | Presentation explaining the problem, analysis and key findings |
| `media/dashboard_walkthrough.mp4` | Short video walkthrough of the project and dashboard |
| `images/dashboard_preview.png` | Project cover image |

## What I Learned

Working on this project helped me improve my practical Excel and data analysis skills. I got hands-on experience with data cleaning, PivotTables, statistical analysis, correlation and dashboard creation.

One of the most important things I learned was how to move beyond simply creating charts and use data to identify patterns, compare results and communicate meaningful findings.

## Author

**Chetan Adhikari**

Aspiring Data Analyst

[Connect with me on LinkedIn](https://www.linkedin.com/in/chetan-a-adhikari)
