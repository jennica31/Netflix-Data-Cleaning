# Netflix Movies and TV Shows – Data Cleaning and Analysis

## Project Overview

This project focuses on cleaning, preparing, and analysing the Netflix Movies and TV Shows dataset using Microsoft Excel.

The project was completed in two phases:

- Week 1 – Data Cleaning: Identifying and handling missing values, correcting data inconsistencies, standardising formats, and validating the dataset.
- Week 2 – Data Analysis: Applying Excel formulas and PivotTables to analyse the cleaned dataset and identify useful insights.

## Dataset Information

- Source: [Kaggle – Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows)
- Total Records: 8,807
- Total Columns: 12
- Tool Used: Microsoft Excel

## Workbook Structure

1. Raw_Data: Original dataset preserved without modifications.
2. Cleaned_Data: Dataset after cleaning and standardisation.
3. Cleaning_log: Documentation of identified issues and cleaning actions.
4. Formula_Analysis: Excel formulas and their calculated results.
5. Pivot_Analysis: PivotTable showing the distribution of Movies and TV Shows.
6. Pivot_Year: PivotTable showing the distribution of titles by release year.

## Week 1 – Data Cleaning

### Data Cleaning Performed

- Replaced missing values in Director, Cast and Country with "Not Available".
- Retained missing Date Added and Rating values as blanks.
- Corrected three duration values incorrectly placed in the Rating column.
- Converted Date Added values into valid Excel dates.
- Standardised the date display to DD-MM-YYYY.
- Performed validation checks on the cleaned data.

### Analysis Questions

1. What is the distribution of Movies and TV Shows on Netflix?
2. Which countries contribute the highest number of Netflix titles?
3. Which genres or categories are most common?
4. How has the number of titles added to Netflix changed over the years?
5. Which release years have the highest number of movies and TV shows?

## Week 2 – Data Analysis

### Excel Formulas Used

The following Excel formulas were applied:

- SUM
- AVERAGE
- COUNTIF
- SUMIF
- MAX
- MIN
- IF
- VLOOKUP
- XLOOKUP
- COUNTA
- COUNTBLANK

### Key Findings

- Total Netflix titles: 8,807
- Movies: 6,131
- TV Shows: 2,676
- Average release year: 2014.18
- Earliest release year: 1925
- Latest release year: 2021
- Missing ratings: 4
- Missing Date Added values: 10
- Titles released after 2020: 592

### PivotTable Analysis

#### 1. Distribution of Movies and TV Shows

- Movies: 6,131 (69.6%)
- TV Shows: 2,676 (30.4%)
- Grand Total: 8,807

#### 2. Distribution of Titles by Release Year

- Highest number of titles: 2018
- Titles released in 2018: 1,147
- Second highest: 2017 (1,032 titles)
- Third highest: 2019 (1,030 titles)

## Files Included

- Netflix_Data_Cleaning.xlsx – Excel workbook containing the raw dataset, cleaned dataset, cleaning log, formulas, and PivotTables.
- Netflix_Data_Cleaning_Report.docx – Week 1 Data Cleaning Report.
- Netflix_Week2_Data_Analysis_Report.docx – Week 2 Data Analysis Report.
- netflix_titles.csv – Original Netflix dataset.

Note: The Excel workbook and original CSV are located inside the `netflix_titles.csv/` folder.

## Tools and Technologies

- Microsoft Excel
- GitHub
- Data Cleaning
- Data Analysis
- Excel Formulas
- PivotTables

## Conclusion

This project provided practical experience in data cleaning, handling missing values, standardising formats, validating data, and performing analysis using Microsoft Excel.

The Week 2 analysis used formulas and PivotTables to identify the distribution of Movies and TV Shows and examine title counts across release years. The project demonstrates the importance of preparing accurate data before performing meaningful analysis.

## Project Repository

[Netflix Data Cleaning and Analysis – GitHub](https://github.com/jennica31/Netflix-Data-Cleaning)
