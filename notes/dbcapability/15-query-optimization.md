# **🌱 Transflower Mentor Session Notes**

## **Database Capability – 12: Database Performance Optimization and Query Tuning**

**TAP | Database Engineering | Design Before Development | Mentor: Ravi Sir**

Learning theme: Write SQL that works today and performs efficiently when the business grows.

## **1. Mentor's goal**

By the end of this session, TAP students should be able to:

- Understand database performance bottlenecks.
- Analyze SQL queries using `EXPLAIN` and `EXPLAIN ANALYZE`.
- Understand indexes and composite indexes.
- Identify full table scans.
- Optimize JOIN operations.
- Implement efficient pagination.
- Understand connection pooling.
- Design performance-aware database queries for TFLCoMentor.

## **2. Start with a business story**

Imagine Transflower starts its TAP program with 40 students.

The attendance dashboard displays:

- Total students.
- Today's attendance.
- Present students.
- Late students.
- Students with poor attendance.
- Course-wise attendance reports.

Initially, everything works quickly.

After two years, the system grows:

- 4,000 students.
- 500,000 attendance records.
- 50,000 assessment submissions.
- Thousands of API requests every day.

The same dashboard now takes 8 seconds to load.

The business owner asks:

> "We have not changed the application much. Why has it become slow?"

This is a database performance engineering problem.

**Mentor's principle:** A query that works with 10 records may not perform well with 10 lakh records.

## **3. What is database performance optimization?**

Database performance optimization means improving the efficiency of database operations while preserving correctness and data integrity.

Common performance indicators:

| Metric               | Meaning                             |
| -------------------- | ----------------------------------- |
| Query execution time | How long a query takes              |
| Rows examined        | Number of rows MySQL examines       |
| Rows returned        | Number of rows delivered            |
| Index usage          | Whether useful indexes are selected |
| CPU usage            | Processing load                     |
| Memory usage         | Memory consumed                     |
| Disk I/O             | Storage read/write activity         |
| Connections          | Active database connections         |

Think about a library.

If you want one particular book:

- Searching every book one by one is slow.
- Using a catalogue helps you locate the book quickly.

A database index works like that catalogue.

## **4. Understand the problem: Full Table Scan**

Suppose we have an Attendance table with 500,000 records.

```sql
SELECT *
FROM Attendance
WHERE StudentId = 100;
```

Without a suitable index, MySQL may examine every row to find records belonging to student 100.

```plaintext
           Attendance Table
           500,000 records
                  |
                  v
          Scan every record
                  |
          +-------+-------+
          |               |
          v               v
      StudentId=1    StudentId=100
          |               |
          v               v
        Ignore          Match
                          |
                          v
                    Return result
```

This is called a full table scan.

A full table scan is not always bad. For a small table or a query returning most rows, it may be the best execution plan.

The goal is not to eliminate every table scan. The goal is to select an efficient execution plan for the workload.

## **5. Database indexes**

An index is a database structure that helps locate records efficiently without examining every row.

MySQL InnoDB commonly uses B-tree indexes.

### **Example: Create an index**

```sql
CREATE INDEX idx_attendance_student
ON Attendance(StudentId);
```

Now execute:

```sql
SELECT *
FROM Attendance
WHERE StudentId = 100;
```

MySQL can use the index to locate matching rows more efficiently.

### **Conceptual index diagram**

```plaintext
          Attendance Table
          ----------------
          AttendanceId
          StudentId
          SessionId
          Status
                |
                |
                v
       StudentId Index
                |
        +-------+-------+
        |       |       |
        v       v       v
      100      101     102
        |       |       |
        v       v       v
     Records  Records Records
```

**Mentor asks:** Does an index store the complete table?

Not necessarily. A secondary index stores indexed key values and references to the corresponding rows. In InnoDB, a secondary index also contains the primary key.

## **6. Practical lab: Analyze query execution**

### **Step 1: Create a sample table**

```sql
CREATE DATABASE IF NOT EXISTS TFLPerformanceLab;
USE TFLPerformanceLab;

CREATE TABLE Attendance (
    AttendanceId INT PRIMARY KEY AUTO_INCREMENT,
    StudentId INT NOT NULL,
    SessionId INT NOT NULL,
    Status VARCHAR(20) NOT NULL,
    MarkedAt DATETIME NOT NULL
);
```

