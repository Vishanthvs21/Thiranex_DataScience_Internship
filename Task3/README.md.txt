
# Date Fruit Exploratory Data Analysis (EDA)

## Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on a Date Fruit dataset to identify patterns, distributions, relationships, and important features that distinguish different varieties of dates.

The analysis uses statistical summaries and data visualizations to understand the dataset and extract meaningful insights.

## Objectives

- Understand the structure and characteristics of the dataset.
- Perform data quality checks.
- Analyze the distribution of numerical features.
- Identify outliers using statistical methods.
- Explore relationships between numerical features.
- Analyze correlations among features.
- Understand differences between date fruit varieties.
- Present findings through visualizations and a structured report.

## Dataset Information

- **Dataset:** Date Fruit Dataset
- **Total Observations:** 898
- **Total Features:** 35
- **Numerical Features:** 34
- **Target Feature:** Class
- **Number of Classes:** 7

### Date Fruit Classes

1. BERHI
2. DEGLET
3. DOKOL
4. IRAQI
5. ROTANA
6. SAFAVI
7. SOGAY

## Project Structure

```text
Date-Fruit-EDA/
│
├── dataset/
│   └── Date_Fruit_Datasets.xlsx
│
├── notebooks/
│   └── Exploratory_data_analysis.ipynb
│
├── reports/
│   └── Date_Fruit_EDA_Submission_Report.pdf
│
├── README.md
└── requirements.txt
```

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## EDA Workflow

The project follows these steps:

### 1. Dataset Understanding
- Load the dataset.
- Examine rows, columns, and data types.
- Understand numerical and categorical features.

### 2. Data Quality Assessment
- Check missing values.
- Identify duplicate records.
- Check for infinite values.
- Review data consistency.

### 3. Outlier Detection
- Use the Interquartile Range (IQR) method.
- Examine unusual observations.
- Compare outlier patterns across fruit classes.

### 4. Univariate Analysis
- Analyze individual numerical features.
- Use histograms and boxplots.
- Understand feature distributions.

### 5. Bivariate Analysis
- Explore relationships between pairs of features.
- Compare numerical features across date fruit classes.
- Identify patterns and differences.

### 6. Multivariate Analysis
- Examine correlations between numerical features.
- Use correlation heatmaps.
- Identify strongly related features.

## Key Findings

- The dataset contains 898 observations across seven date fruit varieties.
- No missing values or duplicate records were identified during the initial data quality checks.
- Several geometric features show strong positive correlations.
- PERIMETER and MAJOR_AXIS have a strong positive correlation.
- AREA and PERIMETER also show a strong positive correlation.
- AREA and ROUNDNESS have a very weak correlation.
- Feature distributions and class-wise comparisons reveal differences among date fruit varieties.
- An unusual observation was identified and highlighted for further investigation rather than automatically removed.

## Project Report

The complete analysis and findings are documented in:

`reports/Date_Fruit_EDA_Submission_Report.pdf`

## How to Run the Project

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

### 2. Navigate to the project folder

```bash
cd Date-Fruit-EDA
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Open the EDA notebook

Navigate to:

`notebooks/Exploratory_data_analysis.ipynb`

Run the cells sequentially to reproduce the analysis.

## Expected Outcome

The project demonstrates practical exploratory data analysis skills through statistical analysis, data visualization, correlation analysis, and interpretation of patterns in a real-world dataset.

## Author

**Vishanth V S**

B.Tech – Artificial Intelligence and Data Science
