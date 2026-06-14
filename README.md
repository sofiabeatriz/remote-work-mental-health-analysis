# Remote Work and Mental Health Analysis

**Author:** Sofia Simão

## Project Overview

This project explores employee wellbeing across different work arrangements using survey data from professionals working in remote, hybrid, and onsite environments.

The analysis focuses on understanding how workplace arrangements relate to employee experiences and wellbeing indicators, including stress levels, work-life balance, sleep quality, social isolation, and satisfaction with remote work.

The project follows a complete exploratory data analysis workflow, including data cleaning, feature engineering, visualization, and pattern exploration.

---

## Business Problem

The adoption of remote and hybrid work models has changed the way organizations operate and support their employees.

Understanding employee experiences under different work arrangements is important for organizations seeking to improve employee wellbeing, engagement, and workplace satisfaction.

This project explores questions such as:

- How are employees distributed across remote, hybrid, and onsite work arrangements?
- What are the characteristics of the workforce?
- How do wellbeing indicators vary across employee groups?
- How does employee satisfaction vary across demographic and workplace factors?
- What role might organizational support and mental health resources play in employee experiences?

---

## Dataset

The dataset contains employee survey responses related to workplace arrangements, demographics, and wellbeing indicators.

Key variables include:

- Age
- Gender
- Region
- Industry
- Job Role
- Work Location
- Years of Experience
- Weekly Working Hours
- Stress Level
- Sleep Quality
- Work-Life Balance Rating
- Social Isolation Rating
- Mental Health Condition
- Satisfaction with Remote Work
- Access to Mental Health Resources
- Company Support for Remote Work

---

## Data Preparation

Several data quality checks and preprocessing steps were performed before analysis.

### Data Cleaning

- Removed duplicate records
- Set Employee ID as the dataset index
- Reviewed missing values across all variables
- Replaced missing categorical information with "No Information"
- Verified categorical value consistency

### Feature Engineering

Additional variables were created to support analysis:

- Age Groups
- Experience Groups

These features enabled comparisons across different employee demographics.

---

## Exploratory Data Analysis

The analysis focused on:

- Workforce demographics
- Work arrangement distribution
- Industry and job role composition
- Weekly working hours
- Stress levels
- Sleep quality
- Work-life balance
- Social isolation
- Satisfaction with remote work
- Company support
- Mental health resources

A variety of visualizations were used to explore patterns and relationships within the data.

---

## Analysis Focus

This project was exploratory in nature and focused on investigating patterns within employee wellbeing data rather than testing formal hypotheses.

The analysis explored:

- Employee demographics and workforce composition
- Distribution of remote, hybrid, and onsite work arrangements
- Stress levels across employee groups
- Work-life balance ratings
- Sleep quality patterns
- Social isolation ratings
- Satisfaction with remote work
- Company support for remote work
- Access to mental health resources
- Relationships between employee characteristics and workplace experiences

The objective was to identify potential trends and relationships that could be investigated further through statistical testing or predictive modeling.

---

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- Exploratory Data Analysis (EDA)

---


## Repository Structure

```text
remote-work-and-mental-health-analysis/
│
├── impact-of-remote-work-on-mental-health.ipynb
├── mental_health_work.csv
└── README.md
```

---

## Future Improvements

Potential extensions to this project include:

- Statistical testing of differences between remote, hybrid, and onsite employees
- Correlation analysis between wellbeing indicators
- Predictive modeling of employee satisfaction
- Employee segmentation using clustering techniques
- Interactive dashboard development using Power BI or Tableau
- Time-series analysis using longitudinal employee data
- Development of HR-focused KPI monitoring dashboards
- Creation of workforce wellbeing scoring models
