# **🌱 Transflower Mentor Session Notes**

## **Database Capability – 10: Database Security, Users and Permissions**

**TAP | Database Engineering | Design Before Development | Mentor: Ravi Sir**

Learning theme: Protect data through identity, authorization and least privilege.

## **1. Mentor's goal**

By the end of this session, TAP students should be able to:

- Explain database authentication and authorization.
- Create MySQL users.
- Understand database privileges and roles.
- Use `GRANT` and `REVOKE`.
- Apply the principle of least privilege.
- Prevent SQL injection using parameterized queries.
- Secure database access from an ASP.NET Core application.

## **2. Start with a business story**

Imagine TFLCoMentor has 100 students, 5 mentors and 2 administrators.

The system stores:

- Student personal information.
- Attendance records.
- Assessment results.
- Mentor feedback.
- Placement readiness.
- Employer information.

Should every student have permission to access every student's records?

Should every mentor be able to delete student accounts?

Should the React application connect directly to MySQL using an administrator account?

**No.**

Different users have different responsibilities. Database security ensures that access is controlled and data is protected.

## **3. Authentication vs Authorization**

Consider entering a corporate office.

- The security guard checks your identity.
- The access-control system checks which areas you are allowed to enter.

These are two different responsibilities.

| Concept        | Meaning          | Example                      |
| -------------- | ---------------- | ---------------------------- |
| Authentication | Who are you?     | Verify username and password |
| Authorization  | What can you do? | Allow SELECT but deny DELETE |

**Mentor asks:** If a person successfully logs into the application, does that mean they should have access to all database tables?

No. Authentication does not automatically grant authorization.

## **4. Understand MySQL users**

MySQL maintains its own database accounts.

A MySQL account is commonly identified by:

```plaintext
'username'@'host'
```

Examples:

```plaintext
'root'@'localhost'
'tfl_app'@'localhost'
'tfl_report'@'localhost'
```

The host part matters. These are separate account identities.

### **Step 1: Create a database**

```sql
CREATE DATABASE IF NOT EXISTS TFLCoMentorDB;

USE TFLCoMentorDB;

CREATE TABLE Students (
    StudentId INT PRIMARY KEY AUTO_INCREMENT,
    FullName VARCHAR(100) NOT NULL,
    Email VARCHAR(150) NOT NULL UNIQUE,
    IsActive BOOLEAN DEFAULT TRUE
);

CREATE TABLE Attendance (
    AttendanceId INT PRIMARY KEY AUTO_INCREMENT,
    StudentId INT NOT NULL,
    SessionId INT NOT NULL,
    Status VARCHAR(20) NOT NULL,
    FOREIGN KEY (StudentId)
        REFERENCES Students(StudentId)
);
```

### **Step 2: Create an application user**

```sql
CREATE USER 'tfl_app'@'localhost'
IDENTIFIED BY 'ReplaceWithAStrongSecret!';
```

This creates a separate account for the application.



Security practice

&#x20;The password above is only a lab placeholder. Never use sample passwords in production.



## **5. Database privileges**

MySQL provides different privileges for different operations.

| Privilege | Purpose                   |
| --------- | ------------------------- |
| SELECT    | Read records              |
| INSERT    | Add records               |
| UPDATE    | Modify records            |
| DELETE    | Delete records            |
| CREATE    | Create database objects   |
| ALTER     | Modify table structure    |
| DROP      | Delete database objects   |
| EXECUTE   | Execute stored routines   |
| TRIGGER   | Create or manage triggers |

Think about a college library.

- Students can view available books.
- Librarians can issue and return books.
- Administrators can manage the library structure.

Everyone does not need administrator privileges.

## **6. GRANT: Give database permissions**

Suppose the TFLCoMentor application needs to read and update student records and insert attendance.

We can grant specific permissions.

```sql
GRANT SELECT, INSERT, UPDATE
ON TFLCoMentorDB.Students
TO 'tfl_app'@'localhost';
```

Grant attendance permissions:

```sql
GRANT SELECT, INSERT, UPDATE
ON TFLCoMentorDB.Attendance
TO 'tfl_app'@'localhost';
```

Check permissions:

```sql
SHOW GRANTS FOR 'tfl_app'@'localhost';
```

Notice that we did not grant `DROP`, `ALTER` or unrestricted database administration privileges.

