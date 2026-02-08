This README content is based on the data preprocessing and imputation techniques demonstrated in the ML day 5 (1).ipynb notebook.

Loan Payment Data Imputation with Scikit-Learn
This project demonstrates professional data cleaning and preprocessing techniques using the Scikit-Learn library. The focus is on implementing automated missing value imputation strategies on a financial dataset to prepare it for robust machine learning modeling.

Project Overview
The primary objective of this project is to move beyond basic Pandas fill methods and utilize Scikit-Learn's SimpleImputer for more scalable data preprocessing.

Key Workflows:
Missing Value Analysis: Systematic identification of null values across numerical and categorical features using .isnull().sum() and .info().

Feature Selection: Programmatically selecting specific data types (e.g., float64) for targeted imputation.

SimpleImputer Implementation: Utilizing Scikit-Learn's SimpleImputer with a "mean" strategy to fill missing values in the past_due_days column.

Data Reconstruction: Transforming processed arrays back into structured Pandas DataFrames for further analysis.

Validation: Verifying the success of the imputation to ensure zero null values remain in the target features.

Technologies Used
Python 3

Scikit-Learn: For the SimpleImputer preprocessing module.

Pandas: For data manipulation and DataFrame management.

Matplotlib & Seaborn: For exploratory data visualization.

Dataset Details
The project utilizes the Loan payments data.csv, which includes:

Target Feature for Imputation: past_due_days (Numerical).

Categorical Features: loan_status, education, Gender, and paid_off_time.

Numerical Features: Principal, terms, and age.