### **Step 2: Insert test data**

For meaningful performance testing, use a large dataset. A simple starting point:

```sql
INSERT INTO Attendance
    (StudentId, SessionId, Status, MarkedAt)
VALUES
    (100, 101, 'Present', NOW()),
    (101, 101, 'Late', NOW()),
    (102, 101, 'Present', NOW()),
    (100, 102, 'Excused', NOW()),
    (103, 101, 'Present', NOW());
```

For this small dataset, performance differences will be negligible. A larger generated dataset is needed to compare query plans meaningfully.

### **Step 3: Use EXPLAIN**

```sql
EXPLAIN
SELECT *
FROM Attendance
WHERE StudentId = 100;
```

Understand important columns:

| Column        | Meaning                          |
| ------------- | -------------------------------- |
| id            | Query operation identifier       |
| select_type   | Type of SELECT                   |
| table         | Table being accessed             |
| type          | Access method                    |
| possible_keys | Indexes MySQL might use          |
| key           | Index selected by optimizer      |
| rows          | Estimated rows examined          |
| Extra         | Additional execution information |

Some common access types:

| Type   | Meaning                                              |
| ------ | ---------------------------------------------------- |
| ALL    | Full table scan                                      |
| index  | Full index scan                                      |
| range  | Index range scan                                     |
| ref    | Non-unique index lookup                              |
| eq_ref | One matching row through a unique lookup             |
| const  | Constant-time lookup through a primary or unique key |

The optimizer chooses a plan based on statistics and estimated cost.

### **Step 4: Create an index**

```sql
CREATE INDEX idx_student
ON Attendance(StudentId);
```

Run the query plan again:

```sql
EXPLAIN
SELECT *
FROM Attendance
WHERE StudentId = 100;
```

Observe the selected index and estimated rows.

### **Step 5: Use EXPLAIN ANALYZE**

```sql
EXPLAIN ANALYZE
SELECT *
FROM Attendance
WHERE StudentId = 100;
```

`EXPLAIN ANALYZE` executes the query and reports actual execution information, including timing and actual row counts.

Use it carefully on production systems because it really executes the statement.

## **7. Composite indexes**

Now consider a common business query:

"Show all attendance records for student 100 in session 101."

```sql
SELECT *
FROM Attendance
WHERE StudentId = 100
  AND SessionId = 101;
```

We can create a composite index:

```sql
CREATE INDEX idx_student_session
ON Attendance(StudentId, SessionId);
```

A composite index contains more than one column.

```plaintext
       Composite Index
       ------------------------
       StudentId | SessionId
       ------------------------
          100    |    101
          100    |    102
          100    |    103
          101    |    101
          101    |    102
```

### **Understand the leftmost-prefix rule**

For an index:

```sql
(StudentId, SessionId)
```

It can generally support searches using:

- `StudentId`
- `StudentId` and `SessionId`

It is not generally an efficient direct lookup for `SessionId` alone.

If the system frequently queries all students in a session, consider a separate index:

```sql
CREATE INDEX idx_session
ON Attendance(SessionId);
```

Do not create indexes blindly. Every additional index consumes storage and adds overhead to INSERT, UPDATE and DELETE operations.

## **8. Query optimization using JOIN**

Suppose we need a report showing student names and their attendance status.

A basic query:

```sql
SELECT
    s.StudentId,
    s.FullName,
    a.SessionId,
    a.Status
FROM Students s
INNER JOIN Attendance a
    ON s.StudentId = a.StudentId
WHERE a.SessionId = 101;
```

Useful indexes may include:

```sql
CREATE INDEX idx_attendance_session_student
ON Attendance(SessionId, StudentId);
```

The Students primary key already provides an index on `StudentId`.

### **Understand JOIN execution**

```plaintext
          Students
              |
              | StudentId
              |
              v
           JOIN
              ^
              |
              | StudentId
              |
          Attendance
              |
              v
        Filter SessionId
              |
              v
        Final Result
```

MySQL can choose different join orders and algorithms depending on the query, indexes and statistics.

**Mentor's lesson:** Index columns used in joins and selective filters, but verify the actual execution plan.

