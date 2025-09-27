## Introduction
This project provides an analytical overview of Nigerian road traffic crashes from 2020 4th quarter to 2024 1st quarter using Excel. The dataset was summarized and visualized to highlight patterns of deaths, injuries, crash frequencies and contributing factors such as speeding, drunk driving, fatigue and poor weather conditions. By applying Excel formulas, pivot tables, and charts, the dashboard brings out clear insights into state-level differences, yearly crash trends, and victim impact.

## Problem Statement 
1.	Which states recorded the highest deaths and injury rates from 2020–2024?
2.	How did crashes, injuries, and deaths change across the 3½ years?
3.	What human factors (speeding, alcohol, fatigue) contribute most to road traffic crashes?
4.	How significant are environmental and infrastructure factors such as poor weather and vehicle damage?
5.	What seasonal or quarterly patterns exist in drunk driving and speed violations?
6.	How can analysis guide recommendations to reduce deaths and injuries?

## Skills Demonstrated
-	Excel data import and cleaning.
-	Removing duplicates and handling missing values.
-	Pivot Tables for summarizing deaths, injuries, and crashes by year, state, and factor.
-	Creation of calculated fields (e.g., injury rates).
-	Use of charts (bar, line, area, and stacked column) for visualization.
-	Dashboard building in Excel.

## Data Sourcing
The dataset was downloaded from Kaggle. It contains 11 columns and 519 rows, with fields such quarter, state, total crashes, number injured, number killed, total vehicles involved, speed violation, driving under alcohol, poor weather condition, fatigue and other factors. 

## Data Cleaning & Pivoting Process
**1.	Import:** Load the dataset into Excel.

**2.	Duplicates:** Remove duplicate records to avoid double-counting.

**3.	Formatting:** Standardize text fields such as state names.

**4.	Missing values:** Replace blank numeric values with 0 or flag as “Unknown” for categorical variables.

**5.	Split column:** Quarter column originally contained years and quarters was split into two columns namely; year which contain only numeric variable years and quarter 2 containing quarters

**6.	Calculated fields:** Additional column created with the named "Total number of people involved" hence
-	Total number of people involved = sum (G1:H1) where G1 is the column for number injured and H1 is the column for number of deaths
  
**7.	Pivot tables:** Summarized data by state, year, and factors (speeding, fatigue, weather, etc.) to support dashboard visuals.

## Analysis & Visualization
### Overview Dashboard
<img width="1109" height="655" alt="Screenshot 2025-09-26 145941" src="https://github.com/user-attachments/assets/e6ac18df-8069-4781-b72a-5df5af02ac68" />

### Victim Impact Dashboard
<img width="1113" height="657" alt="Screenshot 2025-09-26 150256" src="https://github.com/user-attachments/assets/c1860c8f-19a1-4380-b783-cb6fd5d009be" />

### Infrastructure Dashboard
<img width="1108" height="653" alt="Screenshot 2025-09-26 150548" src="https://github.com/user-attachments/assets/e03293eb-c77a-4a51-99c9-41565d6b3d9a" />

-	**National totals (2020 Q4–2024 Q1):** 21,031 deaths, 127,237 injuries, 43,262 crashes.
-	**By state:** Kaduna recorded the highest deaths, while several states such as Niger, Ogun, and FCT also showed significant numbers.
-	**By year:** Crashes rose steeply in 2021, peaked in 2022, and declined afterward.
-	**Victim impact:** Speed violations were the largest human factor (19,634 cases), fatigue followed closely (12,341), while drunk driving was recorded less frequently (73 cases).
- **Quarterly patterns:** Drunk driving and speeding cases fluctuated, with noticeable spikes in Q2 and Q4.
-	**Infrastructure/environment:** 52,146 vehicles were involved overall, with poor weather contributing to 184 crashes, while “other factors” accounted for 19,914.
-	**Severity:** The vehicle damage index fluctuated modestly, indicating varying crash intensity.

## Recommendations
**1.	Focus enforcement in hotspot states** like Kaduna, Niger and Ogun, using targeted campaigns against speeding and fatigue.

**2.	Quarterly awareness drives** before Q2 and Q4 to counter spikes in drunk driving and speeding.

**3.	Fatigue management:** Provide rest stops and regulate commercial driver hours on major highways.

**4.	Data quality improvements:** Standardize crash reporting across states to reduce under-reporting (especially for alcohol-related incidents).

**5.	Infrastructure upgrades:** Prioritize better lighting, signage, and repairs on roads with repeated crashes.

**6.	Emergency preparedness:** Allocate medical and towing services near states with higher damage indices.

**7.	Dashboard updates:** Keep the dataset refreshed yearly and expand analysis to include factors like time-of-day and vehicle types.

