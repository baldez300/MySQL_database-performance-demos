# Database Indexing Performance Demo

This first demo (**01-indexing**) demonstrates **how database indexes dramatically improve query performance** using a realistic MySQL/MariaDB dataset. The demo is designed for developers building slow-loading `websites` or `applications` and shows, step by step, how proper indexing can make queries **up to 100× faster**.

---

## 🎯 What This Demo Shows

Today we're diving into database indexing one of the most POWERFUL optimization techniques in database management.
By the end of this demo, you will understand:

* What database indexes are and **why they matter**
* How to **identify slow queries**
* How to **create effective indexes**
* How indexes affect **JOIN performance**
* Real, measurable performance improvements using actual data

The demo uses **MySQL/MariaDB** with a dataset containing **thousands of employees** & **phone call records**.
And the best part? You can follow along, I've added the SQL files in the `repo` so you can try this yourself!

---

## 🚀 Introduction

> "Have you ever wondered why some database queries take FOREVER while others are lightning fast? This demo shows the ONE technique that can make your queries 100 times faster and it’s simpler than you think."

### **Database Indexing: From Slow 🐢 →  SUPER FAST 🚀** 

---

## 1️⃣ Database Setup — Starting from Scratch

### Step 1: Verify Existing Databases

- Go to your **Terminal** and connect to MySQL/MariaDB Or use a **GUI** tool like: (**MySQL Workbench**, **DBeaver** or **phpMyAdmin**).
- In this example demo, we use the **Terminal**:

```bash
mysql -u your_username  -p
```
- Replace `your_username ` with your actual database username and provide your **password** when prompted.
- Then check existing databases:

```sql
SHOW DATABASES;
```
You should see a list of databases, if `bigcompany` exists, we will remove it in the next step.

### Step 2: Clean Slate

Remove the database if it already exists so we start with zero data and zero custom indexes.

```sql
-- ⚠️ Warning: This permanently deletes all data in `bigcompany` database if it exists.

DROP DATABASE IF EXISTS bigcompany;
SHOW DATABASES;
```

`bigcompany` database should no longer appear in the list now.

---

### Step 3: Create and Populate the Database

