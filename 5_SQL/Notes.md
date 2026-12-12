# GCI — SQL and Database
## Practical Study Notes | Matsuo-Iwasawa Lab, University of Tokyo

> Follow the lecture's themes, with supplemental practical explanations and examples. These notes are a learning reference, not a transcription of the slides.

## 1. Database's role in data science

A data science workflow often includes understanding the business problem, collecting and understanding data, preprocessing, exploration/reporting, model building/evaluation, and deployment/operation. SQL and databases support collection, storage, integration, preprocessing, aggregation, and exploration.

### Data → Information → Knowledge → Wisdom
- **Data:** raw observations.
- **Information:** organized and contextualized data.
- **Knowledge:** patterns and understanding derived from information.
- **Wisdom:** applying that understanding to decisions.

Data must be collected from the world, organized, processed, and interpreted before it can support decisions.

## 2. What is a database?

A database is an organized collection of data that can be stored, retrieved, modified, and managed.

Lecture examples: financial services (ATM transactions, stock/forex), retail POS purchases, e-commerce purchases, and reservation systems.

### Why databases?
- **Consistency:** constraints and coordinated updates help keep data valid.
- **Durability:** data persistence and backup/recovery practices.
- **Concurrency:** multiple users can access data while operations are coordinated.
- **Data independence:** applications can be separated to some degree from storage details.
- **Security:** permissions and encryption can help protect data.

These benefits depend on implementation and configuration; a database alone does not guarantee security or backups.

### Database design
Design structures and processing strategies according to requirements. Consider table structure, keys, relationships, constraints, duplication, query patterns, infrastructure, and domain knowledge. Related terms: data modeling, ER diagrams, normalization, architecture, ETL.

## 3. Database types and DBMS

| Model | Organization |
|---|---|
| Relational | Tables connected through keys |
| Hierarchical | Tree-like parent-child relationships |
| Network | Interconnected records |
| Object-oriented | Data represented as objects |
| NoSQL | Non-relational approaches including document, key-value, graph, and other models |

**DBMS (Database Management System)** is software for creating, managing, querying, and administering databases.

Examples of relational DBMSs: PostgreSQL, MySQL, SQLite, SQL Server, Oracle. Non-relational examples include MongoDB, Redis, Cassandra, and Neo4j.

- **Database:** stored data.
- **DBMS:** software managing the data.
- **SQL:** language used to interact with relational DBMSs.

## 4. Relational databases

A relational database organizes information into tables.

| Term | Meaning |
|---|---|
| Table | Collection of records |
| Row / record | Individual entry |
| Column / field | Attribute |
| Primary key (PK) | Unique identifier for a row |
| Foreign key (FK) | References a key in another table |
| Relationship | Connection between tables |

Example `customers`:

| customer_id | name | city |
|---:|---|---|
| 1 | Bob | Tokyo |
| 2 | Alice | Osaka |
| 3 | Akiko | Kyoto |

Example `purchases`:

| purchase_id | customer_id | item | price |
|---:|---:|---|---:|
| 101 | 1 | Notebook | 108 |
| 102 | 1 | Computer | 60000 |
| 103 | 2 | Bag | 4000 |

`customers.customer_id` uniquely identifies a customer; `purchases.customer_id` associates purchases with customers.

### Keys and referential integrity
- A primary key must uniquely identify rows and cannot be NULL.
- A foreign key connects a row to a referenced record.
- Referential integrity helps prevent invalid references, subject to constraints/configuration.

```sql
CREATE TABLE customers (
    customer_id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    city TEXT
);

CREATE TABLE purchases (
    purchase_id INTEGER PRIMARY KEY,
    customer_id INTEGER NOT NULL,
    item TEXT NOT NULL,
    price NUMERIC NOT NULL,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);
```

## 5. SQL: Structured Query Language

SQL manages and queries relational data. It supports retrieval, insertion, modification, deletion, definition of structures, and other database operations. Processing/filtering/aggregating in the database can reduce data transfer; relative performance depends on the operation and environment.

| Category | Purpose | Examples |
|---|---|---|
| DDL | Define structures | `CREATE`, `ALTER`, `DROP` |
| DML | Modify data | `INSERT`, `UPDATE`, `DELETE` |
| DQL | Query data | `SELECT` |
| DCL | Permissions | `GRANT`, `REVOKE` |
| TCL | Transactions | `COMMIT`, `ROLLBACK` |

## 6. Creating tables — CREATE

