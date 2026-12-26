# 13. Transactions

## Mentor's goal

Keep related changes together so a business operation is either complete or not applied.

## ACID properties

- **Atomicity:** all changes in the transaction succeed together or are rolled back.
- **Consistency:** valid constraints hold before and after the transaction.
- **Isolation:** concurrent transactions are controlled to avoid unacceptable interference.
- **Durability:** committed changes survive failures according to the database's guarantees.

## Commit or roll back

Transferring stock or creating an order may touch several rows:

```sql
START TRANSACTION;

INSERT INTO orders (customer_id, status)
VALUES (101, 'PENDING');

SET @new_order_id = LAST_INSERT_ID();

INSERT INTO order_items (order_id, product_id, quantity, unit_price)
VALUES (@new_order_id, 7, 2, 4.50);

COMMIT;
```

If a required step fails, issue `ROLLBACK` instead of `COMMIT`. In application code, use the driver's transaction API and ensure exceptions roll back; do not rely on a session-scoped SQL variable for application logic.

## Isolation and concurrency

Isolation level affects which concurrent changes a transaction can see. InnoDB commonly uses `REPEATABLE READ` by default; applications should understand their configured isolation and locking behavior. Keep transactions short, access rows in a consistent order where possible, and retry deadlocks safely when the operation is retryable.

A transaction does not automatically prevent every logical race. For example, “read stock, then decrement it” may need a conditional update or row lock.

```sql
UPDATE inventory
SET quantity = quantity - 1
WHERE product_id = 7
  AND quantity > 0;
```

Check that exactly one row was affected before committing the purchase.

## Try it# **🌱 Transflower Mentor Session Notes**

## **Database Capability – 06: Transactions and ACID Properties**

**TAP | Database Engineering | Design Before Development | Mentor: Ravi Sir**

### **1. Today's learning goal**

Imagine a mentor is recording attendance for 40 TAP students.

The application performs these operations:

1. Creates an attendance record.
2. Updates the student's attendance summary.
3. Updates the daily batch report.

Now imagine the application crashes after the first operation.

The attendance record is saved, but the summary and report are not updated.

**Mentor asks:** How can we make sure that a group of database operations succeeds together or fails together?

The answer is: **Database Transactions.**

### **2. What is a transaction?**

A transaction is a group of database operations treated as one logical unit of work.

Think about transferring money between two bank accounts.

Suppose Ravi transfers ₹1,000 to Amit.

```plaintext
             BANK TRANSFER
                  |
          +-------+-------+
          |               |
          v               v
     Ravi Account     Amit Account
       - ₹1000          + ₹1000
```

Two operations are required:

- Debit ₹1,000 from Ravi.
- Credit ₹1,000 to Amit.

What if the debit succeeds but the credit fails?

Money disappears from the system!

A transaction ensures that both operations succeed or neither operation is committed.

### **3. Understanding ACID properties**

ACID represents four important transaction properties.

# **ACID**

# **A**

**Atomicity**

All operations succeed or none are committed.

# **C**

**Consistency**

The database moves from one valid state to another.

# **I**

**Isolation**

Concurrent transactions should not interfere in ways that violate the chosen isolation guarantees.

# **D**

**Durability**

Committed changes survive failures, subject to database durability configuration.

Let's understand each property through practical examples.

### **4. Atomicity – All or Nothing**

Consider an attendance operation.

```plaintext
Start Transaction
       |
       v
Insert Attendance
       |
       v
Update Attendance Summary
       |
       v
Update Batch Report
       |
       v
All successful?
    /       \
  Yes        No
   |          |
 COMMIT     ROLLBACK
   |          |
   v          v
Save all    Undo changes
changes     in transaction
```

Atomicity protects us from partially completed transactions.

### **5. Consistency – Maintain business rules**

Suppose attendance status must always be one of these values:

- Present
- Late
- Excused
- Unexcused

Our database constraint protects this rule.

```sql
CHECK (
    Status IN (
        'Present',
        'Late',
        'Excused',
        'Unexcused'
    )
)
```

Consistency means every committed transaction must preserve the database's defined integrity rules.

### **6. Isolation – Multiple users working together**

