# Bellabeat Wellness Insights
## Data Analyst Portfolio Case Study

### Project overview
This project analyses Fitbit fitness-tracker data to explore patterns in daily activity, sedentary behaviour and sleep. The aim is to translate observed smart-device usage patterns into practical product and marketing opportunities for Bellabeat.

## Dashboard Preview

The Power BI dashboard explores daily activity, sleep patterns, sedentary behaviour and calorie expenditure.

![Bellabeat Wellness Insights Dashboard](Bellabeat%20Dashboard%20overview.png)

### Business Insights

The business insights page translates the analysis into practical opportunities and recommendations for Bellabeat.

![Bellabeat Business Insights](Bellabeat%20insights%20page.png)

### Business task
Identify trends in smart-device usage and wellness tracking, then use the findings to suggest ways Bellabeat could improve customer engagement, personalisation and its wellness offering.

### Dataset and scope
- Public Fitbit Fitness Tracker data made available through Kaggle by Mobius.
- Cleaned daily activity dataset: 1,373 records.
- Matched activity-and-sleep dataset: 410 participant-day records across 24 participants.
- The dataset does not contain a gender field and is from 2016. Findings should not be treated as representative of all women or current Bellabeat customers.

### Tools used
- Python and pandas in Jupyter Notebook for data preparation, cleaning and exploratory analysis.
- Microsoft Power BI for interactive dashboard reporting.
- Microsoft Word for case-study documentation.

### Selected findings
- The full cleaned activity dataset has mean daily steps of 7,377.
- The matched activity-and-sleep dataset has mean daily steps of approximately 8,515.
- In the matched dataset, Saturday has the highest average daily steps (approximately 9,871) and Sunday the lowest (approximately 7,298).
- Average sedentary time in the matched dataset is approximately 712 minutes (11 hours 52 minutes) per day.
- Average recorded sleep in the matched dataset is approximately 6.99 hours.
- Sedentary time and sleep duration show a moderately strong negative association (approximately -0.60); this is correlation, not evidence of causation.

### Important note on the two step averages
The 7,377-step mean is calculated from all 1,373 cleaned activity records. The approximately 8,515-step mean is calculated from the 410 matched participant-day records that contain both activity and sleep information. These are different analysis populations, so the figures should be labelled separately rather than compared as if they came from the same dataset.

### Portfolio files
1. `Bellabeat_Data_Analysis.ipynb` — Python analysis and data preparation.
2. `Bellabeat_Wellness_Dashboard.pbix` — Power BI dashboard.
3. `Bellabeat_Case_Study_Report.docx` — written case-study documentation.

### How to review
- Open the notebook in Jupyter Notebook or JupyterLab. The original source data folders referenced in the notebook are not included in this package; update the data paths if you want to rerun it on another computer.
- Open the `.pbix` file in Power BI Desktop. If the report relies on a local data source, Power BI may ask you to locate or refresh that source.
- Read the Word report for the business context, cleaning decisions, analysis, findings, limitations and recommendations.

### Limitations
The dataset is small, dates from 2016, has uneven participant coverage, and does not include gender or age fields. The results are exploratory and should be tested with current, consented Bellabeat customer data before making wider customer or marketing claims.
