# Customer Churn Analysis – Project Insights

## 1. Project Overview

The Customer Churn Intelligence dashboard analyzes customer retention, churn behavior, revenue patterns, and customer risk using Microsoft Power BI.

The dashboard is divided into three sections:

- **Customer Churn Intelligence:** Provides an overview of customer metrics, revenue, tenure, contract types, billing channels, and risk distribution.
- **Customer Risk & Behavior Analysis:** Examines customer segmentation, churn patterns, payment methods, contract types, and important churn-related features.
- **Customer Retention Action Center:** Focuses on high-risk customers, churn probability, and revenue at risk to support targeted retention efforts.

## 2. Key Performance Indicators

The dashboard reports the following overall metrics:

| Metric | Value |
|---|---:|
| Total Customers | 7,043 |
| Churn Rate | 27% |
| Average Tenure | 32 |
| Monthly Revenue | 456.1K |
| Senior Customer Percentage | 16% |
| High-Risk Customers | 426 |
| Revenue at Risk | 220.25K |
| Average Churn Probability | 0.27 |
| Revenue at Risk Percentage | 1.4% |

These KPIs provide an overview of customer retention, revenue, and the potential impact of customer attrition.

## 3. Customer Churn Intelligence

### 3.1 Subscriber Commitment Analysis

The dashboard compares churn rates across different contract types.

The displayed subscriber commitment chart indicates:
- Month-to-month contracts have the highest churn rate.
- One-year contracts have considerably lower churn.
- Two-year contracts have the lowest churn.

This highlights the relationship between customer commitment periods and retention.

### 3.2 Revenue vs. Tenure

The Revenue vs Tenure visualization examines how monthly revenue varies with customer tenure.

The chart shows fluctuations in revenue across tenure values, allowing customer revenue patterns to be explored in relation to the length of the customer relationship.

### 3.3 Product Revenue Concentration

The dashboard displays the following product revenue concentration percentages:

| Internet Service | Displayed Percentage |
|---|---:|
| Fiber Optic | 42% |
| DSL | 19% |
| No Internet | 7% |

Fiber Optic represents the largest displayed share among these categories.

### 3.4 Risk Level Distribution

Customers are categorized into three risk levels:

- Low Risk
- Medium Risk
- High Risk

The distribution chart shows that the low-risk category contains the largest customer group, followed by medium-risk customers.

## 4. Customer Risk & Behavior Analysis

### 4.1 Key Churn Observations

The dashboard highlights four important observations:

1. **Month-to-month contracts drive the highest churn:** Customers with shorter contract commitments show higher churn.
2. **Low-tenure customers are most at risk:** Customers in the early stages of their relationship with the service require greater retention attention.
3. **High monthly charges increase churn:** Higher monthly charges are identified as an important pattern associated with customer churn.
4. **Electronic check users churn more:** Electronic check payment users show higher churn compared with the other displayed payment methods.

### 4.2 Churn Rate by Contract and Payment Method

The dashboard compares churn rates across contract types and payment methods.

Some displayed values include:

| Contract Type | Bank Transfer | Credit Card | Electronic Check |
|---|---:|---:|---:|
| Month-to-Month | 34% | 33% | 54% |
| One Year | 10% | 10% | 18% |
| Two Year | 3% | 2% | 8% |
| Total | 17% | 15% | 45% |

Electronic check users show higher churn percentages across the displayed contract categories.

### 4.3 Customer Segmentation by Charges and Tenure

The scatter plot compares monthly charges and customer tenure, distinguishing between customers who churned and those who did not.

This visualization helps examine how customer tenure and monthly charges relate to churn behavior.

### 4.4 Key Drivers of Customer Churn

The feature-importance visualization identifies the following as prominent features:

- Total Charges
- Internet Service – Fiber Optic
- Streaming Movies
- Streaming TV
- Multiple Lines – Yes
- Paperless Billing – Yes
- Payment Method
- Senior Citizen

Total Charges and Internet Service – Fiber Optic appear among the most prominent features in the displayed chart.

Feature importance indicates which variables contribute prominently to the model's predictions; it does not independently establish causation.

## 5. Customer Retention Action Center

This section focuses on identifying customers who may require retention intervention.

### 5.1 High-Risk Customer Identification

The dashboard reports **426 high-risk customers**.

The customer details table includes:

- Customer ID
- Tenure
- Monthly Charges
- Contract Type
- Payment Method
- Churn Probability
- Risk Level

The displayed examples include customers with very low tenure, month-to-month contracts, and relatively high churn probabilities.

### 5.2 Revenue at Risk

The dashboard reports:

| Metric | Value |
|---|---:|
| Revenue at Risk | 220.25K |
| Revenue at Risk Percentage | 1.4% |

The Revenue at Risk visualization separates the financial exposure by customer risk category.

### 5.3 Average Churn Probability

The average churn probability displayed is **0.27**.

This metric provides an overview of the predicted churn likelihood across the customers represented in the dashboard.

## 6. Recommended Business Actions

Based on the observations highlighted in the dashboard, the following actions can be considered:

- **Promote long-term plans:** Encourage suitable month-to-month customers to explore one-year or two-year subscription options.
- **Target high-risk customers early:** Prioritize customers identified as high risk for retention campaigns.
- **Improve early customer engagement:** Focus on customers with low tenure to strengthen customer relationships.
- **Review pricing and service experience:** Examine customer concerns related to higher monthly charges.
- **Evaluate payment experience:** Investigate the higher churn observed among electronic check users.
- **Monitor revenue exposure:** Track revenue at risk and changes in customer risk categories.

## 7. Conclusion

The Customer Churn Intelligence dashboard provides a consolidated view of customer retention, churn patterns, customer risk, and potential revenue exposure.

The analysis highlights month-to-month contracts, low customer tenure, higher monthly charges, and electronic check payments as important areas for further investigation.

By combining customer segmentation, churn-related feature importance, and customer-level risk predictions, the dashboard supports a more focused approach to customer retention and business decision-making.

## 8. Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX
- Data Visualization
- Customer Churn Analysis
- Predictive Risk Analysis
