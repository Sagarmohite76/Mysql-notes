# MySQL Complete Notes

---

## Table of Contents

1. [Introduction to MySQL](#1-introduction-to-mysql)
2. [Data Types in SQL](#2-data-types-in-sql)
3. [DDL – Data Definition Language](#3-ddl--data-definition-language)
4. [DML – Data Manipulation Language](#4-dml--data-manipulation-language)
5. [DQL – Data Query Language (SELECT)](#5-dql--data-query-language-select)
6. [Aggregate Functions](#6-aggregate-functions)
7. [Joins](#7-joins)

---

# 1. Introduction to MySQL

## What is a Database?
A **database** is a collection of data organized in a structured way for easy access, management, and retrieval.

---

## Types of Databases

### 1. Relational Database (RDBMS)
A **Relational Database Management System (RDBMS)** is software used to store, manage, and retrieve data in a structured format using **tables**.

**Example:** MySQL

### 2. NoSQL Database
A **NoSQL database** is designed to store and manage data without using traditional table structures.

---

## What is SQL?
**SQL (Structured Query Language)** is a standard language used to communicate with databases.

---

## What is MySQL?
**MySQL** is a popular **open-source RDBMS** used to manage databases using SQL.

### Key Features
- Relational (table-based)
- Uses SQL queries
- Fast & reliable
- Supports large databases

---

## What is a Query?
A **query** is a request made to a database.

---

## Types of SQL Commands

| Category | Full Form                    | Commands                              |
|----------|------------------------------|---------------------------------------|
| DDL      | Data Definition Language     | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` |
| DML      | Data Manipulation Language   | `INSERT`, `UPDATE`, `DELETE`          |
| DQL      | Data Query Language          | `SELECT`                              |
| DCL      | Data Control Language        | `GRANT`, `REVOKE`                     |
| TCL      | Transaction Control Language | `COMMIT`, `ROLLBACK`, `SAVEPOINT`     |

---

# 2. Data Types in SQL

## What are Data Types?
Data types in SQL define what kind of data can be stored in a column.

---

## 1. Numeric Data Types

| Data Type | Description          |
|-----------|----------------------|
| `INT`     | Whole numbers        |
| `FLOAT`   | Decimal numbers      |
| `DOUBLE`  | Large decimal values |

---

## 2. String (Text) Data Types

| Data Type    | Description          |
|--------------|----------------------|
| `CHAR(n)`    | Fixed-length text    |
| `VARCHAR(n)` | Variable-length text |
| `TEXT`       | Large text           |

---

## 3. Date & Time Data Types

| Data Type  | Example               |
|------------|-----------------------|
| `DATE`     | `2026-03-23`          |
| `TIME`     | `14:30:00`            |
| `DATETIME` | `2026-03-23 14:30:00` |

---

## 4. Boolean Data Type

| Data Type | Values               |
|-----------|----------------------|
| `BOOLEAN` | TRUE / FALSE (1 / 0) |

---

## 5. Other Important Data Types

| Data Type | Use                         |
|-----------|-----------------------------|
| `BLOB`    | Binary data (images, files) |
| `ENUM`    | Predefined values           |
| `JSON`    | Store JSON data             |

---

# 3. DDL – Data Definition Language

## What is DDL?
DDL (Data Definition Language) is used to define and manage the **structure** of a database.

### Commands: `CREATE`, `DROP`, `ALTER`, `TRUNCATE`

---

## Database Commands

```sql
-- Show all databases
SHOW DATABASES;

-- Create a new database
CREATE DATABASE Database_Name;

-- Delete an existing database
DROP DATABASE Database_Name;
```

---

## CREATE TABLE

```sql
CREATE TABLE table_name (
  column1 datatype,
  column2 datatype,
  ...
);
```

---

## DROP TABLE

```sql
DROP TABLE table_name;
```

Permanently deletes the table and all its data.

---

## TRUNCATE TABLE

### What is TRUNCATE?
**`TRUNCATE`** removes all records from a table while keeping its **structure intact**.

```sql
TRUNCATE TABLE table_name;
```

> **Difference:** `DROP` removes the table entirely; `TRUNCATE` removes only the data.

---

## ALTER TABLE

### What is ALTER?
**`ALTER TABLE`** is used to **modify the structure** of an existing table.

```sql
ALTER TABLE table_name
operation;
```

### Operations

#### 1. Add Column
```sql
ALTER TABLE table_name
ADD column_name datatype;
```

#### 2. Drop Column
```sql
ALTER TABLE table_name
DROP COLUMN column_name;
```

#### 3. Modify Column (Change Datatype)
```sql
ALTER TABLE table_name
MODIFY column_name new_datatype;
```

#### 4. Rename Column
```sql
ALTER TABLE table_name
RENAME COLUMN old_name TO new_name;
```

#### 5. Rename Table
```sql
ALTER TABLE old_table_name
RENAME TO new_table_name;
```

### ALTER Summary

| Operation       | Purpose            |
|-----------------|--------------------|
| `ADD`           | Add new column     |
| `DROP COLUMN`   | Remove column      |
| `MODIFY`        | Change datatype    |
| `RENAME COLUMN` | Change column name |
| `RENAME TO`     | Rename table       |

---

# 4. DML – Data Manipulation Language

## What is DML?
DML is used to **insert, update, and delete** data in tables.

### Commands: `INSERT`, `UPDATE`, `DELETE`

---

## INSERT

```sql
INSERT INTO table_name (column1, column2)
VALUES (value1, value2);
```

---

## UPDATE

### What is UPDATE?
The **`UPDATE`** statement is used to modify existing records in a table.

```sql
UPDATE table_name
SET column1 = value1,
    column2 = value2
WHERE condition;
```

### Explanation
- **`UPDATE`** → Specifies the table to modify
- **`SET`** → Defines which columns to change and their new values
- **`WHERE`** → Filters which rows should be updated

---

## DELETE

### What is DELETE?
The **`DELETE`** statement is used to remove records (rows) from a table.

```sql
DELETE FROM table_name
WHERE condition;
```

### Explanation
- **`DELETE FROM`** → Specifies the table from which data will be removed
- **`WHERE`** → Filters which rows should be deleted

> ⚠️ Always use `WHERE` with `DELETE` and `UPDATE` to avoid modifying all rows accidentally.

---

# 5. DQL – Data Query Language (SELECT)

## What is SELECT?
The **`SELECT`** statement is used to **retrieve data from a table**.

```sql
SELECT column1, column2
FROM table_name;
```

### Select All Columns
```sql
SELECT * FROM table_name;
```

---

## A. WHERE Clause

### What is WHERE?
The **`WHERE`** clause is used to **filter records** based on a condition.

```sql
SELECT column_name
FROM table_name
WHERE condition;
```

---

### Types of Conditions

#### 1. Comparison Conditions

```sql
SELECT * FROM students
WHERE age > 18;
```

| Operator | Meaning               |
|----------|-----------------------|
| `=`      | Equal                 |
| `>`      | Greater than          |
| `<`      | Less than             |
| `>=`     | Greater than or equal |
| `<=`     | Less than or equal    |
| `!=`     | Not equal             |

---

#### 2. Logical Conditions

```sql
-- AND (both must be true)
SELECT * FROM students WHERE age > 18 AND city = 'Pune';

-- OR (any one true)
SELECT * FROM students WHERE city = 'Pune' OR city = 'Mumbai';

-- NOT (reverse condition)
SELECT * FROM students WHERE NOT age = 20;
```

| Operator | Meaning                        |
|----------|--------------------------------|
| `AND`    | All conditions must be true    |
| `OR`     | At least one condition is true |
| `NOT`    | Reverses the condition         |

---

#### 3. Range Condition (BETWEEN)

```sql
SELECT * FROM students
WHERE age BETWEEN 18 AND 25;
```

| Operator  | Meaning                               |
|-----------|---------------------------------------|
| `BETWEEN` | Value lies within a range (inclusive) |

---

#### 4. List Condition (IN)

```sql
SELECT * FROM students
WHERE city IN ('Pune', 'Mumbai', 'Delhi');
```

| Operator | Meaning                               |
|----------|---------------------------------------|
| `IN`     | Matches any value in the list         |
| `NOT IN` | Excludes any value in the list        |

---

#### 5. Pattern Matching (LIKE)

```sql
SELECT * FROM users WHERE name LIKE 'A%';    -- Starts with 'A'
SELECT * FROM users WHERE name LIKE '%n';    -- Ends with 'n'
SELECT * FROM users WHERE name LIKE '%ar%';  -- Contains 'ar'
SELECT * FROM users WHERE name LIKE '_____'; -- Exactly 5 characters
SELECT * FROM users WHERE name LIKE '_a%';   -- Second letter is 'a'
```

| Symbol | Meaning                  |
|--------|--------------------------|
| `%`    | Any number of characters |
| `_`    | Exactly one character    |

| Task               | Query                   |
|--------------------|-------------------------|
| Starts with A      | `LIKE 'A%'`             |
| Ends with n        | `LIKE '%n'`             |
| Starts A, ends n   | `LIKE 'A%n'`            |
| Contains ar        | `LIKE '%ar%'`           |
| Exact length = n   | `CHAR_LENGTH(name) = n` |
| Length > n         | `CHAR_LENGTH(name) > n` |

| Function        | Meaning                          |
|-----------------|----------------------------------|
| `LENGTH()`      | Returns length in **bytes**      |
| `CHAR_LENGTH()` | Returns length in **characters** |

---

#### 6. NULL Condition

```sql
SELECT * FROM students WHERE email IS NULL;
```

| Operator       | Meaning           |
|----------------|-------------------|
| `IS NULL`      | Value is NULL     |
| `IS NOT NULL`  | Value is not NULL |

---

## B. LIMIT Clause

### What is LIMIT?
The **`LIMIT`** clause restricts the number of rows returned in a query.

```sql
SELECT column_name
FROM table_name
LIMIT number;
```

### LIMIT with OFFSET

```sql
-- Skips n rows, then returns 'number' rows
SELECT column_name
FROM table_name
LIMIT number OFFSET skip_rows;

-- Shortcut syntax
SELECT column_name
FROM table_name
LIMIT skip_rows, number;
```

---

## C. ORDER BY Clause

### What is ORDER BY?
The **`ORDER BY`** clause sorts the result set of a query.

```sql
SELECT column_name
FROM table_name
ORDER BY column_name [ASC | DESC];
```

| Keyword | Meaning                                       |
|---------|-----------------------------------------------|
| `ASC`   | Ascending order (small → large, A → Z) — default |
| `DESC`  | Descending order (large → small, Z → A)       |

---

## D. Alias (AS)

### What is an Alias?
An alias is a **temporary name** given to a column or table in a query. It does not change the actual name in the database.

```sql
SELECT column_name AS alias_name
FROM table_name;
```

- **Column alias** → Rename a column in output
- **Table alias** → Shorten table names (useful in joins)

---

## E. GROUP BY Clause

### What is GROUP BY?
**`GROUP BY`** groups rows that have the same values in specified columns and allows aggregate functions to be applied per group.

```sql
SELECT column_name, AGG_FUNCTION(column)
FROM table_name
GROUP BY column_name;
```

### Key Point
Every column in `SELECT` must either be in `GROUP BY` or inside an aggregate function.

---

## F. HAVING Clause

### What is HAVING?
**`HAVING`** filters grouped data **after aggregation**.

```sql
SELECT column_name, AGG_FUNCTION(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

> **Simple Idea:** `WHERE` filters rows (before grouping); `HAVING` filters groups (after grouping).

### Key Points
- `HAVING` is used **after `GROUP BY`**
- Can use aggregate functions (`COUNT()`, `SUM()`, `AVG()`, etc.)
- `WHERE` **cannot** use aggregate functions
- You can use `WHERE` + `HAVING` together

### Common Mistakes
- Using aggregate functions inside `WHERE`
- Using alias instead of the actual function in `HAVING`

---

## SQL Clauses – Summary Table

| Clause     | Purpose                         | Works On        | Position in Query | Key Use Case                     |
|------------|---------------------------------|-----------------|-------------------|----------------------------------|
| `SELECT`   | Retrieve data from table        | Columns         | 1st (written)     | Choose columns to display        |
| `FROM`     | Specify table                   | Table           | 2nd               | Source of data                   |
| `WHERE`    | Filter rows                     | Individual rows | Before GROUP BY   | Conditions (no aggregates)       |
| `GROUP BY` | Group similar rows              | Groups          | After WHERE       | Use with aggregate functions     |
| `HAVING`   | Filter grouped data             | Groups          | After GROUP BY    | Conditions on aggregates         |
| `ORDER BY` | Sort result                     | Final output    | Last              | Ascending / Descending sorting   |
| `LIMIT`    | Restrict number of rows         | Final output    | Last              | Pagination / top records         |
| `ALIAS`    | Rename column/table temporarily | Output          | In SELECT         | Improve readability              |

---

## Condition Types – Summary

| Type       | Operators / Keywords   | Example                        |
|------------|------------------------|--------------------------------|
| Comparison | `=, >, <, >=, <=, !=`  | `age > 18`                     |
| Logical    | `AND, OR, NOT`         | `age > 18 AND city='Pune'`     |
| Range      | `BETWEEN`              | `age BETWEEN 18 AND 25`        |
| List       | `IN, NOT IN`           | `city IN ('Pune','Mumbai')`    |
| Pattern    | `LIKE, %, _`           | `name LIKE 'A%'`               |
| NULL Check | `IS NULL, IS NOT NULL` | `email IS NULL`                |

---

## SQL Execution Order

```
1. FROM
2. WHERE
3. GROUP BY
4. HAVING
5. SELECT
6. ORDER BY
7. LIMIT
```

---

# 6. Aggregate Functions

## What are Aggregate Functions?
Functions that perform calculations on **multiple rows** and return a **single value**.

```sql
SELECT AGG_FUNCTION(column_name)
FROM table_name;
```

| Function  | Description                                    | Example                              |
|-----------|------------------------------------------------|--------------------------------------|
| `COUNT()` | Counts rows (or non-NULL values in a column)   | `SELECT COUNT(*) FROM employees;`    |
| `SUM()`   | Adds up all values in a numeric column         | `SELECT SUM(salary) FROM employees;` |
| `AVG()`   | Calculates the average of a numeric column     | `SELECT AVG(salary) FROM employees;` |
| `MIN()`   | Finds the smallest value in a column           | `SELECT MIN(salary) FROM employees;` |
| `MAX()`   | Finds the largest value in a column            | `SELECT MAX(salary) FROM employees;` |

---

# 7. Joins

## What is a JOIN?
A **JOIN** is used to combine data from multiple tables based on a related column.

---

## 1. INNER JOIN
Returns **only matching rows** from both tables.

```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

---

## 2. LEFT JOIN
Returns **ALL records from the left table** and matching records from the right table. Non-matching right rows return `NULL`.

```sql
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;
```

---

## 3. RIGHT JOIN
Returns **ALL records from the right table** and matching records from the left table. Non-matching left rows return `NULL`.

```sql
SELECT columns
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```

---

## 4. FULL JOIN (via UNION)
Returns **ALL records from both tables**. Non-matching rows on either side return `NULL`.

```sql
SELECT columns FROM table1
LEFT JOIN table2 ON table1.column = table2.column

UNION

SELECT columns FROM table1
RIGHT JOIN table2 ON table1.column = table2.column;
```

---

## 5. CROSS JOIN
Returns the **Cartesian product** — all possible combinations of rows from both tables.

```sql
SELECT columns
FROM table1
CROSS JOIN table2;
```

---

## 6. SELF JOIN
Joins a **table with itself** using aliases.

```sql
SELECT A.column, B.column
FROM table A, table B
WHERE A.common = B.common;
```

---

## Joins – Summary Table

| Join Type          | Description                              | Returns          | Missing Values     | Syntax                             |
|--------------------|------------------------------------------|------------------|--------------------|------------------------------------|
| **INNER JOIN**     | Only matching rows from both tables      | Common data      | Excluded           | `FROM A INNER JOIN B ON condition` |
| **LEFT JOIN**      | All rows from left + matching from right | Left + match     | NULL (right side)  | `FROM A LEFT JOIN B ON condition`  |
| **RIGHT JOIN**     | All rows from right + matching from left | Right + match    | NULL (left side)   | `FROM A RIGHT JOIN B ON condition` |
| **FULL JOIN**      | All rows from both tables                | Everything       | NULL (both sides)  | `LEFT JOIN + RIGHT JOIN + UNION`   |
| **CROSS JOIN**     | All combinations (Cartesian product)     | A × B rows       | No NULL logic      | `FROM A CROSS JOIN B`              |
| **SELF JOIN**      | Table joined with itself                 | Depends          | Depends            | `FROM A alias1 JOIN A alias2`      |