Project Overview

The dataset contains information about global layoffs during 2022, including:
- Company name
- Location
- Industry
- Number of employees laid off
- Stage and funds raised
- Country
- Date of layoff

Main Steps

1. Create a staging table
   - To preserve raw data and safely perform transformations.

2. Remove duplicates
   - Used `ROW_NUMBER()` window function to identify and delete duplicate rows.

3. Standardize data
   - Fixed inconsistent industry names (e.g., `Crypto Currency`, `CryptoCurrency` → `Crypto`)
   - Cleaned up country names (e.g., `United States.` → `United States`)
   - Converted `date` from text to proper SQL `DATE` format.

4. Handle NULL and empty values
   - Populated missing industries by joining on matching company names.
   - Kept nulls in numerical columns for accurate future analysis.

5. Remove unnecessary data
   - Deleted rows with no useful layoff information.

---

Tools & Technologies

- SQL(MySQL)
- Kaggle dataset: [Layoffs 2022](https://www.kaggle.com/datasets/swaptr/layoffs-2022)
- GitHub for version control

---

Key SQL Concepts Used

- `CREATE TABLE`, `INSERT`, `DELETE`, `ALTER TABLE`
- `CTE` (Common Table Expressions)
- `ROW_NUMBER()` and `PARTITION BY`
- `UPDATE` with `JOIN`
- `TRIM()`, `STR_TO_DATE()`, `IS NULL`
