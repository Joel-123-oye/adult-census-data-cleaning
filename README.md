# Adult Census Income Data Analysis

## Project Overview

This project explores the UCI Adult Census Income Dataset through two stages of data analysis: Data Cleaning and Preparation, followed by Exploratory Data Analysis (EDA).

The objective is to prepare a reliable dataset, investigate income distribution, identify patterns and relationships between variables, and communicate meaningful findings using Python.

## Dataset

- **Source:** [UCI Adult Census Income Dataset](https://archive.ics.uci.edu/dataset/2/adult)
- **Original records:** 32,561
- **Final cleaned records:** 32,537
- **Total columns:** 15
- **Target variable:** Income

The dataset contains demographic and employment information, including age, education, occupation, working hours, capital gains, capital losses, and income category.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- GitHub

## Task 1: Data Cleaning and Preparation

The first stage focused on improving the quality and consistency of the dataset.

### Activities Performed

- Inspected the dataset structure and data types.
- Identified and handled missing values in categorical columns.
- Removed 24 duplicate records.
- Checked categorical values for consistency.
- Validated numerical columns and data types.
- Exported the cleaned dataset as a CSV file.

### Task 1 Results

- Original dataset: 32,561 rows.
- Final dataset: 32,537 rows and 15 columns.
- Missing values after cleaning: 0.
- Duplicate records after cleaning: 0.

## Task 2: Exploratory Data Analysis (EDA)

The second stage focused on exploring the cleaned dataset to identify patterns, trends, relationships, and unusual values.

### Analysis Performed

1. Descriptive statistical analysis.
2. Income distribution analysis.
3. Age distribution analysis.
4. Education level and income analysis.
5. Working hours and income analysis.
6. Occupation and income analysis.
7. Capital gains and capital losses analysis.
8. Investigation of extreme capital gain and loss values.

### Key Findings

**1. Income Distribution**

Approximately 75.91% of individuals earn at or below $50K, while 24.09% earn above $50K.

**2. Age Distribution**

The 26–35 age group has the highest representation in the dataset, followed by the 36–45 age group.

**3. Education and Income**

Individuals with Doctorate qualifications recorded the highest proportion earning above $50K at 74.09%, followed by Professional school qualifications at 73.44%.

**4. Working Hours and Income**

Individuals earning above $50K work an average of 45.47 hours per week, compared with 38.84 hours for those earning at or below $50K.

**5. Occupation and Income**

Executive-managerial occupations recorded the highest proportion earning above $50K at 48.41%, followed by professional-specialty occupations at 44.92%.

**6. Capital Gains and Losses**

About 91.66% of individuals have zero recorded capital gain, while 95.33% have zero recorded capital loss.

These findings show patterns and associations within the dataset; they do not establish cause-and-effect relationships.
## Task 3: Interactive Dashboard Development

The third stage focused on presenting the findings from the analysis through an interactive dashboard built with Microsoft Excel.

### Activities Performed

- Created KPI cards to highlight key metrics.
- Built PivotTables and PivotCharts.
- Visualized income distribution, age, education, occupation, and working hours.
- Added interactive slicers for income, education, occupation, and age.
- Organized the visualizations into a single dashboard.

### Tools Used

- Microsoft Excel
- PivotTables
- PivotCharts
- Slicers
## Project Files

| File | Description |
|---|---|
| `Task_1_Data_Cleaning_Project.ipynb` | Data cleaning and preparation notebook |
| `Adult_Census_Income_EDA.ipynb` | Exploratory data analysis notebook |
| `adult_cleaned.csv` | Cleaned dataset |
| `Adult_Census_Income_Dashboard.xlsx` | Interactive Excel dashboard |
| `README.md` | Project documentation |

## Conclusion

This project provided practical experience in preparing, validating, exploring, and interpreting real-world data using Python.

The analysis revealed useful patterns in income distribution and its relationship with education, age, occupation, working hours, and capital gains and losses.

It also demonstrated the importance of data quality and exploratory analysis in generating meaningful insights.

---

**Project Category:** Data Analytics  
**Status:** Task 1, Task 2, and Task 3 Completed
