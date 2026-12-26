# **Database Capability – 07**

## **SQL Joins and Advanced Reporting**

**TAP | Database Engineering | Relational Thinking | Mentor: Ravi Sir**

### **1. Mentor's goal**

Understand how to retrieve meaningful information from multiple related database tables.

Until now, students have queried individual tables. But real-world business applications rarely store all information in one table.

Consider TFLCoMentor.

- Student details are stored in `Students`.
- Course details are stored in `Courses`.
- Enrollment details are stored in `Enrollments`.
- Mentor details are stored in `Mentors`.

Management wants to answer:

- Which students are enrolled in which courses?
- Which mentor teaches a particular course?
- Which students have not enrolled in any course?
- How many students are enrolled in each course?

To answer these questions, we need **SQL JOINs**.

### **2. Start with a business story**

Imagine a Transflower classroom.

One register contains student information. Another contains course information. A third register records which student enrolled in which course.

How do we connect these registers?

We use common identifiers.

**Students**

| StudentId | StudentName |
| --------- | ----------- |
| 1         | Amit        |
| 2         | Sneha       |
| 3         | Rahul       |
| 4         | Priya       |

**Courses**

| CourseId | CourseName |
| -------- | ---------- |
| 101      | C#         |
| 102      | React      |
| 103      | Python     |

**Enrollments**

| EnrollmentId | StudentId | CourseId |
| ------------ | --------- | -------- |
| 1            | 1         | 101      |
| 2            | 1         | 102      |
| 3            | 2         | 101      |
| 4            | 3         | 103      |

The `StudentId` and `CourseId` columns connect these tables.

### **3. What is a JOIN?**

A JOIN combines rows from two or more tables using a related column.

Think of a JOIN as connecting two pieces of a puzzle.

**Students**

StudentId, Name

**Courses**

CourseId, Name

**Enrollments**

StudentId + CourseId

**Combined Student-Course Report**

Student name + course name

### **4. Prepare the MySQL database**

Let's create a small learning environment.

```sql
CREATE DATABASE TAP_Join_DB;
USE TAP_Join_DB;

CREATE TABLE Students (
    StudentId INT PRIMARY KEY,
    StudentName VARCHAR(100) NOT NULL
);

CREATE TABLE Courses (
    CourseId INT PRIMARY KEY,
    CourseName VARCHAR(100) NOT NULL
);

CREATE TABLE Enrollments (
    EnrollmentId INT PRIMARY KEY,
    StudentId INT NOT NULL,
    CourseId INT NOT NULL,

    FOREIGN KEY (StudentId)
        REFERENCES Students(StudentId),

    FOREIGN KEY (CourseId)
        REFERENCES Courses(CourseId)
);
```

Insert sample records:

```sql
INSERT INTO Students VALUES
(1, 'Amit'),
(2, 'Sneha'),
(3, 'Rahul'),
(4, 'Priya');

INSERT INTO Courses VALUES
(101, 'C#'),
(102, 'React'),
(103, 'Python');

INSERT INTO Enrollments VALUES
(1, 1, 101),
(2, 1, 102),
(3, 2, 101),
(4, 3, 103);
```

### **5. INNER JOIN – Find matching records**

**Business question:** Show students and the courses in which they are enrolled.

```sql
SELECT
    Students.StudentName,
    Courses.CourseName
FROM Students
INNER JOIN Enrollments
    ON Students.StudentId = Enrollments.StudentId
INNER JOIN Courses
    ON Enrollments.CourseId = Courses.CourseId;
```

Expected result:

| StudentName | CourseName |
| ----------- | ---------- |
| Amit        | C#         |
| Amit        | React      |
| Sneha       | C#         |
| Rahul       | Python     |

Notice that Priya is not included because she has no enrollment record.

**Mentor explanation:** INNER JOIN returns only rows that satisfy the join conditions.

### **6. LEFT JOIN – Find all students, even without enrollment**

**Business question:** Show every student and their course, including students who have not enrolled.

```sql
SELECT
    Students.StudentName,
    Courses.CourseName
FROM Students
LEFT JOIN Enrollments
    ON Students.StudentId = Enrollments.StudentId
LEFT JOIN Courses
    ON Enrollments.CourseId = Courses.CourseId;
```

