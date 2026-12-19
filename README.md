# Netflix Movies and TV Shows – Data Cleaning, Analysis and Visualisation

## Project Overview

This project focuses on cleaning, analysing and visualising the Netflix Movies and TV Shows dataset using Microsoft Excel.

Completed over four weeks as part of a Data Analytics internship, the project covers the complete data analytics workflow, from raw data preparation to analysis, visualisation and insights generation.

### Project Objectives

- Clean and validate the Netflix dataset.
- Identify patterns and trends using Excel formulas and PivotTables.
- Create meaningful charts and an Excel dashboard.
- Interpret analytical findings and provide data-driven recommendations.

## Dataset Information

- Dataset: Netflix Movies and TV Shows
- Source: [Kaggle – Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows)
- Total Records: 8,807
- Total Columns: 12
- Primary Tool: Microsoft Excel

## Tools and Technologies

- Microsoft Excel
- Excel Formulas and Functions
- PivotTables and PivotCharts
- Data Cleaning and Validation
- Data Visualisation
- Git and GitHub

---

## Week 1 – Data Cleaning

The first week focused on preparing the raw dataset by identifying missing values, correcting inconsistencies and standardising data formats.

### Data Cleaning Performed

- Replaced missing values in Director, Cast and Country with "Not Available".
- Retained missing Date Added and Rating values as blanks.
- Corrected three duration values incorrectly placed in the Rating column.
- Converted Date Added values into valid Excel dates.
- Standardised the date display to DD-MM-YYYY.
- Performed validation checks to ensure data consistency.
- Preserved the original dataset in the Raw_Data sheet.

### Analysis Questions

1. What is the distribution of Movies and TV Shows available on Netflix?
2. Which countries contribute the highest number of Netflix titles?
3. Which genres or categories are most common on Netflix?
4. How has the number of titles added to Netflix changed over the years?
5. Which release years have the highest number of movies and TV shows?

Deliverable: Data Cleaning Report and cleaned Excel workbook.

---

## Week 2 – Data Analysis

The second week focused on analysing the cleaned dataset using Excel formulas, functions and PivotTables.

### Excel Formulas and Functions Used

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

| Content Type | Number of Titles | Percentage |
|---|---:|---:|
| Movies | 6,131 | 69.6% |
| TV Shows | 2,676 | 30.4% |
| Total | 8,807 | 100% |

#### 2. Distribution by Release Year

- Highest: 2018 – 1,147 titles
- Second highest: 2017 – 1,032 titles
- Third highest: 2019 – 1,030 titles

Deliverable: Data Analysis Report.

---

## Week 3 – Data Visualisation and Dashboard

The third week focused on presenting analytical results through charts and a consolidated Excel dashboard.

### Visualisations Created

1. Netflix Content Distribution by Type – Pie chart comparing Movies and TV Shows.
2. Year-wise Netflix Content Additions (2008–2021) – Line chart showing changes in content additions over time.
3. Netflix Rating Distribution – Horizontal bar chart showing content rating distribution.
4. Netflix Titles by Release Decade – Column chart analysing titles across release decades.
5. Distribution of Netflix Movie Runtimes – Column chart showing movie runtime categories.

### Dashboard Highlights

The dashboard combines five visualisations with three key metrics:

- Total Titles: 8,807
- Movies: 6,131
- TV Shows: 2,676

### Dashboard Preview

![Netflix Dashboard Screenshot 1](Week-3-Data-Visualisation/Dashboard_Screenshot_1.png)

![Netflix Dashboard Screenshot 2](Week-3-Data-Visualisation/Dashboard_Screenshot_2.png)

Deliverable: Data Visualisation Report and Excel Dashboard.

---

## Week 4 – Insights and Recommendations

The final week focused on interpreting findings from the previous weeks and converting analytical results into meaningful recommendations.

### Key Findings

1. **Content Type Distribution:** Movies account for 6,131 titles (69.6%), while TV Shows account for 2,676 titles (30.4%). This shows that movies form the larger share of the dataset.

