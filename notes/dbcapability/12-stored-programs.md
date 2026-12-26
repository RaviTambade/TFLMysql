# **🌱 Transflower Mentor Session Notes**

## **Database Capability – 08: Stored Procedures and Functions**

**TAP | Database Engineering | MySQL | Design Before Development | Mentor: Ravi Sir**

### **1. Today's learning goal**

Imagine we are developing the TFLCoMentor Attendance Management System.

Every morning, a mentor performs several database operations:

1. Find a student.
2. Check the student's enrollment.
3. Record attendance.
4. Prevent duplicate attendance.
5. Generate attendance reports.

Should the developer write the same SQL statements repeatedly in different application methods?

Can we define reusable database operations and execute them whenever required?

**Yes! We use Stored Procedures and Functions.**

### **2. What is a stored procedure?**

A stored procedure is a named collection of SQL statements stored inside the database.

Think of it as a reusable recipe.

[female chef in uniform reading recipe book while colleague cooking on background in restaurant kitchen](https://images.openai.com/static-rsc-4/N-J3pPwVEdCi26zqh5qwNXmimNyVpUAAEp8U92PDQ-B4UnW0TTU1uqRdp534CIoz5hAqdFdF2JP5cmMInj03yJgK-a7y-rEzn-lpbjk8xYubLdGZvz4m32q_yJNWfpyrpaBsWOmWcQL8TwN_uWaGiXUrlWcKiTH3BobqtPqJRKk7flwfpQrA0v34jb615x7t?purpose=inline)

A recipe contains multiple steps. Similarly, a stored procedure contains multiple SQL operations.

For example:

```plaintext
       ASP.NET Core API
              |
              v
       Call Stored Procedure
              |
              v
       MarkStudentAttendance
              |
       +------+------+
       |             |
       v             v
  Validate       Insert
  Student       Attendance
       |             |
       +------+------+
              |
              v
       Return Result
```

Instead of sending multiple SQL statements separately, the application can call a single stored procedure.

### **3. Creating your first stored procedure**

Let's use the TFLCoMentor database.

Suppose we want to retrieve all active students.

```sql
DELIMITER //

CREATE PROCEDURE GetActiveStudents()
BEGIN

    SELECT
        StudentId,
        FullName,
        Email
    FROM Students
    WHERE IsActive = TRUE;

END //

DELIMITER ;
```

Let's understand the syntax:

| Keyword          | Purpose                                      |
| ---------------- | -------------------------------------------- |
| CREATE PROCEDURE | Defines a stored procedure                   |
| BEGIN            | Starts procedure body                        |
| SELECT           | Executes query                               |
| END              | Ends procedure                               |
| DELIMITER        | Changes the MySQL client statement delimiter |

Execute the procedure:

```sql
CALL GetActiveStudents();
```

**Mentor observation:** We have converted a SQL query into a reusable database operation.

### **4. Stored procedure with input parameters**

Suppose a mentor wants to retrieve details of one particular student.

Instead of retrieving all students, we can pass a StudentId.

```sql
DELIMITER //

CREATE PROCEDURE GetStudentById(
    IN p_StudentId INT
)
BEGIN

    SELECT
        StudentId,
        FullName,
        Email
    FROM Students
    WHERE StudentId = p_StudentId;

END //

DELIMITER ;
```

Execute:

```sql
CALL GetStudentById(10);
```

Here:

- `IN` means the caller supplies a value.
- `p_StudentId` is the input parameter.
- The procedure uses that value in its SQL query.

### **5. Stored procedure with IN, OUT and INOUT**

MySQL supports three parameter modes.

| Parameter | Meaning                      | Example          |
| --------- | ---------------------------- | ---------------- |
| IN        | Receives a value             | StudentId        |
| OUT       | Returns a value              | Total attendance |
| INOUT     | Receives and returns a value | Updated counter  |

**Example A: IN parameter**

```sql
DELIMITER //

CREATE PROCEDURE GetStudentCountByStatus(
    IN p_Status VARCHAR(20)
)
BEGIN

    SELECT COUNT(*) AS TotalStudents
    FROM Students
    WHERE IsActive = TRUE;

END //

DELIMITER ;
```

This example illustrates an input parameter, although the query does not yet use it. A more appropriate status-specific example would query a status column in a student-related table.

**Example B: OUT parameter**

Let's calculate the number of attendance records for a student.

```sql
DELIMITER //

CREATE PROCEDURE GetAttendanceCount(
    IN p_StudentId INT,
    OUT p_Total INT
)
BEGIN

    SELECT COUNT(*)
    INTO p_Total
    FROM Attendance
    WHERE StudentId = p_StudentId;

END //

DELIMITER ;
```

Call it:

```sql
CALL GetAttendanceCount(10, @total);

SELECT @total AS TotalAttendanceRecords;
```

The `@total` variable receives the output value.

**Example C: INOUT parameter**

```sql
DELIMITER //

CREATE PROCEDURE IncreaseCounter(
    INOUT p_Counter INT
)
BEGIN

    SET p_Counter = p_Counter + 1;

END //

DELIMITER ;
```

Execute:

```sql
SET @counter = 10;

CALL IncreaseCounter(@counter);

SELECT @counter;
```

Expected output:

```plaintext
11
```

### **6. What is a database function?**

A function is a reusable database program that returns a value.

Think about a calculator.

You provide inputs, it performs a calculation and returns a result.

For example:

```plaintext
       Student Attendance
                |
                v
       Attendance Percentage
                |
                v
        Function Executes
                |
                v
          Returns 85%
```

Let's create a function that calculates attendance percentage.

```sql
DELIMITER //

CREATE FUNCTION CalculateAttendancePercentage(
    p_Present INT,
    p_Total INT
)
RETURNS DECIMAL(5,2)
DETERMINISTIC
BEGIN

    DECLARE v_Percentage DECIMAL(5,2);

    IF p_Total = 0 THEN
        RETURN 0;
    END IF;

    SET v_Percentage =
        (p_Present * 100.0) / p_Total;

    RETURN v_Percentage;

END //

DELIMITER ;
```

Execute:

```sql
SELECT CalculateAttendancePercentage(17, 20)
    AS AttendancePercentage;
```

Expected output:

85.00%

A function can also be used within a query:

```sql
SELECT
    StudentId,
    CalculateAttendancePercentage(17, 20)
        AS AttendancePercentage
FROM Students;
```

Here, the same example percentage is calculated for each returned row; a production report would pass each student's actual attendance counts.

### **7. Stored procedure vs function**

This is an important interview and engineering concept.

| Feature                | Stored Procedure                          | Function                     |
| ---------------------- | ----------------------------------------- | ---------------------------- |
| Main purpose           | Execute an operation                      | Calculate and return a value |
| Invocation             | CALL                                      | SELECT or expression         |
| Return value           | Can return result sets and OUT parameters | Returns one value            |
| Parameters             | IN, OUT, INOUT                            | Input parameters             |
| Used in SQL expression | No                                        | Yes, subject to restrictions |
| Typical example        | Mark attendance                           | Calculate percentage         |

**Remember:**

- Procedure = Perform an operation.
- Function = Calculate and return a value.

### **8. Real-world example: Mark attendance**

Let's build a reusable attendance operation.

Business rules:

1. Student must exist.
2. Session must exist.
3. Attendance status must be valid.
4. Duplicate attendance must be prevented.
5. Attendance and audit information must be saved together.

First, assume our `Attendance` and `AttendanceAudit` tables from the previous session exist.

```sql
DELIMITER //

CREATE PROCEDURE MarkAttendance(
    IN p_StudentId INT,
    IN p_SessionId INT,
    IN p_Status VARCHAR(20)
)
BEGIN

    DECLARE v_StudentCount INT DEFAULT 0;
    DECLARE v_SessionCount INT DEFAULT 0;

    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        ROLLBACK;
        RESIGNAL;
    END;

    START TRANSACTION;

    SELECT COUNT(*)
    INTO v_StudentCount
    FROM Students
    WHERE StudentId = p_StudentId;

    SELECT COUNT(*)
    INTO v_SessionCount
    FROM Sessions
    WHERE SessionId = p_SessionId;

    IF v_StudentCount = 0 THEN
        SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'Student does not exist';
    END IF;

    IF v_SessionCount = 0 THEN
        SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'Session does not exist';
    END IF;

    IF p_Status NOT IN (
        'Present',
        'Late',
        'Excused',
        'Unexcused'
    ) THEN
        SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'Invalid attendance status';
    END IF;

    INSERT INTO Attendance (
        StudentId,
        SessionId,
        Status
    )
    VALUES (
        p_StudentId,
        p_SessionId,
        p_Status
    );

    INSERT INTO AttendanceAudit (
        StudentId,
        ActionName
    )
    VALUES (
        p_StudentId,
        'Attendance Marked'
    );

    COMMIT;

END //

DELIMITER ;
```

Execute:

```sql
CALL MarkAttendance(1, 1, 'Present');
```

The procedure uses a transaction, so the attendance and audit inserts succeed together or roll back together.

The unique constraint on `(StudentId, SessionId)` remains important. It protects against duplicate attendance even if two mentors attempt to record it concurrently.

For production, we would also consider:

- Whether the student is enrolled in the session's course.
- Whether the session is open for attendance.
- Who recorded the attendance.
- Whether a correction is allowed.
- How duplicate-key errors are reported to the API.

### **9. Connecting stored procedures with ASP.NET Core**

Our React application does not need to know the internal SQL implementation.

It sends a request to the Web API.

```plaintext
       React Attendance Form
                 |
                 v
       AttendanceController
                 |
                 v
        AttendanceService
                 |
                 v
       AttendanceRepository
                 |
                 v
        MySQL Stored Procedure
                 |
                 v
          MarkAttendance()
                 |
           +-----+-----+
           |           |
           v           v
       Attendance    Audit
           |           |
           +-----+-----+
                 |
                 v
          Transaction
                 |
                 v
          Result to API
```

An ASP.NET Core application can invoke the stored procedure using ADO.NET.

Example using MySqlConnector:

```bash
dotnet add package MySqlConnector
```

Repository method:

```csharp
using MySqlConnector;
using System.Data;

public async Task MarkAttendanceAsync(
    int studentId,
    int sessionId,
    string status)
{
    await using var connection =
        new MySqlConnection(_connectionString);

    await connection.OpenAsync();

    await using var command =
        new MySqlCommand("MarkAttendance", connection);

    command.CommandType = CommandType.StoredProcedure;

    command.Parameters.AddWithValue(
        "p_StudentId", studentId);

    command.Parameters.AddWithValue(
        "p_SessionId", sessionId);

    command.Parameters.AddWithValue(
        "p_Status", status);

    await command.ExecuteNonQueryAsync();
}
```

This is an illustrative repository method. In a real project, inject the connection string through configuration, use parameter types and sizes deliberately, and map database errors to meaningful API responses.

### **10. When should we use stored procedures?**

Stored procedures are useful when:

- A database operation is reused by multiple applications.
- Complex SQL operations need to run close to the data.
- A reporting operation contains multiple queries.
- Database permissions should expose specific operations rather than unrestricted table access.
- A team wants to centralize certain database operations.

However, not every business rule belongs in the database.

For TFLCoMentor, we should keep the architecture understandable:

| Layer                   | Responsibility                                         |
| ----------------------- | ------------------------------------------------------ |
| React                   | User interaction                                       |
| ASP.NET Core Controller | HTTP request handling                                  |
| Service                 | Business workflow and validation                       |
| Repository              | Database communication                                 |
| MySQL                   | Data integrity, queries and selected stored operations |

**Mentor's advice:** Don't move every business rule into stored procedures. Choose the right place for each responsibility.

### **11. TAP practical assignment**

Hands-on lab

**Problem statement: Develop reusable database operations for TFLCoMentor.**

Create the following stored procedures:

| Procedure                  | Requirement                          |
| -------------------------- | ------------------------------------ |
| GetActiveStudents          | Retrieve active students             |
| GetStudentById             | Retrieve one student                 |
| GetAttendanceCount         | Return attendance count using OUT    |
| MarkAttendance             | Record attendance with transaction   |
| GetCourseEnrollmentSummary | Return course-wise enrollment report |

Create these functions:

| Function                      | Requirement                           |
| ----------------------------- | ------------------------------------- |
| CalculateAttendancePercentage | Calculate percentage                  |
| GetAttendanceCategory         | Return a category based on percentage |

For `GetAttendanceCategory`, use this business rule:

- 90% or above: Excellent
- 75% to below 90%: Good
- 60% to below 75%: Needs Attention
- Below 60%: Critical

**Expected deliverables:**

1. SQL script.
2. Stored procedure execution screenshots.
3. Function execution screenshots.
4. ASP.NET Core repository integration.
5. Explanation of procedure vs function.

### **12. Assessment rubric**

| Assessment area                | Marks   |
| ------------------------------ | ------- |
| Stored procedure creation      | 20      |
| IN, OUT and INOUT parameters   | 15      |
| Function implementation        | 15      |
| Transaction and error handling | 20      |
| ASP.NET Core integration       | 20      |
| Documentation                  | 10      |
| **Total**                      | **100** |

### **13. Knowledge check**

**TAP Database Quiz**

0 / 4 answered

**1. Which command executes a MySQL stored procedure?**

SELECT

CALL

EXECUTE VIEW

CREATE



**2. Which parameter mode returns a value to the caller?**

IN

OUT

LOCAL

STATIC



**3. What does a MySQL function return?**

A required value

A database server

A table definition only

A transaction



**4. Which is a suitable example of a database function?**

Mark attendance

Delete a course

Calculate attendance percentage

Create a student



Check my answers

### **14. Mentor's closing thought**

A SQL query solves a data retrieval problem.

A stored procedure packages a reusable database operation.

A function packages a reusable calculation.

As software engineers, we must learn to recognize repeated operations and design reusable solutions.

**Don't repeat SQL everywhere. Understand the business operation, identify the right abstraction, and implement it in the right layer.**

### **Next learning milestone**

**Database Capability – 09: Database Triggers and Events**

We will explore:

- What is a database trigger?
- BEFORE INSERT and AFTER INSERT.
- BEFORE UPDATE and AFTER UPDATE.
- Automatic audit logging.
- MySQL scheduled events.
- Where triggers fit into TFLCoMentor.

*Our next business question: When attendance is inserted into the database, can the database automatically create an audit record without the application explicitly requesting it?*