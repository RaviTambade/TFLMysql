# **🌱 Transflower Mentor Session Notes**

## **Database Capability – 09: Database Triggers and Events**

**TAP | Database Engineering | Design Before Development | Mentor: Ravi Sir**

Learning theme: Automate database responsibilities without hiding business logic.

## **1. Mentor's goal**

By the end of this session, TAP students should be able to:

- Explain what a database trigger is.
- Understand `BEFORE INSERT`, `AFTER INSERT`, `BEFORE UPDATE` and `AFTER UPDATE`.
- Automatically maintain audit records.
- Create and test MySQL triggers.
- Understand MySQL scheduled events.
- Decide when to use a trigger, an application service, or a scheduled job.

## **2. Start with a business question**

Imagine that a TAP student attends a training session.

The React application sends attendance information to an ASP.NET Core Web API. The API validates the request and inserts a record into the MySQL `Attendance` table.

But the business owner asks:

> "Whenever attendance is recorded, can the database automatically maintain an audit record? What if a developer forgets to insert that audit record from the application?"

This is where a **database trigger** becomes useful.

A trigger allows the database to automatically execute predefined SQL statements when a specified database event occurs.

## **3. What is a database trigger?**

Think about a security alarm.

- A door opens.
- The sensor detects the event.
- The alarm activates automatically.

Nobody needs to remember to press the alarm button.

A database trigger works similarly.

- An INSERT, UPDATE or DELETE operation occurs.
- The database detects the event.
- The associated trigger executes automatically.

**Definition:** A database trigger is a stored database program that automatically executes when a specified event occurs on a table or view, subject to the database engine's supported trigger operations.

## **4. Trigger execution model**

MySQL supports row-level triggers. A trigger executes once for each affected row.

**Database trigger lifecycle**

```plaintext
Application
    |
    | INSERT / UPDATE / DELETE
    v
MySQL Database
    |
    v
Trigger Event Detected
    |
    v
BEFORE Trigger
    |
    v
Row Operation
    |
    v
AFTER Trigger
    |
    v
Transaction Commit
```

The AFTER trigger runs after the row operation, but still within the transaction. It does not mean the transaction has already committed.

### **Four important trigger types**

| Trigger       | When it executes         | Example                    |
| ------------- | ------------------------ | -------------------------- |
| BEFORE INSERT | Before a row is inserted | Validate or normalize data |
| AFTER INSERT  | After a row is inserted  | Create audit record        |
| BEFORE UPDATE | Before a row is updated  | Validate a status change   |
| AFTER UPDATE  | After a row is updated   | Record old and new values  |

MySQL also supports `BEFORE DELETE` and `AFTER DELETE`.

## **5. Practical lab: TFLCoMentor attendance audit**

### **Step 1: Create the database tables**

For this lab, use a simplified schema.

```sql
CREATE DATABASE IF NOT EXISTS TFLTriggerLab;
USE TFLTriggerLab;

CREATE TABLE Students (
    StudentId INT PRIMARY KEY AUTO_INCREMENT,
    FullName VARCHAR(100) NOT NULL,
    Email VARCHAR(150) NOT NULL UNIQUE
);

CREATE TABLE Attendance (
    AttendanceId INT PRIMARY KEY AUTO_INCREMENT,
    StudentId INT NOT NULL,
    SessionId INT NOT NULL,
    Status VARCHAR(20) NOT NULL,
    MarkedAt DATETIME DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT fk_attendance_student
        FOREIGN KEY (StudentId)
        REFERENCES Students(StudentId),

    CONSTRAINT uq_student_session
        UNIQUE (StudentId, SessionId),

    CONSTRAINT chk_attendance_status
        CHECK (Status IN (
            'Present', 'Late', 'Excused', 'Unexcused'
        ))
);

CREATE TABLE AttendanceAudit (
    AuditId INT PRIMARY KEY AUTO_INCREMENT,
    AttendanceId INT NOT NULL,
    StudentId INT NOT NULL,
    SessionId INT NOT NULL,
    Status VARCHAR(20) NOT NULL,
    ActionType VARCHAR(20) NOT NULL,
    ActionTime DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### **Step 2: Insert sample students**

```sql
INSERT INTO Students (FullName, Email)
VALUES
('Aarav Patil', 'aarav@example.com'),
('Sneha Joshi', 'sneha@example.com'),
('Rahul Shah', 'rahul@example.com');
```

### **Step 3: Create an AFTER INSERT trigger**

Business requirement:

Whenever a new attendance record is inserted, automatically create a corresponding audit record.

```sql
DELIMITER //

CREATE TRIGGER trg_Attendance_AfterInsert
AFTER INSERT ON Attendance
FOR EACH ROW
BEGIN
    INSERT INTO AttendanceAudit (
        AttendanceId,
        StudentId,
        SessionId,
        Status,
        ActionType
    )
    VALUES (
        NEW.AttendanceId,
        NEW.StudentId,
        NEW.SessionId,
        NEW.Status,
        'INSERT'
    );
