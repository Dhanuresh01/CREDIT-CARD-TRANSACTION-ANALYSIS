# 📊 Credit Card Transaction Analysis Dashboard (Power BI)

## 📌 Project Overview

This project is a comprehensive Business Intelligence dashboard created using Power BI. It transforms raw credit card transaction data into an interactive and insightful report, providing a 360-degree view of financial performance, customer spending habits, and operational metrics for a financial institution.

## ✨ Key Features & Goals

- **Page 1: Financial & Trend Overview**
    - **Goal:** To provide a high-level executive summary of key financial metrics and analyze transaction trends over time.
- **Page 2: Customer & Spending Behavior**
    - **Goal:** To segment customers based on their spending habits and analyze how they spend their money across different categories and locations.
- **Page 3: Operational & Fraud Insights**
    - **Goal:** To monitor operational efficiency, track decline and fraud rates, and identify potential high-value transactions for review.

## 🛠️ Tools & Technologies

- **Power BI Desktop:** Used for end-to-end dashboard development, from data modeling to report design.
- **Power Query:** Utilized for data cleaning, transformation, and preparation.
- **DAX (Data Analysis Expressions):** Created advanced measures for complex calculations and business logic.

## 📈 Key Skills Demonstrated

- **Advanced DAX:** Built complex formulas for `Monthly Growth Rate`, `Decline Rate %`, and `Fraud Rate %`.
- **Data Visualization:** Created a variety of visuals including Card visuals, Line Charts, Donut Charts, Bar Charts, Scatter Charts, and Maps.
- **Data Modeling & Hierarchy:** Designed a clean data model and implemented date and location hierarchies for drill-down analysis.
- **Actionable Insights:** Translated data into actionable intelligence for sales, marketing, and risk management teams.
- **Interactive Design:** Implemented slicers and conditional formatting to create a dynamic and user-friendly experience.

## 🚀 Challenges & Solutions

| **Challenge** | **Solution** |
| :--- | :--- |
| **Complex KPIs:** Metrics like growth rate and fraud rate were not directly in the data. | I built custom DAX measures using `DIVIDE()`, `CALCULATE()`, and `DATEADD()` to dynamically calculate these ratios and rates. |
| **Data Type for Flags:** The `Is Fraud` column was a numerical `0` or `1`, which can be ambiguous. | I correctly formatted it as a **Whole Number** for calculations and created a new column in Power Query with 'Yes' and 'No' for enhanced readability in visuals. |
| **Customer Segmentation:** Identifying different customer behaviors in a clear visual. | I used a **Scatter Chart** plotting `Total Transactions` vs. `Average Transaction Amount` to visually segment customers into valuable groups. |
| **Alerting:** Notifying users of important transactions without cluttering the report. | I implemented **Conditional Formatting** on a table to automatically highlight high-value transactions, creating a simple but effective alert system. |

## 💡 Key Insights from the Analysis

- **Growth & Trends:** The dashboard clearly shows a positive month-over-month growth rate, with predictable seasonal transaction peaks.
- **Customer Segmentation:** The analysis revealed distinct customer segments, from high-value, high-frequency buyers to infrequent but high-value spenders.
- **Operational Efficiency:** The dashboard highlights the company's dependency on certain card types and reveals the percentage of declined vs. successful transactions.
- **Fraud Detection:** The `Fraud Rate %` KPI and alerts on high-value transactions provide actionable intelligence to the risk management team.

---

### 🖼️ Dashboard Screenshots  

**Page 1: Financial & Trend Overview**  
![Financial & Trend Overview](./FINANCIAL%20&%20TREND%20OVERVIEW.PNG)  

**Page 2: Customer & Spending Behavior**  
![Customer Insights & Spend Analysis](./CUSTOMER%20INSIGHTS%20_%20SPEND%20ANALYSIS.PNG)  

**Page 3: Operational & Fraud Insights**  
![Operational Insights](./OPERATION%20INSIGHTS.PNG)  

### 📝 Feedback  
Thank you for reviewing my project. I truly appreciate your time and I am open to your valuable suggestions and feedback for further improvement.  