```sql
CREATE TABLE customers (
    customer_id INTEGER PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    city VARCHAR(100),
    birth_year INTEGER
);
```

### Common types (dialect-dependent)
| Type | Purpose |
|---|---|
| `INTEGER` | Whole numbers |
| `DECIMAL(p,s)` / `NUMERIC(p,s)` | Exact decimals |
| `REAL` / `FLOAT` | Approximate floating point |
| `VARCHAR(n)` | Variable-length text |
| `TEXT` | Text |
| `DATE` | Date |
| `TIMESTAMP` / `DATETIME` | Date-time |
| `BOOLEAN` | True/false |

For monetary values, consider exact decimal types or integer minor units (such as cents); binary floating point can introduce rounding.

### Constraints
```sql
CREATE TABLE users (
    user_id INTEGER PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    age INTEGER CHECK (age >= 0),
    active BOOLEAN DEFAULT TRUE
);
```
`PRIMARY KEY`, `NOT NULL`, `UNIQUE`, `CHECK`, and `DEFAULT` constrain or define values. Behavior can vary by engine.

## 7. SELECT — reading data

```sql
SELECT name, city
FROM customers;
```

```sql
SELECT *
FROM customers;
```

Prefer explicitly naming needed columns over `SELECT *` in many production queries.

### Aliases and unique values
```sql
SELECT name AS customer_name
FROM customers;

SELECT DISTINCT city
FROM customers;
```

## 8. WHERE — filtering rows

```sql
SELECT *
FROM purchases
WHERE price > 1000;
```

| Operator | Meaning |
|---|---|
| `=` | Equal |
| `<>` / `!=` | Not equal (support varies) |
| `>` / `<` | Greater / less |
| `>=` / `<=` | Greater/less or equal |

Logical operators: `AND`, `OR`, `NOT`. Use parentheses for clarity.
```sql
SELECT *
FROM purchases
WHERE price >= 1000 AND item = 'Computer';

SELECT *
FROM customers
WHERE city = 'Tokyo' OR city = 'Osaka';

SELECT *
FROM customers
WHERE city IN ('Tokyo', 'Osaka', 'Kyoto');

SELECT *
FROM purchases
WHERE price BETWEEN 1000 AND 10000;

SELECT *
FROM customers
WHERE name LIKE 'A%';
```

`LIKE` patterns: `'A%'` starts with A, `'%a'` ends with a, `'%an%'` contains an. Case sensitivity varies.

