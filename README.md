College Management System 

 Project Overview

The College Management System is a MySQL database project designed to store and manage information about college departments, students, courses, and student enrollments. This project was completed using MySQL Workbench. It demonstrates database creation, table relationships, data manipulation, table structure modification, data retrieval, joins, subqueries, and database maintenance.

## Database Information

-   Database name: College_Management
-   Database tool: MySQL Workbench
-   Language: SQL
-   Storage: Relational database

## Database Structure

The database contains four main tables:

  -----------------------------------------------------------------------
  Table                               Description
  ----------------------------------- -----------------------------------
   Departments                        Stores department details such as
                                      department ID, department name, and
                                      location.

   Students                           Stores student details such as
                                      name, age, gender, city, marks, and
                                      department ID.

   Courses                            Stores course details and the
                                      department offering each course.

   Enrollments                        Stores student course
                                      registrations, enrollment dates,
                                      and enrollment statuses.
  -----------------------------------------------------------------------

### Part 1 -- Data Manipulation

1.  Update Arjun's city from Calicut to Wayanad.
2.  Update Fahad's marks from 55 to 7 2.
3.  Change Rahul's enrollment status for Data Analytics to Completed
    using subqueries.
4.  Delete the enrollment record with enrollment ID 321.
5.  Insert a new student, Adithya, with the given details.

SQL concepts: UPDATE, SET, WHERE, DELETE, INSERT INTO, and subqueries.

### Part 2 -- Table Structure Modification

6.  Add an email column to the Students table.
7.  Modify the age column data type to TINYINT.
8.  Rename the location column in Departments to campus_location.
9.  Add a UNIQUE constraint to the email column.
10. Create a Student_Backup table and copy all student records into it.

SQL concepts: ALTER TABLE, ADD, MODIFY, RENAME COLUMN,
UNIQUE, CREATE TABLE LIKE 

### Part 3 -- Data Retrieval and Analysis

11. Display students who scored more than 75 marks.
12. Display female students who scored more than 80 marks.
13. Calculate average marks department-wise.
14. Display departments with an average mark greater than 75.
15. Sort student records from highest to lowest marks.
16. Display student names with their department names.
17. Display department names and course names, including unmatched
    departments and courses.
18. Find students who scored above the overall average using a subquery.
19. Find students belonging to departments that offer courses using a
    multi-row subquery.

SQL concepts: SELECT, WHERE, AND, AVG(), GROUP BY,
HAVING, ORDER BY, DESC, INNER JOIN, `LEFT JOIN`, `RIGHT JOIN`,
UNION, IN, and subqueries.

### Part 4 -- Database Maintenance

20. Remove all records from Student_Backup while keeping its
    structure.
21. Drop the Student_Backup table completely.

SQL concepts:TRUNCATE TABLE and DROP TABLE.

-   Creating and selecting databases.
-   Creating relational tables with primary and foreign keys.
-   Inserting, updating, and deleting records.
-   Altering table structures and adding constraints.
-   Retrieving and filtering data.
-   Grouping and analysing records using aggregate functions.
-   Joining multiple tables.
-   Writing single-row and multi-row subqueries.
-   Creating and managing backup tables.
-   Using `TRUNCATE` and `DROP` for database maintenance.

## Conclusion

The College Management System project demonstrates the use of fundamental and intermediate SQL operations in a relational database. It provides practical experience in managing student, department, course, and enrollment data using MySQL Workbench.
