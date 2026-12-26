# **🌱 Transflower Mentor Session Notes**

# **Database Capability – 03: SQL Querying and Data Manipulation**

TAP | Foundation Module | Database Engineering | Mentor: Ravi Sir

**Today's learning philosophy: A database stores business facts. SQL helps us ask questions and make business decisions using those facts.**

## **1. Mentor's opening story – Become a business investigator**

Imagine Transflower has 40 students enrolled in its TAP program.

As a mentor, you want to answer questions:

- Who are the enrolled students?
- Which students joined recently?
- How many students are learning C#?
- Which students have completed their assignments?
- How many students are enrolled in each course?
- Which students have not submitted their assignments?

Where will you find these answers?

You will query the database using SQL.

SQL stands for **Structured Query Language**.

It is the language used to communicate with relational database systems.

Think of SQL as a conversation between a business application and its database.

[5 Common SQL Database Issues and Their Solutions](https://images.openai.com/static-rsc-4/Y6nLSGTWIei6VEdUtnEU0bzIXMBb_nvP8vkI9UhQ1aPpMbj_bxHEkHkqQMLjNIpqfViWzOBPUHFwivMdv5kOFfJLHIjtHLTJgFFYJdBYMTHeE2DM_-CtWYk3h9KCkv6Styc_BD-4k0x9g_Wzir41yaiSNpS6-loEhBZLPLL7wRg?purpose=inline)

[blog.newdb.io](https://blog.newdb.io/blog/5-common-sql-database-issues-and-their-solutions?utm_source=chatgpt.com)

## **2. Understanding SQL command categories**

SQL commands are commonly grouped into five categories.

| Category | Purpose                    | Commands               |
| -------- | -------------------------- | ---------------------- |
| DDL      | Define database structures | CREATE, ALTER, DROP    |
| DML      | Modify records             | INSERT, UPDATE, DELETE |
| DQL      | Retrieve records           | SELECT                 |
| DCL      | Control permissions        | GRANT, REVOKE          |
| TCL      | Manage transactions        | COMMIT, ROLLBACK       |

**Mentor analogy:**

- DDL – Construct the classroom.
- DML – Add, modify or remove student information.
- DQL – Ask questions about students.
- DCL – Decide who can enter the classroom.
- TCL – Confirm or undo a set of changes.

## **3. Prepare our TAP database**

Let's create a small dataset for practical exercises.

```sql
CREATE DATABASE TAPDatabase;

USE TAPDatabase;

CREATE TABLE Students
(
    StudentId INT PRIMARY KEY AUTO_INCREMENT,
    FullName VARCHAR(100) NOT NULL,
    Email VARCHAR(150),
    City VARCHAR(50),
    Marks INT
);

INSERT INTO Students
(FullName, Email, City, Marks)
VALUES
('Asha Rao', 'asha@example.test', 'Pune', 85),
('Rahul Patil', 'rahul@example.test', 'Kolhapur', 72),
('Sneha Kulkarni', 'sneha@example.test', 'Pune', 91),
('Amit Sharma', 'amit@example.test', 'Mumbai', 65),
('Priya Deshmukh', 'priya@example.test', 'Nashik', 78);
```

Our table now contains five students.

## **4. SELECT – Retrieve information**

Suppose the mentor asks:

"Show me all students enrolled in TAP."

```sql
SELECT * FROM Students;
```

The `*` represents all columns.

But what if we only need student names and cities?

```sql
SELECT FullName, City
FROM Students;
```

Expected result:

| FullName       | City     |
| -------------- | -------- |
| Asha Rao       | Pune     |
| Rahul Patil    | Kolhapur |
| Sneha Kulkarni | Pune     |
| Amit Sharma    | Mumbai   |
| Priya Deshmukh | Nashik   |

**Mentor explains:** Avoid retrieving unnecessary columns in production queries. Retrieve only the information your application needs.

## **5. WHERE – Filter information**

Business question:

"Find all students from Pune."

```sql
SELECT *
FROM Students
WHERE City = 'Pune';
```

Another question:

"Find students who scored more than 80 marks."

```sql
SELECT *
FROM Students
WHERE Marks > 80;
```

### **Important SQL operators**

| Operator | Meaning               |
| -------- | --------------------- |
| =        | Equal                 |
| !=       | Not equal             |
| >        | Greater than          |
| <        | Less than             |
| >=       | Greater than or equal |

\|  1;

````

### WHERE vs HAVING

| WHERE | HAVING |
|---|---|
| Filters individual rows | Filters grouped results |
| Used before grouping | Used after grouping |
| Usually filters columns | Often filters aggregate values |

Remember:

**WHERE filters records. HAVING filters groups.**

## 10. JOIN – Retrieve information from multiple tables

This is one of the most important SQL capabilities.

Real-world business information is distributed across related tables.

Imagine:

**Students table**

| StudentId | FullName |
|---:|---|
| 1 | Asha |
| 2 | Rahul |
| 3 | Sneha |

**Enrollments table**

| EnrollmentId | StudentId | CourseName |
|---:|---:|---|
| 101 | 1 | C# |
| 102 | 1 | React |
| 103 | 2 | Python |

The mentor asks:

"Show me student names along with their enrolled courses."

We need to combine information from both tables.

### INNER JOIN

DIL1

```sql
SELECT
    s.FullName,
    e.CourseName
FROM Students s
INNER JOIN Enrollments e
    ON s.StudentId = e.StudentId;
````

Result:

| FullName | CourseName |
| -------- | ---------- |
| Asha     | C#         |
| Asha     | React      |
| Rahul    | Python     |

INNER JOIN returns matching records from both tables.

### **LEFT JOIN**

[SQL Cheat Sheet – Technical Concepts for the Job Interview - StrataScratch](https://images.openai.com/static-rsc-4/XO8NGVsNw7uysVY5HNFO-w5wCv0N5jIfnio2cdsjWptlP2Ss0s4pHTDa4-hv_x7Z85NY7aTMqkKfjx_dJ9-i-jDlYMqmHyVEfruzcuT1jZb9oCZpOjp2JvY6shXmCuo0i7DHFrDCO14EX7CqVAY0Uv1ELDmBFwtXaQCY7Hwjls4?purpose=inline)

[stratascratch.com](https://www.stratascratch.com/blog/sql-cheat-sheet-technical-concepts-for-the-job-interview?utm_source=chatgpt.com)

```sql
SELECT
    s.FullName,
    e.CourseName
FROM Students s
LEFT JOIN Enrollments e
    ON s.StudentId = e.StudentId;
```

Result:

| FullName | CourseName |
| -------- | ---------- |
| Asha     | C#         |
| Asha     | React      |
| Rahul    | Python     |
| Sneha    | NULL       |

LEFT JOIN returns all records from the left table, including those without a match.

### **RIGHT JOIN**

[A beginner’s guide to 7 types of SQL JOINs | TablePlus](https://images.openai.com/static-rsc-4/eq63tbmp5UGpgxWINTmUseOLZsPfT9b8FNpHFr0_385zoSepC-ziJlIm25yZdJ0sBdSHqZnmrVF-8Bz0agOSI1LAMKtXOGIsPNjOreiv7K3j13ot-ORnrqLiunx3N70jNdWK-N1oar6ceerufigt0tbvBFTJjqpo-bLR6EoXMlg?purpose=inline)

[tableplus.com](https://tableplus.com/blog/2018/09/a-beginners-guide-to-seven-types-of-sql-joins.html?utm_source=chatgpt.com)

```sql
SELECT
    s.FullName,
    e.CourseName
FROM Students s
RIGHT JOIN Enrollments e
    ON s.StudentId = e.StudentId;
```

RIGHT JOIN returns all records from the right table and matching records from the left.

**Engineering principle:** Understand the business question first, then select the appropriate JOIN.

## **11. Subqueries – Query inside another query**

Suppose the mentor asks:

"Find students whose marks are greater than the average marks."

First, calculate average marks.

```sql
SELECT AVG(Marks)
FROM Students;
```

Now use that query inside another query.

```sql
SELECT *
FROM Students
WHERE Marks >
(
    SELECT AVG(Marks)
    FROM Students
);
```

This is called a subquery.

Subqueries are useful when the result of one query is needed by another query.

## **12. Understand the SQL execution journey**

Although we write SQL in a particular order, the database logically processes a SELECT query in a different order.

```plaintext
          SELECT
             |
             v
          FROM
             |
             v
          JOIN
             |
             v
          WHERE
             |
             v
         GROUP BY
             |
             v
          HAVING
             |
             v
         ORDER BY
             |
             v
           LIMIT
             |
             v
          RESULT
```

This logical order helps developers understand why SQL aliases and aggregate conditions behave differently in various clauses.

## **13. Connect SQL with ASP.NET Core**

Now connect database querying with application development.

Imagine a React application requesting student information.

```plaintext
React Student Dashboard
          |
          | GET /api/students
          v
ASP.NET Core StudentsController
          |
          v
StudentService
          |
          v
StudentRepository
          |
          v
      MySQL DB
          |
          v
      Students
          |
          v
     SQL SELECT
          |
          v
       JSON Data
          |
          v
   React Dashboard
```

Example SQL executed by the repository:

```sql
SELECT StudentId, FullName, City, Marks
FROM Students
WHERE City = 'Pune'
ORDER BY Marks DESC;
```

The repository converts the database result into application objects, and the API returns the information to React.

This is the foundation of data-driven full-stack development.

## **14. TAP Hands-on Assignment**

Practical Lab – SQL Business Intelligence

**Problem statement: Build a student performance reporting system.**

Use the TAPDatabase and Students table.

Write SQL queries to answer these business questions:

| No. | Business question                              |
| --- | ---------------------------------------------- |
| 1   | Display all students.                          |
| 2   | Find students from Pune.                       |
| 3   | Find students scoring above 75.                |
| 4   | Sort students by marks.                        |
| 5   | Calculate average marks.                       |
| 6   | Find the highest-scoring student.              |
| 7   | Count students from each city.                 |
| 8   | Find cities having more than one student.      |
| 9   | Find students whose names start with A.        |
| 10  | Find students scoring above the class average. |

**Advanced challenge:**

Create Courses and Enrollments tables. Write JOIN queries to generate a report showing:

- Student name.
- Course name.
- Enrollment date.
- Enrollment status.

## **15. Knowledge Check – SQL Capability**

**SQL Knowledge Assessment**

0/5 answered

**1. Which SQL command retrieves records?**

INSERT

SELECT

UPDATE

**2. Which clause filters grouped results?**

WHERE

ORDER BY

HAVING

**3. Which JOIN returns all records from the left table?**

INNER JOIN

LEFT JOIN

RIGHT JOIN

**4. Which function calculates the average?**

COUNT()

SUM()

AVG()

**5. What does a subquery mean?**

A query inside another query

A database backup

A table without a key

Submit assessment

## **16. Mentor's closing message**

> SQL is not just about retrieving records.
>
> SQL is about asking meaningful questions to business data.
>
> A good software engineer understands the business question, identifies the relevant data and writes the query that produces the correct answer.

**Today's learning outcome:** Students should be able to write SELECT, INSERT, UPDATE, DELETE, WHERE, ORDER BY, GROUP BY, HAVING, JOIN and subqueries.

## **Next TAP Learning Milestone**

Next session

# **Database Capability – 04**

**Advanced SQL, Views, Indexes, Stored Procedures and Transactions**

Topics:

1. Views and reusable queries.
2. Indexes and database performance.
3. Stored procedures.
4. Functions and triggers.
5. ACID properties.
6. COMMIT and ROLLBACK.
7. Transaction management in e-commerce applications.

**Learning objective:** Move from writing SQL queries to understanding how databases support reliable, high-performance business applications.