# Credit Card Default Prediction - Gaussian Naive Bayes

## 📌 Overview
This project predicts whether a credit card holder will **default** on their payment using the **Gaussian Naive Bayes** classification algorithm.  
The dataset contains customer demographic information, credit history, and spending behavior.

---

## 📂 Dataset
**File:** `credit_card_data.csv`  

| Column Name       | Description |
|-------------------|-------------|
| Age               | Age of the customer (years) |
| Gender            | Gender (0 = Female, 1 = Male) |
| Education         | Education level (1 = High School, 2 = Bachelor's, 3 = Master's/PhD) |
| MaritalStatus     | Marital status (0 = Single, 1 = Married) |
| AnnualIncome      | Annual income of the customer (in USD) |
| CreditScore       | Credit score of the customer |
| MonthlySpending   | Average monthly spending (USD) |
| LatePayments      | Number of late payments in the past year |
| OutstandingDebt   | Current outstanding debt (USD) |
| Default           | Target variable (0 = No Default, 1 = Default) |

---

## ⚙️ Requirements
Install the dependencies using:
```bash
pip install pandas scikit-learn
