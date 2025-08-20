# 📊 Telecom Customer Churn Prediction  

This project focuses on analyzing and predicting **customer churn** in the telecom industry using **Exploratory Data Analysis (EDA)**, **Machine Learning algorithms**, and **Tableau dashboards**. Churn, when customers discontinue services, is a major issue in telecom, where switching providers is easy and competition is high. Since retaining customers is cheaper than acquiring new ones, predicting churn enables proactive retention strategies.  

---

## 📂 Dataset  
The dataset contains ~7,000 customers with the following information:  
- **Churn**: Customer left or stayed (target variable).  
- **Demographics**: Gender, senior citizen, partner, dependents.  
- **Services**: Phone, multiple lines, internet, online security, backup, streaming, tech support.  
- **Account Information**: Tenure, contract type, payment method, paperless billing, monthly charges, total charges.  

---

## 🔎 Methodology  
1. **Data Preprocessing**  
   - Removed duplicates, handled missing values, and converted data types.  
   - Encoded categorical variables using Label Encoding & One-Hot Encoding.  
   - Standardized numerical features for ML models.  

2. **Exploratory Data Analysis (EDA)**  
   - Overall churn rate: **26.6%**.  
   - **Month-to-month contracts** had highest churn, while two-year contracts had the least.  
   - Customers paying via **Electronic Check** were most likely to churn.  
   - Lack of **Tech Support** or **Online Security** strongly increased churn.  
   - **Fiber Optic** users churned more compared to DSL, indicating dissatisfaction.  
   - Senior citizens, single customers, and those with lower tenure showed higher churn risk.  

3. **Modeling & Evaluation**  
   - Models: Logistic Regression, Decision Tree, Random Forest, KNN, SVC.  
   - Boosting: AdaBoost, Gradient Boosting, XGBoost.  
   - Ensemble **Voting Classifier** gave the best performance with ~**81% accuracy**, balancing precision and recall.  

4. **Visualization with Tableau**  
   - KPI cards: Total Customers, Churned Customers, Churn Rate, Avg Tenure, Avg Monthly Charges.  
   - Churn by Contract Type.  
   - Churn by Payment Method.  
   - Churn by Demographics (gender, partner, dependents, senior citizens).  
   - Service-based churn analysis (Fiber vs DSL, Online Security, Tech Support).  

---

## 📈 Results & Insights  
- Customers on **month-to-month contracts** and **Electronic Check payment** have the highest churn.  
- Retention strategies should focus on **providing support services** (Tech Support, Online Security).  
- Loyalty-building offers for **Fiber Optic users and senior citizens** can reduce churn.  
- Ensemble ML models proved effective for churn prediction (~81% accuracy).  

---

## 🛠 Tech Stack  
- **Python**: Pandas, NumPy, Scikit-learn, XGBoost, Matplotlib, Seaborn  
- **Tableau**: Interactive dashboards & KPIs  
- **Jupyter Notebook**: EDA and modeling  
- **MS Word/PDF**: Final project report  

---
