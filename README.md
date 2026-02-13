# Telco Customer Churn Prediction

Predicting whether customers will churn and identifying the key drivers of attrition using a **Multiple Logistic Regression** model.

## 📌 Project Overview
This project analyzes the "Telco Customer Churn" dataset to build a classification model that helps the business proactively identify customers at risk of leaving. By tuning the classification threshold, the model was optimized to maximize **Recall**, ensuring that the majority of potential churners are identified for retention strategies.

## 🛠️ Technical Workflow
1.  **Data Cleaning:** Handled missing values in `TotalCharges` and removed unnecessary unique identifiers like `customerID`.
2.  **Feature Engineering:** Converted categorical variables into numerical format using **One-Hot Encoding**.
3.  **Data Scaling:** Applied `StandardScaler` to normalize features, ensuring the Logistic Regression model converged efficiently and coefficients were comparable.
4.  **Modeling:** Built a Logistic Regression model using `Scikit-Learn`.
5.  **Threshold Optimization:** Adjusted the decision threshold from **0.5 to 0.3**, successfully increasing **Recall from 52% to 79%**.

## 📊 Key Insights & Findings
Based on the **Odds Ratios** derived from the model coefficients, the following factors are the strongest predictors of churn:

* **Top Churn Drivers (High Risk):**
    * **Fiber Optic Internet:** Customers with Fiber Optic service are significantly more likely to churn.
    * **Electronic Checks:** Using electronic checks as a payment method increases the odds of churn.
    * **Paperless Billing:** Customers opted into paperless billing show a higher propensity to leave.

* **Top Retention Factors (Low Risk):**
    * **Two-Year Contracts:** The strongest anchor for loyalty; these customers have a very low probability of churning.
    * **One-Year Contracts:** Also significantly reduce churn risk compared to month-to-month plans.
    * **Online Security & Tech Support:** Customers who subscribe to these additional services are much more likely to stay.

## 📈 Model Performance
| Metric | Result (0.3 Threshold) |
| :--- | :--- |
| **Accuracy** | 75.7% |
| **Recall (Catch Rate)** | **79.3%** |
| **Precision** | 53.5% |
| **ROC-AUC** | **0.84** |

## 🚀 How to Use
1. Clone the repo.
2. Install dependencies: `pip install pandas scikit-learn matplotlib seaborn`.
3. Run the Jupyter Notebook `customer_churn.ipynb`.