END //

DELIMITER ;
```

**Understand&#x20;**`NEW`**:**

- `NEW.AttendanceId` means the newly inserted attendance ID.
- `NEW.StudentId` means the student ID in the new row.
- `NEW.Status` means the newly inserted attendance status.

For an UPDATE trigger, both `OLD` and `NEW` are available:

- `OLD.Status` = status before the update.
- `NEW.Status` = status after the update.

### **Step 4: Test the trigger**

```sql
INSERT INTO Attendance (
    StudentId,
    SessionId,
    Status
)
VALUES (1, 101, 'Present');
```

Now execute:

```sql
SELECT * FROM Attendance;

SELECT * FROM AttendanceAudit;
```

Expected outcome

One attendance row and one automatically generated audit row.

**Mentor asks:** Did the application explicitly insert into `AttendanceAudit`?

No. The database trigger did it automatically.

## **6. BEFORE INSERT: Validate data before storing it**

Suppose an application sends attendance status with unwanted spaces:

```plaintext
" Present "
```

We can use a `BEFORE INSERT` trigger to normalize the value and reject invalid statuses.

```sql
DELIMITER //

CREATE TRIGGER trg_Attendance_BeforeInsert
BEFORE INSERT ON Attendance
FOR EACH ROW
BEGIN
    SET NEW.Status = TRIM(NEW.Status);

    IF NEW.Status NOT IN (
        'Present', 'Late', 'Excused', 'Unexcused'
    ) THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Invalid attendance status';
    END IF;
END //

DELIMITER ;
```

Test it:

```sql
INSERT INTO Attendance (StudentId, SessionId, Status)
VALUES (2, 101, ' Present ');
```

The trigger removes the extra spaces before the row is stored.

Try an invalid status:

```sql
INSERT INTO Attendance (StudentId, SessionId, Status)
VALUES (3, 101, 'Holiday');
```

The database rejects the operation.

**Mentor explanation:** A `BEFORE` trigger can inspect and modify the incoming row using `NEW` before the database stores it. The table's CHECK constraint remains a useful second line of defence.

## **7. AFTER UPDATE: Track attendance corrections**

Now imagine a mentor marked a student as `Absent` in an earlier version of the system, but later discovers that the student was actually `Present`.

The business wants to know:

- What was the previous value?
- What is the new value?
- When did the correction happen?

This is an audit requirement.

### **Step 1: Extend the audit table**

Our earlier audit table stores the current status. Add two columns to capture changes:

```sql
ALTER TABLE AttendanceAudit
ADD COLUMN OldStatus VARCHAR(20) NULL,
ADD COLUMN NewStatus VARCHAR(20) NULL;
```

### **Step 2: Create an AFTER UPDATE trigger**

```sql
DELIMITER //

CREATE TRIGGER trg_Attendance_AfterUpdate
AFTER UPDATE ON Attendance
FOR EACH ROW
BEGIN
    IF OLD.Status <> NEW.Status THEN
        INSERT INTO AttendanceAudit (
            AttendanceId,
            StudentId,
            SessionId,
            Status,
            ActionType,
            OldStatus,
            NewStatus
        )
        VALUES (
            NEW.AttendanceId,
            NEW.StudentId,
            NEW.SessionId,
            NEW.Status,
            'UPDATE',
            OLD.Status,
            NEW.Status
        );
    END IF;
END //

DELIMITER ;
```

### **Step 3: Test the correction**

```sql
UPDATE Attendance
SET Status = 'Late'
WHERE StudentId = 1
  AND SessionId = 101;
```

Check the audit history:

```sql
SELECT
    AttendanceId,
    ActionType,
    OldStatus,
    NewStatus,
    ActionTime
FROM AttendanceAudit
ORDER BY AuditId;
```

You should see an INSERT audit record and an UPDATE audit record. The UPDATE record captures the previous and new statuses.

**What happened behind the scenes?**

```plaintext
UPDATE Attendance
     |
     v
BEFORE UPDATE trigger (if defined)
     |
     v
MySQL updates the row
     |
     v
AFTER UPDATE trigger
     |
     +---- OLD.Status = previous value
     |
     +---- NEW.Status = updated value
     |
     v
AttendanceAudit receives a record
```

**Important:** The audit INSERT is part of the same transaction as the attendance update. If the trigger fails, the original update also fails for transactional tables such as InnoDB.

## **8. BEFORE UPDATE: Protect business rules**

Suppose a mentor should not accidentally change attendance to an unsupported status.

We can validate the new value before the update:

```sql
DELIMITER //

