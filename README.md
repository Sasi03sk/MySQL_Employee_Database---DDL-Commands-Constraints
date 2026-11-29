# 🗄️ MySQL Employee Database – DDL Commands & Constraints

## 📌 Project Overview

This project focuses on creating and managing an **Employee Database using MySQL**. The database is designed to store and manage employee details, department information, and office location details.

In this project, I have applied MySQL DDL (Data Definition Language) commands to create, modify, rename, truncate, and delete database objects.

I have also implemented different SQL constraints to maintain data accuracy, consistency, and relationships between tables.

The main purpose of this project is to understand how databases are designed, modified, and managed using SQL.

## 🎯 Project Objectives

- Create an Employee Database using MySQL.
- Create three tables: Departments, Location, and Employees.
- Define appropriate data types and table relationships.
- Apply Primary Key and Foreign Key constraints.
- Add a new Email column to the Employees table.
- Modify the Designation column data type.
- Drop the Age column and rename Hire_date to Date_of_joining.
- Rename the Departments and Location tables.
- Perform TRUNCATE and DROP operations.
- Recreate the database with appropriate constraints.
- Maintain data integrity and consistency using SQL constraints.

## 🛠️ Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| MySQL | Database Management |
| MySQL Workbench | SQL Query Execution |
| SQL | Database Creation and Management |
| DDL | Database Structure Modification |

## 🗂️ Database Structure

This project contains three main tables.

### 1️⃣ Departments Table

Stores department information.

| Column Name | Data Type | Constraints |
|---|---|---|
| Department_ID | INT | PRIMARY KEY, AUTO_INCREMENT |
| Department_name | VARCHAR(100) | NOT NULL, UNIQUE |

### 2️⃣ Location Table

Stores office location information.

| Column Name | Data Type | Constraints |
|---|---|---|
| Location_ID | INT | PRIMARY KEY, AUTO_INCREMENT |
| Location_name | VARCHAR(30) | NOT NULL, UNIQUE |

### 3️⃣ Employees Table

Stores employee-related information.

| Column Name | Data Type | Constraints |
|---|---|---|
| Employee_ID | INT | PRIMARY KEY, AUTO_INCREMENT |
| Employee_name | VARCHAR(50) | NOT NULL |
| Gender | ENUM('M','F') | ENUM |
| Age | INT | CHECK (Age >= 18) |
| Hire_date | DATE | DEFAULT CURRENT_DATE |
| Designation | VARCHAR(100) | - |
| Department_ID | INT | FOREIGN KEY |
| Location_ID | INT | FOREIGN KEY |
| Salary | DECIMAL(10,2) | - |

## 🔗 Database Relationships

The Employees table is connected to the Departments and Location tables using Foreign Keys.

- **Department_ID:** Connects employees with their respective departments.
- **Location_ID:** Connects employees with their respective office locations.
- One department can have multiple employees.
- One location can have multiple employees.

## 💻 SQL Tasks Performed

### 1. Database and Table Creation (CREATE)

- Created the Employee database.
- Created Departments, Location, and Employees tables.
- Defined appropriate data types.
- Established relationships using Primary Key and Foreign Key constraints.

### 2. Table Modification (ALTER)

Performed the following modifications:

- Added a new column named Email to the Employees table.
- Modified Designation from VARCHAR(100) to VARCHAR(150).
- Dropped the Age column.
- Renamed Hire_date to Date_of_joining.

### 3. Table Renaming (RENAME)

- Renamed Departments to Departments_Info.
- Renamed Location to Locations.

### 4. Table Truncation (TRUNCATE)

- Used TRUNCATE TABLE Employees to remove all records while keeping the table structure.

### 5. Database and Table Deletion (DROP)

- Dropped the Employees table.
- Dropped the Employee database.

## 🔐 SQL Constraints Implemented

After completing the DDL operations, the database was recreated with the required constraints.

| Constraint | Purpose |
|---|---|
| PRIMARY KEY | Uniquely identifies each record. |
| FOREIGN KEY | Establishes relationships between tables. |
| UNIQUE | Prevents duplicate department and location names. |
| NOT NULL | Prevents missing values in required columns. |
| AUTO_INCREMENT | Automatically generates sequential IDs. |
| ENUM | Restricts Gender values to M or F. |
| CHECK | Ensures employee age is 18 or above. |
| DEFAULT | Automatically assigns the current date when Hire_date is not provided. |

### Department Constraints
- Department_ID is the Primary Key with AUTO_INCREMENT.
- Department_name has UNIQUE and NOT NULL constraints.

### Location Constraints
- Location_ID is the Primary Key with AUTO_INCREMENT.
- Location_name has UNIQUE and NOT NULL constraints.

### Employee Constraints
- Employee_ID is the Primary Key with AUTO_INCREMENT.
- Employee_name cannot contain NULL values.
- Gender accepts only M or F.
- Age must be 18 or above.
- Hire_date automatically uses the current date when not specified.
- Foreign Keys connect Employees with Departments and Location.

## 📚 Key Learning Outcomes

- Understood how to create and manage databases using MySQL.
- Gained practical experience with CREATE, ALTER, RENAME, TRUNCATE, and DROP commands.
- Learned how to establish relationships between multiple tables.
- Practised implementing Primary Key and Foreign Key constraints.
- Learned how to prevent duplicate and NULL values.
- Understood AUTO_INCREMENT, ENUM, CHECK, and DEFAULT constraints.
- Improved knowledge of relational database design and data integrity.

## 📁 Project Files

| File Name | Description |
|---|---|
| MySQL_Employee_Database.sql | Complete SQL queries used in this project. |
| README.md | Project overview and documentation. |
| Screenshots/ | MySQL Workbench execution screenshots. |

## 🏁 Conclusion

This project helped me gain practical experience in creating and managing relational databases using MySQL.

I learned how to create tables, modify database structures, establish relationships, and apply different SQL constraints to maintain data accuracy and consistency.

Through this assignment, I improved my understanding of SQL DDL commands and database management, which are important skills for a Data Analyst.

---

## 👨‍💻 About Me

I am an **Aspiring Data Analyst** interested in learning and working with data using SQL, Excel, Python, and Power BI.

I am building my GitHub portfolio to showcase my practical projects, technical skills, and continuous learning journey in Data Analytics.

**Thank you for visiting my project!** ⭐

