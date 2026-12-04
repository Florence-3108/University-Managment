# University Database Management System

## 1. Project Overview
The **University Database Management System** is a SQL-based project designed to manage university information efficiently. It stores and manages details about students, departments, courses, instructors, and student enrollments.

This project demonstrates the use of SQL commands, database creation, table relationships, data manipulation, and advanced SQL queries.

## 2. Technologies Used
- **Database:** MySQL
- **Language:** SQL
- **Tool:** MySQL Workbench

## 3. Database Structure
The project contains five main tables:

| Table Name | Description |
|---|---|
| Departments | Stores department details. |
| Students | Stores student personal and enrollment information. |
| Courses | Stores course names, credits, and department details. |
| Instructors | Stores instructor details and salary information. |
| Enrollments | Stores student course enrollment records. |

## 4. Database Relationships
- Each department can have multiple courses.
- Each department can have multiple instructors.
- Students can enroll in multiple courses.
- Courses can have multiple students.
- The Enrollments table connects Students and Courses.

## 5. SQL Concepts Covered

This project demonstrates the following SQL concepts:

- **DDL (Data Definition Language):** CREATE DATABASE, CREATE TABLE.
- **DML (Data Manipulation Language):** INSERT, UPDATE, DELETE.
- **DQL (Data Query Language):** SELECT.
- **WHERE Clause:** Filters records based on conditions.
- **ORDER BY:** Sorts records.
- **Aggregate Functions:** COUNT(), AVG(), MAX().
- **GROUP BY:** Groups similar records.
- **HAVING:** Filters grouped results.
- **Joins:** INNER JOIN and LEFT JOIN.
- **Subqueries:** Uses nested queries.
- **String Functions:** CONCAT().
- **Date Functions:** YEAR(), CURDATE(), DATE_SUB().
- **CASE Statement:** Categorizes students into Senior and Junior.
- **Window Functions:** COUNT() OVER() calculates a running total.

## 6. Project Operations

The project performs the following operations:

1. Creates the UniversityDB database.
2. Creates five related tables.
3. Inserts sample student, department, course, instructor, and enrollment data.
4. Displays records from all tables.
5. Adds, updates, and deletes student records.
6. Filters students based on enrollment dates.
7. Retrieves courses belonging to specific departments.
8. Calculates the average course credits.
9. Finds the maximum instructor salary in the Computer Science department.
10. Counts students enrolled in different departments.
11. Retrieves student and course information using joins.
12. Uses subqueries to retrieve students based on course enrollment.
13. Calculates running totals and student status.

## 7. How to Run the Project

1. Open MySQL Workbench.
2. Create a new SQL query tab.
3. Copy the SQL project code.
4. Paste the code into the query editor.
5. Execute the script.
6. Use SELECT queries to view the database records and results.

## 8. Sample Database

The project includes sample records such as:
- Departments: Computer Science and Mathematics.
- Students: John Doe and Jane Smith.
- Courses: Introduction to SQL and Data Structures.
- Instructors: Alice Johnson and Bob Lee.

## 9. Project Objective

The main objective of this project is to understand how relational databases work and how SQL can be used to store, retrieve, update, delete, and analyze university-related information.

## 10. Conclusion

The University Database Management System provides practical knowledge of MySQL and relational database management. It demonstrates basic as well as advanced SQL concepts and helps develop database management and query-writing skills.

---

**Project Name:** University Database Management System  
**Database Name:** UniversityDB  
**Language:** SQL  
**Database Platform:** MySQL