## **9. Avoid SELECT \***

Consider:

```sql
SELECT *
FROM Attendance
WHERE StudentId = 100;
```

This retrieves every column.

If the UI only needs the session and status, prefer:

```sql
SELECT
    SessionId,
    Status
FROM Attendance
WHERE StudentId = 100;
```

Benefits:

- Less data transferred.
- Less unnecessary processing.
- Clearer API contracts.
- Potential opportunity for a covering index.

A covering index contains all columns needed by a particular query, allowing MySQL to satisfy the query from the index without fetching the corresponding table rows in some cases.

## **10. Pagination: Handling large datasets**

Imagine the mentor dashboard must display 100,000 attendance records.

Should the API return all records at once?

No. Use pagination.

### **Basic pagination with LIMIT and OFFSET**

```sql
SELECT *
FROM Attendance
ORDER BY AttendanceId
LIMIT 20 OFFSET 0;
```

Second page:

```sql
SELECT *
FROM Attendance
ORDER BY AttendanceId
LIMIT 20 OFFSET 20;
```

Third page:

```sql
SELECT *
FROM Attendance
ORDER BY AttendanceId
LIMIT 20 OFFSET 40;
```

### **Offset pagination diagram**

```plaintext
       Attendance Records
       ------------------
       1  - 20     Page 1
       21 - 40     Page 2
       41 - 60     Page 3
       61 - 80     Page 4
       ...
```

For very large datasets, deep OFFSET queries can become expensive because MySQL may still need to scan and discard many preceding rows.

### **Keyset pagination**

A more efficient approach for sequential navigation:

```sql
SELECT *
FROM Attendance
WHERE AttendanceId > 1000
ORDER BY AttendanceId
LIMIT 20;
```

The next request uses the last returned `AttendanceId`.

```plaintext
First request:
AttendanceId > 0
       |
       v
Records 1 - 20
       |
       v
Last ID = 20

Next request:
AttendanceId > 20
       |
       v
Records 21 - 40
```

Keyset pagination works especially well when the ordering column is indexed and stable.

## **11. Connection pooling**

Imagine 100 students simultaneously open the attendance dashboard.

If every HTTP request creates an entirely new database connection and closes it after use, the system may spend unnecessary time establishing connections.

Connection pooling reuses database connections.

### **Without connection pooling**

```plaintext
API Request 1 --> Open DB Connection --> Query --> Close
API Request 2 --> Open DB Connection --> Query --> Close
API Request 3 --> Open DB Connection --> Query --> Close
```

### **With connection pooling**

```plaintext
              ASP.NET Core API
                     |
                     v
               Connection Pool
              /       |       \
             v        v        v
         Connection Connection Connection
             |        |        |
             +--------+--------+
                      |
                      v
                 MySQL Server
```

MySqlConnector supports connection pooling by default.

Example:

```csharp
string connectionString =
    "Server=localhost;" +
    "Database=TFLCoMentorDB;" +
    "User ID=tfl_app;" +
    "Password=YOUR_SECRET;" +
    "Pooling=true;" +
    "MinimumPoolSize=0;" +
    "MaximumPoolSize=100;";
```

The pool settings should be tuned according to actual traffic and MySQL server capacity.

Use `using` or `await using` to dispose of connections properly. With pooling enabled, disposing returns the connection to the pool rather than necessarily closing the underlying network connection.

## **12. TFLCoMentor architecture: Performance-aware data access**

```plaintext
              React Dashboard
                    |
                    v
             ASP.NET Core API
                    |
                    v
              Service Layer
                    |
                    v
             Repository Layer
                    |
                    v
             MySQL Connection
                Pooling
                    |
                    v
             MySQL Optimizer
                    |
          +---------+---------+
          |                   |
          v                   v
      Indexes             Query Plan
          |                   |
          +---------+---------+
                    |
                    v
             Result Records
                    |
                    v
             React Dashboard
```

### **Example business query**

The mentor wants the attendance percentage of each student for a particular course.

