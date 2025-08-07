📊 TELECOM CUSTOMER CHURN ANALYSIS DASHBOARD

-----------------------------------------------------
🔧 Tools Used:
-----------------------------------------------------
- Microsoft Excel      ➤ Initial data inspection and cleaning
- Power Query (Power BI) ➤ Data transformation and preparation
- Python (Jupyter Notebook) ➤ Churn prediction model
- Power BI             ➤ Visualization and dashboard creation

-----------------------------------------------------
🧾 Objective:
-----------------------------------------------------
To analyze historical customer churn patterns and forecast future churn probability based on tenure, internet service, and security-related support. This interactive dashboard is intended to help stakeholders identify patterns and make informed retention strategies.

-----------------------------------------------------
📂 Workflow & Procedure:
-----------------------------------------------------

1. 📥 **Data Collection & Preparation (Excel)**
   - Cleaned raw customer data: removed nulls, renamed columns, ensured data types
   - Saved processed data for Power BI import

2. 🧹 **Data Transformation (Power Query)**
   - Loaded data into Power BI using Power Query
   - Performed:
     - Date formatting
     - Replaced missing values
     - Categorical mapping (e.g., SeniorCitizen: 0 = No, 1 = Yes)
     - Created calculated columns like "Monthly Charges", "Contract Type", etc.

3. 🧠 **Churn Prediction (Python - Random Forest)**
   - Built a classification model using:
     - `Tenure`
     - `InternetService`
     - `OnlineSecurity` and `DeviceProtection`
   - Output was a predicted churn probability column which was exported and loaded into Power BI

4. 📊 **Power BI Visualizations**
   - **KPIs**: 
     - Total Customers
     - Active Customers
     - Churned Customers
     - Predicted Churn Rate
     - Monthly Charges
     - Revenue Contribution
   - **Bar Charts**:
     - Churned by Internet Service
     - Churned by Contract Type
   - **Filters/Slicers**:
     - By Contract
     - By Internet Service
   - **Custom Tables**:
     - Senior Citizens who Churned (with customer details)
   - **Pie Chart**:
     - Revenue Contribution by Mode of Payment
   - **Custom DAX Measures**:
     - Senior Citizen Churn Rate
     - Churn Rate by Category
     - Predicted Churn Rate (%)

-----------------------------------------------------
📌 Key Insights:
-----------------------------------------------------
- The majority of churn comes from **Month-to-month** contract customers.
- **Fiber optic** users show the highest churn.
- **Senior Citizens** contribute significantly to churn (39.3% of all seniors).
- Predicted churn rate (based on model) is higher than actual, suggesting potential upcoming loss.

-----------------------------------------------------
📝 Deliverables:
-----------------------------------------------------
- Telecom_dashboard.pbix    ➤ Interactive dashboard file
- Telecom_dashboard.png     ➤ Dashboard screenshot
- README.txt                ➤ Documentation file

-----------------------------------------------------
👤 Created By:
-----------------------------------------------------
Name: Praveen Kumar R  
Date: August 2025  

