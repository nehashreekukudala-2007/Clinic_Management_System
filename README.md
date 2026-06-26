# Clinic_Management_System
A Database for managing clinic patient records

## Overview

The Clinic Management System is a DBMS project developed using MySQL to manage the day-to-day operations of a clinic. It stores and organizes information related to patients, doctors, appointments, medical records, medicines, billing, rooms, departments, and specializations in a structured relational database.

The project demonstrates database design concepts such as entity-relationship modeling, normalization, relational schema design, and SQL implementation.

## Objectives

* Maintain patient and doctor records.
* Schedule and manage appointments.
* Store medical records and prescriptions.
* Manage medicine inventory.
* Generate billing information.
* Track room allocation for patients.
* Reduce data redundancy through normalization.

## Features

* Patient information management
* Doctor and specialization management
* Appointment scheduling and tracking
* Medical record management
* Medicine inventory and prescription tracking
* Billing and payment management
* Room allocation and occupancy tracking
* Department management

## Database Design

The database consists of the following main entities:

* Patient
* Patient Phone
* Doctor
* Doctor Phone
* Department
* Specialization
* Doctor Specialization
* Appointment
* Medical Record
* Medicine
* Record Medicine
* Room
* Patient Room
* Bill

The database is normalized to **BCNF** to reduce redundancy and maintain data consistency. It uses primary keys, foreign keys, and bridge tables to represent one-to-many and many-to-many relationships.

## Technologies Used

* MySQL
* SQL
* Relational Database Management System (RDBMS)
* ER Diagram
* Database Normalization

## SQL Concepts Used

* DDL Commands (CREATE, ALTER)
* DML Commands (INSERT, UPDATE, DELETE)
* SELECT Queries
* JOIN Operations
* Aggregate Functions
* Primary Keys
* Foreign Keys
* Composite Keys
* Constraints

## Project Structure

Clinic-Management-System/
│── clinic.sql
│── ER_Diagram.png
|── relational_schema.png
│── doc

## Sample Queries

The project includes SQL queries to:

* Display medical records for each patient.
* View billing details of all patients.
* Find the patient with the highest bill amount.
* Identify the doctor assigned to the most appointments.
* List the top two patients with the highest total billing amount.


## How to Run

1. Clone this repository.

git clone https://github.com/your-username/Clinic-Management-System.git
```

2. Open MySQL Workbench or any MySQL client.

3. Create a database.

```sql
CREATE DATABASE clinic;
USE clinic;
```

4. Import and execute the `clinic.sql` file.

5. The database schema, tables, relationships, and sample data will be created successfully.

---

## Learning Outcomes

Through this project, I learned:

* Designing relational databases
* Creating ER diagrams and relational schemas
* Database normalization up to BCNF
* Implementing one-to-one, one-to-many, and many-to-many relationships
* Writing SQL queries for database creation and data manipulation
* Using primary keys, foreign keys, and constraints to maintain data integrity

---

## Future Enhancements

* Develop a web interface using HTML, CSS, JavaScript, and Flask.
* Add user authentication for administrators and doctors.
* Implement stored procedures, triggers, and views.
* Generate reports and dashboards for appointments and billing.

---

## Author

**Nehashree Kukudala**
B.Tech in Computer Science and Engineering
National Institute of Technology Warangal

