# 11. Views

## Mentor's goal

Create a reusable, named query that presents data in a useful shape without copying the underlying rows.

## Create a view

```sql
CREATE VIEW paid_order_totals AS
SELECT
    o.order_id,
    o.customer_id,
    o.ordered_at,
    SUM(oi.quantity * oi.unit_price) AS total_amount
FROM orders AS o
JOIN order_items AS oi ON oi.order_id = o.order_id
WHERE o.status = 'PAID'
GROUP BY o.order_id, o.customer_id, o.ordered_at;
```

Use it like a table:

```sql
SELECT customer_id, SUM(total_amount) AS lifetime_paid
FROM paid_order_totals
GROUP BY customer_id;
```

## Good uses

- Give reports a stable, readable interface.
- Hide repetitive join and calculation logic.
- Expose only selected columns to a database account.

## Important limits

A standard MySQL view stores a query definition, not a materialized copy of its results. Querying a view may still execute substantial work. Some views are not updatable; aggregation, grouping, and joins commonly prevent straightforward updates.

Views are not automatically a security boundary if users can access the underlying tables. Set account privileges deliberately and test access as the intended user.

## Maintain views

Use descriptive names, document assumptions (especially filters), and update dependent views when table definitions change. `CREATE OR REPLACE VIEW` is useful in controlled deployments, but schema changes still need migration review.

## Try it

Create a view for order lines that includes order date, customer name, product name, quantity, and agreed unit price. Compare the view's query plan with the equivalent direct query.

## Remember

A view is a reusable query contract, not a performance guarantee or an automatic data copy.
# **🌱 Transflower Mentor Session Notes**

## **Database Capability – 07: Database Views**

**TAP | Database Engineering | MySQL | Design Before Development | Mentor: Ravi Sir**

### **1. Today's learning goal**

Imagine you are developing the **TFLCoMentor Attendance Management System**.

Every day, mentors want to see:

- Student name
- Email address
- Course name
- Total sessions conducted
- Sessions attended
- Attendance percentage

The required information is distributed across multiple database tables.

Should every developer write the same complex SQL JOIN query again and again?

Can we save that query and give it a meaningful name?

**Yes! That is where Database Views help us.**

### **2. What is a database view?**

A database view is a virtual table created using a SQL query.

Think of a view as a window through which we see selected information from one or more database tables.

