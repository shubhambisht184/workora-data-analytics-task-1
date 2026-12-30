# Workora Data Analytics Task 1
## Zephyrlink Customer Data Cleaning & Structural Validation

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

---

## 1. Project Overview

This project was completed as part of **Workora Data Analytics Task 1**, focusing on data cleaning, preprocessing and structural validation of the Zephyrlink customer dataset.

The primary objective was to transform inconsistent raw customer records into a reliable, standardized and reproducible dataset suitable for downstream analytics and business intelligence.

The project follows an evidence-based approach to resolving data quality issues while maintaining data integrity, documenting cleaning decisions and ensuring transparency through validation reports and data quality flags.

## 2. Project Objectives

- Identify and resolve duplicate customer records.
- Detect missing values, inconsistent categories and invalid numerical values.
- Standardize column names, categorical values, dates and monetary fields.
- Apply business rules to correct invalid or inconsistent records.
- Handle missing values without introducing unsupported assumptions.
- Maintain traceability through cleaning logs and validation flags.
- Perform structural and business-rule-based validation.
- Deliver an analysis-ready dataset through a reproducible Python workflow.

## 3. Tools & Technologies

| Technology | Purpose |
|---|---|
| Python | Data processing and automation |
| Pandas | Data manipulation, cleaning and validation |
| NumPy | Numerical operations and conditional transformations |
| Matplotlib | Data visualization |
| Seaborn | Exploratory data analysis |
| Jupyter Notebook | Interactive development and documentation |
| GitHub | Version control and project presentation |

## 4. Dataset Overview

The Zephyrlink dataset contains customer-level information related to demographics, subscription plans, billing, service usage and customer churn.

### Dataset Characteristics

| Metric | Raw Dataset | Cleaned Dataset |
|---|---:|---:|
| Total records | 4,038 | 4,000 |
| Total columns | 18 | 32 |
| Duplicate records removed | — | 38 |
| Unique customer IDs | — | 4,000 |

### Key Data Categories

- Customer identification and demographics
- Geographic information
- Subscription plans and contract types
- Payment methods and billing information
- Customer tenure and service usage
- Customer support interactions
- Churn status and churn dates

Additional columns were introduced to maintain cleaning flags, document estimated values and support data quality validation.

## 5. Data Cleaning Methodology

### 5.1 Data Profiling & Inspection

- Examined dataset dimensions and column-level information.
- Identified missing values and inconsistent data types.
- Investigated duplicate records and repeated customer identifiers.
- Examined categorical distributions and numerical ranges.

### 5.2 Data Standardization

- Standardized column naming conventions.
- Removed unnecessary whitespace and inconsistent text formatting.
- Standardized categorical values and Yes/No indicators.
- Converted dates into the YYYY-MM-DD format.
- Converted monetary fields into numerical formats.

### 5.3 Duplicate Resolution

- Removed 30 exact duplicate records.
- Resolved 8 conflicting customer records.
- Applied price consistency checks where supporting evidence was available.
- Retained the first record where no conclusive evidence was available and documented the decision.

This process ensured that each customer identifier appeared only once in the final dataset.

### 5.4 Invalid Value Treatment

- Recalculated 5 invalid customer tenure values.
- Corrected 4 monetary scaling errors.
- Identified and flagged 3 invalid data usage values.
- Applied business rules to identify inconsistent billing and customer information.

### 5.5 Missing Value Treatment

Missing values were handled using business logic rather than arbitrary statistical imputation.

| Cleaning Action | Records Affected |
|---|---:|
| Missing total charges filled with zero for zero-tenure customers | 279 |
| Monthly charges estimated using billing evidence | 21 |
| Monthly charges filled using subscription plan prices | 2 |

Unsupported missing values were retained to prevent the introduction of inaccurate information. Estimated values were documented using appropriate cleaning flags.

### 5.6 Structural & Business Rule Validation

The cleaned dataset was evaluated using multiple validation checks covering:

- Customer ID uniqueness and completeness
- Date consistency
- Numerical value ranges
- Categorical value consistency
- Customer churn consistency
- Subscription plan pricing
- Billing amount consistency
- Final row count reconciliation

### 5.7 Data Export & Documentation

The final cleaned dataset and five supporting reports were exported automatically through Python, preserving the original raw dataset without manual modifications.

## 6. Key Results & Achievements

| Performance Indicator | Result |
|---|---:|
| Original customer records | 4,038 |
| Exact duplicates removed | 30 |
| Conflicting records removed | 8 |
| Total duplicate records removed | 38 |
| Final cleaned records | 4,000 |
| Unique customer IDs | 4,000 |
| Remaining duplicate customer IDs | 0 |
| Final dataset columns | 32 |
| Reported validation checks passed | 16/16 |
| Record retention rate | 99.06% |

