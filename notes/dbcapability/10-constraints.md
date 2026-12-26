# **🌱 Transflower Mentor Session Notes**

# **Database Capability – 05: Database Constraints**

**TAP | Database Engineering | Design Before Development | Mentor: Ravi Sir**

*Focus: Protecting data integrity through database constraints.*

## **1. Today's learning goal**

Imagine we are building the TFLCoMentor Attendance Management System.

We have 40 students attending daily sessions. A mentor records attendance, and the system stores it in MySQL.

Now consider these situations:

- A student registers without an email address.
- Two students register using the same email.
- Attendance is recorded for a student who does not exist.
- The same student is marked Present twice for one session.
- Someone enters an invalid attendance status such as `Holiday`.

**Mentor asks:** Should we depend only on React validation or ASP.NET Core validation to prevent these mistakes?

No. The database must also protect important business rules.

**Today's principle: Constraints protect data integrity.**

## **2. What are database constraints?**

A database constraint is a rule applied to a table or column to ensure that only valid data can be stored.

Think of a classroom.

- Every student must have a roll number.
- Two students cannot have the same roll number.
- Attendance must belong to a registered student.
- Attendance status must be valid.

A database constraint enforces similar rules automatically.

## **3. Types of database constraints**

| Constraint  | Purpose                       | Example                 |
| ----------- | ----------------------------- | ----------------------- |
| PRIMARY KEY | Uniquely identifies each row  | StudentId               |
| NOT NULL    | Makes a value mandatory       | FullName                |
| UNIQUE      | Prevents duplicate values     | Email                   |
| FOREIGN KEY | Maintains valid relationships | StudentId in Attendance |
| DEFAULT     | Supplies a default value      | IsActive = TRUE         |
| CHECK       | Restricts allowed values      | Attendance status       |

Let's understand each constraint through practical SQL.

## **4. PRIMARY KEY – Identity of a record**

Every student needs a unique identity.

```sql
CREATE TABLE Students (
    StudentId INT PRIMARY KEY AUTO_INCREMENT,
    FullName VARCHAR(100),
    Email VARCHAR(150)
);
```

The primary key ensures:

- Every row has a unique identifier.
- A primary key cannot contain NULL.
- Duplicate primary key values are not allowed.

Example:

```plaintext
Students
+-----------+-------------+
| StudentId | FullName    |
+-----------+-------------+
| 101       | Amit Patil  |
| 102       | Sneha Joshi |
| 103       | Rahul Shah  |
+-----------+-------------+
```

**Mentor question:** Can two students have StudentId 101?

No. The database rejects the duplicate.

## **5. NOT NULL – Mandatory information**

A student must provide a name.

```sql
CREATE TABLE Students (
    StudentId INT PRIMARY KEY AUTO_INCREMENT,
    FullName VARCHAR(100) NOT NULL,
    Email VARCHAR(150) NOT NULL
);
```

The following insert will fail because FullName is missing:

```sql
INSERT INTO Students (Email)
VALUES ('amit@example.com');
```

**Business application:** Mandatory fields should be enforced at the database level, not only through frontend form validation.

## **6. UNIQUE – Prevent duplicate information**

Imagine two students register with the same email address.

That can create confusion in login and communication.

```sql
CREATE TABLE Students (
    StudentId INT PRIMARY KEY AUTO_INCREMENT,
    FullName VARCHAR(100) NOT NULL,
    Email VARCHAR(150) NOT NULL UNIQUE
);
```

Now try:

```sql
INSERT INTO Students (FullName, Email)
VALUES ('Amit Patil', 'amit@example.com');

INSERT INTO Students (FullName, Email)
VALUES ('Rahul Shah', 'amit@example.com');
```

The second insert fails.

**Remember:** A UNIQUE constraint creates a unique index. In MySQL, unique indexes allow multiple NULL values, subject to the column definition and database behavior. Use `NOT NULL UNIQUE` when the field must be both present and unique.

## **7. FOREIGN KEY – Maintain relationships**

Attendance cannot belong to a nonexistent student.

Consider:

```plaintext
Students
    |
    | StudentId
    |
    v
Attendance
```

Create the tables:

```sql
CREATE TABLE Students (
    StudentId INT PRIMARY KEY AUTO_INCREMENT,
    FullName VARCHAR(100) NOT NULL
);

CREATE TABLE Attendance (
    AttendanceId INT PRIMARY KEY AUTO_INCREMENT,
    StudentId INT NOT NULL,
    Status VARCHAR(20) NOT NULL,

    CONSTRAINT fk_attendance_student
        FOREIGN KEY (StudentId)
        REFERENCES Students(StudentId)
);
```

Now consider:

```sql
INSERT INTO Attendance (StudentId, Status)
VALUES (999, 'Present');
```

If StudentId 999 does not exist, MySQL rejects the insert.

This is called **referential integrity**.

### **Foreign key actions**

MySQL supports actions such as:

- `RESTRICT` – prevent deletion or update when dependent records exist.
- `CASCADE` – propagate certain parent changes to dependent records.
- `SET NULL` – set the foreign key to NULL, when the column permits it.

For attendance history, deleting a student should be considered carefully. Often, deactivating a student is safer than deleting historical business records.

## **8. DEFAULT – Automatically supply a value**

Suppose a new student is active unless explicitly deactivated.

```sql
CREATE TABLE Students (
    StudentId INT PRIMARY KEY AUTO_INCREMENT,
    FullName VARCHAR(100) NOT NULL,
    IsActive BOOLEAN NOT NULL DEFAULT TRUE
);
```

Insert:

```sql
INSERT INTO Students (FullName)
VALUES ('Amit Patil');
```

MySQL supplies `TRUE` for IsActive.