[Shilla Millenium Archive — Tectonics Lab](https://images.openai.com/static-rsc-4/CLwkxyi8eLK-zbEZ1E7gHLY6biKebwMT9o0MFRuFy6xCcDW3neb7NyJASsrR-6qw4Spj4CEqgflrRoLDzfIPqanPMYSo0iOBh8hbU7bmwLPtMv5PZ_Bcu0Bq2yq11p7H2RP7tFhdGafxi0M85g8BDImbnsFNBBmH769fcaiLo_4?purpose=inline)

[tectonicslab.com](https://www.tectonicslab.com/shilla-millenium-archive?utm_source=chatgpt.com)

For example:

- The Students table stores student details.
- The Courses table stores course details.
- The Enrollments table connects students and courses.

Instead of repeatedly joining these tables, we can create a view named `StudentCourseView`.

```plaintext
             DATABASE
    +------------------------+
    |                        |
    |  Students              |
    |  Courses               |
    |  Enrollments           |
    |                        |
    +------------+-----------+
                 |
                 | SQL JOIN
                 v
       StudentCourseView
                 |
                 v
       Application / Reports
```

A view normally stores the query definition, not a separate copy of the underlying data. When queried, it retrieves data from its underlying tables.

### **3. Let's understand through a business example**

Suppose our TFLCoMentor database contains these tables.

**Students**

| StudentId | FullName | Email            |
| --------- | -------- | ---------------- |
| 1         | Amit     | amit\@email.com  |
| 2         | Priya    | priya\@email.com |
| 3         | Rahul    | rahul\@email.com |

**Courses**

| CourseId | CourseName        |
| -------- | ----------------- |
| 101      | C# Programming    |
| 102      | React Development |

**Enrollments**

| EnrollmentId | StudentId | CourseId |
| ------------ | --------- | -------- |
| 1            | 1         | 101      |
| 2            | 2         | 101      |
| 3            | 3         | 102      |

We want to display student names along with their course names.

Without a view, we write:

```sql
SELECT
    s.StudentId,
    s.FullName,
    s.Email,
    c.CourseName
FROM Students s
INNER JOIN Enrollments e
    ON s.StudentId = e.StudentId
INNER JOIN Courses c
    ON e.CourseId = c.CourseId;
```

Imagine writing this query in five different reports.

Can we simplify it?

### **4. Creating your first database view**

Use `CREATE VIEW`.

```sql
CREATE VIEW StudentCourseView AS
SELECT
    s.StudentId,
    s.FullName,
    s.Email,
    c.CourseName
FROM Students s
INNER JOIN Enrollments e
    ON s.StudentId = e.StudentId
INNER JOIN Courses c
    ON e.CourseId = c.CourseId;
```

That's it!

We have created a reusable database view.

Now query it like a normal table:

```sql
SELECT * FROM StudentCourseView;
```

Expected output:

| StudentId | FullName | Email            | CourseName        |
| --------- | -------- | ---------------- | ----------------- |
| 1         | Amit     | amit\@email.com  | C# Programming    |
| 2         | Priya    | priya\@email.com | C# Programming    |
| 3         | Rahul    | rahul\@email.com | React Development |

**Mentor's observation:** We have hidden the complexity of JOIN operations behind a meaningful database object.

### **5. Different types of database views**

For this lesson, understand three useful categories.

**A. Simple view**

A view based on a single table.

```sql
CREATE VIEW ActiveStudents AS
SELECT
    StudentId,
    FullName,
    Email
FROM Students
WHERE IsActive = TRUE;
```

Query:

```sql
SELECT * FROM ActiveStudents;
```

**B. Complex view**

A view based on multiple tables, joins or aggregate functions.

```sql
CREATE VIEW CourseEnrollmentSummary AS
SELECT
    c.CourseId,
    c.CourseName,
    COUNT(e.StudentId) AS TotalStudents
FROM Courses c
LEFT JOIN Enrollments e
    ON c.CourseId = e.CourseId
GROUP BY
    c.CourseId,
    c.CourseName;
```

Query:

```sql
SELECT * FROM CourseEnrollmentSummary;
```

**C. Materialized view concept**

A materialized view stores the result of a query physically and needs a refresh strategy.

Important MySQL distinction: MySQL does not provide native materialized views like some other database systems. We can implement a similar reporting structure using a summary table and scheduled refresh logic.

### **6. Attendance report using a database view**

Now let's apply this concept to our actual TFLCoMentor business problem.

Suppose we have:

```plaintext
Students
   |
   | StudentId
   |
Attendance
   |
   | SessionId
   |
Sessions
```

We want to generate student-wise attendance statistics.

**Create the view:**

```sql
CREATE VIEW StudentAttendanceSummary AS
SELECT
    s.StudentId,
    s.FullName,

    COUNT(a.AttendanceId) AS TotalSessions,

    SUM(
        CASE
            WHEN a.Status = 'Present' THEN 1
            ELSE 0
        END
    ) AS PresentSessions,

    SUM(
        CASE
            WHEN a.Status = 'Late' THEN 1
            ELSE 0
        END
    ) AS LateSessions

FROM Students s

LEFT JOIN Attendance a
    ON s.StudentId = a.StudentId

GROUP BY
    s.StudentId,
    s.FullName;
```

Query the view:

```sql
SELECT *
FROM StudentAttendanceSummary;
```

We can also filter the view:

```sql
SELECT *
FROM StudentAttendanceSummary
WHERE PresentSessions < 10;
```

This is useful when mentors want to identify students who may need guidance.

Note: This example counts attendance records, not necessarily every scheduled session. A student with no attendance records will have zero counts. For a true attendance percentage, compare attendance records against the sessions the student was expected to attend.

### **7. Views as an abstraction layer**

One important software engineering concept is **abstraction**.

A view hides the internal complexity of data retrieval and presents a simplified interface to the consumer.

```plaintext
       React Dashboard
              |
              v
       ASP.NET Core API
              |
              v
       AttendanceService
              |
              v
       Repository Layer
              |
              v
       StudentAttendanceSummary
              |
       +------+------+
       |             |
       v             v
    Students     Attendance
                     |
                   Sessions
```

The application can query the view rather than reconstructing the same JOIN and aggregation logic everywhere.

However, a view is not automatically a security boundary. Database permissions and application authorization must still be designed correctly.

### **8. Updating and managing views**

**Replace an existing view**

```sql
CREATE OR REPLACE VIEW ActiveStudents AS
SELECT
    StudentId,
    FullName,
    Email
FROM Students
WHERE IsActive = TRUE;
```

**Inspect the view definition**

```sql
SHOW CREATE VIEW ActiveStudents;
```

**Delete a view**

```sql
DROP VIEW ActiveStudents;
```

Dropping a view does not delete the underlying tables or their records.

### **9. Can we INSERT or UPDATE through a view?**

Some simple views are updatable.

For example:

```sql
CREATE VIEW StudentContactView AS
SELECT
    StudentId,
    FullName,
    Email
FROM Students;
```

In suitable circumstances:

```sql
UPDATE StudentContactView
SET Email = 'amit.new@email.com'
WHERE StudentId = 1;
```

This updates the underlying `Students` table.

But views containing `GROUP BY`, aggregate functions, `DISTINCT`, or certain joins are generally not directly updatable.

**Mentor's advice:** Use views primarily for data retrieval and reporting. For business operations such as marking attendance, prefer explicit application services or carefully designed stored procedures.

### **10. Practical TAP lab**

Hands-on assignment

**Problem statement: Develop a Mentor Dashboard using database views.**

Create the following views:

| View name                | Business requirement                                |
| ------------------------ | --------------------------------------------------- |
| ActiveStudents           | Display active students                             |
| StudentCourseView        | Display student and course details                  |
| CourseEnrollmentSummary  | Show course-wise student count                      |
| StudentAttendanceSummary | Show student-wise attendance                        |
| MentorAttendanceReport   | Show attendance information for mentor-led sessions |

For each view:

1. Write the `CREATE VIEW` statement.
2. Execute `SELECT * FROM view_name`.
3. Verify the result.
4. Apply a `WHERE` condition.
5. Explain which underlying tables are involved.

**Expected deliverables:**

- SQL script containing five views.
- Screenshots of query results.
- ER diagram showing the underlying tables.
- Short explanation of how views simplify application development.

### **11. Knowledge check**

**TAP Database Quiz**

0 / 4 answered

**1. What is a database view?**

A physical copy of a table

A virtual table based on a query

A database backup

An index



**2. Which SQL command creates a view?**

CREATE TABLE

CREATE INDEX

CREATE VIEW

CREATE DATABASE



**3. Does MySQL support native materialized views?**

Yes

No



**4. What happens when we drop a view?**

Underlying tables are deleted

Underlying records are deleted

Only the view is removed

The database is removed



Check my answers

### **12. Mentor's closing thought**

Think about a large software application.

Different developers need different representations of the same business data:

- Mentor wants attendance information.
- Student wants personal progress.
- Admin wants batch statistics.
- Employer may want placement-readiness reports.

The underlying data remains the same, but the way we present it changes.

**A database view provides a reusable window into business data.**

As software engineers, we should learn to separate how data is stored from how data is presented.

### **Next learning milestone**

**Database Capability – 08: Stored Procedures and Functions**

We will explore:

- What is a stored procedure?
- What is a database function?
- Parameters: IN, OUT and INOUT.
- Reusable business operations in MySQL.
- Calling stored procedures from ASP.NET Core.

*Our next business question: Can we ask the database to execute a complete attendance-report operation using one reusable command?*