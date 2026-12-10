# Diabetes Risk Analysis Dashboard | Excel & Power BI

## Project Overview

This healthcare analytics project explores diabetes prevalence using the Pima Indians Diabetes Dataset. The project examines the relationship between age, body mass index (BMI), glucose levels, and observed diabetes outcomes using Microsoft Excel and Power BI.

The objective is to transform raw healthcare data into meaningful insights through data cleaning, exploratory data analysis, KPI reporting, and dashboard development.

## Tools & Technologies

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge)

- Microsoft Excel
- Microsoft Power BI
- DAX
- PivotTables
- Exploratory Data Analysis (EDA)
- Descriptive Statistics
- Data Visualization

## Project Objectives

- Calculate overall diabetes prevalence.
- Compare diabetes rates across age groups.
- Examine the association between BMI and diabetes outcomes.
- Analyze diabetes rates across glucose categories.
- Develop a dashboard to communicate healthcare insights.

## Dataset Overview

**Source:** Pima Indians Diabetes Dataset — Kaggle

- Total records: 768
- Population: Women aged 21 years and older of Pima heritage
- Original variables: 9
- Target variable: Diabetes Outcome (0 = Negative, 1 = Positive)

| Variable | Description |
|---|---|
| Pregnancies | Number of pregnancies |
| Glucose | Plasma glucose concentration |
| BloodPressure | Diastolic blood pressure |
| SkinThickness | Triceps skinfold thickness |
| Insulin | Serum insulin |
| BMI | Body mass index |
| DiabetesPedigreeFunction | Diabetes pedigree function |
| Age | Age in years |
| Outcome | Diabetes outcome |

## Project Workflow

1. Data collection
2. Data quality assessment
3. Data cleaning and preprocessing
4. Feature categorization
5. Exploratory data analysis
6. KPI calculations
7. Power BI dashboard development
8. Interpretation and communication of findings

## Data Cleaning & Transformation

- Identified zero values representing potentially missing measurements.
- Applied mean imputation to glucose, BMI, and blood pressure.
- Created calculated columns for cleaned measurements.
- Categorized patients into age groups.
- Created BMI and glucose categories.
- Used PivotTables to summarize diabetes outcomes.
- Calculated diabetes prevalence across analytical groups.

## Power BI Dashboard

![Diabetes Risk Analysis Dashboard](Diabetes_Risk_Dashboard.png)

The dashboard includes:

- Overall diabetes prevalence KPI
- Diabetes rate by age group
- Diabetes rate by BMI category
- Diabetes rate by glucose category
- Key analytical insights

## Key Findings

### 1. Overall Diabetes Prevalence

The overall observed diabetes prevalence was **34.9%** across 768 patient records.

### 2. Diabetes Rate by Age Group

| Age Group | Diabetes Rate |
|---|---:|
| 21–29 | 21.2% |
| 30–39 | 46.1% |
| 40–49 | 55.1% |
| 50–59 | 59.6% |
| 60+ | 28.1% |

The 50–59 age group recorded the highest observed diabetes rate, followed by the 40–49 age group. The rate declined among individuals aged 60 and older.

### 3. Diabetes Rate by BMI Category

| BMI Category | Diabetes Rate |
|---|---:|
| Underweight | 0.0% |
| Normal | 6.9% |
| Overweight | 22.3% |
| Obese | 45.8% |

Higher BMI categories were associated with higher observed diabetes rates. The underweight category contained only four records, limiting interpretation.

### 4. Diabetes Rate by Glucose Category

| Dashboard Category | Diabetes Rate |
|---|---:|
| Normal | 7.3% |
| Prediabetic | 28.0% |
| Diabetic Range | 59.3% |

Higher glucose categories were associated with higher observed diabetes rates within the dataset.

## Healthcare Analytics Implications

This analysis demonstrates how healthcare data analytics can help:

- Identify patterns across patient groups.
- Explore factors associated with diabetes outcomes.
- Identify areas for further statistical investigation.
- Communicate healthcare metrics through visual reporting.
- Support exploratory, data-informed discussions.

## Project Limitations

- The dataset represents a specific demographic population and may not generalize to other populations.
- Mean imputation may affect measurement distributions.
- Some analytical categories contain small sample sizes.
- Glucose category labels have not been clinically validated for the dataset's measurement protocol.
- Observed associations do not establish causation.
- Dashboard screening and intervention suggestions require further clinical validation.
- This project is descriptive and is not a clinically validated predictive or diagnostic model.

## Skills Demonstrated

- Healthcare Data Analytics
- Data Cleaning and Preprocessing
- Microsoft Excel
- Microsoft Power BI
- DAX and KPI Reporting
- Exploratory Data Analysis
- Descriptive Statistics
- Dashboard Development
- Data Storytelling
- Analytical Communication

## Future Improvements

- Evaluate alternative missing-value treatment methods.
- Include sample sizes for each analytical category.
- Improve dashboard interactivity.
- Conduct statistical significance testing.
- Develop and evaluate a diabetes classification model.

## Author

**Krishita Patel**

Business Analytics Student  
The University of Texas at San Antonio (UTSA)  
Expected Graduation: May 2027

Aspiring Data Analyst | Business Analyst | Healthcare Analyst | Business Intelligence Analyst

[LinkedIn](https://www.linkedin.com/in/krishitapatel17/) | [GitHub](https://github.com/Krishita177)

---

*This project was developed for educational and portfolio purposes.*