> ⚠️ Note: The `big.sql` dataset is intentionally excluded from Git due to size: (File data/big.sql is 329.57 MB; this exceeds GitHub's file size limit of 100.00 MB)
- Download `data/big.sql` link: [GitHub Release](https://github.com/baldez300/MySQL_database-performance-demos/releases)

- Go to your terminal where the `big.sql` file is located, outside of **MySQL/MariaDB**.

- Run the provided `big.sql` script:

```bash
mysql -u your_username  -p < big.sql
```
- Replace `your_username ` with your actual database username and provide your **password** when prompted.

**What this script does:**

* Creates the `bigcompany` database
* Creates tables:

  * `car`
  * `department`
  * `employee`
  * `phonecall`
  * `postalarea`
* Inserts thousands of rows of sample data that simulates a real-world company database
* Creates **only primary keys and foreign keys**
* ❌ No performance indexes yet (we add those manually)

---

### Step 4: Verify Structure and Data

We will now inspect the database structure and data counts to establish our baseline.

```sql
SHOW DATABASES;

USE bigcompany;

SHOW TABLES;

DESCRIBE employee;
DESCRIBE phonecall;
DESCRIBE car;
DESCRIBE department;
DESCRIBE postalarea;

SELECT COUNT(*) AS total_employees FROM employee;
SELECT COUNT(*) AS total_calls FROM phonecall;
SELECT COUNT(*) AS total_cars FROM car;
SELECT COUNT(*) AS total_departments FROM department;
SELECT COUNT(*) AS total_postalareas FROM postalarea;

SHOW INDEX FROM employee;
SHOW INDEX FROM phonecall;
SHOW INDEX FROM car;
SHOW INDEX FROM department;
SHOW INDEX FROM postalarea;
```

✅ At this point, the database is **unoptimized**, this is our baseline.

---

## 2️⃣ The Problem — Slow Queries

### Example 1: Searching by Last Name

```sql
-- Retrieve the first name and salary of employees with the last name 'Virtanen'.

SELECT FirstName, Salary
FROM employee
WHERE LastName = 'Virtanen';
```

⏱ **Slow execution time**

**Why?**

* MySQL performs a **FULL TABLE SCAN**
* Every row in `employee` is checked

📖 Analogy: Searching a phone number by reading the entire phone book page by page.

---

## 3️⃣ Understanding Indexes

A **database index** works like a book index:

* Without index → read every page
* With index → jump directly to the page

### Key Characteristics

* Stored as a separate, sorted data structure (typically a **B-Tree** an indexing structure), optimized for fast lookups
* Converts **O(n)** linear searches into **O(log n)** indexed lookups
* Trade-offs:

  * Uses additional storage
  * Slightly slower `INSERT` / `UPDATE` / `DELETE` operations

✅ For read-heavy systems, indexes are absolutely worth it.

---

## 4️⃣ Hands-On Demo — Employee Search

### Check Existing Indexes

```sql
SHOW INDEX FROM employee;
```

As expected, we only have indexes on the primary key and foreign keys. No index on LastName.

### Create Index on LastName

```sql
CREATE INDEX idx_last_name ON employee(LastName);
```

### Run the Query Again see improvement

```sql
SELECT FirstName, Salary
FROM employee
WHERE LastName = 'Virtanen';
```

🚀 **Massive performance improvement**

> From high latency to near-instant results!

---

## 5️⃣ Real-World Scenario — Phone Billing System

### Calculate Total Call Cost per Phone Number

```sql
-- Calculate total call cost for a specific phone number

SELECT SUM(Price) AS total_price
FROM phonecall
WHERE PhoneNumber = '041-951114';
```

⏱ Slow due to full table scan.

### Add Index on PhoneNumber

```sql
CREATE INDEX idx_phone_number ON phonecall(PhoneNumber);
```

### Re-run the Query see improvement

```sql
SELECT SUM(Price) AS total_price
FROM phonecall
WHERE PhoneNumber = '041-951114';
```

⚡ **~100× faster**

---

## 6️⃣ JOIN Query Optimization

### Find Calls Made by Employees Named "Virtanen"

```sql
-- Retrieve CallID and Price for calls made by employees with last name 'Virtanen'.
-- Requires JOIN between phonecall and employee tables.
-- without proper indexes, this query is SLOW.
-- because it scans both tables fully.

SELECT p.CallID, p.Price
FROM phonecall p
JOIN employee e ON p.PhoneNumber = e.PhoneNumber
WHERE e.LastName = 'Virtanen';
```

### Problem Without Indexes

* Scan `employee`
* For each match, scan **entire `phonecall` table**
* Results in explosive execution time

---

### Proper Index Strategy for JOINs

```sql
CREATE INDEX idx_employee_phone ON employee(PhoneNumber);

-- Note: we already have idx_last_name ON employee(LastName) & Now idx_employee_phone ON employee(PhoneNumber).
-- Together, these indexes allow MySQL to use an "Index Nested Loop Join".
-- Instead of accessing the full table rows, it can satisfy the query using only the indexes.
```

1. Index on `employee.LastName` ✔
2. Index on `phonecall.PhoneNumber` ✔
3. Index on `employee.PhoneNumber` ✔

This enables an **Index Nested Loop Join**.

### Re-run the Query see improvement

```sql
SELECT p.CallID, p.Price
FROM phonecall p
JOIN employee e ON p.PhoneNumber = e.PhoneNumber
WHERE e.LastName = 'Virtanen';
```
Now the query uses indexes on both sides of the JOIN.

⚡ **~100× faster**
---

### Covering Index (Advanced Optimization)

```sql
CREATE INDEX idx_phone_number_price
ON phonecall(PhoneNumber, Price);
```

- ✔ Reads only the index
- ✔ Avoids table row access
- ✔ Even faster aggregation

---

## 7️⃣ Stress Testing with `mysqlslap`

### Baseline (Without Index)
This simulates a database without optimization indexes. By removing the index on `LastName`, we can see the performance difference.

```sql
DROP INDEX idx_last_name ON employee;
```

- Go to your **Terminal** outside of **MySQL/MariaDB**, make sure you have `mysqlslap` installed (`mysqlslap --version`) link to [mysqlslap documentation](https://dev.mysql.com/doc/refman/8.0/en/mysqlslap.html), it usually comes bundled with MySQL/MariaDB installations.
- Download the `queries.sql` file from this repository (`data/queries.sql`) if you haven't already, link: [data/queries.sql](https://github.com/baldez300/MySQL_database-performance-demos/blob/main/data/queries.sql)
- The terminal should be in the same directory as `queries.sql` downloaded file.
- Run the benchmark:

```bash
# Parameters explained:

# mysqlslap  : MySQL benchmarking tool / diagnostic program included with the MySQL server binary designed to emulate client load and report the timing of various stages.

# --user=your_username : Your database username
# --password          : Prompt for your database password

# --concurrency=10    : Simulate 10 users querying simultaneously
# --iterations=1000   : Run the test 1000 times total for averaging results
# --query="queries.sql" : File containing our test queries
# --create-schema     : Specify which database to use (bigcompany)

mysqlslap --user=your_username --password \
  --concurrency=10 \
  --iterations=1000 \
  --query="queries.sql" \
  --create-schema=bigcompany
```
Change `your_username` by your actual database username and provide your own **password** when prompted.

⏱ High latency under load

---

### Optimized (With Index)

```sql
CREATE INDEX idx_last_name ON employee(LastName);
```

```bash
mysqlslap --user=your_username --password \
  --concurrency=10 \
  --iterations=1000 \
  --query="queries.sql" \
  --create-schema=bigcompany
```
Change `your_username` by your actual database username and provide your own **password** when prompted.

📊 **Dramatic performance improvement under concurrency**

---

## ✅ Key Takeaways

* Indexes eliminate full table scans
* Proper indexing can deliver **10×–100× speedups**
* JOIN queries require indexes on **both sides**
* Covering indexes can eliminate table reads entirely
* Indexes are essential for production databases

---

## 📎 Files Included

* `big.sql` Database schema and sample data script from the repository **release** (`data/big.sql`) link: [GitHub Release](https://github.com/baldez300/MySQL_database-performance-demos/releases)
* `queries.sql` Benchmark queries for stress testing from the repository (`data/queries.sql`) link: [data/queries.sql](https://github.com/baldez300/MySQL_database-performance-demos/blob/main/data/queries.sql)

---

## 🧠 Final Thought

> A slow database is rarely caused by bad queries, it’s usually caused by **missing indexes**.

- Happy optimizing..! 🚀 
- Made with ❤️ by baldez300 (Balde)