Expected result:

| StudentName | CourseName |
| ----------- | ---------- |
| Amit        | C#         |
| Amit        | React      |
| Sneha       | C#         |
| Rahul       | Python     |
| Priya       | NULL       |

Priya appears because LEFT JOIN preserves all records from the left table.

**Find only students who have not enrolled:**

```sql
SELECT
    Students.StudentId,
    Students.StudentName
FROM Students
LEFT JOIN Enrollments
    ON Students.StudentId = Enrollments.StudentId
WHERE Enrollments.EnrollmentId IS NULL;
```

This is a very useful business query.

### **7. RIGHT JOIN – Preserve all records from the right table**

**Business question:** Show all courses, including courses with no enrolled students.

```sql
SELECT
    Students.StudentName,
    Courses.CourseName
FROM Enrollments
RIGHT JOIN Courses
    ON Enrollments.CourseId = Courses.CourseId
LEFT JOIN Students
    ON Enrollments.StudentId = Students.StudentId;
```

Python has no enrollment in our sample, so the report includes Python only when it has no matching enrollment; in our data, Python has Rahul enrolled. React and C# also have enrollments.

To demonstrate an unmatched course, insert another course:

```sql
INSERT INTO Courses
VALUES (104, 'Java');
```

Now Java appears in the RIGHT JOIN output with a NULL student name.

**Remember:** RIGHT JOIN preserves all rows from the right-side table. The same result can often be written by reversing the table order and using LEFT JOIN.

### **8. CROSS JOIN – Generate combinations**

Imagine we have four students and three courses.

What if management wants to generate every possible student-course combination?

```sql
SELECT
    Students.StudentName,
    Courses.CourseName
FROM Students
CROSS JOIN Courses;
```

Result: 4 × 4 = 16 combinations after adding Java.

CROSS JOIN returns the Cartesian product of the two tables.

It is useful for generating combinations, schedules and test data, but can create very large result sets.

### **9. SELF JOIN – A table joins with itself**

Consider an employee management system.

Each employee has a manager, and the manager is also an employee.

`Employees` table:

| EmployeeId | EmployeeName | ManagerId |
| ---------- | ------------ | --------- |
| 1          | Ravi         | NULL      |
| 2          | Amit         | 1         |
| 3          | Sneha        | 1         |
| 4          | Rahul        | 2         |

SQL query:

```sql
SELECT
    Employee.EmployeeName AS Employee,
    Manager.EmployeeName AS Manager
FROM Employees Employee
LEFT JOIN Employees Manager
    ON Employee.ManagerId = Manager.EmployeeId;
```

The same table participates twice using different aliases.

This is called a SELF JOIN.

### **10. Comparison of SQL JOIN types**

| JOIN type  | What it returns                             |
| ---------- | ------------------------------------------- |
| INNER JOIN | Matching records from both sides            |
| LEFT JOIN  | All left records and matching right records |
| RIGHT JOIN | All right records and matching left records |
| CROSS JOIN | Every possible combination                  |
| SELF JOIN  | A table joined with itself                  |

