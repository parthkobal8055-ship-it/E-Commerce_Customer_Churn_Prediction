# E-Commerce Customer Churn Prediction

This is a Machine Learning project on customer purchasing behavior using the Online Retail dataset. I wanted to understand customer activity, identify customers who stopped purchasing, and predict customer churn using classification models. I used Python, Pandas, Matplotlib, Seaborn and Scikit-learn in Jupyter Notebook.

## Why I made this

I wanted to understand how customer transaction data can be used to identify churn patterns and predict customer behavior. This project helped me practice data cleaning, exploratory data analysis, feature engineering and Machine Learning model evaluation.

## Key questions this project answers

1. How does customer purchasing behavior vary?
2. Which customers contribute the most to total spending?
3. How frequently do customers place orders?
4. How does the time since the last purchase relate to customer churn?
5. Can customer churn be predicted using Machine Learning?
6. Which model performs better: Logistic Regression or Random Forest?

## About the dataset

The project uses the Online Retail dataset, containing customer transaction records.

- Dataset: Online Retail Dataset
- Final cleaned dataset: **392,732 rows**
- Unique customers: **4,339**

The dataset includes transaction details such as Invoice Number, Stock Code, Description, Quantity, Invoice Date, Unit Price, Customer ID and Country.

**Dataset Download:** [Kaggle - E-Commerce Data](https://www.kaggle.com/datasets/carrie1/ecommerce-data)

## Steps I followed

### 1. Loading and understanding the data

- Loaded the dataset using Pandas.
- Checked the first few rows, shape, column names and data types.
- Checked missing values and duplicate records.

**Why:** Understanding the dataset before analysis helps identify data quality issues and the structure of the available information.

### 2. Cleaning the data

- Handled missing values.
- Removed cancelled transactions and records with negative quantities.
- Checked zero UnitPrice records.
- Removed duplicate records.
- Converted InvoiceDate into datetime format.

**Why:** Cleaning helps improve data quality and makes the analysis more reliable.

### 3. Exploring the data

- Analyzed monthly sales trends.
- Identified top customers based on spending.
- Examined customer spending distribution.
- Analyzed purchase frequency.
- Explored the relationship between recency and customer spending.

**Why:** EDA helps understand customer purchasing patterns and identify useful trends before building a prediction model.

### 4. Feature Engineering

Created customer-level features:

- Total_Orders
- Total_Spending
- Recency
- Total_Quantity
- Average_Order_Value

**Why:** These features summarize individual customer behavior and provide useful information for churn prediction.

### 5. Churn identification

- Divided transaction data into historical and future periods.
- Used customer activity in the future period to create Churned and Not Churned labels.
- Prepared the final customer-level dataset for Machine Learning.

**Why:** Creating churn labels allows the models to learn the difference between active and inactive customers.

### 6. Data preprocessing

- Split the dataset into training and testing sets.
- Applied StandardScaler for feature scaling.
- Prepared the data for model training.

**Why:** Feature scaling helps Logistic Regression work with numerical features on different scales.

### 7. Model building and evaluation

Built two classification models:

- Logistic Regression
- Random Forest Classifier

Evaluated the models using Accuracy, Precision, Recall, F1-Score and ROC-AUC.

## Model Comparison

| Evaluation Metric | Logistic Regression | Random Forest |
| ----------------- | ------------------- | ------------- |
| Accuracy          | 0.66                | 0.64          |
| Precision         | 0.60                | 0.58          |
| Recall            | 0.62                | 0.60          |
| F1-Score          | 0.61                | 0.59          |

**Result:** Logistic Regression performed better than Random Forest across the evaluated comparison metrics and achieved an AUC score of approximately 0.73.

## Summary of findings

- The cleaned dataset contains 4,339 unique customers.
- 1,921 customers were classified as Not Churned and 1,449 as Churned.
- Customer purchase frequency and spending patterns vary significantly.
- Recency is an important factor in understanding customer inactivity.
- Logistic Regression performed better than Random Forest in this analysis.
- Total_Orders was the most influential feature in the Logistic Regression coefficient analysis.

## Limitations

- The analysis is based on the available historical transaction data.
- Churn labels depend on the selected observation and prediction periods.
- The models do not predict customer behavior with complete accuracy.
- The model performance may change with different datasets or time periods.

## Project files

```text
E-Commerce_Customer_Churn_Prediction.ipynb
    Main notebook containing data analysis,
    visualizations and Machine Learning models.

README.md
    Project documentation.
```

**Note:** The original dataset is not included in this repository because of its large file size. Download it using the dataset link provided above.

## Tools used

- Python
- Pandas and NumPy for data handling
- Matplotlib and Seaborn for data visualization
- Scikit-learn for Machine Learning
- Jupyter Notebook

## How to run it

1. Download or clone this project.
2. Download the original dataset using the link provided above.
3. Place the downloaded CSV file in the same folder as the notebook.
4. Make sure the dataset filename matches the filename used in the notebook.
5. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

6. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

7. Open `E-Commerce_Customer_Churn_Prediction.ipynb` and run all cells from top to bottom.