Imagine two mentors are recording attendance for the same student and session.

```plaintext
        Mentor A             Mentor B
           |                    |
           v                    v
      Transaction A        Transaction B
           |                    |
           +---------+----------+
                     |
                     v
                Database
                     |
                     v
             Isolation Control
```

The database manages concurrent operations according to the selected isolation level.

Common transaction isolation levels:

| Isolation level  | Basic idea                                                                |
| ---------------- | ------------------------------------------------------------------------- |
| READ UNCOMMITTED | May allow dirty reads                                                     |
| READ COMMITTED   | Reads only committed data                                                 |
| REPEATABLE READ  | Repeated reads of a row remain consistent within the transaction          |
| SERIALIZABLE     | Strongest standard isolation; transactions behave as if executed serially |

MySQL InnoDB defaults to `REPEATABLE READ`.

### **7. Durability – Once committed, preserve the result**

Suppose the attendance transaction is committed successfully.

The application restarts unexpectedly.

The committed attendance should still be available.

```plaintext
Transaction
     |
     v
   COMMIT
     |
     v
Database Storage
     |
     v
Application Crash
     |
     v
Application Restart
     |
     v
Committed Data Available
```

Durability is supported by database recovery and storage mechanisms, including transaction logs.

### **8. Practical MySQL lab – Bank transaction**

Let's experience transactions through SQL.

**Step 1: Create Accounts table**

```sql
CREATE DATABASE TransactionLab;
USE TransactionLab;

CREATE TABLE Accounts (
    AccountId INT PRIMARY KEY,
    AccountHolder VARCHAR(100) NOT NULL,
    Balance DECIMAL(12,2) NOT NULL
        CHECK (Balance >= 0)
);

INSERT INTO Accounts VALUES
(1, 'Ravi', 10000),
(2, 'Amit', 5000);
```

**Step 2: Begin a transaction**

```sql
START TRANSACTION;

UPDATE Accounts
SET Balance = Balance - 1000
WHERE AccountId = 1;

UPDATE Accounts
SET Balance = Balance + 1000
WHERE AccountId = 2;

COMMIT;
```

**Step 3: Verify the balances**

```sql
SELECT * FROM Accounts;
```

Expected result:

| AccountId | AccountHolder | Balance |
| --------- | ------------- | ------- |
| 1         | Ravi          | 9000    |
| 2         | Amit          | 6000    |

The money was transferred successfully.

**Step 4: Experiment with ROLLBACK**

```sql
START TRANSACTION;

UPDATE Accounts
SET Balance = Balance - 500
WHERE AccountId = 1;

UPDATE Accounts
SET Balance = Balance + 500
WHERE AccountId = 2;

ROLLBACK;
```

Check the balances again.

```sql
SELECT * FROM Accounts;
```

The balances return to their previous committed values.

**Mentor's observation:** `COMMIT` makes the transaction's changes permanent; `ROLLBACK` discards uncommitted changes.

### **9. Practical TAP lab – Attendance transaction**

Now let's apply the same principle to TFLCoMentor.

Suppose a mentor records attendance and also creates an audit record.

Both operations should succeed together.

```sql
CREATE TABLE AttendanceAudit (
    AuditId INT PRIMARY KEY AUTO_INCREMENT,
    StudentId INT NOT NULL,
    ActionName VARCHAR(50) NOT NULL,
    CreatedAt DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

Example transaction:

```sql
START TRANSACTION;

INSERT INTO Attendance
    (StudentId, SessionId, Status)
VALUES
    (1, 1, 'Present');

INSERT INTO AttendanceAudit
    (StudentId, ActionName)
VALUES
    (1, 'Attendance Marked');

COMMIT;
```

If either insert fails, the application should roll back the transaction rather than leave only one operation committed.

For a real application, handle errors in the application code and explicitly roll back when needed.

### **10. How ASP.NET Core uses transactions**

A React application sends an attendance request to the ASP.NET Core Web API.

The service coordinates the database operations.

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
Begin Transaction
         |
         +--------------------+
         |                    |
         v                    v
AttendanceRepository   AuditRepository
         |                    |
         v                    v
    INSERT                 INSERT
         |                    |
         +---------+----------+
                   |
                   v
             All Successful?
               /       \
             Yes        No
              |          |
           COMMIT     ROLLBACK
              |          |
              v          v
          HTTP 200    HTTP Error
```