### Row Count Reconciliation

```text
Original Dataset             4,038
Exact Duplicates Removed       -30
Conflicting Records Removed     -8
-----------------------------------
Final Cleaned Dataset        4,000
```

The final dataset contains 4,000 unique customer records with no remaining duplicate customer identifiers.

## 7. Remaining Missing Values

| Column | Missing Records | Missing Percentage |
|---|---:|---:|
| Gender | 60 | 1.50% |
| AgeBand | 15 | 0.38% |
| MonthlyChargeINR | 2 | 0.05% |
| TotalChargesINR | 12 | 0.30% |
| SupportTickets90d | 40 | 1.00% |
| AvgMonthlyDataGB | 3 | 0.08% |
| ChurnDate | 3,137 | 78.43% |

**Data Quality Considerations:**

- Missing churn dates are expected for active customers.
- Other unresolved missing values were retained where reliable supporting evidence was unavailable.
- Passing structural validation does not imply that every field is complete.
- Remaining data limitations have been documented to support responsible downstream analysis.

## 8. Project Deliverables

| File | Description |
|---|---|
| Workora_Task_01_Data_Cleaning.ipynb | Complete Python cleaning and validation workflow |
| zephyrlink_customers_raw.csv | Original, unmodified customer dataset |
| zephyrlink_customers_cleaned.csv | Final cleaned and validated dataset |
| Data_Cleaning_Log.csv | Detailed cleaning actions and justifications |
| Duplicate_Customer_Report.csv | Duplicate record investigation and resolution |
| Missing_Value_Report.csv | Remaining missing value summary |
| Row_Count_Report.csv | Before-and-after record reconciliation |
| Validation_Report.csv | Structural and business-rule validation results |
| Workora_Task_01_Data_Cleaning_Log.pdf | Comprehensive project documentation |
| README.md | Project overview and execution instructions |

## 9. Repository Structure

```text
workora-data-analytics-task-1/
│
├── README.md
├── Workora_Task_01_Data_Cleaning.ipynb
├── zephyrlink_customers_raw.csv
├── Workora_Task_01_Data_Cleaning_Log.pdf
│
└── Workora_Task_01_Output/
    ├── zephyrlink_customers_cleaned.csv
    ├── Data_Cleaning_Log.csv
    ├── Duplicate_Customer_Report.csv
    ├── Missing_Value_Report.csv
    ├── Row_Count_Report.csv
    └── Validation_Report.csv
```

## 10. Installation & Execution

### Step 1: Download the Repository

Download or clone this repository to your local system.

### Step 2: Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Step 3: Prepare the Dataset

Ensure that `zephyrlink_customers_raw.csv` is located in the same directory as the Jupyter Notebook.

### Step 4: Execute the Notebook

Open `Workora_Task_01_Data_Cleaning.ipynb` using Jupyter Notebook or Visual Studio Code.

Restart the kernel and execute all cells sequentially.

### Step 5: Review the Outputs

Navigate to the `Workora_Task_01_Output/` directory to access the cleaned dataset, cleaning logs and validation reports.

## 11. Skills Demonstrated

- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Data Quality Assessment
- Missing Value Handling
- Duplicate Detection and Resolution
- Business Rule Implementation
- Structural Validation
- Data Integrity Management
- Python Programming
- Automated Reporting
- Technical Documentation
- Reproducible Data Processing

## 12. Business Value

The cleaned dataset provides a reliable foundation for future analytical initiatives, including:

- Customer churn analysis
- Customer segmentation
- Revenue and billing analysis
- Subscription plan performance analysis
- Customer retention strategies
- Customer support performance analysis
- Business intelligence dashboards

By resolving inconsistencies and documenting remaining data limitations, the project improves the reliability of subsequent analytical and business decisions.

## 13. Conclusion

This project demonstrates a systematic and evidence-based approach to customer data cleaning and structural validation using Python.

The original dataset of 4,038 records was transformed into a standardized dataset containing 4,000 unique customer records, with all 38 duplicate records resolved and 16 out of 16 reported validation checks passed.

The project emphasizes data integrity, transparency, business-rule-based decision-making and reproducibility, establishing a reliable foundation for further customer analytics and business intelligence applications.

## 14. Author

**Shubham Bisht**

B.Tech — Computer Science & Engineering (Data Science)

Data Analytics | Python | SQL | Excel | Power BI

**Project:** Workora Data Analytics Task 1

## 15. Acknowledgment

Special acknowledgment to Workora for providing the Zephyrlink practice dataset and task guidelines, enabling the practical application of data cleaning, structural validation and analytical problem-solving techniques.

---

**Project Status: Completed**