CREATE TRIGGER trg_Attendance_BeforeUpdate
BEFORE UPDATE ON Attendance
FOR EACH ROW
BEGIN
    SET NEW.Status = TRIM(NEW.Status);

    IF NEW.Status NOT IN (
        'Present', 'Late', 'Excused', 'Unexcused'
    ) THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Invalid attendance status';
    END IF;
END //

DELIMITER ;
```

Try:

```sql
UPDATE Attendance
SET Status = 'Unknown'
WHERE AttendanceId = 1;
```

The database rejects the invalid update.

### **OLD and NEW: Remember the difference**

| Trigger operation | OLD           | NEW           |
| ----------------- | ------------- | ------------- |
| INSERT            | Not available | New row       |
| UPDATE            | Previous row  | Updated row   |
| DELETE            | Deleted row   | Not available |

In MySQL, `NEW` values can be assigned in `BEFORE INSERT` and `BEFORE UPDATE` triggers. They cannot be assigned in `AFTER` triggers.

## **9. What is a MySQL scheduled event?**

A trigger responds to a database operation.

But some business activities must happen based on time.

For example:

- Generate daily attendance summaries.
- Archive old operational records.
- Prepare weekly progress reports.
- Refresh reporting tables.
- Perform periodic database maintenance.

A **MySQL Event** is a scheduled database task that executes SQL statements at a specified time or recurring interval.

Think of it as a calendar reminder that can execute database work automatically.

### **Example: Daily attendance summary**

Business requirement:

Every day, calculate the previous day's attendance totals.

First create a summary table:

```sql
CREATE TABLE DailyAttendanceSummary (
    SummaryDate DATE PRIMARY KEY,
    TotalRecords INT NOT NULL,
    PresentCount INT NOT NULL,
    LateCount INT NOT NULL,
    ExcusedCount INT NOT NULL,
    UnexcusedCount INT NOT NULL,
    GeneratedAt DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

Now create a scheduled event:

```sql
SET GLOBAL event_scheduler = ON;
```

This setting may require appropriate database privileges and may need server configuration to persist after a restart.

```sql
DELIMITER //

CREATE EVENT ev_DailyAttendanceSummary
ON SCHEDULE EVERY 1 DAY
STARTS CURRENT_DATE + INTERVAL 1 DAY
DO
BEGIN
    INSERT INTO DailyAttendanceSummary (
        SummaryDate,
        TotalRecords,
        PresentCount,
        LateCount,
        ExcusedCount,
        UnexcusedCount
    )
    SELECT
        CURRENT_DATE - INTERVAL 1 DAY,
        COUNT(*),
        SUM(Status = 'Present'),
        SUM(Status = 'Late'),
        SUM(Status = 'Excused'),
        SUM(Status = 'Unexcused')
    FROM Attendance
    WHERE DATE(MarkedAt) = CURRENT_DATE - INTERVAL 1 DAY
    ON DUPLICATE KEY UPDATE
        TotalRecords = VALUES(TotalRecords),
        PresentCount = VALUES(PresentCount),
        LateCount = VALUES(LateCount),
        ExcusedCount = VALUES(ExcusedCount),
        UnexcusedCount = VALUES(UnexcusedCount),
        GeneratedAt = CURRENT_TIMESTAMP;
END //

DELIMITER ;
```

Check the event:

```sql
SHOW EVENTS;
```

Check generated summaries:

```sql
SELECT *
FROM DailyAttendanceSummary
ORDER BY SummaryDate DESC;
```

Lab note: The event is scheduled to run daily, starting at the next database date boundary. The summary uses the database server's date and time. For production, verify the server time zone, event scheduler configuration, and whether the reporting date should follow the business's local time zone.

## **10. Trigger vs Stored Procedure vs Event**

Students have already learned stored procedures and functions. Now compare all three.

| Feature                    | Trigger                      | Stored Procedure             | Scheduled Event           |
| -------------------------- | ---------------------------- | ---------------------------- | ------------------------- |
| Execution                  | Automatically on table event | Explicitly called            | Automatically by schedule |
| Main purpose               | React to row changes         | Perform a database operation | Perform time-based work   |
| Example                    | Audit attendance insert      | Mark attendance              | Daily summary             |
| Application call required? | No direct call               | Usually yes                  | No direct call            |

**Mentor asks:** Should we use a trigger for every business rule?

No. Triggers are useful for database-level responsibilities, but excessive trigger logic makes application behaviour difficult to understand and debug.

## **11. Where do triggers fit in TFLCoMentor?**

```plaintext
              TAP Student
                   |
                   v
             React Frontend
                   |
                   v
           ASP.NET Core Web API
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
          +--------+---------+
          |                  |
          v                  v
     Attendance          Trigger
       Table                 |
          |                  v
          |            AttendanceAudit
          |
          v
     Daily Event
          |
          v
  DailyAttendanceSummary
```

### **Responsibility boundaries**

- **React:** Captures attendance input and displays results.
- **ASP.NET Core Controller:** Receives HTTP requests.
- **Service:** Applies application workflow and authorization rules.
- **Repository:** Executes database operations.
- **MySQL constraints:** Protect data integrity.
- **MySQL triggers:** Automatically maintain selected database-level side effects.
- **MySQL events:** Execute scheduled database tasks.

**Important design lesson:** A trigger is not a replacement for application authorization. The database should not be the only place where you decide whether a particular mentor is allowed to mark attendance.

## **12. Important engineering considerations**

A good software engineer knows not only how to create triggers, but also when not to use them.

1. **Keep triggers small:** Audit logging and simple data consistency tasks are good candidates.
2. **Avoid hidden business workflows:** Complex approval processes should generally live in application services.
3. **Remember transaction behaviour:** If an audit trigger fails on an InnoDB table, the associated operation normally rolls back too.
4. **Avoid recursive designs:** MySQL does not allow a trigger to modify the same table that caused it to execute.
5. **Plan for concurrency:** A trigger does not replace unique constraints. Keep the unique `(StudentId, SessionId)` constraint to prevent duplicate attendance.
6. **Monitor scheduled events:** Check whether the event scheduler is enabled and whether events are succeeding.
7. **Protect audit history:** Restrict permissions so ordinary application users cannot casually modify or delete audit records.

Useful MySQL commands:

```sql
SHOW TRIGGERS;

SHOW CREATE TRIGGER trg_Attendance_AfterInsert;

SHOW EVENTS;

SHOW VARIABLES LIKE 'event_scheduler';

DROP TRIGGER IF EXISTS trg_Attendance_AfterInsert;

DROP EVENT IF EXISTS ev_DailyAttendanceSummary;
```

## **13. TAP practical assignment**



Hands-on lab

**Build an Attendance Audit and Automation Module**



**Business problem:** Transflower wants to maintain reliable attendance history. Whenever attendance is inserted or corrected, the system must automatically record the operation. Every day, it should generate an attendance summary.

### **Student implementation tasks**

1. Create the `Students`, `Attendance`, and `AttendanceAudit` tables.
2. Insert at least five sample students.
3. Create a `BEFORE INSERT` trigger to validate attendance status.
4. Create an `AFTER INSERT` trigger to record attendance creation.
5. Create a `BEFORE UPDATE` trigger to validate status changes.
6. Create an `AFTER UPDATE` trigger to record old and new values.
7. Create a daily attendance summary table.
8. Create a MySQL scheduled event to generate daily summaries.
9. Test valid and invalid attendance operations.
10. Submit SQL scripts and screenshots showing the results.

### **Assessment rubric**

| Assessment area                 | Marks   |
| ------------------------------- | ------- |
| Database design and constraints | 15      |
| BEFORE INSERT trigger           | 10      |
| AFTER INSERT audit trigger      | 15      |
| BEFORE UPDATE trigger           | 10      |
| AFTER UPDATE audit trigger      | 15      |
| Scheduled event                 | 15      |
| Testing and debugging           | 10      |
| Documentation and explanation   | 10      |
| **Total**                       | **100** |

## **14. Mentor knowledge check**

**Check your understanding**

0 / 4 answered

**1. When does an AFTER INSERT trigger execute?**

Before the INSERT statement

After the row is inserted

Only when called by an API

At midnight

**2. Which keyword refers to the previous row during an UPDATE trigger?**

NEW

OLD

CURRENT

PREVIOUS

**3. What is the primary purpose of a MySQL Event?**

React to an INSERT

Validate an email

Execute scheduled database tasks

Create a foreign key

**4. Which database feature should prevent duplicate attendance for the same student and session?**

A trigger alone

A UNIQUE constraint

A scheduled event

A stored function

Submit answers

## **15. Mentor's closing message**

Students, remember this:

A database is not merely a place where an application stores information. It can also protect data, maintain history, and automate selected responsibilities.

When a student marks attendance, the database can automatically record the audit history. When attendance changes, it can preserve the correction trail. At the end of the day, a scheduled event can prepare reporting information.

But engineering is about responsibility, not just automation.

**AI can suggest a trigger. A good engineer must decide whether that trigger belongs in the system design.**

The goal is not to write more SQL. The goal is to build reliable software.

## **16. Next TAP learning milestone**

**Database Capability – 10: Database Security, Users and Permissions**

Upcoming topics:

- MySQL users and roles.
- CREATE USER and GRANT.
- REVOKE and least privilege.
- Database authentication.
- Application connection security.
- SQL injection prevention.
- Prepared statements and parameterized queries.
- Securing the TFLCoMentor database.

**Business question for the next session:**

*"Should every developer, mentor, student and application component have unrestricted access to the entire TFLCoMentor database?"*

That question takes us from database engineering to database security.