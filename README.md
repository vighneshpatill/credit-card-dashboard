# 💳 Credit Card Customer Report (Power BI + MySQL)

## 📌 Project Overview

This project is an interactive Credit Card Customer Dashboard developed using Power BI and MySQL. It analyzes credit card transactions, customer spending patterns, revenue, and financial insights.

The data is stored in MySQL and connected to Power BI using an ODBC connection.

## 📊 Dashboard Preview

![Credit Card Dashboard](Dashboard.png)

## 🎯 What This Project Shows

- Total Revenue, Total Interest, Total Income, and Customer Satisfaction Score (CSS).
- Revenue by gender over time (weekly).
- Revenue by age group, salary group, dependent count, marital status, and education level.
- Top 5 states by revenue.
- Revenue, transactions, and income by customer job.
- Interactive filters for quarter, week, income group, and card category.

## 🛠️ Tools & Technologies Used

- **Power BI Desktop:** Dashboard development and data visualization.
- **MySQL:** Database management.
- **MySQL ODBC Driver:** Database connectivity.
- **Power Query:** Data cleaning and transformation.
- **DAX:** Calculations and measures.
- **SQL:** Database creation and data management.

## 📂 Data Description

The project uses two tables in the MySQL database `ccdb_pbi_project`, with approximately 10,108 rows each.

| Table | Source File | Description |
|---|---|---|
| cc_details | credit_card.csv | Card category, annual fees, credit limit, transactions, and interest |
| cust_details | customer.csv | Age, gender, job, income, education, marital status, and satisfaction score |

The tables are joined using `Client_Num` with a one-to-many relationship.

## ⚙️ How I Built This Project

1. Created the MySQL database `ccdb_pbi_project`.
2. Imported both CSV files into MySQL using SQL.
3. Connected MySQL to Power BI using the MySQL ODBC driver.
4. Cleaned and transformed the data using Power Query.
5. Created a one-to-many relationship between Customer and Credit_card tables using `Client_Num`.
6. Created calculated columns such as Agegroup and Revenue.
7. Developed DAX measures and KPIs.
8. Designed interactive charts, tables, and slicers in Power BI.

## 📐 DAX Measures

```dax
Total Revenue = SUM(Credit_card[Revenue])

Total Income = SUM(Customer[Income])

CSS = AVERAGE(Customer[Cust_Satisfaction_Score])
```

Other measures used in the report:

- Total Interest
- Total Customers
- Delinquency Rate
- Activation Rate

## 🔧 Problems & Solutions

**1. MySQL Connector Error**

- The built-in connector showed a `MissingClientLibrary` error.
- Solved it by using the MySQL ODBC driver and DSN.

**2. Relationship Error**

- Power BI showed duplicate values on the one side of the relationship.
- Removed duplicate Client_Num values in Power Query.

**3. Slicers Hiding Data**

- Some slicer selections affected KPI values.
- Cleared filters to verify the overall totals.

**4. Line Chart Showing One Point**

- The date axis was using the Year level of the date hierarchy.
- Changed it to the plain date field to display the weekly trend.

## ▶️ How to Run This Project

1. Install Power BI Desktop.
2. Download the `.pbix` file from this repository.
3. Open the file in Power BI Desktop.
4. The dashboard is ready to view.

**Note:** The `.pbix` file already contains the data. MySQL and the ODBC driver are required if you want to reconnect or refresh the original database.

## 📈 Key Insights

- Total Revenue: Approximately 55.32M.
- Total Interest: Approximately 7.84M.
- Total Income: Approximately 575.9M.
- Average Customer Satisfaction Score: 3.19.
- Male customers generate more revenue (approximately 30.22M) than female customers (approximately 25.09M).
- Businessman is the top customer job by revenue.
- Texas (TX) is the top state by revenue.
- Married customers generate the highest revenue.
- Graduate customers contribute the most revenue among education levels.
- Blue is the biggest card category by revenue.

## 📁 Project Structure

```text
credit-card-dashboard/
│
├── Dashboard.png
├── README.md
├── create_tables.sql
└── pbi_07 project.pbix
```

## 👩‍💻 Author

**Sakshi Terdale**

GitHub: [Sakshi-Terdale](https://github.com/Sakshi-Terdale)

## 🙏 Acknowledgement

The dashboard layout was inspired by a sample dashboard used as a reference. The MySQL database setup, ODBC connection, troubleshooting, DAX measures, and dashboard development were completed as part of this project.

---

⭐ If you find this project useful, feel free to explore and give it a star!