2. **Release Year Distribution:** The average release year is approximately 2014.18. The dataset includes titles released between 1925 and 2021, covering a wide range of release periods.

3. **Content Additions Over Time:** Content additions increased significantly after 2015 and peaked in 2019 at 2,016 titles. Additions then decreased to 1,879 in 2020 and 1,498 in 2021.

4. **Release Decade Analysis:** Titles released during the 2010s account for 5,927 records (67.3%). The 2020s contribute another 1,545 records (17.5%).

5. **Content Rating Distribution:** TV-MA is the most common rating, with 3,207 titles, followed by TV-14 with 2,160 titles. Together, they represent approximately 61% of records with available ratings.

6. **Movie Runtime Analysis:** The 91–120 minute category is the most common movie runtime group, containing 2,996 movies (48.9% of all movies).

### Recommendations

- **Content Planning:** Consider the existing content mix when planning future acquisitions and production. Evaluate the balance between movies and TV shows.
- **Content Strategy:** Analyse historical content addition trends to support catalogue planning and understand changes in content growth.
- **Audience Targeting:** Use content ratings and runtime distributions to support audience segmentation, content discovery and personalised recommendations.

### Limitations

- The analysis is based on a static dataset and does not represent Netflix's current catalogue.
- Some records contain missing information, particularly in Director, Cast, Country and Rating.
- The dataset does not include viewership, engagement, revenue or audience demographic information.
- The findings describe patterns in the available dataset and do not establish actual audience preferences or business performance.

Deliverable: Week 4 Insights Report.

---

## Excel Workbook Structure

The Excel workbook contains the following sheets:

1. Raw_Data – Original dataset preserved without modifications.
2. Cleaned_Data – Dataset after cleaning and standardisation.
3. Cleaning_log – Documentation of identified issues and cleaning actions.
4. Formula_Analysis – Excel formulas and calculated results.
5. Pivot_Analysis – PivotTable showing the distribution of Movies and TV Shows.
6. Pivot_Year – PivotTable showing title distribution by release year.
7. Chart_Data – Data prepared for visualisations.
8. Dashboard – Consolidated dashboard containing charts and key metrics.

## Project Files and Reports

| File | Description |
|---|---|
| [Excel Workbook](netflix_titles.csv/Netflix_Data_Cleaning.xlsx) | Raw data, cleaned data, analysis and dashboard |
| [Week 1 Data Cleaning Report](Netflix_Data_Cleaning_Report.docx) | Data cleaning process and validation |
| [Week 2 Data Analysis Report](Netflix_Week2_Data_Analysis_Report.docx) | Formula and PivotTable analysis |
| [Week 3 Data Visualisation Report](Week-3-Data-Visualisation/Netflix_Week3_Data_Visualisation_Report.docx) | Charts and dashboard analysis |
| [Week 4 Insights Report](Netflix_Week4_Insights_Report.docx) | Findings, recommendations and limitations |
| [Original Dataset](netflix_titles.csv/) | Dataset files |

## Project Structure

```text
Netflix-Data-Cleaning/
│
├── netflix_titles.csv/
│   └── Netflix_Data_Cleaning.xlsx
│
├── Week-3-Data-Visualisation/
│   ├── Netflix_Week3_Data_Visualisation_Report.docx
│   ├── Dashboard_Screenshot_1.png
│   └── Dashboard_Screenshot_2.png
│
├── Netflix_Data_Cleaning_Report.docx
├── Netflix_Week2_Data_Analysis_Report.docx
├── Netflix_Week4_Insights_Report.docx
└── README.md
```

## Conclusion

This four-week project provided practical experience in the data analytics lifecycle using Microsoft Excel.

The project progressed from raw data cleaning and validation to formula-based analysis, PivotTables, data visualisation and dashboard creation. The final stage involved interpreting the results and developing recommendations based on the available evidence.

It demonstrates how structured data preparation, analytical techniques and effective visualisation can transform raw data into meaningful insights.

## Project Repository

[Netflix Movies and TV Shows – Data Cleaning and Analysis](https://github.com/jennica31/Netflix-Data-Cleaning)

Dataset Source: [Kaggle – Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows)