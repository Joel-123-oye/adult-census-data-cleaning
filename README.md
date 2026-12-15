# Adult Census Income Dataset – Data Cleaning Project

## 1. Project Overview

This project focuses on cleaning and validating the UCI Adult Census Income Dataset using Python and Pandas in Google Colab.

The objective was to identify and address data quality issues, including missing values, duplicate records, inconsistent categorical values, and potential numerical errors.

## 2. Dataset Information

- **Dataset:** Adult Census Income Dataset
- **Source:** UCI Machine Learning Repository
- **Original Records:** 32,561
- **Columns:** 15
- **Dataset Format:** CSV

## 3. Tools Used

- Python
- Pandas
- NumPy
- Google Colab

## 4. Data Quality Issues Identified

### Missing Values

Missing values were found in three columns:

| Column | Missing Values |
|---|---:|
| workclass | 1,836 |
| occupation | 1,843 |
| native_country | 583 |

### Duplicate Records

A total of 24 duplicate records were identified.

### Categorical Values

Categorical columns were checked for leading and trailing spaces, inconsistent capitalization, and unusual labels.

No extra spaces or capitalization inconsistencies were found. Three unusual country labels were investigated and retained because they appeared in the original source dataset.

### Data Types

All numerical and categorical columns had appropriate data types. No corrections were necessary.

### Numerical Validation

Numerical columns were checked for values outside expected ranges. No invalid values were identified.

## 5. Cleaning Operations Performed

1. Removed 24 duplicate records.
2. Replaced missing values in `workclass`, `occupation`, and `native_country` with `Unknown`.
3. Preserved unusual source category labels rather than making unsupported changes.
4. Validated numerical ranges and categorical values.
5. Confirmed that all columns retained appropriate data types.

## 6. Final Dataset Validation

| Description | Result |
|---|---:|
| Final Records | 32,537 |
| Total Columns | 15 |
| Remaining Missing Values | 0 |
| Remaining Duplicate Records | 0 |

## 7. Output

The cleaned dataset was exported as:

`adult_cleaned.csv`

## 8. Dataset Source

UCI Machine Learning Repository:

https://archive.ics.uci.edu/dataset/2/adult

## 9. Conclusion

The dataset was successfully cleaned and validated using Python and Pandas. Duplicate records were removed, missing categorical values were handled, and numerical and categorical data were examined for potential inconsistencies.

The final dataset contains 32,537 records and 15 columns, with no remaining missing values or duplicate records.
