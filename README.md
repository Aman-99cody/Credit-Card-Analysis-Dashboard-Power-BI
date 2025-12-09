# Credit-Card-Analysis-Dashboard-Power-BI 
Credit Card Analysis Dashboard which analyzes Transaction and Customer Based Reports using Power-Bi
---

# 📊 Credit Card Data Analysis – Power BI Project

### End-to-End Business Intelligence Dashboard

This project is a complete **Power BI analytics solution** built using a **SQL database** as the primary data source. The goal was to analyze **credit card transactions and customer behaviour**, create an optimized data model, and develop interactive dashboards for business insights.

Two dashboards were designed:

* **Credit Card Customer Report**
* **Credit Card Transaction Report**

---

## 🚀 Project Overview

This project replicates and expands upon a real-world credit card analytics case study.
It includes:
✔ Building a SQL database from scratch
✔ Importing raw customer & transaction data
✔ Connecting SQL to Power BI
✔ Performing data cleaning & transformations
✔ Designing multiple interactive dashboards
✔ Generating actionable insights for decision-making

---

## 🗂️ Project Architecture

### 1. Database Creation (MySQL)

* Created a **new SQL database** to store customer and transaction data.
* Designed necessary schema with tables such as:

  * `credit_card_customers`
  * `credit_card_transactions`
* Inserted cleaned and structured data into the database.

### **2. Data Connection to Power BI**

* Used **Power BI Desktop** to import data using **SQL Database Connector**.
* Query used:

  * Server: `localhost`
  * Authentication: Database credentials
* Loaded tables into Power BI for modeling.

- note - please refer to your database server and it's type to load it into PowerBi Desktop

### 3. Data Cleaning & Transformations

Performed essential processing such as:

* Removing duplicates
* Changing data types
* Splitting columns
* Creating custom calculated columns
* Handling missing/invalid entries
* Building relationships between tables

### 4. Data Modeling

* Added DAX measures for metrics like:

  * Total Revenue
  * Transaction Count
  * Average Transaction Value
  * Customer Segment Metrics
  * Year-over-Year & Month-over-Month KPIs

### 5. Dashboard Development (Power BI Reports)

Created two visualization-focused dashboards:

#### 📄 Credit Card Customer Report

Focuses on customer-level insights such as:

* Customer demographics
* Card usage frequency
* Income, education, and occupation distribution
* Customer segmentation
* Behavioral patterns

#### 📄 Credit Card Transaction Report

Focuses on financial/transaction trends:

* Total revenue analysis
* Transaction trends over time
* Category-wise spending patterns
* High-value customer identification
* Transaction type insights (online, POS, etc.)

---

## 🛠️ Tools & Technologies Used

### **Data Source**

* **SQL Database (MySQL)

### **Data Visualization**

* **Power BI Desktop**

  * Power Query Editor
  * Data Modelling
  * DAX Measures
  * Interactive Dashboards

### **Other Tools**

* MS Excel (for initial data inspection)
* DAX Studio (optional, for performance optimization)

---

## 📚 Key Learnings

* Building and structuring a relational database
* Handling ETL operations with SQL + Power BI
* Using DAX to create KPIs and calculated metrics
* Developing professional-quality business dashboards
* Improving storytelling with visuals
* End-to-end BI project workflow from raw data → insights

---

## 🔍 Insights Generated

Valuable Insights are :- 

* Top revenue-generating customer categories
* Spending patterns based on occupation & age
* It is observed that as number of transanctions increases per Quarter, the total Quarterly revenue doesnot increase much which shows transactions amount must be smaller    towards the end of the year.
* Customers are finding swipe mode of payment easier which generates most of the year's revenue.
* CA,TX and NY seems to contribute more in revenue hence , more offers and deals on credit card could be introduced to sustain the customer base.
* States with lesser share in revenue needs more retrospection of policies.
* Customers with No car,house and personal loan are more in numbers so, generating new policies, loan schemes could be introduced to generate more interests amongst users to buy Car, Home etc which will lead to more revenue generated. 
* Total Revenue Generated based on different categories
* Total Revenue Generated based on different customer statistics
* Monthly and yearly transaction trends
* Identification of inactive customers

---

## 🏁 Conclusion

This project demonstrates end-to-end BI development using SQL + Power BI.
It showcases data modeling, dashboard design, DAX calculations, and analytical storytelling—ideal for Analysts to express insights which can benifit the company to know it's customers better, retrospect the credit card policies based on various factors and introduce changes to enhance business growth.