### NULL
NULL means missing/unknown—not zero or an empty string. Use:
```sql
WHERE city IS NULL;
WHERE city IS NOT NULL;
```
Comparisons involving NULL can produce UNKNOWN (SQL's three-valued logic).

## 9. Sorting and limiting

```sql
SELECT *
FROM purchases
ORDER BY price DESC
LIMIT 5;
```
`ASC` is ascending (usually default), `DESC` descending. Sort by multiple columns with comma-separated expressions. `LIMIT` is common in PostgreSQL, SQLite, and MySQL; other systems may use different syntax.

## 10. Aggregation

| Function | Purpose |
|---|---|
| `COUNT()` | Count rows/non-NULL values |
| `SUM()` | Sum |
| `AVG()` | Average |
| `MIN()` | Minimum |
| `MAX()` | Maximum |

```sql
SELECT COUNT(*) AS purchase_count FROM purchases;
SELECT SUM(price) AS total_spending FROM purchases;
SELECT AVG(price) AS average_price FROM purchases;
```
`COUNT(*)` counts rows; `COUNT(column)` counts non-NULL values in that column.

### GROUP BY
```sql
SELECT
    customer_id,
    COUNT(*) AS purchase_count,
    SUM(price) AS total_spending
FROM purchases
GROUP BY customer_id;
```
Produces one result per group.

### HAVING
```sql
SELECT customer_id, SUM(price) AS total_spending
FROM purchases
GROUP BY customer_id
HAVING SUM(price) > 10000;
```

`WHERE` filters rows before grouping; `HAVING` filters groups after aggregation.

## 11. JOIN

Joins combine records across related tables.

### INNER JOIN
Only rows matching the join condition:
```sql
SELECT customers.name, purchases.item, purchases.price
FROM customers
INNER JOIN purchases
    ON customers.customer_id = purchases.customer_id;
```

### LEFT JOIN
All rows from the left table, with matching right-side values where available; unmatched right-side values are NULL.
```sql
SELECT customers.name, purchases.item
FROM customers
LEFT JOIN purchases
    ON customers.customer_id = purchases.customer_id;
```
Useful for finding customers with no purchases, for example (filter for NULL on the joined key).

| Join | Result |
|---|---|
| `INNER JOIN` | Matching rows only |
| `LEFT JOIN` | All left rows plus matches |
| `RIGHT JOIN` | All right rows plus matches (not all engines support it) |
| `FULL OUTER JOIN` | All rows from both sides (not all engines support it) |
| `CROSS JOIN` | Cartesian product |

Multiple joins:
```sql
SELECT c.name, p.item, cat.category_name
FROM customers AS c
JOIN purchases AS p ON c.customer_id = p.customer_id
JOIN categories AS cat ON p.category_id = cat.category_id;
```

**Pitfall: row multiplication.** One-to-many joins produce multiple rows for a parent. Check relationship cardinality before aggregating or you may inflate totals.

## 12. CASE — conditional logic

```sql
SELECT item, price,
    CASE
        WHEN price >= 50000 THEN 'Expensive'
        WHEN price >= 1000 THEN 'Medium'
        ELSE 'Low'
    END AS price_category
FROM purchases;
```

Useful for categories, conditional metrics, and simple rule-based logic:
```sql
SELECT
    SUM(CASE WHEN price >= 1000 THEN 1 ELSE 0 END) AS high_value_count,
    SUM(CASE WHEN price < 1000 THEN 1 ELSE 0 END) AS low_value_count
FROM purchases;
```

## 13. Modifying data

### INSERT
```sql
INSERT INTO customers (customer_id, name, city, birth_year)
VALUES (4, 'Charlie', 'Nagoya', 1995);

INSERT INTO customers (customer_id, name, city, birth_year)
VALUES
    (5, 'Diana', 'Tokyo', 1998),
    (6, 'Ethan', 'Osaka', 1992);
```

### UPDATE
```sql
UPDATE customers
SET city = 'Fukuoka'
WHERE customer_id = 4;
```

### DELETE
```sql
DELETE FROM customers
WHERE customer_id = 4;
```

**Safeguard:** Always inspect affected rows first. UPDATE or DELETE without a WHERE clause can affect the entire table.

### ALTER TABLE
```sql
ALTER TABLE customers
ADD COLUMN email VARCHAR(255);
```
Changing, renaming, or dropping columns differs among DBMSs.

## 14. Views

A view is a saved query presented as a virtual table. A normal view often stores a query definition rather than a separate result copy; materialized views are distinct.

```sql
CREATE VIEW customer_purchase_summary AS
SELECT customer_id, COUNT(*) AS purchase_count, SUM(price) AS total_spending
FROM purchases
GROUP BY customer_id;

SELECT * FROM customer_purchase_summary;
DROP VIEW customer_purchase_summary;
```
Views can simplify repeated queries and support abstraction or access restriction (depending on DBMS and permissions).

## 15. ETL — Extract, Transform, Load

1. **Extract:** collect from files, APIs, databases, or other sources.
2. **Transform:** clean, parse, validate, standardize, reshape, or aggregate.
3. **Load:** store in a destination such as a relational database or warehouse.

Example for messy financial records: extract records, parse encoded fields, normalize timestamps, validate IDs and numeric values, handle invalid/missing records, and load structured rows.

ETL helps prepare data for analysis and machine learning and can improve consistency and quality.

**ETL vs ELT:** ETL transforms before loading; ELT loads first, then transforms within the destination platform. Both are used in modern data systems.

## 16. SQL in data science

SQL can extract relevant data, join tables, aggregate, investigate quality, and create analytical datasets. Python/pandas complements it with visualization, flexible analysis, custom logic, and ML workflows.

```text
Sources → Database / Warehouse
        → SQL (filter, join, aggregate)
        → Python (pandas, NumPy, visualization)
        → ML (e.g., scikit-learn)
        → Evaluation / Reporting / Deployment
```

| SQL | Python / pandas |
|---|---|
| Query/transform inside database | Flexible analysis and programming |
| Filtering, joins, aggregation | Visualization, custom logic, modeling |
| Can reduce data transfer | Often works with data loaded into a Python environment |

Often it is sensible to filter/aggregate in the database and transfer only needed data—depending on the task.

## 17. Legacy systems and data strategy

Legacy systems can be difficult to connect to newer systems and may have complex schemas, maintenance costs, and integration expenses. The lecture stresses integrating attribute, behavioral, and other data strategically: raw data is not automatically valuable.

## 18. Query structure and logical processing

Written structure:
```sql
SELECT column_a, COUNT(*)
FROM table_name
WHERE condition
GROUP BY column_a
HAVING COUNT(*) > 1
ORDER BY column_a
LIMIT 10;
```

Conceptual logical processing order:
1. `FROM` / `JOIN`
2. `WHERE`
3. `GROUP BY`
4. `HAVING`
5. `SELECT`
6. `ORDER BY`
7. `LIMIT`

This helps explain why aggregate results are not normally filtered in WHERE.

## 19. Mistakes and safeguards

- Missing WHERE in UPDATE/DELETE: inspect target rows with SELECT first.
- `= NULL`: use `IS NULL`.
- Grouping incorrectly: selected expressions must follow grouping/aggregation rules.
- Confusing WHERE with HAVING: row filters vs group filters.
- Joining on the wrong key: validate relationships and cardinality.
- Inflated totals after joins: check one-to-many/many-to-many relationships.
- Using `SELECT *` unnecessarily: explicitly select columns.
- Assuming SQL dialects are identical: syntax/features vary.
- Treating NULL as zero: they are different.
- Ignoring data types: conversions can change results.

Safe workflow:
```sql
SELECT *
FROM customers
WHERE customer_id = 4; -- inspect

UPDATE customers
SET city = 'Fukuoka'
WHERE customer_id = 4;

SELECT *
FROM customers
WHERE customer_id = 4; -- verify
```
In production, use transactions, backups, least-privilege permissions, and testing.

## 20. Exercises

Use the example `customers` and `purchases` tables above.

### Beginner
1. Retrieve all customers.
2. Retrieve only names and cities.
3. Find customers from Tokyo.
4. Find purchases over 1,000.
5. Sort purchases descending by price.
6. Retrieve the five most expensive purchases.
7. Find customers whose city is NULL.
8. Find items whose name contains `o`.

### Intermediate
9. Count purchases.
10. Calculate total purchase value.
11. Calculate average purchase price.
12. Calculate each customer's purchase count.
13. Calculate each customer's total spending.
14. Find customers spending over 10,000.
15. Join customers and purchases to show purchase details and customer names.
16. LEFT JOIN to include customers without purchases.
17. Categorize purchases with CASE.
18. Count purchases per item.

### Database operations
19. Create a categories table with a primary key and category name.
20. Insert several categories.
21. Add a column using ALTER TABLE.
22. Update a test customer's city.
23. Delete a test record safely.
24. Create a view of customer purchase totals.

### Data science applications
25. Produce a customer-level dataset with count, total, and average spending.
26. Group purchases by item and calculate revenue.
27. Identify customers without purchases.
28. Explain which processing you'd do in SQL and which in pandas for a large dataset.

## 21. Quick reference

| Task | Syntax |
|---|---|
| Read | `SELECT columns FROM table;` |
| Filter | `WHERE condition` |
| Sort | `ORDER BY column ASC/DESC` |
| Limit | `LIMIT n` |
| Unique | `SELECT DISTINCT column` |
| Values list | `WHERE column IN (...)` |
| Range | `BETWEEN a AND b` |
| Pattern | `LIKE 'pattern'` |
| Missing | `IS NULL` |
| Count / sum / avg | `COUNT()` / `SUM()` / `AVG()` |
| Group | `GROUP BY column` |
| Filter groups | `HAVING condition` |
| Inner join | `JOIN table2 ON condition` |
| Left join | `LEFT JOIN table2 ON condition` |
| Conditional | `CASE WHEN ... THEN ... ELSE ... END` |
| Create | `CREATE TABLE ...` |
| Insert | `INSERT INTO ...` |
| Update | `UPDATE ... SET ... WHERE ...` |
| Delete | `DELETE FROM ... WHERE ...` |
| Alter | `ALTER TABLE ...` |
| View | `CREATE VIEW ... AS SELECT ...` |

## 22. Lecture summary and retention targets

The lecture's core points:
- Databases manage data efficiently and centrally.
- Relational databases use tables connected by keys.
- SQL supports large-scale retrieval and processing.
- Data can be stored and prepared for analysis using SQL or Python.
- ETL prepares data and helps maintain quality and consistency.
- Data integration and strategy are essential to extracting value.

**Retain and practice:** tables/records/columns, primary and foreign keys, SELECT, WHERE, ORDER BY, aggregation, GROUP BY, HAVING, INNER/LEFT JOIN, CASE, CREATE, INSERT, UPDATE, DELETE, ALTER, views, ETL, and SQL's role in data science.
