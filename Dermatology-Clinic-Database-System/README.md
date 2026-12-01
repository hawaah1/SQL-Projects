# Dermatology Clinic Database System

![SQL](https://img.shields.io/badge/SQL-806B5A?style=flat-square&logoColor=white)
![ERD](https://img.shields.io/badge/ERD-B49A80?style=flat-square)
![Database Design](https://img.shields.io/badge/Database_Design-4A382E?style=flat-square)
![Healthcare](https://img.shields.io/badge/Healthcare-806B5A?style=flat-square)
![Data Management](https://img.shields.io/badge/Data_Management-B49A80?style=flat-square)

## Overview

Designed and implemented a relational database system 
for a dermatology clinic to support clinical and 
administrative operations through structured data 
management and SQL querying.

## Database Scope

The database addresses the following areas:

- Patient information
- Staff records
- Appointment scheduling
- Clinical procedures
- Insurance claims

## Project Objectives

- Develop a structured database for clinic operations.
- Organize healthcare-related information.
- Establish relationships between database entities.
- Demonstrate SQL-based data management and retrieval.

## Database Structure

| Entity | Description |
|---|---|
| Patient | Patient information and records |
| Staff | Healthcare and administrative personnel |
| Appointment | Patient appointment scheduling |
| Procedure | Clinical procedures and treatments |
| Insurance Claim | Insurance claims information |
| Room | Clinical room information |
| Insurance | Patient insurance information |
| Prescriptions | Medication and prescription records |

## Entity Relationship Diagram

The ERD illustrates the relationships between 
clinical and administrative database entities.

<p align="center">
  <img src="./ER%20Diagram.png" width="90%" alt="Dermatology Clinic Entity Relationship Diagram">
</p>

## Database Implementation

| SQL Script | Description |
|---|---|
| [CREATE TABLE](./Create-Table.sql) | Database schema and table creation |
| [INSERT INTO](./Insert-Into.sql) | Database population |
| [SQL Queries](./Queries.sql) | Data retrieval and analysis |

### 01 | Database Creation

![CREATE TABLE](https://img.shields.io/badge/CREATE_TABLE-806B5A?style=flat-square)

Creation of relational database tables, including 
data types, primary keys, foreign keys, and 
relationships between database entities.

[View SQL Script](./Create-Table.sql)

---

### 02 | Data Population

![INSERT INTO](https://img.shields.io/badge/INSERT_INTO-B49A80?style=flat-square)

Population of database tables using SQL INSERT 
statements to support database testing and analysis.

[View SQL Script](./Insert-Into.sql)

---

### 03 | SQL Queries and Analysis

![SQL Queries](https://img.shields.io/badge/SQL_Queries-4A382E?style=flat-square)

Application of SQL queries to retrieve, filter, 
aggregate, and analyze clinical and administrative 
data within the dermatology clinic database.

[View SQL Queries](./Queries.sql)

## SQL Techniques

- Database creation
- Table creation
- Primary and foreign keys
- SQL joins
- Aggregate functions
- Data filtering and sorting
- Data retrieval and reporting

## Healthcare Applications

This database demonstrates how relational data 
management can support:

- Patient record management
- Appointment scheduling
- Clinical workflow management
- Insurance claims processing
- Operational reporting

## Skills Demonstrated

SQL · Relational Database Design · Entity Relationship 
Modeling · Healthcare Data Management · Data Analysis

## Disclaimer

Academic database project. All example patient information should be synthetic or appropriately de-identified.
