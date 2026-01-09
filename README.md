# 👥 Employee Performance Analysis – ScienceQtech (SQL Project)

## Project Overview
This project focuses on analyzing employee performance data for **ScienceQtech**, a startup delivering advanced data science solutions such as fraud detection, market basket analysis, autonomous systems, supply chain optimization, sentiment analysis, and drug discovery.

Ahead of the annual appraisal cycle, the HR team requested a detailed performance analysis to better understand employee ratings, job role alignment, compensation structure, and departmental strengths. As a **Junior Data Analyst**, I used **SQL and relational database concepts** to generate insights that support fair appraisals and strategic workforce planning.

---

## 🎯 Project Objective
The primary goals of this project were to:

- Analyze employee performance ratings across departments  
- Evaluate salary ranges, bonuses, and experience-based role standards  
- Validate whether job roles align with employee experience  
- Support HR appraisal and compensation decisions  
- Assess departmental strength and project allocation  
- Improve query performance using indexing and optimized SQL queries  

---

## 🗂️ Dataset Overview
The analysis is based on three relational tables stored in MySQL:

### 1️⃣ `emp_record_table`
Contains complete employee-level information including role, department, experience, salary, ratings, manager, and project assignments.

**Key Columns:**  
EMP_ID, NAME, GENDER, ROLE, DEPT, EXP, SALARY, EMP_RATING, MANAGER_ID, PROJ_ID, COUNTRY, CONTINENT

---

### 2️⃣ `proj_table`
Stores project-related details such as project name, domain, timelines, and status.

**Key Columns:**  
PROJECT_ID, PROJ_NAME, DOMAIN, START_DATE, CLOSURE_DATE, STATUS

---

### 3️⃣ `data_science_team`
A filtered subset of employees belonging specifically to the Data Science department, used for role-validation analysis.

---

## 🛠️ Methodology & Key Tasks
The project was executed using a structured SQL-based approach:

- Created and populated a relational database using CSV datasets  
- Designed an **ER diagram** to establish relationships between employees, managers, and projects  
- Queried employee details department-wise to understand workforce distribution  
- Analyzed employee ratings using conditional filters and grouping logic  
- Identified managers and evaluated team sizes through self-joins  
- Compared salary ranges across roles using aggregation functions  
- Ranked employees based on experience using window functions  
- Created views and subqueries to analyze high earners and senior employees  
- Built stored procedures and functions to automate experience-based role validation  
- Applied indexing techniques to optimize database query performance  
- Calculated employee bonuses based on performance ratings  

---

## 📈 Key Insights
The analysis revealed several valuable insights for HR and leadership teams:

- Employee experience shows a strong relationship with role level and compensation  
- Performance ratings vary significantly across departments  
- Some employees’ roles do not align with expected experience standards, indicating upskilling or promotion opportunities  
- Managers with a high number of reportees may require workload redistribution  
- Indexing significantly improves query execution time for large datasets  
- Bonus calculations provide clarity for financial and appraisal planning  

---

## 🏁 Conclusion
This project demonstrates the effective use of **SQL and relational database design** to solve real-world HR analytics problems. By combining ER modeling, analytical queries, views, stored procedures, functions, and indexing, the solution delivers a comprehensive employee performance mapping system.

The insights generated help ScienceQtech’s HR department make **data-driven appraisal decisions**, improve role alignment, and optimize workforce planning.

---

## 🛠️ Tools & Technologies
- MySQL  
- SQL (Joins, Subqueries, Window Functions)  
- Stored Procedures & Functions  
- Indexing & Query Optimization  
- ER Diagram Modeling  