With Entity Framework Core, the service can use an explicit transaction:

```csharp
public async Task MarkAttendanceAsync(
    int studentId,
    int sessionId)
{
    await using var transaction =
        await _dbContext.Database
            .BeginTransactionAsync();

    try
    {
        var attendance = new Attendance
        {
            StudentId = studentId,
            SessionId = sessionId,
            Status = "Present"
        };

        _dbContext.Attendances.Add(attendance);

        var audit = new AttendanceAudit
        {
            StudentId = studentId,
            ActionName = "Attendance Marked"
        };

        _dbContext.AttendanceAudits.Add(audit);

        await _dbContext.SaveChangesAsync();

        await transaction.CommitAsync();
    }
    catch
    {
        await transaction.RollbackAsync();
        throw;
    }
}
```

This is an illustrative service method. The actual application should also validate the student and session, handle duplicate attendance, and map exceptions to suitable API responses.

### **11. Important engineering concept: Transactions and business boundaries**

A transaction should represent one meaningful business operation.

For example:

| Business operation                       | Transaction boundary                     |
| ---------------------------------------- | ---------------------------------------- |
| Mark attendance and create audit entry   | One transaction                          |
| Transfer money between accounts          | One transaction                          |
| Create order and order items             | Usually one transaction                  |
| Send email notification after attendance | Usually outside the database transaction |

Why not keep a transaction open while sending an email?

Because external services may be slow or unavailable. Long-running transactions can lock database resources and affect other users.

For workflows involving multiple independent services, distributed transaction alternatives such as the Saga pattern and transactional outbox may be more suitable.

### **12. TAP practical assignment**

**Problem statement: Build a reliable attendance operation.**

Implement a transaction that:

1. Checks whether the student exists.
2. Checks whether the session exists.
3. Inserts an attendance record.
4. Inserts an audit record.
5. Commits both changes together.
6. Rolls back if an operation fails.
7. Prevents duplicate attendance using the existing unique constraint.

**Expected deliverables:**

- SQL transaction script.
- ASP.NET Core service implementation.
- Successful transaction screenshot.
- Rollback demonstration.
- Explanation of all four ACID properties.

### **13. Assessment rubric**

| Assessment area                     | Marks   |
| ----------------------------------- | ------- |
| Understanding ACID                  | 20      |
| SQL transaction implementation      | 20      |
| COMMIT and ROLLBACK                 | 20      |
| ASP.NET Core transaction handling   | 25      |
| Practical testing and documentation | 15      |
| **Total**                           | **100** |

### **14. Mentor knowledge check**

**TAP Database Quiz**

0 / 4 answered

**1. What does Atomicity mean?**

All or nothing

Only one user

Permanent storage

Fast searching



**2. Which SQL command saves transaction changes?**

ROLLBACK

COMMIT

DELETE

EXPLAIN



**3. Which ACID property deals with concurrent transactions?**

Atomicity

Consistency

Isolation

Durability



**4. What happens when an uncommitted transaction is rolled back?**

Changes are discarded

Changes become permanent

An index is created

A table is deleted



Check my answers

### **15. Mentor's closing thought**

A database operation is not successful merely because one SQL statement executed successfully.

A business operation is successful when all the required changes are completed consistently.

**Constraints protect individual data rules. Transactions protect complete business operations.**

As software engineers, we must think beyond individual SQL statements and understand the business operation as a whole.

### **Next learning milestone**

**Database Capability – 07: Database Views, Stored Procedures and Functions**

We will explore:

- Views as virtual tables.
- Stored procedures for reusable database operations.
- SQL functions for calculations.
- Separating application logic from database logic.
- Calling stored procedures from ASP.NET Core.

*Our next business question: Can we prepare a reusable attendance report directly inside the database instead of repeating the same SQL query in every application?*

Simulate a two-step order operation where the second insert violates a constraint. Verify that the first insert does not remain after rollback.

## Remember

Define the business unit of work, make all related changes transactional, and test failure paths as carefully as success paths.
