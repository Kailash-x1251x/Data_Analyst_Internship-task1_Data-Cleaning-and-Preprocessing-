# Task 1: Data Cleaning and Preprocessing

## 🚀 Objective
The goal of this task was to clean and prepare the **Customer Personality Analysis** dataset for analysis. This involved handling missing values, standardizing formats, and correcting data types to ensure data integrity.

## 🛠️ Tools Used
- **Python** (Pandas, NumPy)
- **Jupyter Notebook / Google Colab**

## 📂 Dataset
- **Source:** Kaggle (Customer Personality Analysis)
- **Description:** A dataset containing customer attributes, spending habits, and interaction data.

## 🧹 Key Cleaning Steps
1. **Column Renaming:** Standardized all column names to lowercase with underscores (e.g., `Year_Birth` → `year_birth`).
2. **Date Formatting:** Converted `dt_customer` from object to datetime format (`%d-%m-%Y`).
3. **Missing Values:**
   - Identified missing values in the `income` column.
   - Filled missing values with the **median income** to avoid data loss.
4. **Categorical Fixes:**
   - Grouped inconsistent `marital_status` values ("Alone", "YOLO", "Absurd") into standard categories ("Single", "Other").
5. **Deduplication:** Removed duplicate rows to ensure uniqueness.

## 📊 Final Outcome
The cleaned dataset (`task1_cleaned_data.csv`) is now structured and ready for exploratory data analysis (EDA).