## **7. REVOKE: Remove database permissions**

Suppose the application no longer needs to delete attendance records.

If DELETE permission had previously been granted, revoke it:

```sql
REVOKE DELETE
ON TFLCoMentorDB.Attendance
FROM 'tfl_app'@'localhost';
```

Check again:

```sql
SHOW GRANTS FOR 'tfl_app'@'localhost';
```

**Engineering principle:** Access should be granted deliberately and removed when no longer required.

## **8. Principle of Least Privilege**

This is one of the most important security principles.

Give each user only the minimum permissions necessary to perform their responsibilities.

**TFLCoMentor access model**

**Database Administrator**

Manages schema, users, backup and database configuration.

Administrative access

**Application Service Account**

Performs approved application operations on selected tables and routines.

Restricted application access

**Reporting Account**

Reads approved views and reporting data.

Read-only access

### **Create a reporting user**

```sql
CREATE USER 'tfl_report'@'localhost'
IDENTIFIED BY 'AnotherStrongSecret!';
```

Grant read-only access:

```sql
GRANT SELECT
ON TFLCoMentorDB.*
TO 'tfl_report'@'localhost';
```

This account can read permitted database objects but cannot insert, update or delete records.

## **9. MySQL Roles**

Imagine you have 20 mentors.

Instead of assigning identical permissions individually to each mentor, you can define a role and grant that role to multiple accounts.

A role is a named collection of privileges.

### **Step 1: Create roles**

```sql
CREATE ROLE 'tfl_readonly_role';

CREATE ROLE 'tfl_attendance_role';
```

### **Step 2: Grant permissions to roles**

```sql
GRANT SELECT
ON TFLCoMentorDB.*
TO 'tfl_readonly_role';
```

```sql
GRANT SELECT, INSERT, UPDATE
ON TFLCoMentorDB.Attendance
TO 'tfl_attendance_role';
```

### **Step 3: Create a mentor account**

```sql
CREATE USER 'mentor_01'@'localhost'
IDENTIFIED BY 'ReplaceWithStrongSecret!';
```

### **Step 4: Assign a role**

```sql
GRANT 'tfl_readonly_role',
      'tfl_attendance_role'
TO 'mentor_01'@'localhost';
```

### **Step 5: Set the default role**

```sql
SET DEFAULT ROLE ALL
TO 'mentor_01'@'localhost';
```

Now inspect:

```sql
SHOW GRANTS FOR 'mentor_01'@'localhost';
```

Roles make permission management easier as an organization grows.

## **10. Application security architecture**

Now connect database security with the full-stack application.

```plaintext
             Student / Mentor
                    |
                    v
             React Frontend
                    |
                    v
             ASP.NET Core API
                    |
             Authentication
                    |
             Authorization
                    |
                    v
             Application Service
                    |
                    v
              Repository
                    |
              MySQL Driver
                    |
                    v
              MySQL Database
                    |
          +---------+---------+
          |                   |
          v                   v
     DB Privileges       Constraints
          |                   |
          v                   v
    Allowed Operations   Data Integrity
```

There are multiple security layers.

1. React controls the user experience, but it is not a security boundary.
2. ASP.NET Core authenticates users and enforces application permissions.
3. The repository uses a restricted database account.
4. MySQL privileges restrict what that account can execute.
5. Database constraints protect data integrity.

**Important distinction:** A database account is not the same as an application user. Hundreds of students may use the same application database account. The application must enforce which student's records each authenticated user can access.

## **11. SQL Injection: A serious security problem**

Consider a login application.

A developer writes:

```csharp
string sql =
    "SELECT * FROM Students WHERE Email = '" +
    email + "'";
```

This is dangerous because user input is directly concatenated into SQL.

An attacker may supply crafted input that changes the meaning of the SQL statement.

### **Better approach: Parameterized queries**

Using MySqlConnector:

```csharp
using MySqlConnector;

public async Task<Student?> GetStudentByEmail(
    string email)
{
    using var connection =
        new MySqlConnection(connectionString);

    await connection.OpenAsync();

    string sql = """
        SELECT StudentId, FullName, Email
        FROM Students
        WHERE Email = @Email
        """;

    using var command =
        new MySqlCommand(sql, connection);

    command.Parameters.AddWithValue(
        "@Email", email);

    using var reader =
        await command.ExecuteReaderAsync();

    if (await reader.ReadAsync())
    {
        return new Student
        {
            StudentId = reader.GetInt32("StudentId"),
            FullName = reader.GetString("FullName"),
            Email = reader.GetString("Email")
        };
    }

    return null;
}
```

