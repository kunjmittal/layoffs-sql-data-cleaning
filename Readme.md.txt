# SQL Data Cleaning Project – Layoffs Dataset (MySQL)

This project focuses on cleaning and transforming a real-world layoffs dataset using **MySQL**.  
The goal is to take raw, messy data and convert it into a clean, analysis-ready dataset using industry-standard SQL techniques.

> This project was inspired by the Layoffs Data Cleaning video series on YouTube (Alex The Analyst).

---

## 🔧 Tech & Skills Used

- **Database:** MySQL  
- **Concepts:**
  - Data cleaning & preprocessing
  - Window functions (`ROW_NUMBER`)
  - Common Table Expressions (CTE)
  - Removing duplicates
  - Handling NULLs and blank values
  - Text standardization (TRIM, REPLACE, NULLIF)
  - Date conversion to proper `DATE` type
  - Staging tables for safe transformation

---

## 📂 Project Structure

```text
layoffs-sql-data-cleaning/
│
├── README.md                     # Project documentation (this file)
└── sql/
      └── layoffs_data_cleaning_mysql.sql   # Full MySQL cleaning script
🧱 Dataset
The dataset contains company layoff information from 2020–2023, including:

company

location

industry

total_laid_off

percentage_laid_off

date

stage

country

funds_raised_millions

Before running the script, import the raw CSV into a MySQL table named layoffs.

🪜 Cleaning Steps Overview
1. Create staging tables
layoffs_staging → raw data copy

layoffs_staging2 → includes row_num to track duplicates

2. Identify duplicates
Using:

sql
Copy code
ROW_NUMBER() OVER (PARTITION BY all_columns)
3. Remove duplicates
Delete rows where row_num > 1.

4. Standardize text fields
Trim whitespace

Fix country names

Convert empty strings to NULL

5. Convert date formats
Convert text-based dates into MySQL DATE type using:

sql
Copy code
STR_TO_DATE(date, '%Y-%m-%d')
6. Validate & inspect cleaned data
Check for missing values and inconsistencies.

7. Produce final cleaned dataset
Ready for BI dashboards, visualizations, or Python/Pandas analysis.

▶ How to Run This Project
Create a database in MySQL (optional).

Import the raw layoffs CSV into a table named layoffs.

Open the file:
sql/layoffs_data_cleaning_mysql.sql

Run the SQL script step-by-step in MySQL Workbench.

Use the cleaned table (layoffs_staging2) for further analysis.

📊 Final Outcome
After running the script:

All duplicate rows are removed

Text values are standardized

Date column is stored as DATE type

Dataset is clean and consistent

Ready for analytics, dashboards, and reporting

💼 Why This Project Is Valuable
This project demonstrates:

Practical SQL experience

Working with staging layers

Real data cleaning techniques

Ability to handle messy, inconsistent datasets

Skills needed for Data Analyst, BI Analyst, SQL Developer, and entry-level Data Engineering roles