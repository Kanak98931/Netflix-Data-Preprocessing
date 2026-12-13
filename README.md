# Netflix Data Cleaning and Preprocessing

## 1. Project Overview
This project focuses on cleaning and preprocessing the Netflix Movies and TV Shows dataset using Python and Pandas.

The objective is to identify and handle missing values, remove duplicates, standardize text, and prepare a clean dataset for further analysis.

## 2. Dataset Information
- Dataset: Netflix Movies and TV Shows
- Original Records: 8,807
- Total Columns: 12
- Format: CSV

## 3. Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Visual Studio Code

## 4. Data Cleaning Steps Performed
1. Loaded and explored the dataset.
2. Identified missing values.
3. Handled missing values using appropriate replacement values.
4. Checked and removed duplicate records.
5. Standardized text values.
6. Cleaned column names.
7. Converted date columns into datetime format.
8. Checked and verified data types.
9. Performed final data quality checks.
10. Exported the cleaned dataset.

## 5. Final Results
- Original Records: 8,807
- Final Records: 8,807
- Duplicate Records: 0
- Missing Values Before Cleaning: 4,307
- Missing Values After Cleaning: 10

The remaining 10 missing values belong to the date_added column and were retained rather than replaced with assumed dates.

## 6. Project Files
- `netflix_titles.csv` – Original dataset
- `cleaned_netflix_titles.csv` – Cleaned dataset
- `data_preprocessing.ipynb` – Python notebook containing the cleaning process
- `README.md` – Project documentation

## 7. Conclusion
Successfully performed data cleaning and preprocessing on the Netflix dataset. The dataset is now more consistent and structured, making it suitable for further exploratory data analysis.

**Project Status: Completed**