[What are SQL Joins? Types of SQL joins explained - DEV Community](https://images.openai.com/static-rsc-4/9UeePMbfm7LPmoLDYF36dE3RPGiHJ1gwmyQAQdyW00d-n0yGjA9QkSfHSaqQHpYTvdGBiuDlNM7QfeHCo1jeQb_00jdSukCf8XAdnAY5ZHDh10YxnSyEnXxIMlcmR9VrNClWghxaRR0GE-HsaY17Ht2IVUIq1PvDN6CTn43AqGc?purpose=inline)

[dev.to](https://dev.to/educative/what-are-sql-joins-types-of-sql-joins-explained-5ci5?utm_source=chatgpt.com)

Note: MySQL does not support `FULL OUTER JOIN` directly. It can be emulated with LEFT JOIN and RIGHT JOIN combined using `UNION` where appropriate.

### **11. Advanced reporting – JOIN + GROUP BY**

Now let's combine our previous session's knowledge of aggregation with JOINs.

**Business question:** How many students are enrolled in each course?

```sql
SELECT
    Courses.CourseName,
    COUNT(Enrollments.StudentId) AS TotalStudents
FROM Courses
LEFT JOIN Enrollments
    ON Courses.CourseId = Enrollments.CourseId
GROUP BY
    Courses.CourseId,
    Courses.CourseName
ORDER BY TotalStudents DESC;
```

Why use LEFT JOIN?

Because management wants to see courses even when nobody has enrolled.

**Business question:** Find courses with more than one student.

```sql
SELECT
    Courses.CourseName,
    COUNT(Enrollments.StudentId) AS TotalStudents
FROM Courses
INNER JOIN Enrollments
    ON Courses.CourseId = Enrollments.CourseId
GROUP BY
    Courses.CourseId,
    Courses.CourseName
HAVING COUNT(Enrollments.StudentId) > 1;
```

### **12. JOINs in a real-world application**

How does this help TFLCoMentor?

Imagine a mentor opening the student dashboard and selecting a course.

The application needs to display:

- Student name
- Course name
- Enrollment date
- Mentor name
- Attendance percentage

These facts may live in different tables.

```plaintext
React Dashboard
      |
      v
ASP.NET Core Web API
      |
      v
EnrollmentService
      |
      v
EnrollmentRepository
      |
      v
       MySQL
      |
      +---- Students
      |
      +---- Enrollments
      |
      +---- Courses
      |
      +---- Mentors
      |
      +---- Attendance
      |
      v
Combined SQL Report
      |
      v
JSON Response
      |
      v
React Student-Course Dashboard
```

**Important engineering lesson:** The JOIN belongs in the data retrieval/query layer. The service layer can apply business rules, and the API returns a useful response to the frontend.

### **13. TAP hands-on assignment**



Practical Lab

**Build a Student Enrollment Reporting System**



Create these tables:

1. Students
2. Courses
3. Mentors
4. Enrollments

Implement the following business questions:

| No. | Business question                                | SQL capability      |
| --- | ------------------------------------------------ | ------------------- |
| 1   | List students and enrolled courses               | INNER JOIN          |
| 2   | List all students, including unenrolled students | LEFT JOIN           |
| 3   | Find students without enrollment                 | LEFT JOIN + IS NULL |
| 4   | List all courses, including empty courses        | LEFT JOIN           |
| 5   | Count students per course                        | JOIN + GROUP BY     |
| 6   | Find courses with more than five students        | JOIN + HAVING       |
| 7   | Show every possible student-course combination   | CROSS JOIN          |
| 8   | Show employees and their managers                | SELF JOIN           |
| 9   | Display course, mentor and student details       | Multiple JOINs      |
| 10  | Generate a student enrollment report             | JOIN + ORDER BY     |

**Expected deliverables**

- MySQL database creation script.
- At least 10 students and 4 courses.
- Sample enrollment records.
- Ten SQL queries with output screenshots.
- A short explanation of why each JOIN was selected.

### **14. Knowledge check**

**SQL JOIN assessment**

0/5 answered

**1. Which JOIN returns only matching records from both tables?**

LEFT JOIN

INNER JOIN

CROSS JOIN

**2. Which JOIN preserves all rows from the left table?**

LEFT JOIN

RIGHT JOIN

INNER JOIN

**3. How do you find students without enrollment?**

WHERE StudentId = NULL

WHERE EnrollmentId IS NULL after LEFT JOIN

HAVING COUNT(\*) = 0

**4. What is the result of a CROSS JOIN between 4 and 3 rows?**

7 rows

12 rows

4 rows

**5. What is a SELF JOIN?**

Joining two databases

Joining a table with itself

Joining without a condition

Submit answers

### **15. Mentor's closing thought**

> A beginner queries tables. An intermediate developer connects tables. An experienced engineer understands the relationships behind the data.

JOINs teach an important software engineering principle: **business information is distributed across related entities, but business decisions require a connected view.**

**Next TAP learning milestone – Database Views and Virtual Tables**

We will learn how to save reusable SQL queries as database views, simplify complex reporting, create role-oriented data access, and understand how views help application developers.