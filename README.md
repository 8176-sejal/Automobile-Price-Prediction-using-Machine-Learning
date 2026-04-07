# 🚗 Automobile Price Prediction using Machine Learning

## 📌 Project Overview
This project focuses on building a predictive model to estimate automobile prices based on various technical, performance, and design-related features. The dataset includes attributes such as engine specifications, fuel type, body style, and fuel efficiency, which collectively influence the pricing of vehicles.

The objective is to understand how these factors impact price and develop a model that can generalize well to unseen data, supporting data-driven pricing decisions.

---

## 🎯 Business Objective
To help stakeholders understand:
- Which features significantly impact car prices
- How changes in specifications affect pricing
- How to strategically position vehicles in different price segments

---

## 📂 Dataset Summary
- **Source:** Automobile Imports Dataset (1985)
- **Records:** 205 rows  
- **Features:** 26 columns (mixed: numerical + categorical)
- **Target Variable:** `price`

---

## ⚙️ Workflow & Approach

### 1. Data Understanding & Cleaning
- Identified invalid missing values represented as `"?"`
- Converted them into proper `NaN` values
- Handled missing data using median/mode imputation
- Ensured correct data types for all features

### 2. Exploratory Data Analysis (EDA)
- Analyzed distributions and detected skewness in features like `price`, `engine-size`, and `horsepower`
- Used log transformation to stabilize variance
- Explored relationships between features and target variable

### 3. Feature Engineering
- Applied:
  - **Log transformation** for skewed numerical features
  - **Label encoding** for binary categorical variables
  - **One-hot encoding** for nominal variables
- Addressed multicollinearity using correlation insights and regularization

### 4. Model Building
Implemented and compared multiple regression models:
- Linear Regression (baseline)
- Ridge Regression (regularized)
- Lasso Regression
- Random Forest Regressor
- Gradient Boosting Regressor

### 5. Model Evaluation
Evaluated models using:
- **R² Score**
- **Mean Absolute Error (MAE)**
- **Root Mean Squared Error (RMSE)**

---

## 📊 Final Model Performance (Ridge Regression)

| Metric        | Value   |
|--------------|--------|
| R² (Train)   | 0.9488 |
| R² (Test)    | 0.9546 |
| MAE          | 0.1022 |
| RMSE         | 0.1327 |

The Ridge model provided the best balance between bias and variance, with strong generalization and minimal overfitting.

---

## 🧠 Key Insights
- Engine-related features (`engine-size`, `horsepower`) strongly influence price
- Vehicle size (`curb-weight`, `width`) is positively correlated with price
- Fuel efficiency (`mpg`) shows an inverse relationship with price
- Brand and body style significantly affect pricing tiers

---

## ⚠️ Challenges Faced
- Handling non-standard missing values (`"?"`)
- Avoiding silent failures during type conversion and imputation
- Managing multicollinearity among highly correlated features
- Debugging evaluation logic and ensuring correct metric calculations

---

## 📚 Learnings
- Importance of validating data types after preprocessing
- Careful handling of categorical encoding to avoid data leakage
- Understanding when to apply regularization vs feature removal
- Writing reusable and correct evaluation functions

---

## 💡 Business Recommendations
- Pricing strategies should prioritize engine capacity and vehicle weight
- Manufacturers can adjust specifications to target specific price segments
- Regularized models like Ridge are effective for pricing prediction due to correlated features
- Further improvement can be achieved by incorporating external factors such as market demand or brand perception

---

## 🚀 Future Improvements
- Hyperparameter tuning (GridSearchCV / RandomizedSearchCV)
- Cross-validation for robust evaluation
- Feature importance analysis for better interpretability
- Deployment using Streamlit or Flask

---

## 🛠️ Tech Stack
- Python (Pandas, NumPy)
- Data Visualization (Matplotlib, Seaborn)
- Machine Learning (Scikit-learn)

---

## 📌 Conclusion
This project demonstrates a complete machine learning pipeline, from data preprocessing to model evaluation. The Ridge Regression model achieved strong predictive performance with an R² score of **0.9546**, making it a reliable choice for automobile price prediction tasks.


---

## 👩‍💻 Author
**Sejal Kumari**  
Aspiring Data Analyst / Data Scientist  

---

## ⭐ If you found this project useful, feel free to give it a star!
