# 📈 Market Sales Prediction using Machine Learning

## 🧩 Project Objective
The objective of this project is to develop a robust **regression model** capable of accurately predicting **market sales** using historical supermarket data.  
Accurate sales forecasting empowers businesses to make **data-driven decisions** in:
- Inventory management  
- Marketing strategy  
- Resource allocation  

By leveraging historical sales trends and identifying key drivers of sales, organizations can reduce **stockouts**, avoid **overstock situations**, and enhance **strategic growth planning**.


## 🛒 Business Problem
Many businesses face challenges in **demand forecasting**, often leading to:
- Overstock (leading to high storage costs and wastage)  
- Stockouts (leading to lost sales and dissatisfied customers)  

**Predictive analytics** can mitigate these challenges by:
- Anticipating future sales  
- Enabling proactive operational planning  
- Identifying key factors influencing sales performance  

## 🧪 Machine Learning Workflow

### **1. Data Preprocessing**
- Loaded and explored a **real-world supermarket sales dataset**.
- Checked for and handled **missing values** to ensure data quality.
- Applied **one-hot encoding** to transform categorical variables into numerical format.
- Scaled **numerical features** (essential for algorithms like Support Vector Machines).
- Split data into **80% training** and **20% testing** sets.

### **2. Feature Engineering**
Created new features and refined existing ones to enhance model learning:
- Extracted **hour** from time column to capture time-based purchase patterns.
- Encoded categorical variables such as:
  - Branch
  - City
  - Customer Type
  - Gender
  - Product Line
  - Payment Method
- Considered numerical predictors such as:
  - Quantity
  - Unit Price
  - Tax
  - Total
  - Time

## 🤖 Modeling and Evaluation

I tested **four regression models** and compared their performance:

| Model              | MAE    | RMSE   | R² Score  | Verdict             |
|--------------------|--------|--------|-----------|---------------------|
| **Linear Regression** | 64.40  | 81.97  | 0.8922    | ❌ Too simplistic    |
| **Random Forest**     | 4.78   | 15.67  | 0.9961    | ✅ Strong performance|
| **Gradient Boosting** | 5.72   | 10.30  | 0.9983    | ✅ Best overall      |
| **SVR**               | 155.69 | 210.48 | 0.2894    | ❌ Poor generalization|


### 🏆 **Best Model: Gradient Boosting Regressor**
The **Gradient Boosting Regressor** was selected due to:
- **Highest R² score:** 0.9983  
- **Low error metrics:** MAE = 5.72, RMSE = 10.30  
- Strong ability to capture **complex non-linear relationships** in the dataset.  
- Better **generalization** compared to other models tested.


## 📌 Key Insights
- **Quantity sold**, **unit price**, **product line**, and **payment method** are **strong drivers** of total sales.
- Advanced **ensemble methods** significantly outperform simpler linear models and SVR on real-world datasets.
- **Data preprocessing** (scaling, encoding, and feature creation) plays a **critical role** in boosting model accuracy.
- **Gradient Boosting** is particularly effective for sales prediction tasks involving complex patterns.

---

## 📂 Project Structure
├── data

│ └── supermarket_sales.csv

├── notebooks

│ └── sales_prediction.ipynb

├── models

│ ├── gradient_boosting_model.pkl

│ └── random_forest_model.pkl

├── README.md

└── requirements.txt

# 🛠 Technologies Used
- **Python** (pandas, numpy, matplotlib, seaborn)

- **Scikit-learn** (Linear Regression, Random Forest, Gradient Boosting, SVR)

- **Jupyter Notebook** for experimentation

- **Pickle for model serialization**

# 👨‍💻 Author
- **Seun Paul**
- Data Analyst & Machine Learning Enthusiast
- 📧 Email: olutolaseunpaul@gmail.com
- 🌐 Portfolio: linktr.ee/seunpaul1
- 💼 LinkedIn: linkedin.com/in/seunpaul/