A default is used when the column is omitted or `DEFAULT` is specified. It does not generally replace an explicitly supplied NULL.

## **9. CHECK – Restrict allowed values**

Our attendance status must be one of:

- Present
- Late
- Excused
- Unexcused

```sql
CREATE TABLE Attendance (
    AttendanceId INT PRIMARY KEY AUTO_INCREMENT,
    StudentId INT NOT NULL,
    Status VARCHAR(20) NOT NULL,

    CONSTRAINT chk_attendance_status
        CHECK (
            Status IN (
                'Present',
                'Late',
                'Excused',
                'Unexcused'
            )
        )
);
```

This insert is valid:

```sql
INSERT INTO Attendance (StudentId, Status)
VALUES (101, 'Present');
```

This insert is invalid:

```sql
INSERT INTO Attendance (StudentId, Status)
VALUES (101, 'Holiday');
```

MySQL 8.0.16 and later enforce CHECK constraints.

## **10. Hands-on lab – TFLCoMentor Attendance Database**

Let's combine the constraints.

**Step 1 – Create database**

```sql
CREATE DATABASE TFLCoMentorDB;
USE TFLCoMentorDB;
```

**Step 2 – Students table**

```sql
CREATE TABLE Students (
    StudentId INT PRIMARY KEY AUTO_INCREMENT,
    FullName VARCHAR(100) NOT NULL,
    Email VARCHAR(150) NOT NULL UNIQUE,
    IsActive BOOLEAN NOT NULL DEFAULT TRUE
);
```

**Step 3 – Sessions table**

```sql
CREATE TABLE Sessions (
    SessionId INT PRIMARY KEY AUTO_INCREMENT,
    Topic VARCHAR(150) NOT NULL,
    SessionDate DATE NOT NULL
);
```

**Step 4 – Attendance table**

```sql
CREATE TABLE Attendance (
    AttendanceId INT PRIMARY KEY AUTO_INCREMENT,
    StudentId INT NOT NULL,
    SessionId INT NOT NULL,
    Status VARCHAR(20) NOT NULL DEFAULT 'Present',

    CONSTRAINT fk_attendance_student
        FOREIGN KEY (StudentId)
        REFERENCES Students(StudentId),

    CONSTRAINT fk_attendance_session
        FOREIGN KEY (SessionId)
        REFERENCES Sessions(SessionId),

    CONSTRAINT uq_student_session
        UNIQUE (StudentId, SessionId),

    CONSTRAINT chk_attendance_status
        CHECK (
            Status IN (
                'Present',
                'Late',
                'Excused',
                'Unexcused'
            )
        )
);
```

Notice this important constraint:

```sql
UNIQUE (StudentId, SessionId)
```

It prevents the same student from receiving multiple attendance records for the same session.

## **11. How constraints protect business rules**

**TFLCoMentor attendance data validation**

**Mentor records attendance**

**Database checks constraints**

Primary key valid?

Unique identity

Student exists?

Foreign key

Duplicate attendance?

Unique

Valid status?

Check

**Valid data**

Record accepted

**Invalid data**

Operation rejected

## **12. Constraints in full-stack development**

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
   Constraints    Indexes
       |             |
       v             v
  Data Integrity  Fast Lookup
       |             |
       +------+------+
              |
              v
       Reliable Reports
```

Each layer has a responsibility:

- React: user input and user experience.
- API: request validation and authorization.
- Service: business workflow and rules.
- Repository: database operations.
- Database: final enforcement of data integrity.

**Mentor's principle:** Frontend validation improves user experience. Database constraints protect the stored data, even when requests come from other applications or concurrent users.

## **13. TAP practical assignment**

**Problem statement: Build a reliable Attendance Database.**

Your task is to implement database rules for a batch of 40 students.

Requirements:

1. Create Students, Sessions and Attendance tables.
2. Make student email mandatory and unique.
3. Prevent attendance for nonexistent students.
4. Prevent duplicate attendance for a student in one session.
5. Restrict attendance status to Present, Late, Excused and Unexcused.
6. Define an appropriate default value.
7. Test valid and invalid inserts.
8. Capture database error messages and explain why the operations failed.

**Expected evidence:** SQL scripts, sample records, screenshots of successful constraint tests and an explanation of the business rules.

### **Assessment rubric**

| Assessment area                | Marks   |
| ------------------------------ | ------- |
| Primary key and NOT NULL       | 15      |
| UNIQUE constraints             | 15      |
| Foreign key relationships      | 20      |
| DEFAULT and CHECK              | 20      |
| Testing valid and invalid data | 20      |
| Documentation                  | 10      |
| **Total**                      | **100** |

## **14. Mentor knowledge check**

**TAP Database Quiz**

0/4 answered

**1. Which constraint prevents duplicate student email addresses?**

NOT NULL

UNIQUE

DEFAULT

CHECK



**2. Which constraint prevents duplicate attendance for the same student and session?**

PRIMARY KEY only

CHECK

UNIQUE(StudentId, SessionId)

DEFAULT



**3. Which constraint maintains a valid relationship between Attendance and Students?**

DEFAULT

FOREIGN KEY

CHECK

NOT NULL



**4. Which constraint restricts attendance status to approved values?**

CHECK

UNIQUE

PRIMARY KEY

DEFAULT



Check my answers

## **15. Mentor's closing thought**

A good database is not just a place where data is stored.

It is a system that protects business rules, maintains relationships and supports reliable information.

**Remember:**

- PRIMARY KEY identifies.
- NOT NULL mandates.
- UNIQUE prevents duplicates.
- FOREIGN KEY maintains relationships.
- DEFAULT supplies a value.
- CHECK validates allowed values.

> Design the rules before writing the application code. A reliable system begins with reliable data.

 