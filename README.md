# 📊 HR Analytics Dashboard – Power BI

## 🔷 Project Overview

This project presents an **HR Analytics Dashboard** built using Power BI to analyze workforce trends, employee distribution, attrition, and internal transfers.

The dashboard enables HR teams and management to make **data-driven decisions** related to employee retention, workforce planning, and organizational structure.

---

## 🔷 Objective

The main objective of this project is to:

* Monitor overall workforce strength
* Track employee attrition and retention
* Analyze employee distribution across departments and job levels
* Identify trends in employee transfers
* Provide actionable insights to improve HR strategies

---

## 🔷 Data Model

The project follows a **Star Schema** approach:

### 🧾 Fact Table

**fact_employee**

* Employee_ID
* Join_Date
* Exit_Date
* Status (Active / Inactive)
* Salary
* Transfer_Flag

### 📁 Dimension Table

**dim_employee**

* Employee_ID
* Employee_Name
* Department
* Gender
* Job_Level
* Employment_Type
* Manager_Name

---

## 🔷 Key KPIs

The dashboard includes the following key performance indicators:

* **Total Headcount** – Total number of employees
* **Active Headcount** – Currently active employees
* **Attrition Count** – Employees who left the organization
* **Attrition %** – Percentage of employees who left
* **Transfers** – Number of internal employee transfers

---

## 🔷 Dashboard Features

### 📊 Visualizations

* Headcount by Department
* Attrition by Department
* Employee Distribution by Gender
* Job Level Distribution
* Transfers by Department
* Trend analysis based on Join Date

### 🎛️ Interactive Filters (Slicers)

* Department
* Gender
* Job Level
* Employment Type
* Year

---

## 🔷 Tools & Technologies

* Power BI (Data Visualization)
* Power Query (Data Transformation)
* DAX (Data Analysis Expressions)

---

## 🔷 Data Preparation

* Cleaned and transformed raw data using Power Query
* Handled missing values (e.g., Exit_Date for active employees)
* Converted data types (Date fields)
* Established relationships between fact and dimension tables

---

## 🔷 Key Insights

* Attrition trends across departments highlight areas with higher employee turnover
* Workforce distribution shows concentration in specific job levels
* Transfer patterns indicate internal mobility within departments
* Active vs inactive analysis helps in understanding retention

---

## 🔷 Business Impact

This dashboard helps organizations to:

* Improve employee retention strategies
* Identify high attrition departments
* Support workforce planning decisions
* Enhance internal mobility tracking

---

## 🔷 Limitations

* The dataset represents a snapshot of employee data
* Real-time headcount tracking is not included
* Historical tracking of employee status changes is limited

---

## 🔷 Future Enhancements

* Add Year-over-Year (YoY) attrition analysis
* Implement dynamic headcount calculation
* Integrate real-time HR data sources
* Add predictive analytics for attrition

---

## 🔷 How to Use

1. Open the `HR_Analytics.pbix` file in Power BI Desktop
2. Interact with slicers to filter data
3. Analyze KPIs and visualizations
4. Use insights for decision-making

---

## 🔷 Author

**Bhanu**
Data Analyst

---