```sql
SELECT
    s.StudentId,
    s.FullName,
    COUNT(a.AttendanceId) AS TotalSessions,
    SUM(a.Status = 'Present') AS PresentCount,
    ROUND(
        100.0 * SUM(a.Status = 'Present')
        / NULLIF(COUNT(a.AttendanceId), 0),
        2
    ) AS AttendancePercentage
FROM Students s
INNER JOIN Attendance a
    ON s.StudentId = a.StudentId
WHERE a.SessionId BETWEEN 100 AND 150
GROUP BY s.StudentId, s.FullName
ORDER BY AttendancePercentage DESC;
```

This example calculates the percentage of attendance records marked `Present` within the selected session ID range. It does not automatically count sessions a student was absent from if no attendance record exists.

For a production course-wise report, model the session and enrollment relationships correctly and include the scheduled sessions in the calculation.

## **13. Performance optimization checklist**

Before deploying a database query, ask:

- Does the query return only the required columns?
- Are the filtering conditions selective?
- Are useful indexes available?
- Does the execution plan use an appropriate access method?
- Are JOIN conditions using compatible indexed columns?
- Is pagination implemented?
- Is the application reusing connections?
- Are unnecessary queries being executed repeatedly?
- Has performance been tested with realistic data volumes?

**Remember:** The fastest query is not always the one with the most indexes. Good optimization balances query execution, write performance, storage and maintainability.

## **14. TAP practical assignment**



Hands-on lab

**Optimize the TFLCoMentor Attendance Dashboard**



**Business problem:** TFLCoMentor has grown from 40 students to 4,000 students. Attendance reports are taking too long to load.

### **Student implementation tasks**

1. Create a database with Students, Sessions and Attendance.
2. Insert a realistic test dataset with at least 100,000 attendance records.
3. Write a query to retrieve attendance for one student.
4. Analyze it using `EXPLAIN`.
5. Create a suitable index and compare execution plans.
6. Create a composite index for student and session searches.
7. Write an attendance JOIN report.
8. Implement LIMIT/OFFSET pagination.
9. Implement keyset pagination.
10. Connect the database to an ASP.NET Core API using MySqlConnector.
11. Demonstrate connection pooling.
12. Document query plans and measured performance.

### **Assessment rubric**

| Assessment area                          | Marks   |
| ---------------------------------------- | ------- |
| Database and test data                   | 10      |
| EXPLAIN analysis                         | 15      |
| Index design                             | 15      |
| Composite index understanding            | 10      |
| JOIN optimization                        | 10      |
| Pagination                               | 15      |
| Connection pooling                       | 10      |
| Performance comparison and documentation | 15      |
| **Total**                                | **100** |

## **15. Mentor knowledge check**

**Test your understanding**

0 / 4 answered

**1. What is the primary purpose of a database index?**

Store application passwords

Help locate records efficiently

Replace database tables

Automatically back up data

**2. Which statement helps inspect a MySQL query execution plan?**

SHOW DATABASES

EXPLAIN

CREATE USER

DROP TABLE

**3. What is the leftmost-prefix principle for a composite index?**

Only the last column can be searched

Leading indexed columns can support lookups

All indexes must contain three columns

Indexes cannot support equality filters

**4. Why can keyset pagination be useful for large datasets?**

It avoids database indexes

It can avoid scanning and discarding large OFFSET ranges

It returns every row

It removes the need for sorting

Submit answers

## **16. Mentor's closing message**

Students, writing a SQL query is only the beginning.

A professional engineer must understand how that query behaves when the database grows.

When you work on a real project, don't just ask:

"Does my query return the correct result?"

Also ask:

- How many rows did it examine?
- Which index did it use?
- How much time did it take?
- What happens when ten times more users access it?
- Can the system still perform under load?

**First make it correct. Then make it measurable. Finally, make it efficient.**

## **17. Next TAP learning milestone**

**Database Capability – 13: Database Architecture, Replication and Scalability**

Upcoming topics:

- Database server architecture.
- Primary and replica databases.
- MySQL replication fundamentals.
- Read/write separation.
- High availability concepts.
- Database sharding.
- Horizontal vs vertical scaling.
- Database scalability in cloud applications.
- Designing a database architecture for growing TFLCoMentor workloads.

**Business question for the next session:**

*"What happens when thousands of students, mentors and administrators use TFLCoMentor simultaneously? Should every request depend on one database server?"*

That question takes us from query optimization to database architecture and scalability.