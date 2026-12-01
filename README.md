# 📊 Amazon 2023–2024 Data Analysis Project

## 📌 Project Overview

This project focuses on analyzing Amazon sales data from 2023 and 2024 using Python. It demonstrates an end-to-end data analysis workflow, including data exploration, data cleaning, exploratory data analysis (EDA), feature engineering, feature selection, categorical encoding, numerical scaling, and final data preparation.

The primary objective is to transform raw sales data into a clean, structured, and analysis-ready dataset while identifying meaningful patterns and insights that can support business understanding and decision-making.

---

## 🎯 Project Objectives

- Explore and understand the structure of the Amazon sales dataset.
- Identify and handle missing values, duplicate records, and data inconsistencies.
- Perform data cleaning and validation.
- Conduct exploratory data analysis using statistical methods and visualizations.
- Analyze sales trends, product categories, payment methods, and order patterns.
- Create meaningful features through feature engineering.
- Select relevant features for further analysis.
- Apply One-Hot Encoding to selected categorical variables.
- Apply Min-Max Scaling and Standardization to selected numerical variables.
- Prepare and export cleaned and transformed datasets.

---

## 🛠️ Technologies and Libraries

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Google Colab | Development environment |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Feature encoding and numerical scaling |
| GitHub | Project hosting and version control |

---

## 📂 Project Structure

```text

Final_Data_Analysis_Project/
│
├── README.md
│
├── Data/
│
├── Images/
│
├── notebooks/
│   └── Amazon_2023_2024_Sales_Data_Analysis.ipynb
│
└── requirements.txt

```

---

## 📁 Dataset Information

The project contains three versions of the dataset:

| Dataset | Description |
|---|---|
| Original Dataset | Raw dataset before data cleaning |
| Clean Dataset | Dataset after cleaning and validation |
| Transformed Dataset | Dataset after feature engineering and preprocessing |

**Dataset Period:** 2023–2024

**Original Dataset Size:** 39,966 records and 20 columns.

---

## 🔍 Project Workflow

### 1. Data Exploration
- Examining dataset structure, dimensions, and data types.
- Generating descriptive statistics.
- Identifying missing values and duplicate records.
- Checking unique values and data inconsistencies.

### 2. Data Cleaning and Validation
- Handling missing values.
- Identifying and removing duplicate records.
- Detecting and treating outliers.
- Validating data types and numerical values.
- Checking financial calculations and product category consistency.

### 3. Exploratory Data Analysis (EDA)
- Descriptive statistical analysis.
- Univariate analysis.
- Categorical variable analysis.
- Time-series analysis.
- Bivariate analysis.
- Correlation analysis.
- Visual exploration of sales patterns and trends.

### 4. Feature Engineering
- Extracting useful date-based features.
- Creating financial analysis features.
- Calculating Gross Amount, Discount Amount, and Net Product Amount.

### 5. Feature Selection
- Examining dataset columns and data types.
- Classifying numerical, categorical, descriptive, and identifier features.
- Evaluating feature relevance for further analysis.

### 6. Categorical Encoding
- Selecting five categorical features.
- Applying One-Hot Encoding.
- Validating encoded values.
- Verifying one active category per original feature.

### 7. Numerical Scaling
- Applying Min-Max Scaling.
- Applying Standardization (Z-Score).
- Comparing the results of both scaling methods.

### 8. Final Data Preparation
- Performing final data quality checks.
- Saving and exporting the transformed dataset.
- Verifying the exported CSV file.

---

## 📊 Key Project Outputs

- Cleaned and validated dataset.
- Exploratory data analysis visualizations.
- Statistical summaries and business insights.
- Engineered financial and date-based features.
- One-Hot Encoded categorical features.
- Min-Max scaled numerical dataset.
- Standardized numerical dataset.
- Final transformed CSV dataset.

---

## 📊 Project Visualizations

### 1. Correlation Heatmap
![Correlation Heatmap](Images/Correlation_Heatmap.png)

### 2. Monthly Sales Trend
![Monthly Sales Trend](Images/Monthly_Sales_Trend_Distribution.png)

### 3. Order Status Distribution
![Order Status Distribution](Images/Order_Status_Distribution.png)

### 4. Payment Method Distribution
![Payment Method Distribution](Images/Payment_Method_Distribution.png)

### 5. Product Category Distribution
![Product Category Distribution](Images/Product_Category_Distribution.png)

---


## 📓 Project Notebook

You can explore the complete data analysis, including data cleaning, exploratory data analysis (EDA), feature engineering, categorical encoding, and numerical scaling, in the Jupyter Notebook below.

[View Amazon 2023–2024 Sales Data Analysis Notebook](notebooks/Amazon_2023_2024_Sales_Data_Analysis.ipynb)

---

## 📜 Dataset Attribution and License

**Original Dataset:** [Amazon Sales Dataset](https://www.kaggle.com/datasets/rohiteng/amazon-sales-dataset)

**Dataset Creator:** rohiteng (Kaggle)

**License:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)

This project uses a synthetic Amazon-style e-commerce sales dataset originally published on Kaggle by rohiteng. The dataset contains artificially generated transactions designed to simulate real-world online retail behavior.

**Modifications Made:**
- Selected the 2023 and 2024 transaction records for this project.
- Performed data cleaning and validation.
- Conducted exploratory data analysis (EDA).
- Applied feature engineering and data transformations.
- Prepared additional datasets for analysis.

The original dataset is licensed under CC BY 4.0. Appropriate attribution is provided, and modifications have been made for this project.

This project is an independent educational data analysis project and is not affiliated with or endorsed by Amazon or the original dataset creator.
---

## 🚀 Conclusion

This project demonstrates a structured data analysis workflow using Python, from raw dataset exploration to final data preparation.

It provides practical experience in data manipulation, data cleaning, exploratory analysis, feature engineering, categorical encoding, and numerical scaling.

The project also highlights the importance of data quality, validation, and systematic preprocessing in preparing datasets for further analytical and machine learning applications.

---
**Dataset Authenticity and Limitations**

This project uses a synthetic Amazon-style e-commerce dataset obtained from Kaggle. The transactions are artificially generated to simulate real-world online retail behavior and do not represent actual Amazon customer transactions.

The dataset does not include product cost or cost-of-goods-sold information. Therefore, profit and profit margin cannot be reliably calculated. This project focuses on sales performance, order trends, product categories, payment methods, and other available business metrics.
---

## 👨‍💻 Author - Yubaraj Shrestha

**Data Analysis Project | Amazon Dataset 2023–2024**

*Developed using Python and Google Colab.*

