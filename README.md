# DATA TRANSFORMER
### SQL-Based Data Transformation & Analysis System

<p align="center">
  <strong>Turning raw business data into meaningful information using SQL.</strong>
</p>

---

## Overview

**Data Transformer** is a MySQL-based data analysis project developed to explore how structured business data can be transformed, connected, and analyzed through SQL.

The project simulates a corporate data environment consisting of customer records, sales transactions, and employee information. It focuses on applying SQL concepts to retrieve meaningful information, perform calculations, identify patterns, and organize data for reporting purposes.

The main objective is to strengthen practical knowledge of SQL through real-world-style database operations.

---

## Project Architecture

The database is divided into three main tables, each representing a different part of the corporate data system.

```text
                 DATA TRANSFORMER
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
      CUSTOMERS        ORDERS        EMPLOYEES
          |              |
          |              |
          +--------------+
             customerid
```

### Database Tables

| Table | Purpose |
|:---|:---|
| customers | Stores customer details and registration dates |
| orders | Maintains sales transactions and order amounts |
| employees | Stores employee details, departments, and salaries |

**Relationship:** The `customerid` field connects the `customers` and `orders` tables.

---

## Key Features & SQL Operations

The project includes 17 SQL queries organized into six major areas.

### 01. Data Relationships – Joins

- `inner join` – Retrieves matching customer and order records.
- `left join` – Displays all customers with available order details.
- `right join` – Retrieves all orders with corresponding customer details.
- `full outer join` – Combines matching and non-matching records using `union`.

### 02. Advanced Data Retrieval – Subqueries

- Identifying customers with orders above the average order value.
- Finding employees whose salaries exceed the average salary.

### 03. Date Transformation

- Extracting year and month from order dates.
- Calculating the difference between dates.
- Formatting dates into readable formats.

### 04. String Manipulation

- Combining first and last names.
- Replacing specific text values.
- Converting text into uppercase and lowercase.
- Removing unnecessary spaces.

### 05. Analytical Operations – Window Functions

- Calculating cumulative sales using `sum() over()`.
- Ranking orders using `rank() over()`.

### 06. Conditional Data Classification

- Applying discounts based on order amounts.
- Categorizing employee salaries into high, medium, and low.

---

## Project Workflow

```mermaid
flowchart TD
    A([Start]) --> B[Create Database]
    B --> C[Create Tables]
    C --> D[Insert Sample Records]
    D --> E[Establish Table Relationships]
    E --> F[Execute SQL Queries]
    F --> G[Transform and Analyze Data]
    G --> H[Generate Query Results]
    H --> I([End])

    classDef main fill:#172b4d,color:#ffffff,stroke:#526d91
    classDef finish fill:#263b35,color:#ffffff,stroke:#6b9982
    class A,I finish
    class B,C,D,E,F,G,H main
```

---

## Technologies Used

| Technology | Usage |
|:---|:---|
| MySQL | Database creation and management |
| SQL | Data retrieval and transformation |
| MySQL Workbench | Writing and executing queries |
| GitHub | Project documentation and version control |

---

## Repository Structure

```text
data-transformer/
│
├── data_transformer.sql
│
└── README.md
```

---

## How to Execute

Follow these steps to run the project:

1. Install and open MySQL Workbench.
2. Connect to your MySQL server.
3. Open the `data_transformer.sql` file.
4. Execute the database and table creation queries.
5. Insert the sample records.
6. Execute the 17 queries individually or in sections.
7. Review the results in the output grid.

**Note:** The project uses MySQL syntax. MySQL does not directly support `full outer join`, so the equivalent result is obtained using `union`.

---

## Learning Outcomes

Through this project, I gained practical experience in:

- Working with relational databases.
- Understanding different types of joins.
- Writing nested queries and subqueries.
- Manipulating date and string values.
- Using window functions for analytical calculations.
- Applying conditional logic through CASE expressions.
- Transforming structured data into meaningful information.

---

## Project Information

| Detail | Information |
|:---|:---|
| Project Name | Data Transformer |
| Domain | Database Management & Data Analysis |
| Database | MySQL |
| Query Count | 17 |
| Project Type | Practical SQL Project |
| Status | Completed |

---

<p align="center">
  <strong>DATA TRANSFORMER</strong><br>
  <sub>Explore. Transform. Analyze.</sub>
</p>
