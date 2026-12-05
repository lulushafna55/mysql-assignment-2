# mysql-assignment-2

MySQL Assignment 2 – Querying Data

Project Overview

In this assignment, I worked with an Employee Database using MySQL Workbench. I practised different SQL queries to retrieve, filter, sort, group, and analyse employee information.

Database Used

Database Name: employee

Tables:

Employees
Departments
Location
Tasks Completed

1. DISTINCT

Retrieved unique salary values from the Employees table.

2. Column Aliases

Used AS to display Age and Salary with alternative column names.

3. WHERE Clause and UPDATE

Retrieved employees whose salary was greater than 50,000 and who were hired before 1 January 2016.
Identified employees with NULL designation.
Updated the missing designation to Data Scientist.

4. ORDER BY

Sorted employees by Department ID in ascending order and Salary in descending order.
5. LIMIT

Retrieved the first five employees hired in 2018.

6. Aggregate Functions

Calculated the total salary of employees in the Finance department.
Found the minimum age of employees.

7. GROUP BY

Found the maximum salary in each location.
Calculated the average salary for designations containing the word ‘Analyst’.

8. HAVING

Identified departments having fewer than 3 employees.
Found locations where the average age of female employees was below 30.

9. JOINS

INNER JOIN: Retrieved employee names, designations, and department names.
LEFT JOIN: Displayed all departments with their total employee counts, including departments with no employees.
RIGHT JOIN: Displayed all locations along with their employee names, including locations without employees.

Tools Used

MySQL
MySQL Workbench

Conclusion

This assignment helped me improve my SQL skills through practical exercises using employee data. It gave me a better understanding of querying data from multiple related tables.


