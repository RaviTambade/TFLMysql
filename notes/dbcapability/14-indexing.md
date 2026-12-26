# **Database Indexing – Transflower Mentor Session Notes**

**TAP Database Capability | Employability-Oriented Learning**

Core database engineering skill

## **1. Mentor's goal**

Understand how database indexes improve data retrieval, how MySQL uses indexes to execute queries efficiently, and how to choose the right index for a business requirement.

By the end of this session, TAP students should be able to:

- Explain database indexing using a real-world analogy.
- Understand clustered and secondary indexes.
- Create single-column and composite indexes.
- Understand the leftmost prefix rule.
- Use `EXPLAIN` to analyze query execution.
- Identify situations where indexes help or hurt performance.
- Design indexes for an Attendance Management System.

## **2. Start with a real-world story**

Imagine Transflower maintains attendance records for 4,000 students.

The database contains 5 lakh attendance records.

A mentor wants to answer:

"Show me the attendance history of student number 105."

Without a suitable index, the database may need to examine many records to find matching rows.

Imagine searching for a student's name in a register containing 5 lakh entries.

Would you read every page?

Instead, you would use an alphabetical index.

A database index works in a similar way.

[How Indexes Speed Up Database Reads: A Simple Analogy | Dheeraj Kumar posted on the topic | LinkedIn](https://images.openai.com/static-rsc-4/XnAGs_4A-2VtRb_66N6wQ_AsCwCCVqGFrjwNoLr1ANVLJt4l35ESixD_YSm5sOvWw9oJxOUKLVkcdV4NZtWhKlnovolKVO5aG86iDecHsEqARDXyOKA44QRWAlC_h3PSN9WfhcX7ctXY7lQIRfT_p9smb1w6SYVhkJ3QfzLTOsQ?purpose=inline)

[linkedin.com](https://www.linkedin.com/posts/dheerajkr1729_databasedesign-systemdesign-indexes-activity-7349803975233204225-V6m-?utm_source=chatgpt.com)

**Mentor explains:**

An index is an additional data structure maintained by the database to locate records more efficiently.

It helps the database find data without examining every row when an appropriate index can be used.

## **3. What is a database index?**

Consider this table:

**Attendance**

| AttendanceId | StudentId | SessionId | Status  |
| ------------ | --------- | --------- | ------- |
| 1            | 101       | 1         | Present |
| 2            | 102       | 1         | Late    |
| 3            | 103       | 1         | Present |
| 4            | 101       | 2         | Absent  |
| 5            | 104       | 2         | Present |
| 6            | 105       | 2         | Present |

Suppose we execute:

```sql
SELECT *
FROM Attendance
WHERE StudentId = 101;
```

Without an index on `StudentId`, MySQL may perform a full table scan.

With a suitable index, MySQL can locate matching entries more directly.

**Without an index**

```plaintext
Attendance Table
     |
     v
Check Row 1
     |
     v
Check Row 2
     |
     v
Check Row 3
     |
     v
Check Row 4
     |
     v
Check Row 5 ...
```

Potentially examines every row.

**With an index**

```plaintext
StudentId Index
     |
     v
 Find key: 101
     |
     v
 Locate matching rows
     |
     v
 Fetch required data
```

Can locate matching rows without scanning the entire table.

## **4. How does a database index work?**

MySQL's InnoDB storage engine commonly uses B+ tree indexes.

A B+ tree maintains keys in sorted order and organizes them in a balanced tree structure.

[\[Database\] 인덱스(Index) 동작 원리와 장단점 | 프로의 개발일지](https://images.openai.com/static-rsc-4/-Ttn2HYXaTeHN7bTTGsEzWmhrzfq3sk4-IWzIYHnTp2AhYMIRjszE8W7YVOAefjXniGHPaMG4LmUgyjUVID423i9oK-_nDGh7q74xutmzcQLI6wVGDxu3axIjqlNbYUunhJFqcILZgvkkG-rfAjYWRbAR1ux2ma1ZQrRZmVFp2U?purpose=inline)

[devpro.kr](https://devpro.kr/posts/Database-%EC%9D%B8%EB%8D%B1%EC%8A%A4%28Index%29-%EB%8F%99%EC%9E%91-%EC%9B%90%EB%A6%AC%EC%99%80-%EC%9E%A5%EB%8B%A8%EC%A0%90/?utm_source=chatgpt.com)

Conceptual representation:

```plaintext
                  [50]
                 /    \
                /      \
          [20, 35]    [70, 90]
           /  |  \     /  |  \
          v   v   v   v   v   v
       Sorted leaf-level index entries
```

The database navigates the tree to locate the requested key.

**Important concepts:**

- Root node: starting point of the tree.
- Internal nodes: guide the search.
- Leaf nodes: contain sorted index entries.
- Balanced structure: keeps search paths relatively short.
- Leaf-level navigation: supports efficient range scans.

An index is not necessarily a separate copy of the entire table. Its entries contain indexed values and row-location information.

## **5. Types of indexes in MySQL**

### **A. Primary key index**

A primary key uniquely identifies each row.

```sql
CREATE TABLE Students (
    StudentId INT PRIMARY KEY AUTO_INCREMENT,
    FullName VARCHAR(100),
    Email VARCHAR(150)
);
```

In InnoDB, the primary key is the clustered index.

The table's row data is organized around the primary key's B+ tree.

### **B. Secondary index**

A secondary index is an additional index on another column.

```sql
CREATE INDEX idx_student_email
ON Students(Email);
```

Now the database can use this index for queries such as:

```sql
SELECT *
FROM Students
WHERE Email = 'amit@example.com';
```

In InnoDB, secondary index entries contain the indexed column values and the primary key value used to locate the corresponding row.

### **C. Unique index**

A unique index prevents duplicate indexed values.

```sql
CREATE UNIQUE INDEX idx_unique_email
ON Students(Email);
```

Useful for:

- Email addresses.
- Employee codes.
- Registration numbers.
- Business identifiers.

### **D. Composite index**

An index created using multiple columns.

```sql
CREATE INDEX idx_student_session
ON Attendance(StudentId, SessionId);
```

This index can support queries such as:

```sql
SELECT *
FROM Attendance
WHERE StudentId = 101;
```

And:

```sql
SELECT *
FROM Attendance
WHERE StudentId = 101
AND SessionId = 2;
```

It may also support sorting and range queries depending on the query structure.

### **E. Full-text index**

Useful for searching words in text fields.

```sql
CREATE FULLTEXT INDEX idx_course_description
ON Courses(Description);
```

Example:

```sql
SELECT *
FROM Courses
WHERE MATCH(Description)
AGAINST('database indexing');
```

Full-text indexes are different from ordinary B+ tree indexes and have their own search behavior.

## **6. Composite index and the leftmost prefix rule**

This is an important interview topic.

Suppose we create:

```sql
CREATE INDEX idx_student_session_date
ON Attendance(StudentId, SessionId, AttendanceDate);
```

The index column order matters.

| Query condition                        | Can use leftmost prefix?                                                     |
| -------------------------------------- | ---------------------------------------------------------------------------- |
| StudentId                              | Yes                                                                          |
| StudentId + SessionId                  | Yes                                                                          |
| StudentId + SessionId + AttendanceDate | Yes                                                                          |
| SessionId alone                        | Generally no                                                                 |
| AttendanceDate alone                   | Generally no                                                                 |
| StudentId + AttendanceDate             | Can use StudentId prefix; later column may not narrow the lookup efficiently |

Why?

Because the composite index is organized by the ordered combination:

```plaintext
StudentId
    |
    v
SessionId
    |
    v
AttendanceDate
```

Think of a telephone directory sorted by surname, then first name.

Searching by first name alone does not directly benefit from that ordering.

**Mentor question:** If most reports search by `SessionId`, should we create another index beginning with `SessionId`?

Yes, if the workload and query plan justify it.

```sql
CREATE INDEX idx_session_student
ON Attendance(SessionId, StudentId);
```

## **7. Hands-on MySQL indexing lab**

Let's build a practical attendance table.

**Step 1 – Create the database**

```sql
CREATE DATABASE TFLIndexingLab;
USE TFLIndexingLab;
```

**Step 2 – Create the table**

```sql
CREATE TABLE Attendance (
    AttendanceId INT PRIMARY KEY AUTO_INCREMENT,
    StudentId INT NOT NULL,
    SessionId INT NOT NULL,
    AttendanceDate DATE NOT NULL,
    Status VARCHAR(20) NOT NULL
);
```

**Step 3 – Insert sample records**

```sql
INSERT INTO Attendance
(StudentId, SessionId, AttendanceDate, Status)
VALUES
(101, 1, '2026-12-01', 'Present'),
(102, 1, '2026-12-01', 'Late'),
(103, 1, '2026-12-01', 'Present'),
(101, 2, '2026-12-02', 'Absent'),
(104, 2, '2026-12-02', 'Present'),
(105, 2, '2026-12-02', 'Present');
```

**Step 4 – Examine indexes**

```sql
SHOW INDEX FROM Attendance;
```

**Step 5 – Analyze query execution**

```sql
EXPLAIN
SELECT *
FROM Attendance
WHERE StudentId = 101;
```

Look at these columns:

| EXPLAIN column | Meaning                          |
| -------------- | -------------------------------- |
| type           | Access method                    |
| possible_keys  | Indexes that may be considered   |
| key            | Index actually selected          |
| rows           | Estimated rows examined          |
| Extra          | Additional execution information |

**Step 6 – Create an index**

```sql
CREATE INDEX idx_student
ON Attendance(StudentId);
```

**Step 7 – Run EXPLAIN again**

```sql
EXPLAIN
SELECT *
FROM Attendance
WHERE StudentId = 101;
```

Compare the execution plan.

For a tiny table, MySQL may still choose a table scan because it can be cheaper. That does not mean the index is broken.

## **8. Indexing and query performance**

Consider this query:

```sql
SELECT *
FROM Attendance
WHERE StudentId = 101
ORDER BY AttendanceDate DESC;
```

A suitable composite index could be:

```sql
CREATE INDEX idx_student_date
ON Attendance(StudentId, AttendanceDate);
```

This can help with filtering by student and ordering by date, depending on the execution plan and data distribution.

Compare:

```sql
-- Less efficient pattern for an indexed date column
SELECT *
FROM Attendance
WHERE YEAR(AttendanceDate) = 2026;
```

With:

```sql
-- Range condition can use a suitable date index
SELECT *
FROM Attendance
WHERE AttendanceDate >= '2026-01-01'
AND AttendanceDate < '2027-01-01';
```

Applying a function to an indexed column can prevent an ordinary index range lookup. There are exceptions, such as suitable functional indexes, but range conditions are a good default.

## **9. When should we create indexes?**

Create indexes when:

- A column is frequently used in WHERE conditions.
- Columns are commonly used in JOIN conditions.
- Queries frequently use ORDER BY or GROUP BY.
- A column needs uniqueness enforcement.
- Performance analysis shows that an index can improve an important query.

Avoid creating indexes blindly.

**Why?**

Every additional index consumes storage and requires maintenance when rows are inserted, updated or deleted.

| Too few indexes         | Too many indexes   |
| ----------------------- | ------------------ |
| Slow searches           | More storage usage |
| More full scans         | Slower inserts     |
| Expensive joins         | Slower updates     |
| Poor report performance | Slower deletes     |

The goal is not maximum indexing.

The goal is appropriate indexing.

## **10. TFLCoMentor Attendance indexing design**

Consider the following application queries:

| Business requirement                     | Suggested index                |
| ---------------------------------------- | ------------------------------ |
| Find attendance by student               | `(StudentId)`                  |
| Find students attending a session        | `(SessionId, StudentId)`       |
| Find student's history by date           | `(StudentId, AttendanceDate)`  |
| Prevent duplicate attendance per session | `UNIQUE(StudentId, SessionId)` |

Example production-oriented table:

```sql
CREATE TABLE Attendance (
    AttendanceId BIGINT PRIMARY KEY AUTO_INCREMENT,
    StudentId INT NOT NULL,
    SessionId INT NOT NULL,
    AttendanceDate DATE NOT NULL,
    Status VARCHAR(20) NOT NULL,

    CONSTRAINT uq_student_session
        UNIQUE (StudentId, SessionId),

    INDEX idx_session_student (SessionId, StudentId),

    INDEX idx_student_date (StudentId, AttendanceDate)
);
```

The unique constraint automatically creates a unique index. We do not need another identical index on `(StudentId, SessionId)`.

The indexes above are starting design choices. Validate them against real queries and execution plans.

## **11. Application architecture connection**

```plaintext
              React Frontend
                    |
                    v
             ASP.NET Core API
                    |
                    v
             AttendanceService
                    |
                    v
           AttendanceRepository
                    |
                    v
               MySQL Database
                    |
             +------+------+
             |             |
             v             v
         Tables         Indexes
             |             |
             +------+------+
                    |
                    v
             Query Execution
                    |
                    v
              Query Results
                    |
                    v
              React Dashboard
```

The developer writes a business query.

The database optimizer decides how to execute it, considering available indexes, statistics and estimated costs.

The developer's responsibility is to design useful indexes and validate the execution plan.

## **12. TAP practical assignment**

**Problem statement: Optimize the TFLCoMentor Attendance Dashboard**

Assume your database contains 100,000 attendance records.

Implement and demonstrate:

1. Create an Attendance table.
2. Insert at least 10,000 records.
3. Execute a query filtering by StudentId.
4. Analyze it using `EXPLAIN`.
5. Create a single-column index.
6. Compare the execution plan.
7. Create a composite index.
8. Test the leftmost prefix rule.
9. Create a unique index to prevent duplicate attendance.
10. Document the effect of indexes on insert and update operations.

### **Assessment rubric**

| Assessment area               | Marks   |
| ----------------------------- | ------- |
| Index fundamentals            | 10      |
| Primary and secondary indexes | 15      |
| Unique indexes                | 10      |
| Composite indexes             | 15      |
| Leftmost prefix rule          | 15      |
| EXPLAIN analysis              | 15      |
| Query optimization            | 10      |
| Documentation and explanation | 10      |
| **Total**                     | **100** |

## **13. Interview preparation**

**Q1. What is a database index?**

An additional data structure that helps the database locate records efficiently.

**Q2. Which data structure does MySQL InnoDB commonly use for indexes?**

B+ tree.

**Q3. What is a clustered index?**

In InnoDB, the clustered index organizes table rows by the primary key.

**Q4. What is a secondary index?**

An additional index that stores indexed values and primary-key information for locating rows.

**Q5. What is a composite index?**

An index built using two or more columns.

**Q6. What is the leftmost prefix rule?**

A composite index can generally be used starting from its leftmost indexed column or a prefix of those columns.

**Q7. Can too many indexes reduce performance?**

Yes. They increase storage and write-maintenance overhead.

**Q8. How do you analyze query performance in MySQL?**

Use `EXPLAIN` and, where appropriate, `EXPLAIN ANALYZE` to inspect the execution plan and actual execution behavior.

## **14. Mentor's closing message**

A beginner developer writes SQL queries.

An experienced developer understands tables, relationships and constraints.

An industry-ready software engineer also understands how the database executes those queries.

**Remember:**

> A good database design stores data correctly. A good indexing strategy helps retrieve it efficiently.

**Next learning milestone:** Database Capability – Query Optimization and Execution Plans: reading `EXPLAIN ANALYZE`, understanding optimizer decisions, identifying bottlenecks and tuning real-world SQL queries.