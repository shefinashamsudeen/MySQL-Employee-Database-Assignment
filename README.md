# MySQL Assignment 1 – DDL Commands and Constraints

## Project Overview

This project focuses on creating and managing an Employee Database using MySQL. It demonstrates the use of DDL (Data Definition Language) commands and different SQL constraints to build a structured relational database.

## Database Name

"employee"

## Tables Created

### The database contains three tables:

1. Departments
2. Location
3. Employees

## Tasks Performed

### 1. Database Creation

- Created the employee database.
- Used the "USE" command to select the database.
- Dropped the existing database and recreated it.

### 2. Table Creation

#### Created three tables:

- Departments
- Location
- Employees

### 3. Table Alteration

#### Performed different ALTER TABLE operations:

- Added an email column to the Employees table.
- Modified the designation column.
- Dropped the age column.
- Renamed hire_date to date_of_joining.

### 4. Table Renaming

- Renamed Departments to Departments_Info.
- Renamed Location to Locations.

### 5. Table Truncation

- Used TRUNCATE TABLE to remove all records from the Employees table while keeping its structure.

### 6. Dropping Tables and Database

- Dropped the Employees table.
- Dropped the employee database.
- Recreated the database with the required schema and constraints.

## Constraints Implemented

## Departments Table

- PRIMARY KEY on department_id.
- NOT NULL and UNIQUE constraints on department_name.

## Location Table

- AUTO_INCREMENT and PRIMARY KEY on location_id.
- NOT NULL and UNIQUE constraints on location.

## Employees Table

- PRIMARY KEY on employee_id.
- NOT NULL constraint on employee_name.
- ENUM constraint on gender ('M', 'F').
- CHECK constraint to ensure age is 18 or above.
- DEFAULT constraint to automatically assign the current date to hire_date.
- FOREIGN KEY connecting department_id with Departments.
- FOREIGN KEY connecting location_id with Location.

## SQL Concepts Learned

- CREATE DATABASE
- USE
- CREATE TABLE
- ALTER TABLE
- ADD COLUMN
- MODIFY COLUMN
- DROP COLUMN
- RENAME TABLE
- TRUNCATE TABLE
- DROP TABLE
- DROP DATABASE
- PRIMARY KEY
- FOREIGN KEY
- AUTO_INCREMENT
- NOT NULL
- UNIQUE
- ENUM
- CHECK
- DEFAULT

## Tools Used

- MySQL
- MySQL Workbench

## Conclusion

Through this assignment, I practised creating and managing relational database tables, modifying table structures, applying constraints, and establishing relationships between tables using MySQL.

This project helped me strengthen my understanding of SQL DDL commands and database design.
