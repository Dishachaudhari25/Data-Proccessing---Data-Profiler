# 📊 Data Profiler | Python Data Analysis Project

## 📌 Project Overview

This project focuses on **Data Acquisition, Data Understanding, Data Cleaning, Exploratory Data Analysis (EDA), and Data Profiling** using Python.

A sample Customer Purchase Behavior dataset is created and analyzed to understand customer information, purchasing patterns, income distribution, and customer churn.

The project also generates an automated Data Profiling Report using the YData Profiling library.

## 🎯 Project Objectives

- Understand the fundamentals of Data Analysis.
- Create and acquire a customer dataset.
- Load and explore data using Pandas.
- Identify and handle missing values.
- Check duplicate records.
- Perform Exploratory Data Analysis (EDA).
- Create different data visualizations.
- Generate an automated Data Profiling Report.

## 🛠️ Technologies & Libraries Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- YData Profiling

## 📂 Dataset Information

The project uses a sample customer dataset containing **200 records**.

### Dataset Columns

| Column Name | Description |
|---|---|
| Customer_ID | Unique customer identification |
| Age | Customer age |
| Gender | Customer gender |
| Income | Customer income |
| Purchases | Number of purchases |
| Total_Spending | Total customer spending |
| Churn | Customer churn status (Yes/No) |

## 🔍 Project Workflow

### 1. Data Acquisition
- Created a sample customer dataset using NumPy.
- Converted the dataset into a CSV file.
- Loaded the CSV file using Pandas.

### 2. Data Understanding & Cleaning
- Displayed the first and last five records.
- Checked dataset information and statistical description.
- Checked missing values.
- Checked duplicate records.
- Checked dataset shape.
- Handled missing numerical values using mean.
- Dropped irrelevant columns.

### 3. Exploratory Data Analysis (EDA)

**Univariate Analysis**
- Age Distribution
- Income Distribution
- Purchases Distribution

**Bivariate Analysis**
- Gender vs Purchases
- Income vs Churn

**Multivariate Analysis**
- Correlation Heatmap
- Pair Plot

### 4. Data Profiling
- Used YData Profiling.
- Generated an automated customer data profiling report.
- Exported the report in HTML format.

## 📈 Data Visualizations

The following charts were created using Matplotlib and Seaborn:

1. Age Distribution Histogram
2. Income Distribution Histogram
3. Purchases Distribution Histogram
4. Gender vs Purchases Bar Plot
5. Income vs Churn Box Plot
6. Correlation Heatmap
7. Pair Plot

## 📁 Project Structure

```text
Data-Profiler/
│
├── Data Profiler.ipynb
├── customers.csv
├── profiling_report.html
├── Charts/
│   ├── 01_Age_Distribution.png
│   ├── 02_Income_Distribution.png
│   ├── 03_Purchases_Distribution.png
│   ├── 04_Gender_vs_Purchases.png
│   ├── 05_Income_vs_Churn.png
│   ├── 06_Correlation_Heatmap.png
│   └── 07_Pairplot.png
│
└── README.md
```

## ⚙️ Installation & Setup

Install the required Python libraries:

```bash
pip install numpy pandas matplotlib seaborn ydata-profiling
```

### Run the Project

1. Download or clone this repository.
2. Open Jupyter Notebook.
3. Open `Data Profiler.ipynb`.
4. Run all the cells step by step.
5. View the generated charts and profiling report.

## 📊 Project Outcome

Through this project, I learned how to:

- Work with datasets using Python.
- Perform data acquisition and data cleaning.
- Understand and analyze customer data.
- Create meaningful visualizations.
- Perform Univariate, Bivariate, and Multivariate Analysis.
- Generate an automated Data Profiling Report.

## 📝 Conclusion

This project helped me understand the complete basic workflow of Data Analysis, from creating and loading a dataset to cleaning, exploring, visualizing, and profiling data.

The analyzed customer dataset can be used for further machine learning tasks, such as Customer Churn Prediction.

## 👩‍💻 Author

**Disha Chaudhari**

Python | Data Analysis | Data Visualization

---

⭐ If you find this project useful, feel free to explore the repository!
