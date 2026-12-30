Workora Data Analytics Task 1 — Data Cleaning & Structural Validation
Project Overview
This project cleans and structurally validates the Zephyrlink customer dataset as part of Workora Data Analytics Task 1. The goal is to transform inconsistent raw customer records into a reliable, reproducible dataset suitable for further analysis while documenting every important cleaning decision.
Objectives
- Identify missing values, duplicates, inconsistent categories and invalid records.
- Standardize column names, dates, categorical values and monetary fields.
- Resolve conflicting customer records using available evidence.
- Fill missing values only when supported by business rules, and flag estimates.
- Validate the cleaned dataset and document the results.
Tools and Technologies
Python, Pandas, NumPy, Matplotlib, Seaborn and Jupyter Notebook.
Dataset Overview
Metric	Raw dataset	Cleaned dataset
Records	4,038	4,000
Columns	18	32
The dataset contains customer identifiers, demographics, location, subscription plans, contract types, payment methods, billing amounts, tenure, support tickets, data usage and churn information. Additional columns in the cleaned dataset document cleaning and validation flags.
Data Cleaning Workflow
1. Data profiling: inspected dimensions, data types, missing values and duplicates.
2. Standardization: standardized headers, category spellings, Yes/No values, dates and currency formats.
3. Duplicate resolution: removed 30 exact copies and 8 conflicting records. Used price consistency where conclusive; otherwise retained the first record and documented the decision.
4. Invalid value treatment: recalculated five invalid tenure values, corrected four monetary scaling errors and flagged three invalid data usage values.
5. Missing value treatment: filled 279 missing total charges for zero-tenure customers with zero, estimated 21 monthly charges using billing evidence, and filled two monthly charges from plan prices. Retained unsupported missing values rather than inventing data.
6. Structural validation: checked customer IDs, dates, numerical ranges, churn consistency and billing consistency.
7. Export: generated the cleaned CSV and five supporting reports without modifying the raw dataset.
Final Results
Metric	Result
Original records	4,038
Exact duplicates removed	30
Conflicting copies removed	8
Final records	4,000
Unique customer IDs	4,000
Duplicate customer IDs remaining	0
Reported validation checks passed	16/16
Remaining Missing Values
Column	Missing count
Gender	60
AgeBand	15
MonthlyChargeINR	2
TotalChargesINR	12
SupportTickets90d	40
AvgMonthlyDataGB	3
ChurnDate	3,137
Blank churn dates are expected for active customers. Other unresolved values were retained where reliable evidence was unavailable. Passing structural checks does not imply that every field is complete.
Repository Structure
Recommended file organization (rename downloaded files to the names below):
workora-data-analytics-task-1/
├── README.md
├── Workora_Task_01_Data_Cleaning.ipynb
├── zephyrlink_customers_raw.csv
├── Workora_Task_01_Data_Cleaning_Log.pdf
└── Workora_Task_01_Output/
    ├── zephyrlink_customers_cleaned.csv
    ├── Data_Cleaning_Log.csv
    ├── Duplicate_Customer_Report.csv
    ├── Missing_Value_Report.csv
    ├── Row_Count_Report.csv
    └── Validation_Report.csv
How to Run
1. Download or clone the repository.
2. Install the required Python packages:
   pip install pandas numpy matplotlib seaborn jupyter
3. Keep zephyrlink_customers_raw.csv in the same directory as the notebook.
4. Open Workora_Task_01_Data_Cleaning.ipynb in Jupyter Notebook or VS Code.
5. Restart the kernel and run all cells in order.
6. Review the generated files in Workora_Task_01_Output/ and confirm the validation results.
Conclusion
The project demonstrates a systematic, evidence-based approach to data cleaning, duplicate resolution, missing value handling, business-rule validation and reproducible reporting. The exported reports record 4,000 unique customer records and 16 passing validation checks. The resulting dataset provides a foundation for further customer and churn analysis, with remaining data limitations documented.
Author
Shubham Bisht — Data Analytics | Workora Task 1
Acknowledgment
Dataset and task guidance: Workora Data Analytics Task 1 (Zephyrlink practice dataset).