### **What changed?**

```plaintext
Unsafe approach:

User Input
    |
    v
String Concatenation
    |
    v
SQL Statement
    |
    v
Possible SQL Injection


Safe approach:

User Input
    |
    v
SQL Template + Parameter
    |
    v
Database Driver
    |
    v
SQL Statement + Separate Value
```

The database driver sends parameter values separately from SQL syntax. This prevents the input from being interpreted as SQL code.

**Mentor's rule:** Never build SQL statements by concatenating untrusted input.

## **12. Secure the connection string**

Do not hardcode database credentials in source code.

A local development configuration might look like:

```json
{
  "ConnectionStrings": {
    "TFLCoMentorDB": "Server=localhost;Database=TFLCoMentorDB;User ID=tfl_app;Password=YOUR_SECRET;"
  }
}
```

For local development, use .NET User Secrets or environment variables to supply credentials rather than committing real passwords to Git.

For production:

- Use a secrets manager.
- Use encrypted database connections with certificate validation.
- Restrict network access to the database server.
- Rotate credentials periodically.
- Avoid exposing database ports publicly.
- Never send database credentials to React.

## **13. TAP practical assignment**



Hands-on lab

**Build a Secure TFLCoMentor Database Access Model**



### **Business problem**

TFLCoMentor has three categories of access:

- Application: reads students and manages attendance.
- Reporting: reads reporting data.
- Administrator: manages database objects and users.

### **Student implementation tasks**

1. Create the `TFLCoMentorDB` database.
2. Create the Students and Attendance tables.
3. Create the `tfl_app` user.
4. Grant SELECT, INSERT and UPDATE permissions to the appropriate tables.
5. Create the `tfl_report` user with read-only permissions.
6. Create a role for attendance operations.
7. Assign the role to a mentor database account.
8. Demonstrate `GRANT` and `REVOKE`.
9. Write a parameterized C# query using MySqlConnector.
10. Explain how ASP.NET Core authentication and authorization protect application-level data.

### **Assessment rubric**

| Assessment area                 | Marks   |
| ------------------------------- | ------- |
| Database and user creation      | 10      |
| GRANT and REVOKE                | 15      |
| MySQL role management           | 15      |
| Least privilege design          | 15      |
| SQL injection understanding     | 15      |
| Parameterized C# query          | 15      |
| Connection security             | 5       |
| Documentation and demonstration | 10      |
| **Total**                       | **100** |

## **14. Mentor knowledge check**

**Test your understanding**

0 / 4 answered

**1. What is authentication?**

Determining what a user can access

Verifying a user's identity

Creating a database

Deleting records

**2. Which SQL statement grants database permissions?**

GRANT

REVOKE

DROP

UPDATE

**3. What does least privilege mean?**

Everyone gets administrator access

Give only the permissions necessary

Disable all users

Allow unrestricted database access

**4. What is the recommended way to pass user input into SQL?**

String concatenation

SQL comments

Parameterized queries

Dynamic SQL with raw input

Submit answers

## **15. Mentor's closing message**

Students, imagine building a software system for 10,000 learners.

A good application should not trust every user with every record. A good database should not give every application unrestricted access.

Security is not a feature added at the end. It is a design responsibility from the beginning.

**Authentication identifies. Authorization controls. Constraints protect. Least privilege limits damage.**

Remember:

> A well-designed system does not merely decide what users can do. It also ensures what they cannot do.

## **16. Next TAP learning milestone**

**Database Capability – 11: Database Backup, Restore and Recovery**

Upcoming topics:

- Why database backups matter.
- Logical and physical backups.
- MySQL `mysqldump`.
- Restoring databases.
- Full and incremental backup concepts.
- Point-in-time recovery and binary logs.
- Backup scheduling.
- Disaster recovery planning.
- Protecting TFLCoMentor business data.

**Business question for the next session:**

*"What happens to Transflower's student attendance, assessments and learning history if the database server crashes tomorrow?"*

That question takes us from database security to database reliability and recovery.