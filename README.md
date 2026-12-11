# HR Employee Attrition Analysis

## Project Overview

An HR analytics project focused on understanding employee attrition, workforce demographics, compensation and employee satisfaction through interactive Power BI dashboards.

The project uses Python for data preprocessing and Power BI for visualization and business intelligence.

## Business Objectives

- Analyze employee attrition patterns.
- Identify departments with higher attrition rates.
- Understand the relationship between salary and employee attrition.
- Analyze overtime, job satisfaction and work-life balance.
- Provide insights to support employee retention strategies.

## Tools and Technologies

- Python
- Pandas
- Microsoft Power BI
- DAX
- Data Visualization
- Business Intelligence

## Dataset

IBM HR Analytics Employee Attrition Dataset containing 1,470 employee records.

Important attributes include:

- Age
- Gender
- Department
- Job Role
- Monthly Income
- Attrition
- OverTime
- Job Satisfaction
- Work-Life Balance
- Years at Company
- Performance Rating

Dataset source: [IBM HR Analytics Dataset — Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)

## Project Workflow

1. Load the raw employee dataset.
2. Remove redundant and unnecessary columns.
3. Create age brackets and salary bands.
4. Export the cleaned dataset.
5. Import the cleaned data into Power BI.
6. Calculate KPIs using DAX.
7. Analyze employee attrition and workforce trends.

## Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Employees | 1,470 |
| Employees Left | 237 |
| Retained Employees | 1,233 |
| Attrition Rate | 16.12% |
| Retention Rate | 83.88% |
| Average Employee Age | 36.92 Years |
| Average Years at Company | 7.01 Years |

## Dashboard Pages

### HR Overview

Provides an overview of workforce demographics, employee count and attrition metrics.

### Attrition Analysis

Analyzes employee attrition across departments, job roles and demographic categories.

### Salary Analysis

Examines compensation patterns and attrition across different salary bands.

### Employee Insights

Explores overtime, job satisfaction, performance and work-life balance.

## Key Insights

- The overall employee attrition rate is 16.12%.
- The Sales department recorded the highest departmental attrition rate at 20.63%.
- Employees in the low salary band recorded an attrition rate of 21.76%.
- Employees working overtime recorded an attrition rate of 30.53%, compared with 10.44% for employees not working overtime.
- Compensation and workload patterns provide useful areas for further investigation.

## Business Recommendations

- Investigate excessive employee workload.
- Review compensation and employee benefits.
- Improve employee engagement and satisfaction.
- Develop department-specific retention strategies.
- Support employee work-life balance.

## Repository Structure

```text
HR-Employee-Attrition-Analysis/
├── HR_Data_cleaned.csv
├── process_hr_data.py
├── generate_hr_bg.py
├── HR_Analytics_Background.png
├── HR_Analytics_Theme.json
├── HR Analytics Dashboard.pbix
└── README.md
```

## How to Run

1. Clone the repository.
2. Install Pandas using `pip install pandas`.
3. Download the original dataset from Kaggle.
4. Place the raw dataset in the project folder.
5. Run `python process_hr_data.py`.
6. Open the PBIX file using Power BI Desktop.
7. Configure the data source and refresh the dashboard.

## Limitations

The analysis identifies historical associations between employee attributes and attrition. It does not establish causation or predict individual employee departures.

## Learning Outcomes

- Data preprocessing using Pandas
- Conditional columns and feature engineering
- Employee segmentation
- DAX measures and KPI calculations
- Interactive dashboard analysis
- HR business analytics

## Acknowledgements

Original project credit: [Parag Varshney](https://github.com/VarshneyParag).

This reference project is studied for educational purposes, data analytics skill development and interview preparation. The preprocessing file path has been adapted for portability.
